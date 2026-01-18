# Chapter 11: Dependency Management

> 의존성 관리 심화

## 학습 목표

- dependencyManagement의 역할을 이해한다
- BOM(Bill of Materials)을 사용할 수 있다
- 버전 충돌 해결 전략을 익힌다
- 의존성 스코프 상속을 이해한다

## 사전 요구사항

- Part 2 완료
- 의존성 기본 개념 이해

---

## 1. dependencyManagement

### 1.1 개념

`dependencyManagement`는 의존성의 **버전을 중앙에서 관리**하는 메커니즘입니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                 dependencyManagement 역할                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   부모 POM (dependencyManagement)                               │
│   ┌────────────────────────────────────────┐                   │
│   │ spring-core: 6.1.5                     │                   │
│   │ jackson-databind: 2.17.0               │                   │
│   │ junit-jupiter: 5.10.2                  │                   │
│   └────────────────────────────────────────┘                   │
│                         │                                       │
│                    버전 상속                                     │
│                         ▼                                       │
│   자식 POM (dependencies)                                       │
│   ┌────────────────────────────────────────┐                   │
│   │ spring-core (버전 생략 가능)            │                   │
│   │ jackson-databind (버전 생략 가능)       │                   │
│   └────────────────────────────────────────┘                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 사용법

**부모 POM**
```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-core</artifactId>
            <version>6.1.5</version>
        </dependency>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>5.10.2</version>
            <scope>test</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

**자식 POM**
```xml
<dependencies>
    <!-- 버전 생략 - 부모에서 관리 -->
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-core</artifactId>
    </dependency>
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <!-- scope도 상속됨: test -->
    </dependency>
</dependencies>
```

### 1.3 dependencies vs dependencyManagement

| 항목 | dependencies | dependencyManagement |
|------|--------------|---------------------|
| 실제 추가 | 클래스패스에 추가됨 | 추가되지 않음 |
| 상속 | 자식이 자동 상속 | 버전만 관리 |
| 용도 | 실제 의존성 선언 | 버전 중앙 관리 |

---

## 2. BOM (Bill of Materials)

### 2.1 BOM이란?

**BOM**은 관련된 의존성들의 버전을 함께 관리하는 특수한 POM입니다.

```xml
<!-- BOM POM 예시 -->
<project>
    <groupId>com.example</groupId>
    <artifactId>my-bom</artifactId>
    <version>1.0.0</version>
    <packaging>pom</packaging>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>module-a</artifactId>
                <version>1.0.0</version>
            </dependency>
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>module-b</artifactId>
                <version>1.0.0</version>
            </dependency>
        </dependencies>
    </dependencyManagement>
</project>
```

### 2.2 BOM 가져오기 (import)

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
    </dependencies>
</dependencyManagement>

<dependencies>
    <!-- 버전 명시 불필요 - BOM에서 관리 -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-openfeign</artifactId>
    </dependency>
</dependencies>
```

### 2.3 주요 BOM

| BOM | 용도 |
|-----|------|
| `spring-boot-dependencies` | Spring Boot 관련 |
| `spring-cloud-dependencies` | Spring Cloud |
| `spring-framework-bom` | Spring Framework |
| `junit-bom` | JUnit 5 |
| `jackson-bom` | Jackson |
| `testcontainers-bom` | Testcontainers |

---

## 3. 버전 충돌 해결

### 3.1 충돌 상황

```
my-app
├── library-a:1.0 → commons-lang3:3.12.0
└── library-b:1.0 → commons-lang3:3.8.1
```

### 3.2 Maven 기본 해결 전략

**Nearest Definition** (가장 가까운 정의)
- 의존성 트리에서 루트에 더 가까운 버전 선택
- 같은 거리면 먼저 선언된 것 선택

### 3.3 직접 선언으로 해결

```xml
<dependencyManagement>
    <dependencies>
        <!-- 사용할 버전 명시 -->
        <dependency>
            <groupId>org.apache.commons</groupId>
            <artifactId>commons-lang3</artifactId>
            <version>3.14.0</version>
        </dependency>
    </dependencies>
</dependencyManagement>
```

### 3.4 exclusions로 해결

```xml
<dependency>
    <groupId>com.example</groupId>
    <artifactId>library-a</artifactId>
    <version>1.0</version>
    <exclusions>
        <exclusion>
            <groupId>org.apache.commons</groupId>
            <artifactId>commons-lang3</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

### 3.5 충돌 분석 도구

```bash
# 의존성 트리
mvn dependency:tree

# 특정 아티팩트 검색
mvn dependency:tree -Dincludes=commons-lang3

# 버전 충돌 분석
mvn dependency:analyze-duplicate

# 버전 수렴 분석
mvn enforcer:enforce -Drules=dependencyConvergence
```

---

## 4. Maven Enforcer Plugin

### 4.1 설정

```xml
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
                    <!-- 의존성 버전 수렴 검사 -->
                    <dependencyConvergence/>

                    <!-- Java 버전 검사 -->
                    <requireJavaVersion>
                        <version>[21,)</version>
                    </requireJavaVersion>

                    <!-- Maven 버전 검사 -->
                    <requireMavenVersion>
                        <version>[3.9,)</version>
                    </requireMavenVersion>

                    <!-- 금지된 의존성 -->
                    <bannedDependencies>
                        <excludes>
                            <exclude>commons-logging:commons-logging</exclude>
                            <exclude>log4j:log4j</exclude>
                        </excludes>
                    </bannedDependencies>
                </rules>
            </configuration>
        </execution>
    </executions>
</plugin>
```

### 4.2 실행

```bash
# enforcer 실행
mvn enforcer:enforce

# 빌드 시 자동 실행 (validate phase)
mvn validate
```

---

## 5. 의존성 스코프 상속

### 5.1 스코프 전파 규칙

dependencyManagement에서 정의한 scope는 자식에게 상속됩니다.

```xml
<!-- 부모 -->
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>5.10.2</version>
            <scope>test</scope>  <!-- 스코프 포함 -->
        </dependency>
    </dependencies>
</dependencyManagement>

<!-- 자식 -->
<dependencies>
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <!-- scope=test 자동 적용 -->
    </dependency>
</dependencies>
```

### 5.2 스코프 오버라이드

자식에서 명시적으로 스코프를 지정하면 오버라이드됩니다.

```xml
<dependencies>
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <scope>compile</scope>  <!-- 부모의 test를 오버라이드 -->
    </dependency>
</dependencies>
```

---

## 6. 실습: 종합 의존성 관리

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project>
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>my-parent</artifactId>
    <version>1.0.0</version>
    <packaging>pom</packaging>

    <properties>
        <java.version>21</java.version>
        <spring-boot.version>3.2.5</spring-boot.version>
        <testcontainers.version>1.19.7</testcontainers.version>
    </properties>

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

            <!-- Testcontainers BOM -->
            <dependency>
                <groupId>org.testcontainers</groupId>
                <artifactId>testcontainers-bom</artifactId>
                <version>${testcontainers.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>

            <!-- 추가 의존성 버전 관리 -->
            <dependency>
                <groupId>org.mapstruct</groupId>
                <artifactId>mapstruct</artifactId>
                <version>1.5.5.Final</version>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <build>
        <pluginManagement>
            <!-- 플러그인 버전 관리 -->
        </pluginManagement>

        <plugins>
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
                                <dependencyConvergence/>
                                <requireJavaVersion>
                                    <version>[${java.version},)</version>
                                </requireJavaVersion>
                            </rules>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```

---

## 정리

### 핵심 포인트

1. **dependencyManagement**
   - 버전 중앙 관리
   - 실제로 의존성 추가 안 됨
   - 자식 POM에서 버전 생략 가능

2. **BOM**
   - 관련 의존성 버전 묶음
   - `scope=import`로 가져오기
   - Spring Boot, JUnit 등 제공

3. **버전 충돌 해결**
   - Nearest Definition 규칙
   - dependencyManagement로 명시
   - Maven Enforcer로 검증

### 다음 단계

다음 챕터에서는 빌드 프로파일을 학습합니다.

---

## 연습 문제

1. dependencyManagement와 dependencies의 차이를 설명하세요.

2. BOM을 import하는 설정을 작성하세요.

3. Maven Enforcer Plugin의 dependencyConvergence 규칙의 역할은?

4. 의존성 버전 충돌을 해결하는 3가지 방법을 설명하세요.

---

## 참고 자료

- [Dependency Management](https://maven.apache.org/guides/introduction/introduction-to-dependency-management.html)
- [Bill of Materials](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html#bill-of-materials-bom-poms)
- [Maven Enforcer Plugin](https://maven.apache.org/enforcer/maven-enforcer-plugin/)

---

이전: [Chapter 10: Properties](../part2-core-concepts/10-properties.md) | 다음: [Chapter 12: Build Profiles](12-build-profiles.md)
