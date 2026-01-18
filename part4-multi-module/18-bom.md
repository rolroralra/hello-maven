# Chapter 18: BOM Usage

> BOM(Bill of Materials) 활용

## 학습 목표

- BOM의 개념과 필요성을 이해한다
- BOM을 가져와서 사용할 수 있다
- 프로젝트 BOM을 생성할 수 있다
- 여러 BOM을 함께 사용할 수 있다

## 사전 요구사항

- Chapter 17 완료
- Parent POM과 dependencyManagement 이해

---

## 1. BOM 개요

### 1.1 BOM이란?

**BOM (Bill of Materials)**은 관련된 의존성들의 버전을 함께 관리하는 특수한 POM입니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                     BOM (Bill of Materials)                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌──────────────────────────────────────────────────────────┐ │
│   │              spring-boot-dependencies                    │ │
│   │                   (BOM POM)                              │ │
│   ├──────────────────────────────────────────────────────────┤ │
│   │                                                          │ │
│   │  spring-boot-starter-web: 3.2.5                         │ │
│   │  spring-boot-starter-data-jpa: 3.2.5                    │ │
│   │  spring-boot-starter-security: 3.2.5                    │ │
│   │  jackson-databind: 2.15.4                               │ │
│   │  logback-classic: 1.4.14                                │ │
│   │  ... 수백 개의 관련 의존성                               │ │
│   │                                                          │ │
│   └──────────────────────────────────────────────────────────┘ │
│                                                                 │
│   → 호환되는 버전 조합 보장                                      │
│   → 개별 버전 관리 불필요                                        │
│   → 버전 충돌 예방                                               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 BOM이 필요한 이유

| 문제 | BOM 해결책 |
|------|-----------|
| 버전 호환성 | 테스트된 버전 조합 제공 |
| 버전 중복 선언 | 한 번에 모든 버전 관리 |
| 업그레이드 복잡성 | BOM 버전만 변경 |
| 전이적 의존성 충돌 | 일관된 버전 적용 |

---

## 2. BOM 가져오기

### 2.1 기본 방법

```xml
<dependencyManagement>
    <dependencies>
        <!-- BOM 가져오기 -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>3.2.5</version>
            <type>pom</type>           <!-- 필수 -->
            <scope>import</scope>      <!-- 필수 -->
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <!-- 버전 명시 불필요 - BOM에서 관리 -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
</dependencies>
```

### 2.2 여러 BOM 사용

```xml
<dependencyManagement>
    <dependencies>
        <!-- Spring Boot BOM -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>3.2.5</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>

        <!-- Spring Cloud BOM -->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>2023.0.1</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>

        <!-- Testcontainers BOM -->
        <dependency>
            <groupId>org.testcontainers</groupId>
            <artifactId>testcontainers-bom</artifactId>
            <version>1.19.7</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>

        <!-- JUnit BOM -->
        <dependency>
            <groupId>org.junit</groupId>
            <artifactId>junit-bom</artifactId>
            <version>5.10.2</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

### 2.3 BOM 순서와 우선순위

```
┌─────────────────────────────────────────────────────────────────┐
│                    BOM 우선순위                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   dependencyManagement 선언 순서:                                │
│                                                                 │
│   1. 프로젝트의 직접 선언 (최우선)                               │
│      │                                                          │
│   2. 부모 POM의 선언                                             │
│      │                                                          │
│   3. BOM import (선언 순서대로)                                  │
│      ├── spring-boot-dependencies (먼저 선언)                   │
│      └── spring-cloud-dependencies (나중 선언)                  │
│                                                                 │
│   ※ 같은 라이브러리가 여러 BOM에 있으면 먼저 선언된 BOM 적용      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

```xml
<dependencyManagement>
    <dependencies>
        <!-- 직접 선언 - 최우선 적용 -->
        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-databind</artifactId>
            <version>2.17.0</version>  <!-- Spring Boot BOM 버전을 오버라이드 -->
        </dependency>

        <!-- Spring Boot BOM -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>3.2.5</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

---

## 3. 주요 BOM

### 3.1 Spring 생태계

| BOM | 용도 | 예시 버전 |
|-----|------|---------|
| `spring-boot-dependencies` | Spring Boot 전체 | 3.2.5 |
| `spring-cloud-dependencies` | Spring Cloud | 2023.0.1 |
| `spring-framework-bom` | Spring Framework | 6.1.5 |
| `spring-data-bom` | Spring Data | 2023.1.4 |
| `spring-security-bom` | Spring Security | 6.2.3 |

### 3.2 테스트

| BOM | 용도 | 예시 버전 |
|-----|------|---------|
| `junit-bom` | JUnit 5 | 5.10.2 |
| `testcontainers-bom` | Testcontainers | 1.19.7 |
| `mockito-bom` | Mockito | 5.11.0 |

### 3.3 기타

| BOM | 용도 | 예시 버전 |
|-----|------|---------|
| `jackson-bom` | Jackson JSON | 2.17.0 |
| `netty-bom` | Netty | 4.1.107.Final |
| `aws-java-sdk-bom` | AWS SDK v1 | 1.12.679 |
| `software.amazon.awssdk:bom` | AWS SDK v2 | 2.25.16 |

---

## 4. 프로젝트 BOM 생성

### 4.1 BOM POM 구조

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>my-project-bom</artifactId>
    <version>1.0.0</version>
    <packaging>pom</packaging>

    <name>My Project BOM</name>
    <description>Bill of Materials for My Project</description>

    <properties>
        <!-- 내부 모듈 버전 -->
        <my-project.version>1.0.0</my-project.version>

        <!-- 외부 의존성 버전 -->
        <guava.version>33.1.0-jre</guava.version>
        <mapstruct.version>1.5.5.Final</mapstruct.version>
    </properties>

    <dependencyManagement>
        <dependencies>
            <!-- 프로젝트 모듈들 -->
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>common-utils</artifactId>
                <version>${my-project.version}</version>
            </dependency>
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>common-domain</artifactId>
                <version>${my-project.version}</version>
            </dependency>
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>order-api</artifactId>
                <version>${my-project.version}</version>
            </dependency>
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>payment-api</artifactId>
                <version>${my-project.version}</version>
            </dependency>

            <!-- 외부 의존성 -->
            <dependency>
                <groupId>com.google.guava</groupId>
                <artifactId>guava</artifactId>
                <version>${guava.version}</version>
            </dependency>
            <dependency>
                <groupId>org.mapstruct</groupId>
                <artifactId>mapstruct</artifactId>
                <version>${mapstruct.version}</version>
            </dependency>
        </dependencies>
    </dependencyManagement>
</project>
```

### 4.2 BOM 사용 예시

```xml
<!-- 다른 프로젝트에서 사용 -->
<project>
    <dependencyManagement>
        <dependencies>
            <!-- 프로젝트 BOM -->
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>my-project-bom</artifactId>
                <version>1.0.0</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <dependencies>
        <!-- 버전 생략 -->
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>common-utils</artifactId>
        </dependency>
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>order-api</artifactId>
        </dependency>
    </dependencies>
</project>
```

---

## 5. Parent POM vs BOM

### 5.1 차이점

```
┌─────────────────────────────────────────────────────────────────┐
│                  Parent POM vs BOM                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Parent POM:                                                   │
│   ┌─────────────────────────────────────┐                      │
│   │ • <parent>로 상속                    │                      │
│   │ • 단일 상속만 가능                    │                      │
│   │ • 모든 설정 상속                      │                      │
│   │   - properties                       │                      │
│   │   - dependencies                     │                      │
│   │   - build/plugins                    │                      │
│   │   - repositories                     │                      │
│   │ • 프로젝트 구조의 일부               │                      │
│   └─────────────────────────────────────┘                      │
│                                                                 │
│   BOM:                                                          │
│   ┌─────────────────────────────────────┐                      │
│   │ • <scope>import</scope>로 가져오기   │                      │
│   │ • 여러 개 가져오기 가능              │                      │
│   │ • dependencyManagement만 가져옴      │                      │
│   │ • 버전 관리 전용                     │                      │
│   │ • 외부 라이브러리처럼 사용           │                      │
│   └─────────────────────────────────────┘                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 함께 사용하기

```xml
<project>
    <!-- Parent로 공통 설정 상속 -->
    <parent>
        <groupId>com.example</groupId>
        <artifactId>my-parent</artifactId>
        <version>1.0.0</version>
    </parent>

    <artifactId>my-app</artifactId>

    <dependencyManagement>
        <dependencies>
            <!-- BOM으로 외부 의존성 버전 관리 -->
            <dependency>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-dependencies</artifactId>
                <version>3.2.5</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>
</project>
```

### 5.3 선택 가이드

| 상황 | 권장 |
|------|------|
| 프로젝트 내부 모듈 | Parent POM |
| 외부 라이브러리 버전 | BOM |
| 여러 독립 프로젝트 공유 | BOM |
| 빌드 설정 공유 | Parent POM |
| 버전만 공유 | BOM |

---

## 6. Spring Boot와 BOM

### 6.1 Spring Boot Parent

```xml
<!-- 방법 1: Parent로 사용 -->
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.2.5</version>
</parent>
```

```
spring-boot-starter-parent 포함 내용:
• dependencyManagement (spring-boot-dependencies)
• pluginManagement (빌드 플러그인 설정)
• resource filtering
• plugin 기본 설정
```

### 6.2 BOM으로 사용

```xml
<!-- 방법 2: 다른 Parent가 있을 때 -->
<parent>
    <groupId>com.example</groupId>
    <artifactId>my-parent</artifactId>
    <version>1.0.0</version>
</parent>

<dependencyManagement>
    <dependencies>
        <!-- Spring Boot BOM만 가져오기 -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>3.2.5</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<build>
    <plugins>
        <!-- Spring Boot 플러그인은 직접 설정 필요 -->
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
            <version>3.2.5</version>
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
```

---

## 7. 실습: BOM 기반 프로젝트

### 7.1 프로젝트 구조

```
my-project/
├── pom.xml                    # Parent + Aggregator
├── bom/
│   └── pom.xml                # 프로젝트 BOM
├── common/
│   └── pom.xml
├── api/
│   └── pom.xml
└── web/
    └── pom.xml
```

### 7.2 BOM 모듈

```xml
<!-- bom/pom.xml -->
<project>
    <parent>
        <groupId>com.example</groupId>
        <artifactId>my-project</artifactId>
        <version>1.0.0-SNAPSHOT</version>
    </parent>

    <artifactId>my-project-bom</artifactId>
    <packaging>pom</packaging>

    <dependencyManagement>
        <dependencies>
            <!-- 프로젝트 모듈 -->
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>common</artifactId>
                <version>${project.version}</version>
            </dependency>
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>api</artifactId>
                <version>${project.version}</version>
            </dependency>

            <!-- 외부 의존성 -->
            <dependency>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-dependencies</artifactId>
                <version>${spring-boot.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>
</project>
```

### 7.3 루트 POM

```xml
<!-- pom.xml -->
<project>
    <groupId>com.example</groupId>
    <artifactId>my-project</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <modules>
        <module>bom</module>
        <module>common</module>
        <module>api</module>
        <module>web</module>
    </modules>

    <properties>
        <java.version>21</java.version>
        <spring-boot.version>3.2.5</spring-boot.version>
    </properties>

    <dependencyManagement>
        <dependencies>
            <!-- 프로젝트 BOM import -->
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>my-project-bom</artifactId>
                <version>${project.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>
</project>
```

### 7.4 외부 프로젝트에서 사용

```xml
<!-- 다른 프로젝트 -->
<project>
    <groupId>com.example</groupId>
    <artifactId>other-project</artifactId>
    <version>1.0.0</version>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>my-project-bom</artifactId>
                <version>1.0.0-SNAPSHOT</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <dependencies>
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>common</artifactId>
        </dependency>
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>api</artifactId>
        </dependency>
    </dependencies>
</project>
```

---

## 정리

### 핵심 포인트

1. **BOM 개념**
   - 관련 의존성의 버전 묶음
   - 호환되는 버전 조합 보장
   - 중복 선언 제거

2. **BOM 사용법**
   - `<type>pom</type>` + `<scope>import</scope>`
   - 여러 BOM 동시 사용 가능
   - 선언 순서가 우선순위

3. **Parent vs BOM**
   - Parent: 전체 설정 상속, 단일 상속
   - BOM: 버전만 공유, 다중 import

### Part 4 완료

Part 4에서 멀티 모듈 프로젝트를 학습했습니다. 다음 Part에서는 고급 주제를 학습합니다.

---

## 연습 문제

1. BOM을 가져오는 데 필요한 두 가지 필수 설정은?

2. 여러 BOM이 같은 라이브러리를 정의할 때 어떤 버전이 적용되나요?

3. Parent POM과 BOM의 차이점 3가지를 설명하세요.

4. 프로젝트 BOM을 만들어야 하는 상황을 설명하세요.

---

## 참고 자료

- [Bill of Materials](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html#bill-of-materials-bom-poms)
- [Spring Boot Dependencies](https://docs.spring.io/spring-boot/docs/current/reference/html/dependency-versions.html)
- [Import Scope](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html#importing-dependencies)

---

이전: [Chapter 17: Parent POM](17-parent-pom.md) | 다음: [Part 5: Advanced](../part5-advanced/19-custom-plugins.md)
