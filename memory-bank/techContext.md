# Java 21 Ultimate Handbook - Tech Context

## Technologies Overview

### Core Technologies
| Technology | Version | Purpose |
|------------|---------|---------|
| Java | 21 | Primary programming language |
| JDK | 21 | Development kit |
| JVM | 21 | Runtime environment |

### Build Tools
| Tool | Version | Configuration File |
|------|---------|-------------------|
| Maven | 3.9+ | pom.xml |
| Gradle | 8.x+ | build.gradle.kts / build.gradle |

### Frameworks & Libraries
| Component | Technology | Notes |
|-----------|------------|-------|
| Spring Boot | 3.2+ | Main application framework |
| Spring MVC | 6.x | Web layer framework |
| Spring Security | 6.x | Security management |
| Spring Data JPA | 3.2+ | Data access abstraction |
| Hibernate | 6.5+ | ORM implementation |

### Databases
| Type | Technology | Driver |
|------|------------|--------|
| SQL | PostgreSQL | org.postgresql:postgresql |
| SQL | MySQL | mysql:mysql-connector-j |
| SQL | H2 (dev) | com.h2database:h2 |
| NoSQL | MongoDB | org.springframework.data:spring-data-mongodb |
| Cache | Redis | org.springframework.data:spring-data-redis |

### API Documentation
| Tool | Version | Format |
|------|---------|--------|
| SpringDoc OpenAPI | 2.3+ | OpenAPI 3.0 |
| Swagger UI | 5.x | Interactive documentation |

### DevOps Tools
| Category | Tool | Purpose |
|----------|------|---------|
| Containerization | Docker | Application packaging |
| Orchestration | Kubernetes | Deployment automation |
| CI/CD | GitHub Actions | Build & deploy pipeline |

## Development Setup

### Required Software
1. **Java 21 JDK**
   - Download from [Adoptium](https://adoptium.net/)
   - Verify: `java --version`

2. **IDE Options**
   - IntelliJ IDEA (Community or Ultimate)
   - VS Code with Java extensions
   - Eclipse with OpenJDK

3. **Build Tools**
   - Maven 3.9+ or Gradle 8.x
   - IDE bundled or standalone

### Project Structure Template
```
my-application/
├── src/
│   ├── main/
│   │   ├── java/com/example/package/
│   │   └── resources/
│   └── test/java/com/example/package/
├── pom.xml (or build.gradle.kts)
└── README.md
```

## Technical Constraints

### Compatibility Requirements
- Java 21 features only (no preview features)
- Spring Boot 3.x compatible (requires Java 17+)
- Maven/Gradle must support Java 21 modules

### Best Practices
- Use `var` for local variables where type is obvious
- Leverage records for immutable data carriers
- Use text blocks for multi-line strings
- Apply pattern matching where applicable
- Prefer virtual threads for high-concurrency scenarios

## Tool Usage Patterns

### Maven Commands
```bash
# Create new project
mvn archetype:generate

# Build project
mvn clean package

# Run application
mvn spring-boot:run

# Run tests
mvn test
```

### Gradle Commands
```kotlin
// Create wrapper
gradle wrapper --gradle-version 8.5

// Build project
./gradlew build

// Run application
./gradlew bootRun

// Run tests
./gradlew test