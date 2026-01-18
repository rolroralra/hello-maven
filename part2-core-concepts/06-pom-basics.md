# Chapter 06: POM Basics

> pom.xml 기본 구조 이해하기

## 학습 목표

- POM(Project Object Model)의 개념을 이해한다
- pom.xml의 기본 구조를 파악한다
- 주요 요소들의 역할을 이해한다
- Super POM과 유효 POM의 개념을 이해한다

## 사전 요구사항

- Part 1 완료
- Maven 프로젝트 생성 경험

---

## 1. POM이란?

### 1.1 Project Object Model

**POM**은 Maven 프로젝트의 기본 작업 단위입니다. 프로젝트의 모든 설정 정보를 담고 있는 XML 파일입니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                      POM (pom.xml)                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌──────────────────────────────────────────────────┐        │
│   │  프로젝트 식별 정보                                │        │
│   │  - groupId, artifactId, version                  │        │
│   └──────────────────────────────────────────────────┘        │
│                         │                                       │
│   ┌──────────────────────────────────────────────────┐        │
│   │  의존성 정보                                       │        │
│   │  - dependencies                                   │        │
│   └──────────────────────────────────────────────────┘        │
│                         │                                       │
│   ┌──────────────────────────────────────────────────┐        │
│   │  빌드 설정                                        │        │
│   │  - plugins, resources                            │        │
│   └──────────────────────────────────────────────────┘        │
│                         │                                       │
│   ┌──────────────────────────────────────────────────┐        │
│   │  프로젝트 관계                                    │        │
│   │  - parent, modules                               │        │
│   └──────────────────────────────────────────────────┘        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 POM의 역할

| 역할 | 설명 |
|------|------|
| **프로젝트 식별** | GAV 좌표로 고유하게 식별 |
| **의존성 관리** | 라이브러리 의존성 선언 |
| **빌드 설정** | 컴파일, 패키징 등 빌드 설정 |
| **배포 정보** | 저장소, 배포 위치 정보 |
| **환경 설정** | 프로파일별 설정 |

---

## 2. pom.xml 기본 구조

### 2.1 최소 POM

가장 간단한 형태의 pom.xml입니다.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>my-app</artifactId>
    <version>1.0.0</version>

</project>
```

### 2.2 전체 구조

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>

    <!-- 기본 정보 -->
    <groupId>com.example</groupId>
    <artifactId>my-app</artifactId>
    <version>1.0.0</version>
    <packaging>jar</packaging>

    <!-- 프로젝트 메타데이터 -->
    <name>My Application</name>
    <description>My awesome application</description>
    <url>https://example.com</url>

    <!-- 부모 POM -->
    <parent>...</parent>

    <!-- 속성 -->
    <properties>...</properties>

    <!-- 의존성 관리 -->
    <dependencyManagement>...</dependencyManagement>

    <!-- 의존성 -->
    <dependencies>...</dependencies>

    <!-- 빌드 설정 -->
    <build>...</build>

    <!-- 프로파일 -->
    <profiles>...</profiles>

    <!-- 저장소 -->
    <repositories>...</repositories>

    <!-- 배포 정보 -->
    <distributionManagement>...</distributionManagement>

    <!-- 모듈 (멀티 모듈) -->
    <modules>...</modules>
</project>
```

---

## 3. 프로젝트 좌표

### 3.1 GAV 좌표

모든 Maven 아티팩트는 **GAV** 좌표로 고유하게 식별됩니다.

```xml
<groupId>com.example.mycompany</groupId>
<artifactId>my-application</artifactId>
<version>1.2.3</version>
```

| 요소 | 설명 | 규칙 |
|------|------|------|
| **groupId** | 조직/프로젝트 그룹 | 역순 도메인명 (com.example) |
| **artifactId** | 프로젝트/모듈명 | 소문자, 하이픈 사용 |
| **version** | 버전 | Semantic Versioning 권장 |

### 3.2 버전 규칙

```
1.0.0          # Release 버전
1.0.0-SNAPSHOT # 개발 중 버전 (매번 새로 다운로드)
1.0.0-RC1      # Release Candidate
1.0.0-BETA     # Beta 버전
1.0.0-alpha    # Alpha 버전
```

**SNAPSHOT 버전**
- 개발 중인 버전을 나타냄
- Maven은 원격 저장소에서 매번 최신 버전 확인
- 배포 시에는 SNAPSHOT 제거

### 3.3 Packaging

```xml
<packaging>jar</packaging>  <!-- 기본값 -->
```

| 타입 | 설명 |
|------|------|
| `jar` | Java Archive (기본값) |
| `war` | Web Application Archive |
| `pom` | 부모 POM (코드 없음) |
| `ear` | Enterprise Archive |
| `maven-plugin` | Maven 플러그인 |

---

## 4. 프로젝트 메타데이터

### 4.1 기본 정보

```xml
<name>My Application</name>
<description>A sample Maven project</description>
<url>https://example.com/my-app</url>
<inceptionYear>2024</inceptionYear>
```

### 4.2 라이선스

```xml
<licenses>
    <license>
        <name>Apache License, Version 2.0</name>
        <url>https://www.apache.org/licenses/LICENSE-2.0</url>
        <distribution>repo</distribution>
    </license>
</licenses>
```

### 4.3 개발자 정보

```xml
<developers>
    <developer>
        <id>john</id>
        <name>John Doe</name>
        <email>john@example.com</email>
        <organization>Example Inc.</organization>
        <roles>
            <role>developer</role>
        </roles>
    </developer>
</developers>
```

### 4.4 SCM (소스 제어 관리)

```xml
<scm>
    <connection>scm:git:git://github.com/example/my-app.git</connection>
    <developerConnection>scm:git:ssh://github.com/example/my-app.git</developerConnection>
    <url>https://github.com/example/my-app</url>
    <tag>HEAD</tag>
</scm>
```

---

## 5. Super POM

### 5.1 Super POM이란?

모든 Maven POM은 암묵적으로 **Super POM**을 상속합니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                      POM 상속 구조                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌──────────────────┐                                         │
│   │    Super POM     │  ← Maven에 내장                          │
│   │  (maven-model)   │                                         │
│   └────────┬─────────┘                                         │
│            │ 상속                                                │
│            ▼                                                    │
│   ┌──────────────────┐                                         │
│   │   Parent POM     │  ← 선택적                                │
│   │  (spring-boot)   │                                         │
│   └────────┬─────────┘                                         │
│            │ 상속                                                │
│            ▼                                                    │
│   ┌──────────────────┐                                         │
│   │   Your POM       │  ← 프로젝트 pom.xml                      │
│   │   (my-app)       │                                         │
│   └──────────────────┘                                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 Super POM의 주요 내용

Super POM은 다음을 정의합니다:

```xml
<!-- Super POM에 정의된 기본값들 -->
<repositories>
    <repository>
        <id>central</id>
        <url>https://repo.maven.apache.org/maven2</url>
    </repository>
</repositories>

<pluginRepositories>
    <pluginRepository>
        <id>central</id>
        <url>https://repo.maven.apache.org/maven2</url>
    </pluginRepository>
</pluginRepositories>

<build>
    <directory>${project.basedir}/target</directory>
    <outputDirectory>${project.build.directory}/classes</outputDirectory>
    <sourceDirectory>${project.basedir}/src/main/java</sourceDirectory>
    <testSourceDirectory>${project.basedir}/src/test/java</testSourceDirectory>
    <!-- ... -->
</build>
```

### 5.3 Super POM 확인

```bash
# Super POM 위치
$MAVEN_HOME/lib/maven-model-builder-X.X.X.jar
# 내부의 org/apache/maven/model/pom-4.0.0.xml
```

---

## 6. Effective POM

### 6.1 Effective POM이란?

**Effective POM**은 Super POM + Parent POM + 현재 POM이 병합된 최종 결과입니다.

```bash
# Effective POM 확인
mvn help:effective-pom

# 파일로 저장
mvn help:effective-pom -Doutput=effective-pom.xml
```

### 6.2 예시

```xml
<!-- 작성한 pom.xml -->
<project>
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>my-app</artifactId>
    <version>1.0.0</version>
</project>
```

```xml
<!-- Effective POM (일부) -->
<project>
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>my-app</artifactId>
    <version>1.0.0</version>
    <packaging>jar</packaging>

    <!-- Super POM에서 상속 -->
    <repositories>
        <repository>
            <id>central</id>
            <url>https://repo.maven.apache.org/maven2</url>
        </repository>
    </repositories>

    <build>
        <sourceDirectory>/path/to/my-app/src/main/java</sourceDirectory>
        <testSourceDirectory>/path/to/my-app/src/test/java</testSourceDirectory>
        <outputDirectory>/path/to/my-app/target/classes</outputDirectory>
        <directory>/path/to/my-app/target</directory>

        <plugins>
            <!-- 기본 플러그인들 -->
            <plugin>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.11.0</version>
            </plugin>
            <!-- ... -->
        </plugins>
    </build>
</project>
```

---

## 7. POM 요소 상세

### 7.1 properties

```xml
<properties>
    <!-- 인코딩 설정 -->
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>

    <!-- Java 버전 -->
    <maven.compiler.source>21</maven.compiler.source>
    <maven.compiler.target>21</maven.compiler.target>

    <!-- 의존성 버전 -->
    <spring.version>6.1.5</spring.version>
    <junit.version>5.10.0</junit.version>
</properties>
```

### 7.2 properties 사용

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-core</artifactId>
        <version>${spring.version}</version>
    </dependency>
</dependencies>
```

### 7.3 내장 속성

| 속성 | 설명 |
|------|------|
| `${project.groupId}` | 프로젝트 groupId |
| `${project.artifactId}` | 프로젝트 artifactId |
| `${project.version}` | 프로젝트 version |
| `${project.basedir}` | 프로젝트 루트 디렉토리 |
| `${project.build.directory}` | target 디렉토리 |
| `${maven.build.timestamp}` | 빌드 시작 시간 |

---

## 8. 실습: 완성된 POM

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <!-- 프로젝트 좌표 -->
    <groupId>com.example</groupId>
    <artifactId>my-app</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <!-- 메타데이터 -->
    <name>My Application</name>
    <description>A sample Maven project for learning</description>
    <url>https://github.com/example/my-app</url>

    <!-- 속성 -->
    <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
        <junit.version>5.10.2</junit.version>
    </properties>

    <!-- 의존성 -->
    <dependencies>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>${junit.version}</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <!-- 빌드 설정 -->
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.12.1</version>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.2.5</version>
            </plugin>
        </plugins>
    </build>
</project>
```

---

## 정리

### 핵심 포인트

1. **POM의 역할**
   - 프로젝트 설정의 중심
   - 의존성, 빌드, 배포 정보 관리

2. **GAV 좌표**
   - groupId + artifactId + version
   - 모든 아티팩트의 고유 식별자

3. **Super POM**
   - 모든 POM의 암묵적 부모
   - 기본값과 표준 설정 제공

4. **Effective POM**
   - 상속이 모두 적용된 최종 POM
   - `mvn help:effective-pom`으로 확인

### 다음 단계

다음 챕터에서는 의존성 관리를 상세히 학습합니다.

---

## 연습 문제

1. POM의 최소 필수 요소 4가지는 무엇인가요?

2. SNAPSHOT 버전의 특징을 설명하세요.

3. Super POM에서 상속받는 주요 설정 3가지를 나열하세요.

4. Effective POM을 확인하는 명령어를 작성하세요.

---

## 참고 자료

- [POM Reference](https://maven.apache.org/pom.html)
- [Super POM](https://maven.apache.org/ref/current/maven-model-builder/super-pom.html)
- [Maven Coordinates](https://maven.apache.org/pom.html#Maven_Coordinates)

---

이전: [Chapter 05: Standard Directory Layout](../part1-fundamentals/05-standard-directory-layout.md) | 다음: [Chapter 07: Dependencies](07-dependencies.md)
