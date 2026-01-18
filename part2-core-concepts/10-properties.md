# Chapter 10: Properties

> 속성 정의와 활용

## 학습 목표

- Maven 속성의 종류를 이해한다
- 속성을 정의하고 사용할 수 있다
- 리소스 필터링을 활용할 수 있다
- 속성 우선순위를 이해한다

## 사전 요구사항

- Chapter 09 완료
- POM 기본 구조 이해

---

## 1. 속성 개요

### 1.1 속성이란?

Maven **속성(Properties)**은 POM 내에서 재사용 가능한 값을 정의하는 방법입니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                      Maven 속성                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   정의                                                          │
│   ┌───────────────────────────────────────────┐               │
│   │ <properties>                               │               │
│   │     <spring.version>6.1.5</spring.version> │               │
│   │ </properties>                              │               │
│   └───────────────────────────────────────────┘               │
│                                                                 │
│   사용                                                          │
│   ┌───────────────────────────────────────────┐               │
│   │ <dependency>                               │               │
│   │     <version>${spring.version}</version>   │               │
│   │ </dependency>                              │               │
│   └───────────────────────────────────────────┘               │
│                                                                 │
│   결과: 6.1.5로 치환됨                                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 속성의 장점

- **중복 제거**: 버전 등을 한 곳에서 관리
- **일관성**: 동일 값 보장
- **유지보수성**: 변경 시 한 곳만 수정
- **가독성**: 의미 있는 이름 부여

---

## 2. 속성 종류

### 2.1 내장 속성

Maven이 기본 제공하는 속성입니다.

| 속성 | 설명 | 예시 값 |
|------|------|---------|
| `${project.groupId}` | 프로젝트 groupId | `com.example` |
| `${project.artifactId}` | 프로젝트 artifactId | `my-app` |
| `${project.version}` | 프로젝트 version | `1.0.0` |
| `${project.name}` | 프로젝트 이름 | `My Application` |
| `${project.basedir}` | 프로젝트 루트 경로 | `/path/to/project` |
| `${project.build.directory}` | 빌드 디렉토리 | `/path/to/project/target` |
| `${project.build.outputDirectory}` | 클래스 출력 디렉토리 | `.../target/classes` |
| `${project.build.sourceDirectory}` | 소스 디렉토리 | `.../src/main/java` |

### 2.2 settings 속성

settings.xml의 값을 참조합니다.

```xml
${settings.localRepository}  <!-- ~/.m2/repository -->
${settings.offline}          <!-- true/false -->
```

### 2.3 환경 변수

시스템 환경 변수를 참조합니다.

```xml
${env.JAVA_HOME}        <!-- /usr/lib/jvm/java-21 -->
${env.PATH}             <!-- 시스템 PATH -->
${env.HOME}             <!-- 사용자 홈 디렉토리 -->
${env.MY_CUSTOM_VAR}    <!-- 커스텀 환경 변수 -->
```

### 2.4 Java 시스템 속성

JVM 시스템 속성을 참조합니다.

```xml
${java.version}         <!-- 21.0.2 -->
${java.home}            <!-- /usr/lib/jvm/java-21 -->
${os.name}              <!-- Mac OS X -->
${user.home}            <!-- /Users/username -->
${file.separator}       <!-- / 또는 \ -->
```

### 2.5 사용자 정의 속성

pom.xml에서 직접 정의합니다.

```xml
<properties>
    <!-- 버전 관리 -->
    <spring.version>6.1.5</spring.version>
    <junit.version>5.10.2</junit.version>

    <!-- 빌드 설정 -->
    <maven.compiler.source>21</maven.compiler.source>
    <maven.compiler.target>21</maven.compiler.target>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>

    <!-- 커스텀 속성 -->
    <my.custom.property>custom-value</my.custom.property>
</properties>
```

---

## 3. 속성 사용

### 3.1 의존성 버전 관리

```xml
<properties>
    <spring.version>6.1.5</spring.version>
    <spring-boot.version>3.2.5</spring-boot.version>
    <jackson.version>2.17.0</jackson.version>
</properties>

<dependencies>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-core</artifactId>
        <version>${spring.version}</version>
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-context</artifactId>
        <version>${spring.version}</version>
    </dependency>
    <dependency>
        <groupId>com.fasterxml.jackson.core</groupId>
        <artifactId>jackson-databind</artifactId>
        <version>${jackson.version}</version>
    </dependency>
</dependencies>
```

### 3.2 플러그인 설정

```xml
<properties>
    <java.version>21</java.version>
    <encoding>UTF-8</encoding>
</properties>

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <configuration>
                <source>${java.version}</source>
                <target>${java.version}</target>
                <encoding>${encoding}</encoding>
            </configuration>
        </plugin>
    </plugins>
</build>
```

### 3.3 빌드 경로 참조

```xml
<build>
    <plugins>
        <plugin>
            <configuration>
                <!-- 프로젝트 내장 속성 사용 -->
                <outputDirectory>${project.build.directory}/generated</outputDirectory>
                <sourceDirectory>${project.basedir}/src/main/java</sourceDirectory>
            </configuration>
        </plugin>
    </plugins>
</build>
```

---

## 4. 리소스 필터링

### 4.1 필터링이란?

리소스 파일 내의 `${property}`를 빌드 시점에 실제 값으로 치환합니다.

### 4.2 필터링 설정

```xml
<build>
    <resources>
        <resource>
            <directory>src/main/resources</directory>
            <filtering>true</filtering>
            <includes>
                <include>**/*.properties</include>
                <include>**/*.yml</include>
            </includes>
        </resource>
        <resource>
            <directory>src/main/resources</directory>
            <filtering>false</filtering>
            <excludes>
                <exclude>**/*.properties</exclude>
                <exclude>**/*.yml</exclude>
            </excludes>
        </resource>
    </resources>
</build>
```

### 4.3 필터링 예시

**src/main/resources/application.properties**
```properties
app.name=${project.name}
app.version=${project.version}
app.description=${project.description}
build.timestamp=${maven.build.timestamp}
java.version=${java.version}
```

**빌드 후 target/classes/application.properties**
```properties
app.name=My Application
app.version=1.0.0
app.description=Sample Maven project
build.timestamp=2025-01-18T10:30:00Z
java.version=21
```

### 4.4 필터 파일 사용

```xml
<build>
    <filters>
        <filter>src/main/filters/dev.properties</filter>
    </filters>
    <resources>
        <resource>
            <directory>src/main/resources</directory>
            <filtering>true</filtering>
        </resource>
    </resources>
</build>
```

**src/main/filters/dev.properties**
```properties
db.url=jdbc:mysql://localhost:3306/devdb
db.username=devuser
```

---

## 5. 속성 우선순위

### 5.1 우선순위 (높은 순)

```
┌─────────────────────────────────────────────────────────────────┐
│                     속성 우선순위                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   1. 명령줄 인자          mvn -Dproperty=value                  │
│            │                                                    │
│            ▼                                                    │
│   2. pom.xml properties   <properties>에 정의                   │
│            │                                                    │
│            ▼                                                    │
│   3. 프로젝트 .mvn/maven.config                                 │
│            │                                                    │
│            ▼                                                    │
│   4. settings.xml activeProfile                                │
│            │                                                    │
│            ▼                                                    │
│   5. 환경 변수            ${env.VARIABLE}                       │
│            │                                                    │
│            ▼                                                    │
│   6. 시스템 속성          ${java.version}                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 명령줄에서 오버라이드

```bash
# 속성 오버라이드
mvn package -Dspring.version=6.1.6

# 여러 속성 설정
mvn package -Djava.version=17 -Dencoding=UTF-8
```

### 5.3 .mvn/maven.config

프로젝트별 기본 옵션 설정:

```
# .mvn/maven.config
-Dspring.version=6.1.5
-Djava.version=21
-T 4
```

---

## 6. 속성 활용 패턴

### 6.1 버전 통합 관리

```xml
<properties>
    <!-- Spring 생태계 -->
    <spring.version>6.1.5</spring.version>
    <spring-boot.version>3.2.5</spring-boot.version>
    <spring-cloud.version>2023.0.1</spring-cloud.version>

    <!-- 데이터베이스 -->
    <mysql.version>8.3.0</mysql.version>
    <hikaricp.version>5.1.0</hikaricp.version>

    <!-- 테스트 -->
    <junit.version>5.10.2</junit.version>
    <mockito.version>5.10.0</mockito.version>
    <testcontainers.version>1.19.7</testcontainers.version>

    <!-- 유틸리티 -->
    <lombok.version>1.18.30</lombok.version>
    <mapstruct.version>1.5.5.Final</mapstruct.version>
</properties>
```

### 6.2 경로 설정

```xml
<properties>
    <generated.sources>${project.build.directory}/generated-sources</generated.sources>
    <docs.directory>${project.basedir}/docs</docs.directory>
</properties>

<build>
    <plugins>
        <plugin>
            <configuration>
                <outputDirectory>${generated.sources}/java</outputDirectory>
            </configuration>
        </plugin>
    </plugins>
</build>
```

### 6.3 조건부 속성 (프로파일)

```xml
<profiles>
    <profile>
        <id>dev</id>
        <properties>
            <env>development</env>
            <log.level>DEBUG</log.level>
        </properties>
    </profile>
    <profile>
        <id>prod</id>
        <properties>
            <env>production</env>
            <log.level>INFO</log.level>
        </properties>
    </profile>
</profiles>
```

```bash
mvn package -Pdev   # env=development, log.level=DEBUG
mvn package -Pprod  # env=production, log.level=INFO
```

---

## 7. 속성 확인

### 7.1 유효 속성 확인

```bash
# 특정 속성 값 확인
mvn help:evaluate -Dexpression=project.version -q -DforceStdout

# Java 버전 확인
mvn help:evaluate -Dexpression=java.version -q -DforceStdout

# 사용자 정의 속성 확인
mvn help:evaluate -Dexpression=spring.version -q -DforceStdout
```

### 7.2 모든 시스템 속성

```bash
mvn help:system
```

### 7.3 Effective POM에서 확인

```bash
mvn help:effective-pom | grep -A 20 "<properties>"
```

---

## 8. 실습: 완성된 속성 설정

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>my-app</artifactId>
    <version>1.0.0-SNAPSHOT</version>

    <properties>
        <!-- 빌드 설정 -->
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>

        <!-- 빌드 타임스탬프 -->
        <maven.build.timestamp.format>yyyy-MM-dd HH:mm:ss</maven.build.timestamp.format>

        <!-- 의존성 버전 -->
        <spring-boot.version>3.2.5</spring-boot.version>
        <lombok.version>1.18.30</lombok.version>
        <junit.version>5.10.2</junit.version>

        <!-- 플러그인 버전 -->
        <compiler-plugin.version>3.12.1</compiler-plugin.version>
        <surefire-plugin.version>3.2.5</surefire-plugin.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <version>${lombok.version}</version>
            <scope>provided</scope>
        </dependency>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>${junit.version}</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <!-- 리소스 필터링 -->
        <resources>
            <resource>
                <directory>src/main/resources</directory>
                <filtering>true</filtering>
                <includes>
                    <include>**/*.properties</include>
                </includes>
            </resource>
            <resource>
                <directory>src/main/resources</directory>
                <filtering>false</filtering>
                <excludes>
                    <exclude>**/*.properties</exclude>
                </excludes>
            </resource>
        </resources>

        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>${compiler-plugin.version}</version>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>${surefire-plugin.version}</version>
            </plugin>
        </plugins>
    </build>
</project>
```

---

## 정리

### 핵심 포인트

1. **속성 종류**
   - 내장 속성 (project.*, settings.*)
   - 환경 변수 (env.*)
   - 시스템 속성 (java.*, os.*)
   - 사용자 정의 속성

2. **리소스 필터링**
   - 빌드 시 속성 값 치환
   - `<filtering>true</filtering>` 설정
   - 민감한 파일은 필터링 제외

3. **우선순위**
   - 명령줄 > pom.xml > settings.xml > 환경변수

### Part 2 완료

Part 2에서 Maven의 핵심 개념을 학습했습니다. 다음 Part에서는 POM의 심화 기능을 학습합니다.

---

## 연습 문제

1. 내장 속성과 사용자 정의 속성의 차이를 설명하세요.

2. 리소스 필터링을 활성화하는 설정을 작성하세요.

3. 명령줄에서 속성을 오버라이드하는 방법은?

4. `${project.build.directory}`의 기본값은 무엇인가요?

---

## 참고 자료

- [Properties Reference](https://maven.apache.org/pom.html#Properties)
- [Resource Filtering](https://maven.apache.org/plugins/maven-resources-plugin/examples/filter.html)
- [POM Reference](https://maven.apache.org/pom.html)

---

이전: [Chapter 09: Repositories](09-repositories.md) | 다음: [Part 3: POM Advanced](../part3-pom-advanced/11-dependency-management.md)
