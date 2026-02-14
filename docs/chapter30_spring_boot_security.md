# Chapter 30: Spring Boot Security

## Introduction to Spring Boot Security

Spring Boot Security is a powerful framework that provides comprehensive security solutions for Spring applications. It handles authentication, authorization, and protection against common web application vulnerabilities.

### Core Security Concepts

- Authentication: Verifying who the user is
- Authorization: Determining what the authenticated user can do
- Protection against common attacks: CSRF, XSS, SQL injection
- Integration with various authentication mechanisms

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

## Spring Security Configuration

### Basic Security Configuration

```java
import org.springframework.context.annotation.Bean;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;

@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .authorizeRequests()
                .antMatchers("/public/**").permitAll()
                .antMatchers("/admin/**").hasRole("ADMIN")
                .antMatchers("/user/**").hasAnyRole("USER", "ADMIN")
                .anyRequest().authenticated()
            .and()
            .formLogin()
                .loginPage("/login")
                .defaultSuccessUrl("/dashboard")
                .permitAll()
            .and()
            .logout()
                .logoutUrl("/logout")
                .logoutSuccessUrl("/login?logout")
                .permitAll()
            .and()
            .csrf().disable(); // For REST APIs
    }
    
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

### JWT-based Security Configuration

```java
import org.springframework.context.annotation.Bean;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.config.annotation.authentication.builders.AuthenticationManagerBuilder;
import org.springframework.security.config.annotation.method.configuration.EnableGlobalMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;

@EnableWebSecurity
@EnableGlobalMethodSecurity(prePostEnabled = true)
public class JwtSecurityConfig extends WebSecurityConfigurerAdapter {
    
    private final JwtAuthenticationEntryPoint jwtAuthenticationEntryPoint;
    private final JwtRequestFilter jwtRequestFilter;
    private final UserDetailsService userDetailsService;
    
    public JwtSecurityConfig(JwtAuthenticationEntryPoint jwtAuthenticationEntryPoint,
                           JwtRequestFilter jwtRequestFilter,
                           UserDetailsService userDetailsService) {
        this.jwtAuthenticationEntryPoint = jwtAuthenticationEntryPoint;
        this.jwtRequestFilter = jwtRequestFilter;
        this.userDetailsService = userDetailsService;
    }
    
    @Override
    protected void configure(AuthenticationManagerBuilder auth) throws Exception {
        auth.userDetailsService(userDetailsService).passwordEncoder(passwordEncoder());
    }
    
    @Bean
    @Override
    public AuthenticationManager authenticationManagerBean() throws Exception {
        return super.authenticationManagerBean();
    }
    
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http.csrf().disable()
            .authorizeRequests()
                .antMatchers("/api/auth/**").permitAll()
                .antMatchers("/api/public/**").permitAll()
                .anyRequest().authenticated()
            .and()
            .exceptionHandling().authenticationEntryPoint(jwtAuthenticationEntryPoint)
            .and()
            .sessionManagement()
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS);
        
        http.addFilterBefore(jwtRequestFilter, UsernamePasswordAuthenticationFilter.class);
    }
    
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

## User Authentication and Authorization

### Custom UserDetailsService Implementation

```java
import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.stereotype.Service;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.Map;

@Service
public class CustomUserDetailsService implements UserDetailsService {
    
    private final Map<String, UserDetails> users = new HashMap<>();
    
    public CustomUserDetailsService() {
        // In a real application, this would come from a database
        users.put("admin", User.builder()
                .username("admin")
                .password("$2a$10$8K1p/9q3Y7d8z4c5v6b7a8c9d0e1f2g3h4i5j6k7l8m9n0o1p2q3r")
                .authorities("ROLE_ADMIN", "ROLE_USER")
                .build());
        
        users.put("user", User.builder()
                .username("user")
                .password("$2a$10$8K1p/9q3Y7d8z4c5v6b7a8c9d0e1f2g3h4i5j6k7l8m9n0o1p2q3r")
                .authorities("ROLE_USER")
                .build());
    }
    
    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        UserDetails user = users.get(username);
        if (user == null) {
            throw new UsernameNotFoundException("User not found: " + username);
        }
        return user;
    }
}
```

### Role-based Authorization

```java
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/admin")
public class AdminController {
    
    @GetMapping("/users")
    @PreAuthorize("hasRole('ADMIN')")
    public List<User> getAllUsers() {
        return userService.getAllUsers();
    }
    
    @PostMapping("/users")
    @PreAuthorize("hasRole('ADMIN') and hasPermission(#user, 'CREATE')")
    public User createUser(@RequestBody User user) {
        return userService.createUser(user);
    }
    
    @DeleteMapping("/users/{id}")
    @PreAuthorize("@userSecurityService.canDeleteUser(authentication, #id)")
    public void deleteUser(@PathVariable Long id) {
        userService.deleteUser(id);
    }
    
    @GetMapping("/reports")
    @PreAuthorize("hasAnyRole('ADMIN', 'REPORT_VIEWER')")
    public List<Report> getReports() {
        return reportService.getReports();
    }
}
```

## Password Security and Management

### Password Encoding and Validation

```java
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;

@Service
public class PasswordService {
    
    private final PasswordEncoder passwordEncoder = new BCryptPasswordEncoder();
    
    public String encodePassword(String password) {
        return passwordEncoder.encode(password);
    }
    
    public boolean verifyPassword(String rawPassword, String encodedPassword) {
        return passwordEncoder.matches(rawPassword, encodedPassword);
    }
    
    public boolean isPasswordStrong(String password) {
        // Check password strength requirements
        if (password.length() < 8) return false;
        if (!password.matches(".*[A-Z].*")) return false;
        if (!password.matches(".*[a-z].*")) return false;
        if (!password.matches(".*\\d.*")) return false;
        if (!password.matches(".*[!@#$%^&*()_+\\-=\\[\\]{};':\"\\\\|,.<>\\/?].*")) return false;
        return true;
    }
}
```

### Password Reset and Recovery

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;

@Service
public class UserService {
    
    @Autowired
    private PasswordResetTokenRepository tokenRepository;
    
    @Autowired
    private PasswordEncoder passwordEncoder;
    
    public void requestPasswordReset(String email) {
        // Generate reset token
        String token = UUID.randomUUID().toString();
        LocalDateTime expiryDate = LocalDateTime.now().plusHours(24);
        
        PasswordResetToken resetToken = new PasswordResetToken(token, email, expiryDate);
        tokenRepository.save(resetToken);
        
        // Send email with reset link
        emailService.sendPasswordResetEmail(email, token);
    }
    
    public void resetPassword(String token, String newPassword) {
        PasswordResetToken resetToken = tokenRepository.findByToken(token);
        
        if (resetToken == null || resetToken.getExpiryDate().isBefore(LocalDateTime.now())) {
            throw new RuntimeException("Invalid or expired token");
        }
        
        // Update user password
        User user = userRepository.findByEmail(resetToken.getEmail());
        user.setPassword(passwordEncoder.encode(newPassword));
        userRepository.save(user);
        
        // Remove token
        tokenRepository.delete(resetToken);
    }
}
```

## Session Management

### Session Configuration and Security

```java
import org.springframework.context.annotation.Bean;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter;
import org.springframework.security.config.http.SessionCreationPolicy;

@EnableWebSecurity
public class SessionSecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .sessionManagement()
                .sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED)
                .maximumSessions(1)
                .maxSessionsPreventsLogin(false)
                .expiredUrl("/login?expired")
            .and()
                .sessionFixation().migrateSession()
            .and()
            .authorizeRequests()
                .anyRequest().authenticated();
    }
}
```

### Session Timeout and Inactivity

```java
import org.springframework.context.annotation.Bean;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter;

@EnableWebSecurity
public class SessionTimeoutConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .sessionManagement()
                .sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED)
                .maximumSessions(1)
                .maxSessionsPreventsLogin(false)
                .expiredUrl("/login?expired")
            .and()
                .sessionFixation().migrateSession()
            .and()
            .authorizeRequests()
                .anyRequest().authenticated();
    }
    
    @Bean
    public HttpSessionListener httpSessionListener() {
        return new CustomHttpSessionListener();
    }
}

public class CustomHttpSessionListener implements HttpSessionListener {
    
    @Override
    public void sessionCreated(HttpSessionEvent se) {
        // Set session timeout (30 minutes)
        se.getSession().setMaxInactiveInterval(30 * 60);
    }
    
    @Override
    public void sessionDestroyed(HttpSessionEvent se) {
        // Cleanup resources when session ends
        System.out.println("Session destroyed: " + se.getSession().getId());
    }
}
```

## CSRF Protection

### Cross-Site Request Forgery Protection

```java
import org.springframework.context.annotation.Bean;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter;
import org.springframework.security.web.csrf.CsrfTokenRepository;
import org.springframework.security.web.csrf.HttpSessionCsrfTokenRepository;

@EnableWebSecurity
public class CsrfSecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .csrf()
                .csrfTokenRepository(csrfTokenRepository())
                .ignoringAntMatchers("/api/public/**")
            .and()
            .authorizeRequests()
                .anyRequest().authenticated();
    }
    
    @Bean
    public CsrfTokenRepository csrfTokenRepository() {
        HttpSessionCsrfTokenRepository repository = new HttpSessionCsrfTokenRepository();
        repository.setSessionAttributeName("_csrf");
        return repository;
    }
}
```

### CSRF Token in REST APIs

```java
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class CsrfController {
    
    @GetMapping("/api/csrf-token")
    public CsrfToken getCsrfToken(CsrfToken token) {
        return token;
    }
}

// In your frontend JavaScript:
// fetch('/api/csrf-token', { credentials: 'include' })
//   .then(response => response.json())
//   .then(token => {
//     // Include CSRF token in subsequent requests
//     fetch('/api/data', {
//       method: 'POST',
//       headers: {
//         'X-CSRF-TOKEN': token.token,
//         'Content-Type': 'application/json'
//       }
//     });
//   });
```

## OAuth2 and Social Login

### OAuth2 Configuration

```java
import org.springframework.context.annotation.Bean;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.oauth2.client.CommonOAuth2Provider;
import org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter;

@EnableWebSecurity
public class OAuth2SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .oauth2Login()
                .defaultSuccessUrl("/dashboard")
                .failureUrl("/login?error=true")
            .and()
            .authorizeRequests()
                .anyRequest().authenticated();
    }
}

@Configuration
@EnableConfigurationProperties(SecurityProperties.class)
public class OAuth2ClientConfig {
    
    @Bean
    public ClientRegistrationRepository clientRegistrationRepository(
            SecurityProperties securityProperties) {
        
        List<ClientRegistration> registrations = new ArrayList<>();
        
        if (securityProperties.getGoogle() != null) {
            registrations.add(ClientRegistration.withProviderConfiguration(
                CommonOAuth2Provider.GOOGLE.getBuilder()
                    .clientId(securityProperties.getGoogle().getClientId())
                    .clientSecret(securityProperties.getGoogle().getClientSecret())
                    .build()
            ).build());
        }
        
        return new InMemoryClientRegistrationRepository(registrations);
    }
}
```

## Security Best Practices

### Secure Coding Practices

```java
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/secure")
public class SecureController {
    
    // 1. Always validate input data
    @PostMapping("/users")
    public User createUser(@Valid @RequestBody CreateUserRequest request) {
        // Validate input
        if (request.getUsername() == null || request.getUsername().trim().isEmpty()) {
            throw new IllegalArgumentException("Username is required");
        }
        return userService.createUser(request);
    }
    
    // 2. Use proper authorization checks
    @GetMapping("/users/{id}")
    @PreAuthorize("@userSecurityService.canAccessUser(authentication, #id)")
    public User getUser(@PathVariable Long id) {
        return userService.getUser(id);
    }
    
    // 3. Implement rate limiting
    @PostMapping("/login")
    @RateLimiter(limit = 5, window = 60) // 5 requests per minute
    public ResponseEntity<LoginResponse> login(@RequestBody LoginRequest request) {
        // Login logic
        return ResponseEntity.ok(loginService.login(request));
    }
    
    // 4. Secure sensitive endpoints
    @DeleteMapping("/users/{id}")
    @PreAuthorize("hasRole('ADMIN') and #userId == authentication.principal.id")
    public void deleteUser(@PathVariable Long id) {
        userService.deleteUser(id);
    }
}
```

### Security Headers Configuration

```java
import org.springframework.context.annotation.Bean;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter;

@EnableWebSecurity
public class SecurityHeadersConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .headers()
                .frameOptions().deny()
                .contentTypeOptions().and()
                .httpStrictTransportSecurity()
                    .maxAgeInSeconds(31536000)
                    .includeSubdomains(true)
                    .preload(true)
                .and()
                .xssProtection()
                .and()
                .cacheControl();
    }
}
```

This concludes Chapter 30 on Spring Boot Security. The chapter covers comprehensive security topics including configuration, authentication and authorization, password management, session handling, CSRF protection, OAuth2 integration, and security best practices.