# Chapter 42: Microservices with Spring Boot

## Introduction to Microservices Architecture

Microservices architecture is a software architectural approach that structures an application as a collection of loosely coupled services. This chapter covers building, deploying, and managing microservices using Spring Boot and related technologies.

### Key Topics Covered

- Microservices concepts and benefits
- Service discovery and registration
- API Gateway patterns
- Communication between services
- Distributed tracing
- Configuration management
- Security in microservices
- Monitoring and observability

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class MicroserviceApplication {
    public static void main(String[] args) {
        SpringApplication.run(MicroserviceApplication.class, args);
    }
}
```

## Service Discovery with Eureka

### Eureka Server Configuration

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.netflix.eureka.server.EnableEurekaServer;

@SpringBootApplication
@EnableEurekaServer
public class EurekaServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(EurekaServerApplication.class, args);
    }
}
```

### Eureka Client Configuration

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.client.discovery.EnableDiscoveryClient;

@SpringBootApplication
@EnableDiscoveryClient
public class ServiceClientApplication {
    public static void main(String[] args) {
        SpringApplication.run(ServiceClientApplication.class, args);
    }
}
```

### Eureka Client Properties

```properties
# application.properties
spring.application.name=user-service
eureka.client.service-url.default-zone=http://localhost:8761/eureka/
eureka.instance.prefer-ip-address=true
server.port=8081
```

## API Gateway with Spring Cloud Gateway

### Gateway Configuration

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.client.discovery.EnableDiscoveryClient;

@SpringBootApplication
@EnableDiscoveryClient
public class ApiGatewayApplication {
    public static void main(String[] args) {
        SpringApplication.run(ApiGatewayApplication.class, args);
    }
}
```

### Route Configuration

```java
import org.springframework.cloud.gateway.route.RouteLocator;
import org.springframework.cloud.gateway.route.builder.RouteLocatorBuilder;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class GatewayConfig {
    
    @Bean
    public RouteLocator customRouteLocator(RouteLocatorBuilder builder) {
        return builder.routes()
                .route("user-service", r -> r.path("/users/**")
                        .uri("lb://user-service"))
                .route("product-service", r -> r.path("/products/**")
                        .uri("lb://product-service"))
                .build();
    }
}
```

### Gateway Properties

```properties
# application.properties
spring.application.name=api-gateway
server.port=8080
spring.cloud.gateway.routes[0].id=user-service
spring.cloud.gateway.routes[0].uri=lb://user-service
spring.cloud.gateway.routes[0].predicates[0]=Path=/users/**
spring.cloud.gateway.routes[1].id=product-service
spring.cloud.gateway.routes[1].uri=lb://product-service
spring.cloud.gateway.routes[1].predicates[0]=Path=/products/**
eureka.client.service-url.default-zone=http://localhost:8761/eureka/
```

## Communication Between Microservices

### REST Client with Feign

```java
import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;

@FeignClient(name = "user-service", url = "${user.service.url:http://localhost:8081}")
public interface UserServiceClient {
    
    @GetMapping("/users/{id}")
    User getUserById(@PathVariable("id") Long id);
    
    @GetMapping("/users/email/{email}")
    User getUserByEmail(@PathVariable("email") String email);
}
```

### REST Client Configuration

```java
import org.springframework.cloud.openfeign.EnableFeignClients;
import org.springframework.context.annotation.Configuration;

@Configuration
@EnableFeignClients(basePackages = "com.example.client")
public class FeignConfig {
    // Feign configuration
}
```

### Asynchronous Communication with Spring Cloud Stream

```java
import org.springframework.cloud.stream.annotation.EnableBinding;
import org.springframework.cloud.stream.annotation.StreamListener;
import org.springframework.cloud.stream.messaging.Sink;
import org.springframework.cloud.stream.messaging.Source;
import org.springframework.messaging.handler.annotation.SendTo;

@EnableBinding({Source.class, Sink.class})
public class MessageProcessor {
    
    @StreamListener(Sink.INPUT)
    @SendTo(Source.OUTPUT)
    public String processMessage(String message) {
        // Process the incoming message
        System.out.println("Processing message: " + message);
        return "Processed: " + message;
    }
}
```

## Distributed Tracing with Spring Cloud Sleuth

### Tracing Configuration

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.client.discovery.EnableDiscoveryClient;

@SpringBootApplication
@EnableDiscoveryClient
public class TracingApplication {
    public static void main(String[] args) {
        SpringApplication.run(TracingApplication.class, args);
    }
}
```

### Trace Properties

```properties
# application.properties
spring.application.name=tracing-service
spring.sleuth.enabled=true
spring.sleuth.web.skip-pattern=(/health|/info)
spring.zipkin.base-url=http://localhost:9411
spring.sleuth.sampler.probability=1.0
```

### Custom Span Creation

```java
import brave.Tracer;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

@Service
public class TracingService {
    
    @Autowired
    private Tracer tracer;
    
    public void doWork() {
        // Create a custom span
        brave.Span span = tracer.nextSpan().name("custom-work").start();
        try {
            // Do some work
            performTask();
        } finally {
            span.finish();
        }
    }
    
    private void performTask() {
        // Task implementation
    }
}
```

## Configuration Management with Spring Cloud Config

### Config Server Setup

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.config.server.EnableConfigServer;

@SpringBootApplication
@EnableConfigServer
public class ConfigServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(ConfigServerApplication.class, args);
    }
}
```

### Config Server Properties

```properties
# application.properties
server.port=8888
spring.cloud.config.server.git.uri=https://github.com/example/config-repo
spring.cloud.config.server.git.username=username
spring.cloud.config.server.git.password=password
spring.cloud.config.server.git.clone-on-start=true
```

### Client Configuration

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.client.discovery.EnableDiscoveryClient;
import org.springframework.cloud.context.config.annotation.RefreshScope;

@SpringBootApplication
@EnableDiscoveryClient
@RefreshScope
public class ConfigClientApplication {
    public static void main(String[] args) {
        SpringApplication.run(ConfigClientApplication.class, args);
    }
}
```

### Client Properties

```properties
# bootstrap.properties
spring.application.name=user-service
spring.cloud.config.uri=http://localhost:8888
management.endpoints.web.exposure.include=refresh
```

## Security in Microservices

### OAuth2 Resource Server Configuration

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.security.config.annotation.method.configuration.EnableGlobalMethodSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;

@SpringBootApplication
@EnableWebSecurity
@EnableGlobalMethodSecurity(prePostEnabled = true)
public class SecurityApplication {
    public static void main(String[] args) {
        SpringApplication.run(SecurityApplication.class, args);
    }
}
```

### Security Configuration

```java
import org.springframework.context.annotation.Bean;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter;
import org.springframework.security.oauth2.server.resource.authentication.JwtAuthenticationConverter;

public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt
                    .jwtAuthenticationConverter(jwtAuthenticationConverter())
                )
            )
            .authorizeHttpRequests(authz -> authz
                .requestMatchers("/public/**").permitAll()
                .anyRequest().authenticated()
            );
    }
    
    @Bean
    public JwtAuthenticationConverter jwtAuthenticationConverter() {
        JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
        converter.setJwtGrantedAuthoritiesConverter(new CustomJwtGrantedAuthoritiesConverter());
        return converter;
    }
}
```

## Monitoring and Observability

### Micrometer Configuration

```java
import io.micrometer.core.instrument.MeterRegistry;
import org.springframework.boot.actuate.autoconfigure.metrics.MetricsProperties;
import org.springframework.boot.actuate.autoconfigure.metrics.export.simple.SimpleMetricsExportAutoConfiguration;
import org.springframework.boot.autoconfigure.EnableAutoConfiguration;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
@EnableAutoConfiguration(exclude = SimpleMetricsExportAutoConfiguration.class)
public class MonitoringConfig {
    
    @Bean
    public MeterRegistryCustomizer<MeterRegistry> metricsCommonTags() {
        return registry -> registry.config()
                .commonTags("application", "microservice-app");
    }
}
```

### Custom Metrics

```java
import io.micrometer.core.instrument.Counter;
import io.micrometer.core.instrument.MeterRegistry;
import org.springframework.stereotype.Component;

@Component
public class ServiceMetrics {
    
    private final Counter requestCounter;
    
    public ServiceMetrics(MeterRegistry registry) {
        this.requestCounter = Counter.builder("service.requests")
                .description("Number of service requests")
                .register(registry);
    }
    
    public void incrementRequests() {
        requestCounter.increment();
    }
}
```

### Health Check Integration

```java
import org.springframework.boot.actuate.health.Health;
import org.springframework.boot.actuate.health.HealthIndicator;
import org.springframework.stereotype.Component;

@Component
public class CustomHealthIndicator implements HealthIndicator {
    
    @Override
    public Health health() {
        // Perform custom health check logic
        boolean isServiceHealthy = checkServiceStatus();
        
        if (isServiceHealthy) {
            return Health.up()
                    .withDetail("service", "Microservice is running")
                    .withDetail("timestamp", System.currentTimeMillis())
                    .build();
        } else {
            return Health.down()
                    .withDetail("service", "Microservice is down")
                    .withDetail("timestamp", System.currentTimeMillis())
                    .build();
        }
    }
    
    private boolean checkServiceStatus() {
        // Implement your custom health check logic
        return true;
    }
}
```

This completes Chapter 42 on Microservices with Spring Boot. The next chapters will cover reactive programming, deployment strategies, and advanced topics.

</final_file_content>

IMPORTANT: For any future changes to this file, use the final_file_content shown above as your reference. This content reflects the current state of the file, including any auto-formatting (e.g., if you used single quotes but the formatter converted them to double quotes). Always base your SEARCH/REPLACE operations on this final version to ensure accuracy.

<environment_details>
# Visual Studio Code Visible Files
docs/chapter42_microservices.md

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
docs/chapter36_spring_boot_testing.md
docs/chapter37_spring_boot_mvc.md
docs/chapter38_spring_boot_rest_apis.md
docs/chapter39_database_handling.md
docs/chapter40_spring_security.md
docs/chapter41_spring_boot_advanced.md
docs/chapter42_microservices.md
docs/chapter10_exception_handling.md
docs/chapter12_streams_api.md

# Current Time
2/10/2026, 3:08:25 PM (Europe/Berlin, UTC+1:00)

# Context Window Usage
30,902 / 4.096K tokens used (755%)

# Current Mode
ACT MODE
</environment_details>