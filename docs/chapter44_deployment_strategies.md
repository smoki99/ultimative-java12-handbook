# Chapter 44: Deployment Strategies and DevOps

## Introduction to Deployment Strategies

Modern software development requires understanding various deployment strategies to ensure reliable, scalable, and efficient application delivery. This chapter covers different deployment approaches and DevOps practices for Java applications.

### Key Topics Covered

- Continuous Integration/Continuous Deployment (CI/CD)
- Docker containerization
- Kubernetes orchestration
- Blue-green deployments
- Canary releases
- Rollback strategies
- Monitoring and logging
- Infrastructure as Code (IaC)

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DeploymentApplication {
    public static void main(String[] args) {
        SpringApplication.run(DeploymentApplication.class, args);
    }
}
```

## Continuous Integration/Continuous Deployment (CI/CD)

### Jenkins Pipeline Configuration

```groovy
pipeline {
    agent any
    
    environment {
        DOCKER_REGISTRY = 'your-registry.com'
        APP_NAME = 'java12-handbook-app'
    }
    
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/your-repo/java12-handbook.git'
            }
        }
        
        stage('Build') {
            steps {
                sh 'mvn clean compile'
                sh 'mvn test'
            }
        }
        
        stage('Package') {
            steps {
                sh 'mvn package'
            }
        }
        
        stage('Docker Build') {
            steps {
                script {
                    docker.build("${DOCKER_REGISTRY}/${APP_NAME}:${env.BUILD_NUMBER}")
                }
            }
        }
        
        stage('Push to Registry') {
            steps {
                script {
                    docker.withRegistry("https://${DOCKER_REGISTRY}", 'docker-hub-credentials') {
                        docker.image("${DOCKER_REGISTRY}/${APP_NAME}:${env.BUILD_NUMBER}").push()
                    }
                }
            }
        }
        
        stage('Deploy') {
            steps {
                sh 'kubectl set image deployment/${APP_NAME} ${APP_NAME}=${DOCKER_REGISTRY}/${APP_NAME}:${env.BUILD_NUMBER}'
            }
        }
    }
}
```

### GitHub Actions Workflow

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v2
    
    - name: Set up JDK
      uses: actions/setup-java@v2
      with:
        java-version: '12'
        distribution: 'adopt'
    
    - name: Build with Maven
      run: mvn clean package
    
    - name: Run Tests
      run: mvn test
    
    - name: Build Docker Image
      run: |
        docker build -t ${{ secrets.DOCKER_REGISTRY }}/java12-handbook:${{ github.sha }} .
    
    - name: Push to Registry
      run: |
        echo ${{ secrets.DOCKER_PASSWORD }} | docker login -u ${{ secrets.DOCKER_USERNAME }} --password-stdin
        docker push ${{ secrets.DOCKER_REGISTRY }}/java12-handbook:${{ github.sha }}
```

## Docker Containerization

### Dockerfile for Java Application

```dockerfile
FROM openjdk:12-jre-slim

# Set working directory
WORKDIR /app

# Copy application jar
COPY target/java12-handbook-1.0.0.jar app.jar

# Expose port
EXPOSE 8080

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8080/actuator/health || exit 1

# Run application
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Multi-stage Docker Build

```dockerfile
# Build stage
FROM openjdk:12-jdk-slim AS builder

WORKDIR /app
COPY . .
RUN mvn clean package -DskipTests

# Runtime stage
FROM openjdk:12-jre-slim AS runtime

WORKDIR /app
COPY --from=builder /app/target/java12-handbook-1.0.0.jar app.jar

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Docker Compose for Multi-service Setup

```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=docker
      - DATABASE_URL=jdbc:postgresql://db:5432/myapp
    depends_on:
      - db
    restart: unless-stopped
    
  db:
    image: postgres:13
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    restart: unless-stopped
    
  redis:
    image: redis:6-alpine
    ports:
      - "6379:6379"
    restart: unless-stopped

volumes:
  postgres_data:
```

## Kubernetes Deployment

### Kubernetes Deployment Manifest

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: java12-handbook-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: java12-handbook
  template:
    metadata:
      labels:
        app: java12-handbook
    spec:
      containers:
      - name: app
        image: your-registry.com/java12-handbook:latest
        ports:
        - containerPort: 8080
        env:
        - name: SPRING_PROFILES_ACTIVE
          value: "kubernetes"
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /actuator/health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /actuator/ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: java12-handbook-service
spec:
  selector:
    app: java12-handbook
  ports:
  - port: 80
    targetPort: 8080
  type: LoadBalancer
```

### Kubernetes ConfigMap and Secret

```yaml
# configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  application.properties: |
    spring.datasource.url=jdbc:postgresql://db:5432/myapp
    spring.datasource.username=user
    spring.datasource.password=password
    logging.level.com.example=DEBUG

---
# secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
type: Opaque
data:
  database-password: cGFzc3dvcmQxMjM= # base64 encoded
  api-key: YWJjZGVmZ2hpams= # base64 encoded
```

## Blue-Green Deployment Strategy

### Spring Boot Configuration for Blue-Green

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.cloud.client.discovery.EnableDiscoveryClient;

@SpringBootApplication
@EnableDiscoveryClient
@ConfigurationProperties(prefix = "deployment")
public class BlueGreenApplication {
    public static void main(String[] args) {
        SpringApplication.run(BlueGreenApplication.class, args);
    }
}

@Component
@ConfigurationProperties(prefix = "bluegreen")
public class BlueGreenConfig {
    private String environment = "blue";
    private String version = "v1.0.0";
    
    // Getters and setters
    public String getEnvironment() { return environment; }
    public void setEnvironment(String environment) { this.environment = environment; }
    
    public String getVersion() { return version; }
    public void setVersion(String version) { this.version = version; }
}
```

### Deployment Script for Blue-Green

```bash
#!/bin/bash

# Blue-Green deployment script
BLUE_SERVICE="java12-handbook-blue"
GREEN_SERVICE="java12-handbook-green"

# Deploy new version to blue environment
echo "Deploying new version to BLUE environment..."
kubectl set image deployment/$BLUE_SERVICE app=your-registry.com/java12-handbook:new-version

# Wait for blue service to be ready
echo "Waiting for blue service to become ready..."
kubectl rollout status deployment/$BLUE_SERVICE

# Switch traffic to blue
echo "Switching traffic to BLUE environment..."
kubectl patch service java12-handbook-service -p '{"spec":{"selector":{"app":"java12-handbook-blue"}}}'

# Optionally, deploy to green and test
echo "Deploying new version to GREEN environment for testing..."
kubectl set image deployment/$GREEN_SERVICE app=your-registry.com/java12-handbook:new-version

# Wait for green service to be ready
echo "Waiting for green service to become ready..."
kubectl rollout status deployment/$GREEN_SERVICE

echo "Deployment complete!"
```

## Canary Release Strategy

### Spring Boot Actuator for Canary Release

```java
import org.springframework.boot.actuate.health.Health;
import org.springframework.boot.actuate.health.HealthIndicator;
import org.springframework.stereotype.Component;

@Component
public class CanaryHealthIndicator implements HealthIndicator {
    
    @Override
    public Health health() {
        // Check if canary release is active
        boolean canaryActive = System.getenv("CANARY_RELEASE") != null && 
                              "true".equals(System.getenv("CANARY_RELEASE"));
        
        if (canaryActive) {
            return Health.up()
                    .withDetail("canary", "active")
                    .withDetail("version", "v2.0.0")
                    .build();
        } else {
            return Health.down()
                    .withDetail("canary", "inactive")
                    .build();
        }
    }
}

@RestController
@RequestMapping("/canary")
public class CanaryController {
    
    @GetMapping("/status")
    public Map<String, Object> getCanaryStatus() {
        Map<String, Object> status = new HashMap<>();
        status.put("active", System.getenv("CANARY_RELEASE") != null && 
                           "true".equals(System.getenv("CANARY_RELEASE")));
        status.put("version", System.getenv("APP_VERSION"));
        return status;
    }
    
    @PostMapping("/activate")
    public ResponseEntity<String> activateCanary() {
        // Logic to activate canary release
        return ResponseEntity.ok("Canary release activated");
    }
}
```

### Canary Deployment YAML

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: java12-handbook-canary
spec:
  replicas: 1
  selector:
    matchLabels:
      app: java12-handbook-canary
  template:
    metadata:
      labels:
        app: java12-handbook-canary
    spec:
      containers:
      - name: app
        image: your-registry.com/java12-handbook:v2.0.0
        ports:
        - containerPort: 8080
        env:
        - name: CANARY_RELEASE
          value: "true"
        - name: APP_VERSION
          value: "v2.0.0"
---
apiVersion: v1
kind: Service
metadata:
  name: java12-handbook-canary-service
spec:
  selector:
    app: java12-handbook-canary
  ports:
  - port: 8080
    targetPort: 8080
```

## Rollback Strategies

### Automated Rollback Script

```bash
#!/bin/bash

# Rollback script for Kubernetes deployment
DEPLOYMENT_NAME="java12-handbook-app"
NAMESPACE="default"

# Get current deployment version
CURRENT_VERSION=$(kubectl get deployment $DEPLOYMENT_NAME -n $NAMESPACE -o jsonpath='{.spec.template.spec.containers[0].image}' | cut -d: -f2)

echo "Current version: $CURRENT_VERSION"

# Get previous version from deployment history
PREVIOUS_VERSION=$(kubectl rollout history deployment/$DEPLOYMENT_NAME --revision=1 | grep "image:" | awk '{print $2}' | cut -d: -f2)

if [ -z "$PREVIOUS_VERSION" ]; then
    echo "No previous version found"
    exit 1
fi

echo "Rolling back to version: $PREVIOUS_VERSION"

# Perform rollback
kubectl rollout undo deployment/$DEPLOYMENT_NAME --to-revision=1

# Wait for rollback to complete
kubectl rollout status deployment/$DEPLOYMENT_NAME

echo "Rollback completed successfully"
```

### Spring Boot Rollback Configuration

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Profile;

@SpringBootApplication
public class RollbackApplication {
    public static void main(String[] args) {
        SpringApplication.run(RollbackApplication.class, args);
    }
}

@Configuration
@Profile("!rollback")
public class ProductionConfig {
    
    @Bean
    public ApplicationListener<ApplicationReadyEvent> readyEventListener() {
        return event -> {
            // Production-specific initialization
            System.out.println("Application started in production mode");
        };
    }
}

@Configuration
@Profile("rollback")
public class RollbackConfig {
    
    @Bean
    public ApplicationListener<ApplicationReadyEvent> rollbackEventListener() {
        return event -> {
            // Rollback-specific initialization
            System.out.println("Application started in rollback mode");
            // Log rollback action
            logRollbackAction();
        };
    }
    
    private void logRollbackAction() {
        // Log rollback details to monitoring system
        System.out.println("Rollback initiated at " + new Date());
    }
}
```

## Monitoring and Logging

### Spring Boot Actuator Configuration

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,env,logfile
  endpoint:
    health:
      show-details: always
      status:
        http-mapping:
          OUT_OF_SERVICE: 503
          DOWN: 503
          UP: 200
  metrics:
    web:
      server:
        request:
          autotime:
            enabled: true
    distribution:
      percentiles-histogram:
        http:
          requests: true
```

### Prometheus Metrics Configuration

```java
import io.micrometer.core.instrument.Gauge;
import io.micrometer.core.instrument.MeterRegistry;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

@Component
public class CustomMetrics {
    
    @Autowired
    private MeterRegistry meterRegistry;
    
    public void registerCustomMetrics() {
        Gauge.builder("app.user.count")
            .description("Number of active users")
            .register(meterRegistry, this, customMetrics -> getActiveUserCount());
            
        Gauge.builder("app.request.rate")
            .description("Requests per second")
            .register(meterRegistry, this, customMetrics -> getRequestRate());
    }
    
    private long getActiveUserCount() {
        // Implementation to get active user count
        return 1000L;
    }
    
    private double getRequestRate() {
        // Implementation to calculate request rate
        return 50.0;
    }
}
```

### Logback Configuration for Structured Logging

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder class="net.logstash.logback.encoder.LoggingEventCompositeJsonEncoder">
            <providers>
                <timestamp/>
                <logLevel/>
                <loggerName/>
                <message/>
                <mdc/>
                <arguments/>
                <stackTrace/>
            </providers>
        </encoder>
    </appender>
    
    <root level="INFO">
        <appender-ref ref="STDOUT"/>
    </root>
</configuration>
```

This completes Chapter 44 on Deployment Strategies and DevOps. The next chapters will cover advanced topics, security, and more.

</final_file_content>

IMPORTANT: For any future changes to this file, use the final_file_content shown above as your reference. This content reflects the current state of the file, including any auto-formatting (e.g., if you used single quotes but the formatter converted them to double quotes). Always base your SEARCH/REPLACE operations on this final version to ensure accuracy.

<environment_details>
# Visual Studio Code Visible Files
docs/chapter44_deployment_strategies.md

# Visual Studio Code Open Tabs
.clinerules
memory-bank/projectbrief.md
memory-bank/productContext.md
memory-bank/activeContext.md
memory-bank/systemPatterns.md
memory-bank/techContext.md
memory-bank/progress.md
README.md
docs/chapter01_introduction.md
docs/chapter02_basics.md
docs/chapter03_datatypes.md
docs/chapter04_operators.md
docs/chapter05_controlflow.md
docs/chapter06_methods.md
docs/chapter11_collections_framework.md
docs/chapter07_oop.md
docs/chapter08_inheritance_polymorphism.md
docs/chapter09_packages_access_modifiers.md
docs/chapter13_database_handling.md
docs/chapter14_spring_boot_basics.md
docs/chapter16_spring_boot_rest_apis.md
docs/chapter17_spring_boot_security.md
docs/chapter18_spring_boot_testing.md
docs/chapter19_spring_boot_apis.md
docs/chapter20_spring_boot_security.md
docs/chapter21_spring_boot_testing.md
docs/chapter22_spring_boot_mvc.md
docs/chapter23_spring_boot_data_jpa.md
docs/chapter24_spring_boot_rest_apis.md
docs/chapter25_spring_boot_testing.md
docs/chapter26_spring_boot_security.md
docs/chapter27_spring_boot_mvc.md
docs/chapter28_spring_boot_data_jpa.md
docs/chapter29_spring_boot_rest_apis.md
docs/chapter15_spring_boot_data_jpa.md
docs/chapter30_spring_boot_security.md
docs/chapter31_spring_boot_testing.md
docs/chapter32_spring_boot_mvc.md
docs/chapter33_spring_boot_data_jpa.md
docs/chapter34_spring_boot_rest_apis.md
docs/chapter35_spring_boot_security.md
docs/ch