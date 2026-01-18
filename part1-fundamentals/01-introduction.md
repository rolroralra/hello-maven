# Chapter 01: Introduction

> Maven이란 무엇이며, 왜 사용해야 하는가

## 학습 목표

- 빌드 도구의 필요성을 이해한다
- Maven의 탄생 배경과 특징을 파악한다
- Gradle과 Maven의 차이점을 이해한다
- Maven 사용 사례를 살펴본다

## 사전 요구사항

- Java 기본 문법 이해
- 소프트웨어 개발 프로세스에 대한 기본 지식

---

## 1. 빌드 도구란?

### 1.1 빌드의 의미

**빌드(Build)**란 소스 코드를 실행 가능한 소프트웨어 산출물로 변환하는 과정입니다.

```
소스 코드 (.java) → 컴파일 → 바이트코드 (.class) → 패키징 → JAR/WAR
```

### 1.2 빌드 도구가 하는 일

빌드 도구는 다음과 같은 작업을 자동화합니다:

| 작업 | 설명 |
|-----|------|
| **컴파일** | 소스 코드를 바이트코드로 변환 |
| **테스트** | 단위 테스트 및 통합 테스트 실행 |
| **패키징** | JAR, WAR 등의 아카이브 파일 생성 |
| **의존성 관리** | 외부 라이브러리 다운로드 및 관리 |
| **배포** | 산출물을 서버나 저장소에 배포 |
| **문서화** | JavaDoc 등의 문서 생성 |

### 1.3 빌드 도구의 발전

```
┌─────────────────────────────────────────────────────────────────┐
│                     빌드 도구의 역사                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   2000년          2004년          2007년          2012년        │
│     │               │               │               │          │
│   ┌─▼─┐          ┌──▼──┐         ┌──▼──┐         ┌──▼──┐      │
│   │Ant│    →     │Maven│    →    │Maven│    →    │Gradle│     │
│   │   │          │ 1.0 │         │ 2.0 │         │ 1.0 │      │
│   └───┘          └─────┘         └─────┘         └─────┘      │
│     │               │               │               │          │
│   XML 기반       Convention      의존성 관리      유연성 +     │
│   절차적         over Config     개선             성능         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. Maven이란?

### 2.1 Maven 소개

**Maven**은 2004년에 출시된 Apache 재단의 오픈 소스 빌드 자동화 및 프로젝트 관리 도구입니다.

> "Maven is a software project management and comprehension tool."
> — Apache Maven 공식 문서

"Maven"은 이디시어로 "지식의 축적자"를 의미합니다.

### 2.2 Maven의 핵심 철학

1. **Convention over Configuration**
   - 표준 디렉토리 구조
   - 암묵적인 규칙으로 설정 최소화
   - 프로젝트 간 일관성 유지

2. **선언적 빌드 (Declarative Build)**
   - "무엇을" 원하는지 선언
   - "어떻게" 할지는 Maven이 결정
   - XML 기반의 명확한 설정

3. **재사용성 (Reusability)**
   - 플러그인 아키텍처
   - 상속과 집합을 통한 설정 재사용
   - 중앙 저장소를 통한 의존성 공유

### 2.3 Maven의 특징

#### Convention over Configuration

Maven은 표준 규칙을 따르면 설정이 거의 필요 없습니다.

```xml
<!-- pom.xml -->
<project>
    <groupId>com.example</groupId>
    <artifactId>my-app</artifactId>
    <version>1.0.0</version>
    <packaging>jar</packaging>
</project>

<!-- src/main/java 에 소스 코드 -->
<!-- src/test/java 에 테스트 코드 -->
<!-- 이 규칙을 따르면 추가 설정 불필요 -->
```

#### 선언적 의존성 관리

필요한 라이브러리를 선언하면 Maven이 자동으로 다운로드하고 관리합니다.

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
        <version>3.2.5</version>
    </dependency>
</dependencies>
```

#### 표준화된 빌드 라이프사이클

모든 Maven 프로젝트는 동일한 빌드 명령을 사용합니다.

```bash
mvn clean     # 빌드 산출물 삭제
mvn compile   # 소스 코드 컴파일
mvn test      # 테스트 실행
mvn package   # JAR/WAR 패키징
mvn install   # 로컬 저장소에 설치
mvn deploy    # 원격 저장소에 배포
```

---

## 3. Maven vs Gradle

### 3.1 비교표

| 항목 | Maven | Gradle |
|-----|-------|--------|
| 설정 파일 | XML (pom.xml) | Groovy/Kotlin DSL |
| 빌드 속도 | 상대적으로 느림 | 빠름 (캐싱, 증분 빌드) |
| 유연성 | 제한적 | 높음 |
| 학습 곡선 | 낮음 | 중간 |
| 표준화 | 높음 (엄격한 규칙) | 중간 |
| IDE 지원 | 우수 | 우수 |
| 커뮤니티 | 매우 큼 (오래된 생태계) | 큼 (활발한 성장) |

### 3.2 빌드 스크립트 비교

**Maven (pom.xml)**
```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>my-app</artifactId>
    <version>1.0.0</version>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
            <version>3.2.5</version>
        </dependency>
    </dependencies>
</project>
```

**Gradle (build.gradle.kts)**
```kotlin
plugins {
    java
}

group = "com.example"
version = "1.0.0"

dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web:3.2.5")
}
```

### 3.3 Maven의 강점

```
┌─────────────────────────────────────────────────────────────────┐
│                      Maven의 강점                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────────┐                                          │
│  │   표준화/일관성   │ → 프로젝트 간 동일한 구조와 명령어         │
│  └──────────────────┘                                          │
│            │                                                    │
│            ▼                                                    │
│  ┌──────────────────┐                                          │
│  │   간단한 학습     │ → XML만 알면 쉽게 시작 가능               │
│  └──────────────────┘                                          │
│            │                                                    │
│            ▼                                                    │
│  ┌──────────────────┐                                          │
│  │   안정적인 생태계 │ → 20년 이상의 검증된 플러그인              │
│  └──────────────────┘                                          │
│            │                                                    │
│            ▼                                                    │
│  ┌──────────────────┐                                          │
│  │   엔터프라이즈    │ → 대기업에서 널리 사용                    │
│  └──────────────────┘                                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3.4 언제 무엇을 선택할까?

**Maven을 선택하는 경우**
- 표준적인 Java 프로젝트
- 팀이 이미 Maven에 익숙한 경우
- 엔터프라이즈 환경의 기존 프로젝트
- 단순하고 예측 가능한 빌드 필요

**Gradle을 선택하는 경우**
- 복잡한 빌드 로직이 필요한 경우
- 빌드 성능이 중요한 경우
- Android 개발 (Gradle 필수)
- 커스텀 빌드 작업이 많은 경우

---

## 4. Maven 사용 사례

### 4.1 주요 사용처

| 분야 | 사용 예 |
|-----|--------|
| **Spring Boot** | Spring Initializr에서 기본 선택 가능 |
| **엔터프라이즈** | 대부분의 대기업 Java 프로젝트 |
| **오픈 소스** | Apache 재단 프로젝트 대부분 |
| **레거시 시스템** | 기존 Java 프로젝트 유지보수 |

### 4.2 실제 프로젝트 예시 - settlement

이 교재에서 사용하는 settlement 프로젝트는 다음과 같은 구조입니다:

```xml
<!-- pom.xml (루트) -->
<project>
    <groupId>com.kakaopay.settlement</groupId>
    <artifactId>settlement</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <packaging>pom</packaging>

    <modules>
        <module>server/settlement-api</module>
        <module>server/api-gateway</module>
        <module>server/settlement-batch</module>
        <module>repository/settlement-r2dbc-repository</module>
        <module>common</module>
        <module>client/transfer-api-client</module>
        <module>client/fcm-client</module>
    </modules>
</project>
```

7개의 서브 모듈로 구성된 멀티 모듈 프로젝트로, Maven의 상속과 집합 기능을 잘 보여주는 예시입니다.

---

## 5. Maven의 구성 요소

### 5.1 핵심 파일

| 파일 | 역할 |
|-----|------|
| `pom.xml` | 프로젝트 설정 (Project Object Model) |
| `settings.xml` | Maven 전역/사용자 설정 |
| `.mvn/maven.config` | 프로젝트별 Maven 옵션 |
| `.mvn/wrapper/*` | Maven Wrapper 파일 |

### 5.2 디렉토리 구조

```
my-project/
├── pom.xml                   # 프로젝트 설정
├── mvnw                      # Unix 실행 스크립트
├── mvnw.cmd                  # Windows 실행 스크립트
├── .mvn/
│   └── wrapper/
│       ├── maven-wrapper.jar
│       └── maven-wrapper.properties
├── src/
│   ├── main/
│   │   ├── java/             # Java 소스
│   │   └── resources/        # 리소스 파일
│   └── test/
│       ├── java/             # 테스트 소스
│       └── resources/        # 테스트 리소스
└── target/                   # 빌드 산출물 (자동 생성)
```

---

## 정리

### 핵심 포인트

1. **Maven은 표준화된 빌드 도구**
   - Convention over Configuration
   - 선언적 XML 기반 설정
   - 표준 디렉토리 구조

2. **선언적 의존성 관리**
   - 중앙 저장소에서 자동 다운로드
   - 전이 의존성 자동 해결
   - 버전 충돌 관리

3. **멀티 모듈 프로젝트 지원**
   - 상속(Inheritance)을 통한 설정 재사용
   - 집합(Aggregation)을 통한 모듈 관리
   - BOM을 통한 버전 통합 관리

### 다음 단계

다음 챕터에서는 Maven을 설치하고 환경을 설정합니다.

---

## 연습 문제

1. Maven과 Gradle의 주요 차이점 3가지를 설명하세요.

2. Maven의 "Convention over Configuration" 철학이 무엇인지 설명하세요.

3. 다음 중 Maven 프로젝트의 필수 파일은?
   - a) build.gradle.kts
   - b) pom.xml
   - c) settings.gradle.kts
   - d) gradle.properties

---

## 참고 자료

- [Maven 공식 문서 - What is Maven?](https://maven.apache.org/what-is-maven.html)
- [Maven vs Gradle Comparison](https://gradle.org/maven-vs-gradle/)
- [Maven Getting Started Guide](https://maven.apache.org/guides/getting-started/)

---

이전: [Overview](../README.md) | 다음: [Chapter 02: Installation & Setup](02-installation-and-setup.md)
