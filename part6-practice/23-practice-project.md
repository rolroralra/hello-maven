# Chapter 23: Practice Project

> 실습 프로젝트: 멀티 모듈 웹 애플리케이션

## 학습 목표

- 실제 프로젝트 구조를 설계할 수 있다
- 학습한 Maven 기능을 종합적으로 적용할 수 있다
- 멀티 모듈 웹 애플리케이션을 빌드할 수 있다

## 사전 요구사항

- Part 1~5 완료
- Java 및 Spring Boot 기본 지식

---

## 1. 프로젝트 개요

### 1.1 프로젝트 소개

**Task Manager** - 간단한 할 일 관리 애플리케이션

```
┌─────────────────────────────────────────────────────────────────┐
│                   Task Manager 구조                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌──────────────────────────────────────────────────────────┐ │
│   │                     task-manager                         │ │
│   │                    (Root Project)                        │ │
│   └──────────────────────────────────────────────────────────┘ │
│                            │                                    │
│        ┌───────────────────┼───────────────────┐               │
│        │                   │                   │                │
│        ▼                   ▼                   ▼                │
│   ┌──────────┐       ┌──────────┐       ┌──────────┐          │
│   │  common  │       │   core   │       │   api    │          │
│   │  (공통)  │       │ (비즈니스)│       │ (REST)   │          │
│   └──────────┘       └──────────┘       └──────────┘          │
│                                                                 │
│   • common: 공통 유틸리티, DTO                                  │
│   • core: 도메인 모델, 비즈니스 로직                            │
│   • api: REST API, Spring Boot 애플리케이션                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 기능 요구사항

| 기능 | 설명 |
|------|------|
| Task 생성 | 새로운 할 일 생성 |
| Task 조회 | 전체/개별 할 일 조회 |
| Task 수정 | 할 일 내용/상태 변경 |
| Task 삭제 | 할 일 삭제 |

### 1.3 기술 스택

- Java 21
- Spring Boot 3.2
- Maven 3.9
- H2 Database (개발)
- JUnit 5, AssertJ

---

## 2. 프로젝트 구조 생성

### 2.1 디렉토리 구조

```
task-manager/
├── pom.xml                          # Root POM
├── mvnw                             # Maven Wrapper
├── mvnw.cmd
├── .mvn/
│   └── wrapper/
│       ├── maven-wrapper.jar
│       └── maven-wrapper.properties
│
├── common/                          # 공통 모듈
│   ├── pom.xml
│   └── src/
│       ├── main/java/
│       └── test/java/
│
├── core/                            # 핵심 모듈
│   ├── pom.xml
│   └── src/
│       ├── main/java/
│       └── test/java/
│
└── api/                             # API 모듈
    ├── pom.xml
    └── src/
        ├── main/
        │   ├── java/
        │   └── resources/
        └── test/java/
```

### 2.2 Root POM 생성

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>task-manager</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <name>Task Manager</name>
    <description>Multi-module Task Management Application</description>

    <!-- 모듈 정의 -->
    <modules>
        <module>common</module>
        <module>core</module>
        <module>api</module>
    </modules>

    <!-- 속성 정의 -->
    <properties>
        <!-- 기본 설정 -->
        <java.version>21</java.version>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>

        <!-- 버전 관리 -->
        <spring-boot.version>3.2.5</spring-boot.version>
        <lombok.version>1.18.32</lombok.version>
        <mapstruct.version>1.5.5.Final</mapstruct.version>

        <!-- 플러그인 버전 -->
        <maven-compiler-plugin.version>3.12.1</maven-compiler-plugin.version>
        <maven-surefire-plugin.version>3.2.5</maven-surefire-plugin.version>
    </properties>

    <!-- 의존성 관리 -->
    <dependencyManagement>
        <dependencies>
            <!-- Spring Boot BOM -->
            <dependency>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-dependencies</artifactId>
                <version>${spring-boot.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>

            <!-- 프로젝트 모듈 -->
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>task-manager-common</artifactId>
                <version>${project.version}</version>
            </dependency>
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>task-manager-core</artifactId>
                <version>${project.version}</version>
            </dependency>

            <!-- 추가 라이브러리 -->
            <dependency>
                <groupId>org.mapstruct</groupId>
                <artifactId>mapstruct</artifactId>
                <version>${mapstruct.version}</version>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <!-- 공통 의존성 -->
    <dependencies>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <scope>provided</scope>
        </dependency>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.assertj</groupId>
            <artifactId>assertj-core</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <!-- 빌드 설정 -->
    <build>
        <pluginManagement>
            <plugins>
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-compiler-plugin</artifactId>
                    <version>${maven-compiler-plugin.version}</version>
                    <configuration>
                        <release>${java.version}</release>
                        <annotationProcessorPaths>
                            <path>
                                <groupId>org.projectlombok</groupId>
                                <artifactId>lombok</artifactId>
                                <version>${lombok.version}</version>
                            </path>
                            <path>
                                <groupId>org.mapstruct</groupId>
                                <artifactId>mapstruct-processor</artifactId>
                                <version>${mapstruct.version}</version>
                            </path>
                        </annotationProcessorPaths>
                    </configuration>
                </plugin>

                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-surefire-plugin</artifactId>
                    <version>${maven-surefire-plugin.version}</version>
                </plugin>

                <plugin>
                    <groupId>org.springframework.boot</groupId>
                    <artifactId>spring-boot-maven-plugin</artifactId>
                    <version>${spring-boot.version}</version>
                </plugin>
            </plugins>
        </pluginManagement>

        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
            </plugin>
        </plugins>
    </build>

    <!-- 프로파일 -->
    <profiles>
        <profile>
            <id>dev</id>
            <activation>
                <activeByDefault>true</activeByDefault>
            </activation>
            <properties>
                <spring.profiles.active>dev</spring.profiles.active>
            </properties>
        </profile>
        <profile>
            <id>prod</id>
            <properties>
                <spring.profiles.active>prod</spring.profiles.active>
            </properties>
        </profile>
    </profiles>
</project>
```

---

## 3. Common 모듈

### 3.1 pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>com.example</groupId>
        <artifactId>task-manager</artifactId>
        <version>1.0.0-SNAPSHOT</version>
    </parent>

    <artifactId>task-manager-common</artifactId>

    <dependencies>
        <!-- 유효성 검증 -->
        <dependency>
            <groupId>jakarta.validation</groupId>
            <artifactId>jakarta.validation-api</artifactId>
        </dependency>
    </dependencies>
</project>
```

### 3.2 공통 DTO

```java
// common/src/main/java/com/example/taskmanager/common/dto/TaskDto.java
package com.example.taskmanager.common.dto;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;
import lombok.Builder;
import lombok.Data;

import java.time.LocalDateTime;

@Data
@Builder
public class TaskDto {
    private Long id;

    @NotBlank(message = "제목은 필수입니다")
    @Size(max = 100, message = "제목은 100자 이내여야 합니다")
    private String title;

    @Size(max = 500, message = "설명은 500자 이내여야 합니다")
    private String description;

    private TaskStatus status;
    private LocalDateTime createdAt;
    private LocalDateTime updatedAt;
}
```

### 3.3 공통 Enum

```java
// common/src/main/java/com/example/taskmanager/common/dto/TaskStatus.java
package com.example.taskmanager.common.dto;

public enum TaskStatus {
    TODO("할 일"),
    IN_PROGRESS("진행 중"),
    DONE("완료");

    private final String description;

    TaskStatus(String description) {
        this.description = description;
    }

    public String getDescription() {
        return description;
    }
}
```

### 3.4 공통 Response

```java
// common/src/main/java/com/example/taskmanager/common/dto/ApiResponse.java
package com.example.taskmanager.common.dto;

import lombok.Builder;
import lombok.Data;

@Data
@Builder
public class ApiResponse<T> {
    private boolean success;
    private String message;
    private T data;

    public static <T> ApiResponse<T> success(T data) {
        return ApiResponse.<T>builder()
                .success(true)
                .data(data)
                .build();
    }

    public static <T> ApiResponse<T> error(String message) {
        return ApiResponse.<T>builder()
                .success(false)
                .message(message)
                .build();
    }
}
```

---

## 4. Core 모듈

### 4.1 pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>com.example</groupId>
        <artifactId>task-manager</artifactId>
        <version>1.0.0-SNAPSHOT</version>
    </parent>

    <artifactId>task-manager-core</artifactId>

    <dependencies>
        <!-- Common 모듈 -->
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>task-manager-common</artifactId>
        </dependency>

        <!-- Spring Data JPA -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>

        <!-- MapStruct -->
        <dependency>
            <groupId>org.mapstruct</groupId>
            <artifactId>mapstruct</artifactId>
        </dependency>

        <!-- H2 (테스트) -->
        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

### 4.2 도메인 엔티티

```java
// core/src/main/java/com/example/taskmanager/core/domain/Task.java
package com.example.taskmanager.core.domain;

import com.example.taskmanager.common.dto.TaskStatus;
import jakarta.persistence.*;
import lombok.*;

import java.time.LocalDateTime;

@Entity
@Table(name = "tasks")
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@AllArgsConstructor
@Builder
public class Task {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 100)
    private String title;

    @Column(length = 500)
    private String description;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private TaskStatus status;

    @Column(nullable = false, updatable = false)
    private LocalDateTime createdAt;

    private LocalDateTime updatedAt;

    @PrePersist
    protected void onCreate() {
        createdAt = LocalDateTime.now();
        if (status == null) {
            status = TaskStatus.TODO;
        }
    }

    @PreUpdate
    protected void onUpdate() {
        updatedAt = LocalDateTime.now();
    }

    public void updateTitle(String title) {
        this.title = title;
    }

    public void updateDescription(String description) {
        this.description = description;
    }

    public void updateStatus(TaskStatus status) {
        this.status = status;
    }
}
```

### 4.3 Repository

```java
// core/src/main/java/com/example/taskmanager/core/repository/TaskRepository.java
package com.example.taskmanager.core.repository;

import com.example.taskmanager.common.dto.TaskStatus;
import com.example.taskmanager.core.domain.Task;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.List;

public interface TaskRepository extends JpaRepository<Task, Long> {
    List<Task> findByStatus(TaskStatus status);
    List<Task> findByTitleContaining(String title);
}
```

### 4.4 Service

```java
// core/src/main/java/com/example/taskmanager/core/service/TaskService.java
package com.example.taskmanager.core.service;

import com.example.taskmanager.common.dto.TaskDto;
import com.example.taskmanager.common.dto.TaskStatus;
import com.example.taskmanager.core.domain.Task;
import com.example.taskmanager.core.mapper.TaskMapper;
import com.example.taskmanager.core.repository.TaskRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class TaskService {

    private final TaskRepository taskRepository;
    private final TaskMapper taskMapper;

    public List<TaskDto> findAll() {
        return taskRepository.findAll().stream()
                .map(taskMapper::toDto)
                .toList();
    }

    public TaskDto findById(Long id) {
        return taskRepository.findById(id)
                .map(taskMapper::toDto)
                .orElseThrow(() -> new IllegalArgumentException("Task not found: " + id));
    }

    public List<TaskDto> findByStatus(TaskStatus status) {
        return taskRepository.findByStatus(status).stream()
                .map(taskMapper::toDto)
                .toList();
    }

    @Transactional
    public TaskDto create(TaskDto dto) {
        Task task = taskMapper.toEntity(dto);
        Task saved = taskRepository.save(task);
        return taskMapper.toDto(saved);
    }

    @Transactional
    public TaskDto update(Long id, TaskDto dto) {
        Task task = taskRepository.findById(id)
                .orElseThrow(() -> new IllegalArgumentException("Task not found: " + id));

        task.updateTitle(dto.getTitle());
        task.updateDescription(dto.getDescription());
        if (dto.getStatus() != null) {
            task.updateStatus(dto.getStatus());
        }

        return taskMapper.toDto(task);
    }

    @Transactional
    public void delete(Long id) {
        if (!taskRepository.existsById(id)) {
            throw new IllegalArgumentException("Task not found: " + id);
        }
        taskRepository.deleteById(id);
    }
}
```

### 4.5 Mapper

```java
// core/src/main/java/com/example/taskmanager/core/mapper/TaskMapper.java
package com.example.taskmanager.core.mapper;

import com.example.taskmanager.common.dto.TaskDto;
import com.example.taskmanager.core.domain.Task;
import org.mapstruct.Mapper;
import org.mapstruct.Mapping;

@Mapper(componentModel = "spring")
public interface TaskMapper {

    TaskDto toDto(Task task);

    @Mapping(target = "id", ignore = true)
    @Mapping(target = "createdAt", ignore = true)
    @Mapping(target = "updatedAt", ignore = true)
    Task toEntity(TaskDto dto);
}
```

---

## 5. API 모듈

### 5.1 pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>com.example</groupId>
        <artifactId>task-manager</artifactId>
        <version>1.0.0-SNAPSHOT</version>
    </parent>

    <artifactId>task-manager-api</artifactId>

    <dependencies>
        <!-- Core 모듈 -->
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>task-manager-core</artifactId>
        </dependency>

        <!-- Spring Boot Web -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!-- Validation -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>

        <!-- H2 Database -->
        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
            <scope>runtime</scope>
        </dependency>

        <!-- Test -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
                <executions>
                    <execution>
                        <goals>
                            <goal>repackage</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```

### 5.2 Application

```java
// api/src/main/java/com/example/taskmanager/api/TaskManagerApplication.java
package com.example.taskmanager.api;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.autoconfigure.domain.EntityScan;
import org.springframework.data.jpa.repository.config.EnableJpaRepositories;

@SpringBootApplication(scanBasePackages = "com.example.taskmanager")
@EntityScan("com.example.taskmanager.core.domain")
@EnableJpaRepositories("com.example.taskmanager.core.repository")
public class TaskManagerApplication {

    public static void main(String[] args) {
        SpringApplication.run(TaskManagerApplication.class, args);
    }
}
```

### 5.3 Controller

```java
// api/src/main/java/com/example/taskmanager/api/controller/TaskController.java
package com.example.taskmanager.api.controller;

import com.example.taskmanager.common.dto.ApiResponse;
import com.example.taskmanager.common.dto.TaskDto;
import com.example.taskmanager.common.dto.TaskStatus;
import com.example.taskmanager.core.service.TaskService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/tasks")
@RequiredArgsConstructor
public class TaskController {

    private final TaskService taskService;

    @GetMapping
    public ResponseEntity<ApiResponse<List<TaskDto>>> getAll(
            @RequestParam(required = false) TaskStatus status) {

        List<TaskDto> tasks = (status != null)
                ? taskService.findByStatus(status)
                : taskService.findAll();

        return ResponseEntity.ok(ApiResponse.success(tasks));
    }

    @GetMapping("/{id}")
    public ResponseEntity<ApiResponse<TaskDto>> getById(@PathVariable Long id) {
        TaskDto task = taskService.findById(id);
        return ResponseEntity.ok(ApiResponse.success(task));
    }

    @PostMapping
    public ResponseEntity<ApiResponse<TaskDto>> create(@Valid @RequestBody TaskDto dto) {
        TaskDto created = taskService.create(dto);
        return ResponseEntity.status(HttpStatus.CREATED)
                .body(ApiResponse.success(created));
    }

    @PutMapping("/{id}")
    public ResponseEntity<ApiResponse<TaskDto>> update(
            @PathVariable Long id,
            @Valid @RequestBody TaskDto dto) {

        TaskDto updated = taskService.update(id, dto);
        return ResponseEntity.ok(ApiResponse.success(updated));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        taskService.delete(id);
        return ResponseEntity.noContent().build();
    }
}
```

### 5.4 application.yml

```yaml
# api/src/main/resources/application.yml
spring:
  application:
    name: task-manager

  datasource:
    url: jdbc:h2:mem:taskdb
    driver-class-name: org.h2.Driver
    username: sa
    password:

  jpa:
    hibernate:
      ddl-auto: create-drop
    show-sql: true
    properties:
      hibernate:
        format_sql: true

  h2:
    console:
      enabled: true
      path: /h2-console

server:
  port: 8080
```

---

## 6. 빌드 및 실행

### 6.1 전체 빌드

```bash
# Maven Wrapper 생성
mvn wrapper:wrapper -Dmaven=3.9.6

# 전체 빌드
./mvnw clean install

# 테스트 스킵 빌드
./mvnw clean install -DskipTests
```

### 6.2 애플리케이션 실행

```bash
# API 모듈 실행
./mvnw spring-boot:run -pl api

# 또는 JAR 실행
java -jar api/target/task-manager-api-1.0.0-SNAPSHOT.jar
```

### 6.3 API 테스트

```bash
# Task 생성
curl -X POST http://localhost:8080/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Maven 학습","description":"Part 6까지 완료하기"}'

# 전체 조회
curl http://localhost:8080/api/tasks

# 상태별 조회
curl http://localhost:8080/api/tasks?status=TODO

# 개별 조회
curl http://localhost:8080/api/tasks/1

# 수정
curl -X PUT http://localhost:8080/api/tasks/1 \
  -H "Content-Type: application/json" \
  -d '{"title":"Maven 학습 완료","status":"DONE"}'

# 삭제
curl -X DELETE http://localhost:8080/api/tasks/1
```

---

## 정리

### 학습 포인트

1. **멀티 모듈 구조**
   - Root POM: 공통 설정, 모듈 관리
   - Common: 공유 DTO, 유틸리티
   - Core: 비즈니스 로직, 도메인
   - API: REST 엔드포인트

2. **의존성 관리**
   - dependencyManagement로 버전 중앙 관리
   - 모듈 간 의존성 명확한 정의

3. **빌드 설정**
   - pluginManagement로 플러그인 설정 공유
   - Spring Boot 플러그인으로 실행 가능 JAR 생성

### 다음 단계

다음 챕터에서는 이 프로젝트에 기능을 추가하는 실습을 진행합니다.

---

## 참고 자료

- [Spring Boot Documentation](https://docs.spring.io/spring-boot/docs/current/reference/html/)
- [MapStruct](https://mapstruct.org/)
- [H2 Database](https://h2database.com/)

---

다음: [Chapter 24: Hands-On Practice](24-practice-hands-on.md)
