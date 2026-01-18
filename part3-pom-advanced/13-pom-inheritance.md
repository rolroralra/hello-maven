# Chapter 13: POM Inheritance

> POM 상속과 집합

## 학습 목표

- POM 상속의 개념을 이해한다
- Parent POM을 설정할 수 있다
- 집합(Aggregation)과 상속의 차이를 이해한다
- 효과적인 POM 구조를 설계할 수 있다

## 사전 요구사항

- Chapter 12 완료
- 멀티 모듈 프로젝트 개념 이해

---

## 1. POM 상속 개요

### 1.1 상속이란?

자식 POM이 부모 POM의 설정을 **상속**받아 재사용하는 메커니즘입니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                     POM 상속 구조                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌──────────────────┐                                         │
│   │    Super POM     │  ← Maven 내장 (자동 상속)                │
│   └────────┬─────────┘                                         │
│            │                                                    │
│            ▼                                                    │
│   ┌──────────────────┐                                         │
│   │   Parent POM     │  ← 회사/프로젝트 공통 설정               │
│   │  (my-parent)     │                                         │
│   └────────┬─────────┘                                         │
│            │                                                    │
│      ┌─────┴─────┐                                             │
│      ▼           ▼                                              │
│   ┌──────┐   ┌──────┐                                         │
│   │ 모듈A │   │ 모듈B │  ← 실제 프로젝트 모듈                   │
│   └──────┘   └──────┘                                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 상속되는 요소

| 요소 | 상속 | 비고 |
|------|:---:|------|
| groupId | O | 자식에서 생략 가능 |
| version | O | 자식에서 생략 가능 |
| artifactId | X | 항상 명시 필요 |
| dependencies | O | 자동 상속 |
| dependencyManagement | O | 버전만 상속 |
| pluginManagement | O | 설정 상속 |
| properties | O | 자동 상속 |
| build (일부) | O | 플러그인 설정 등 |

---

## 2. Parent POM 설정

### 2.1 부모 POM 정의

```xml
<!-- parent-pom/pom.xml -->
<project>
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>my-parent</artifactId>
    <version>1.0.0</version>
    <packaging>pom</packaging>  <!-- 중요: pom 패키징 -->

    <properties>
        <java.version>21</java.version>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <spring-boot.version>3.2.5</spring-boot.version>
    </properties>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-dependencies</artifactId>
                <version>${spring-boot.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <build>
        <pluginManagement>
            <plugins>
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-compiler-plugin</artifactId>
                    <version>3.12.1</version>
                    <configuration>
                        <release>${java.version}</release>
                    </configuration>
                </plugin>
            </plugins>
        </pluginManagement>
    </build>
</project>
```

### 2.2 자식 POM에서 상속

```xml
<!-- child-module/pom.xml -->
<project>
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>com.example</groupId>
        <artifactId>my-parent</artifactId>
        <version>1.0.0</version>
        <relativePath>../parent-pom/pom.xml</relativePath>
    </parent>

    <!-- groupId와 version은 부모에서 상속 -->
    <artifactId>my-child</artifactId>

    <dependencies>
        <!-- 버전 생략 - 부모 dependencyManagement에서 관리 -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
    </dependencies>
</project>
```

### 2.3 relativePath

| 값 | 의미 |
|----|------|
| 생략 | 기본값 `../pom.xml` |
| `../pom.xml` | 상위 디렉토리의 pom.xml |
| 빈 값 `<relativePath/>` | 로컬 검색 안 함, 저장소에서 검색 |

---

## 3. 집합 (Aggregation)

### 3.1 집합이란?

하나의 부모 POM에서 여러 모듈을 **함께 빌드**하는 메커니즘입니다.

```xml
<!-- aggregator/pom.xml -->
<project>
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>my-aggregator</artifactId>
    <version>1.0.0</version>
    <packaging>pom</packaging>

    <modules>
        <module>module-core</module>
        <module>module-api</module>
        <module>module-web</module>
    </modules>
</project>
```

### 3.2 상속 vs 집합

| 특성 | 상속 (Inheritance) | 집합 (Aggregation) |
|------|-------------------|-------------------|
| 목적 | 설정 재사용 | 함께 빌드 |
| 키워드 | `<parent>` | `<modules>` |
| 방향 | 자식 → 부모 | 부모 → 자식 |
| 관계 | 설정 상속 | 빌드 포함 |

### 3.3 상속 + 집합 (일반적 패턴)

```xml
<!-- 루트 POM: 집합 + 부모 역할 -->
<project>
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>my-project</artifactId>
    <version>1.0.0</version>
    <packaging>pom</packaging>

    <!-- 집합 -->
    <modules>
        <module>core</module>
        <module>api</module>
        <module>web</module>
    </modules>

    <!-- 상속할 설정 -->
    <properties>
        <java.version>21</java.version>
    </properties>

    <dependencyManagement>
        <!-- 버전 관리 -->
    </dependencyManagement>
</project>
```

```xml
<!-- core/pom.xml -->
<project>
    <parent>
        <groupId>com.example</groupId>
        <artifactId>my-project</artifactId>
        <version>1.0.0</version>
    </parent>

    <artifactId>core</artifactId>
</project>
```

---

## 4. 상속 요소 오버라이드

### 4.1 속성 오버라이드

```xml
<!-- 부모 -->
<properties>
    <java.version>17</java.version>
</properties>

<!-- 자식: 오버라이드 -->
<properties>
    <java.version>21</java.version>
</properties>
```

### 4.2 의존성 오버라이드

```xml
<!-- 부모 dependencyManagement -->
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.google.guava</groupId>
            <artifactId>guava</artifactId>
            <version>32.0.0-jre</version>
        </dependency>
    </dependencies>
</dependencyManagement>

<!-- 자식: 다른 버전 사용 -->
<dependencies>
    <dependency>
        <groupId>com.google.guava</groupId>
        <artifactId>guava</artifactId>
        <version>33.0.0-jre</version>  <!-- 오버라이드 -->
    </dependency>
</dependencies>
```

### 4.3 플러그인 설정 병합

```xml
<!-- 부모 -->
<build>
    <plugins>
        <plugin>
            <artifactId>maven-compiler-plugin</artifactId>
            <configuration>
                <source>17</source>
                <target>17</target>
            </configuration>
        </plugin>
    </plugins>
</build>

<!-- 자식: 설정 추가/변경 -->
<build>
    <plugins>
        <plugin>
            <artifactId>maven-compiler-plugin</artifactId>
            <configuration>
                <source>21</source>  <!-- 오버라이드 -->
                <target>21</target>
                <compilerArgs>       <!-- 추가 -->
                    <arg>-parameters</arg>
                </compilerArgs>
            </configuration>
        </plugin>
    </plugins>
</build>
```

---

## 5. 프로젝트 구조 설계

### 5.1 단일 부모 패턴

```
my-project/
├── pom.xml                 # 부모 + 집합
├── core/
│   └── pom.xml
├── api/
│   └── pom.xml
└── web/
    └── pom.xml
```

### 5.2 분리된 부모 패턴

```
my-project/
├── pom.xml                 # 집합만
├── parent/
│   └── pom.xml             # 공통 설정 (상속용)
├── core/
│   └── pom.xml
├── api/
│   └── pom.xml
└── web/
    └── pom.xml
```

### 5.3 계층적 구조

```
my-project/
├── pom.xml                    # 루트
├── server/
│   ├── pom.xml                # 서버 그룹 부모
│   ├── api/
│   │   └── pom.xml
│   └── batch/
│       └── pom.xml
└── client/
    ├── pom.xml                # 클라이언트 그룹 부모
    └── sdk/
        └── pom.xml
```

---

## 6. 실습: 멀티 레벨 상속

### 6.1 루트 POM

```xml
<!-- pom.xml -->
<project>
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>my-project</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <modules>
        <module>server</module>
        <module>common</module>
    </modules>

    <properties>
        <java.version>21</java.version>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <spring-boot.version>3.2.5</spring-boot.version>
    </properties>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-dependencies</artifactId>
                <version>${spring-boot.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <build>
        <pluginManagement>
            <plugins>
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-compiler-plugin</artifactId>
                    <version>3.12.1</version>
                    <configuration>
                        <release>${java.version}</release>
                    </configuration>
                </plugin>
            </plugins>
        </pluginManagement>
    </build>
</project>
```

### 6.2 서버 그룹 POM

```xml
<!-- server/pom.xml -->
<project>
    <parent>
        <groupId>com.example</groupId>
        <artifactId>my-project</artifactId>
        <version>1.0.0-SNAPSHOT</version>
    </parent>

    <artifactId>server</artifactId>
    <packaging>pom</packaging>

    <modules>
        <module>api</module>
        <module>batch</module>
    </modules>

    <!-- 서버 모듈 공통 의존성 -->
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
        </dependency>
    </dependencies>
</project>
```

### 6.3 실제 모듈 POM

```xml
<!-- server/api/pom.xml -->
<project>
    <parent>
        <groupId>com.example</groupId>
        <artifactId>server</artifactId>
        <version>1.0.0-SNAPSHOT</version>
    </parent>

    <artifactId>api</artifactId>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>common</artifactId>
            <version>${project.version}</version>
        </dependency>
    </dependencies>
</project>
```

---

## 정리

### 핵심 포인트

1. **상속 (Inheritance)**
   - `<parent>` 태그로 설정
   - 설정 재사용 목적
   - 자식에서 오버라이드 가능

2. **집합 (Aggregation)**
   - `<modules>` 태그로 설정
   - 함께 빌드 목적
   - 빌드 순서 자동 결정

3. **일반적 패턴**
   - 루트 POM이 부모 + 집합 역할
   - dependencyManagement로 버전 관리
   - pluginManagement로 플러그인 관리

### Part 3 완료

Part 3에서 POM의 심화 기능을 학습했습니다. 다음 Part에서는 멀티 모듈 프로젝트를 학습합니다.

---

## 연습 문제

1. 상속(Inheritance)과 집합(Aggregation)의 차이를 설명하세요.

2. Parent POM의 packaging 타입이 pom인 이유는?

3. relativePath가 빈 값일 때의 동작을 설명하세요.

4. 자식 POM에서 부모의 설정을 오버라이드하는 예시를 작성하세요.

---

## 참고 자료

- [POM Inheritance](https://maven.apache.org/pom.html#Inheritance)
- [Project Aggregation](https://maven.apache.org/pom.html#Aggregation)
- [Multi-Module Projects](https://maven.apache.org/guides/mini/guide-multiple-modules.html)

---

이전: [Chapter 12: Build Profiles](12-build-profiles.md) | 다음: [Part 4: Multi-Module](../part4-multi-module/14-multi-module-intro.md)
