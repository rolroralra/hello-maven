# Chapter 24: Hands-On Practice

> 실습: 프로젝트 확장과 Maven 기능 적용

## 학습 목표

- 실습 프로젝트에 새 모듈을 추가할 수 있다
- 프로파일을 활용한 환경별 빌드를 설정할 수 있다
- 품질 도구를 통합할 수 있다
- CI/CD 파이프라인을 구성할 수 있다

## 사전 요구사항

- Chapter 23의 Task Manager 프로젝트 완료

---

## 1. 실습 1: Batch 모듈 추가

### 1.1 목표

Task Manager에 배치 처리 모듈을 추가합니다.

### 1.2 모듈 생성

```
task-manager/
├── ...
└── batch/                           # 새 모듈
    ├── pom.xml
    └── src/
        └── main/java/
```

### 1.3 batch/pom.xml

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

    <artifactId>task-manager-batch</artifactId>

    <dependencies>
        <!-- Core 모듈 -->
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>task-manager-core</artifactId>
        </dependency>

        <!-- Spring Batch -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-batch</artifactId>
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
        <dependency>
            <groupId>org.springframework.batch</groupId>
            <artifactId>spring-batch-test</artifactId>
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

### 1.4 Root POM 업데이트

```xml
<!-- 루트 pom.xml에 모듈 추가 -->
<modules>
    <module>common</module>
    <module>core</module>
    <module>api</module>
    <module>batch</module>  <!-- 추가 -->
</modules>

<!-- dependencyManagement에 추가 -->
<dependency>
    <groupId>com.example</groupId>
    <artifactId>task-manager-batch</artifactId>
    <version>${project.version}</version>
</dependency>
```

### 1.5 Batch Job 구현

```java
// batch/src/main/java/com/example/taskmanager/batch/BatchApplication.java
package com.example.taskmanager.batch;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.autoconfigure.domain.EntityScan;
import org.springframework.data.jpa.repository.config.EnableJpaRepositories;

@SpringBootApplication(scanBasePackages = "com.example.taskmanager")
@EntityScan("com.example.taskmanager.core.domain")
@EnableJpaRepositories("com.example.taskmanager.core.repository")
public class BatchApplication {

    public static void main(String[] args) {
        SpringApplication.run(BatchApplication.class, args);
    }
}
```

```java
// batch/src/main/java/com/example/taskmanager/batch/job/TaskCleanupJobConfig.java
package com.example.taskmanager.batch.job;

import com.example.taskmanager.common.dto.TaskStatus;
import com.example.taskmanager.core.domain.Task;
import com.example.taskmanager.core.repository.TaskRepository;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.batch.core.Job;
import org.springframework.batch.core.Step;
import org.springframework.batch.core.job.builder.JobBuilder;
import org.springframework.batch.core.repository.JobRepository;
import org.springframework.batch.core.step.builder.StepBuilder;
import org.springframework.batch.core.step.tasklet.Tasklet;
import org.springframework.batch.repeat.RepeatStatus;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.transaction.PlatformTransactionManager;

import java.time.LocalDateTime;
import java.util.List;

@Configuration
@RequiredArgsConstructor
@Slf4j
public class TaskCleanupJobConfig {

    private final TaskRepository taskRepository;

    @Bean
    public Job taskCleanupJob(JobRepository jobRepository, Step cleanupStep) {
        return new JobBuilder("taskCleanupJob", jobRepository)
                .start(cleanupStep)
                .build();
    }

    @Bean
    public Step cleanupStep(JobRepository jobRepository,
                           PlatformTransactionManager transactionManager) {
        return new StepBuilder("cleanupStep", jobRepository)
                .tasklet(cleanupTasklet(), transactionManager)
                .build();
    }

    @Bean
    public Tasklet cleanupTasklet() {
        return (contribution, chunkContext) -> {
            List<Task> doneTasks = taskRepository.findByStatus(TaskStatus.DONE);

            // 완료된 지 7일이 지난 태스크 삭제
            LocalDateTime threshold = LocalDateTime.now().minusDays(7);
            int deleted = 0;

            for (Task task : doneTasks) {
                if (task.getUpdatedAt() != null &&
                    task.getUpdatedAt().isBefore(threshold)) {
                    taskRepository.delete(task);
                    deleted++;
                }
            }

            log.info("Cleaned up {} old completed tasks", deleted);
            return RepeatStatus.FINISHED;
        };
    }
}
```

### 1.6 빌드 확인

```bash
# 전체 빌드
./mvnw clean install

# batch 모듈만 빌드
./mvnw clean install -pl batch -am
```

---

## 2. 실습 2: 환경별 프로파일 설정

### 2.1 목표

개발/운영 환경에 따라 다른 설정을 적용합니다.

### 2.2 프로파일 정의

```xml
<!-- 루트 pom.xml에 프로파일 추가 -->
<profiles>
    <!-- 개발 환경 -->
    <profile>
        <id>dev</id>
        <activation>
            <activeByDefault>true</activeByDefault>
        </activation>
        <properties>
            <spring.profiles.active>dev</spring.profiles.active>
            <db.url>jdbc:h2:mem:taskdb</db.url>
            <log.level>DEBUG</log.level>
        </properties>
    </profile>

    <!-- 운영 환경 -->
    <profile>
        <id>prod</id>
        <properties>
            <spring.profiles.active>prod</spring.profiles.active>
            <db.url>jdbc:mysql://localhost:3306/taskdb</db.url>
            <log.level>INFO</log.level>
        </properties>
        <dependencies>
            <dependency>
                <groupId>mysql</groupId>
                <artifactId>mysql-connector-java</artifactId>
                <version>8.0.33</version>
                <scope>runtime</scope>
            </dependency>
        </dependencies>
    </profile>

    <!-- CI 환경 -->
    <profile>
        <id>ci</id>
        <properties>
            <skipTests>false</skipTests>
            <maven.test.failure.ignore>false</maven.test.failure.ignore>
        </properties>
    </profile>
</profiles>
```

### 2.3 환경별 설정 파일

```yaml
# api/src/main/resources/application.yml (공통)
spring:
  application:
    name: task-manager
  profiles:
    active: ${spring.profiles.active:dev}

logging:
  level:
    com.example: ${log.level:DEBUG}

---
# 개발 환경
spring:
  config:
    activate:
      on-profile: dev
  datasource:
    url: jdbc:h2:mem:taskdb
    driver-class-name: org.h2.Driver
  jpa:
    hibernate:
      ddl-auto: create-drop
  h2:
    console:
      enabled: true

---
# 운영 환경
spring:
  config:
    activate:
      on-profile: prod
  datasource:
    url: ${DB_URL:jdbc:mysql://localhost:3306/taskdb}
    username: ${DB_USERNAME:root}
    password: ${DB_PASSWORD:}
    driver-class-name: com.mysql.cj.jdbc.Driver
  jpa:
    hibernate:
      ddl-auto: validate
  h2:
    console:
      enabled: false
```

### 2.4 프로파일별 빌드

```bash
# 개발 환경 빌드 (기본)
./mvnw clean package

# 운영 환경 빌드
./mvnw clean package -Pprod

# 프로파일 확인
./mvnw help:active-profiles
```

---

## 3. 실습 3: 품질 도구 통합

### 3.1 목표

코드 품질 검사 도구를 통합합니다.

### 3.2 JaCoCo 설정 (코드 커버리지)

```xml
<!-- 루트 pom.xml에 추가 -->
<properties>
    <jacoco.version>0.8.11</jacoco.version>
    <coverage.minimum>0.70</coverage.minimum>
</properties>

<build>
    <pluginManagement>
        <plugins>
            <!-- JaCoCo -->
            <plugin>
                <groupId>org.jacoco</groupId>
                <artifactId>jacoco-maven-plugin</artifactId>
                <version>${jacoco.version}</version>
                <executions>
                    <execution>
                        <id>prepare-agent</id>
                        <goals>
                            <goal>prepare-agent</goal>
                        </goals>
                    </execution>
                    <execution>
                        <id>report</id>
                        <phase>test</phase>
                        <goals>
                            <goal>report</goal>
                        </goals>
                    </execution>
                    <execution>
                        <id>check</id>
                        <goals>
                            <goal>check</goal>
                        </goals>
                        <configuration>
                            <rules>
                                <rule>
                                    <element>BUNDLE</element>
                                    <limits>
                                        <limit>
                                            <counter>LINE</counter>
                                            <value>COVEREDRATIO</value>
                                            <minimum>${coverage.minimum}</minimum>
                                        </limit>
                                    </limits>
                                </rule>
                            </rules>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </pluginManagement>
</build>
```

```xml
<!-- core/pom.xml에 JaCoCo 활성화 -->
<build>
    <plugins>
        <plugin>
            <groupId>org.jacoco</groupId>
            <artifactId>jacoco-maven-plugin</artifactId>
        </plugin>
    </plugins>
</build>
```

### 3.3 SpotBugs 설정 (버그 탐지)

```xml
<!-- 루트 pom.xml에 추가 -->
<properties>
    <spotbugs.version>4.8.3.1</spotbugs.version>
</properties>

<build>
    <pluginManagement>
        <plugins>
            <plugin>
                <groupId>com.github.spotbugs</groupId>
                <artifactId>spotbugs-maven-plugin</artifactId>
                <version>${spotbugs.version}</version>
                <configuration>
                    <effort>Max</effort>
                    <threshold>Medium</threshold>
                    <failOnError>true</failOnError>
                </configuration>
            </plugin>
        </plugins>
    </pluginManagement>
</build>
```

### 3.4 Maven Enforcer 설정

```xml
<!-- 루트 pom.xml -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-enforcer-plugin</artifactId>
    <version>3.4.1</version>
    <executions>
        <execution>
            <id>enforce</id>
            <goals>
                <goal>enforce</goal>
            </goals>
            <configuration>
                <rules>
                    <!-- Java 버전 검사 -->
                    <requireJavaVersion>
                        <version>[21,)</version>
                    </requireJavaVersion>

                    <!-- Maven 버전 검사 -->
                    <requireMavenVersion>
                        <version>[3.9,)</version>
                    </requireMavenVersion>

                    <!-- 의존성 수렴 검사 -->
                    <dependencyConvergence/>

                    <!-- 금지된 의존성 -->
                    <bannedDependencies>
                        <excludes>
                            <exclude>commons-logging:commons-logging</exclude>
                        </excludes>
                    </bannedDependencies>
                </rules>
            </configuration>
        </execution>
    </executions>
</plugin>
```

### 3.5 품질 검사 실행

```bash
# 전체 품질 검사
./mvnw clean verify

# 커버리지 리포트 생성
./mvnw clean test jacoco:report
# 결과: target/site/jacoco/index.html

# SpotBugs 실행
./mvnw spotbugs:check

# Enforcer 검사
./mvnw enforcer:enforce
```

---

## 4. 실습 4: CI/CD 파이프라인

### 4.1 목표

GitHub Actions CI/CD 파이프라인을 구성합니다.

### 4.2 워크플로우 생성

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'
          cache: maven

      - name: Build and Test
        run: ./mvnw -B verify -Pci

      - name: Upload Coverage Report
        uses: codecov/codecov-action@v4
        with:
          files: '**/target/site/jacoco/jacoco.xml'

      - name: Upload Test Results
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: test-results
          path: '**/target/surefire-reports/'

  security:
    runs-on: ubuntu-latest
    needs: build

    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'
          cache: maven

      - name: OWASP Dependency Check
        run: ./mvnw org.owasp:dependency-check-maven:check
        continue-on-error: true

      - name: Upload Dependency Check Report
        uses: actions/upload-artifact@v4
        with:
          name: dependency-check-report
          path: target/dependency-check-report.html
```

### 4.3 릴리스 워크플로우

```yaml
# .github/workflows/release.yml
name: Release

on:
  push:
    tags:
      - 'v*'

jobs:
  release:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'
          cache: maven

      - name: Build Release
        run: ./mvnw -B package -DskipTests -Pprod

      - name: Create GitHub Release
        uses: softprops/action-gh-release@v1
        with:
          files: |
            api/target/*.jar
            batch/target/*.jar
          generate_release_notes: true
```

---

## 5. 실습 5: Docker 빌드

### 5.1 목표

Docker 이미지 빌드를 Maven에 통합합니다.

### 5.2 Jib 플러그인 설정

```xml
<!-- api/pom.xml에 추가 -->
<plugin>
    <groupId>com.google.cloud.tools</groupId>
    <artifactId>jib-maven-plugin</artifactId>
    <version>3.4.1</version>
    <configuration>
        <from>
            <image>eclipse-temurin:21-jre</image>
        </from>
        <to>
            <image>task-manager-api</image>
            <tags>
                <tag>latest</tag>
                <tag>${project.version}</tag>
            </tags>
        </to>
        <container>
            <jvmFlags>
                <jvmFlag>-Xms256m</jvmFlag>
                <jvmFlag>-Xmx512m</jvmFlag>
            </jvmFlags>
            <ports>
                <port>8080</port>
            </ports>
            <environment>
                <SPRING_PROFILES_ACTIVE>prod</SPRING_PROFILES_ACTIVE>
            </environment>
        </container>
    </configuration>
</plugin>
```

### 5.3 Docker 이미지 빌드

```bash
# 로컬 Docker 데몬에 빌드
./mvnw -pl api jib:dockerBuild

# 이미지 확인
docker images | grep task-manager

# 실행
docker run -p 8080:8080 task-manager-api:latest
```

---

## 6. 실습 체크리스트

### 완료 확인

| 실습 | 완료 | 확인 방법 |
|------|:----:|----------|
| Batch 모듈 추가 | ☐ | `./mvnw clean install` 성공 |
| 환경별 프로파일 | ☐ | `-Pprod` 빌드 성공 |
| JaCoCo 커버리지 | ☐ | 리포트 생성 확인 |
| Maven Enforcer | ☐ | 규칙 검사 통과 |
| CI 워크플로우 | ☐ | GitHub Actions 실행 확인 |
| Docker 빌드 | ☐ | `docker images` 확인 |

---

## 정리

### 학습 포인트

1. **모듈 확장**
   - 새 모듈 추가 절차
   - 의존성 관계 설정

2. **환경 관리**
   - 프로파일 활용
   - 환경별 설정 분리

3. **품질 도구**
   - JaCoCo 커버리지
   - Maven Enforcer 규칙

4. **CI/CD 통합**
   - GitHub Actions 워크플로우
   - Docker 빌드 자동화

### 다음 단계

다음 챕터에서는 연습 문제를 통해 학습을 점검합니다.

---

## 참고 자료

- [Spring Batch](https://docs.spring.io/spring-batch/docs/current/reference/html/)
- [JaCoCo Maven Plugin](https://www.eclemma.org/jacoco/trunk/doc/maven.html)
- [Jib Maven Plugin](https://github.com/GoogleContainerTools/jib)

---

이전: [Chapter 23: Practice Project](23-practice-project.md) | 다음: [Chapter 25: Exercises](25-practice-exercises.md)
