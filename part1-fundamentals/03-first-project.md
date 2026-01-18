# Chapter 03: First Project

> 첫 번째 Maven 프로젝트 만들기

## 학습 목표

- Maven Archetype으로 프로젝트를 생성할 수 있다
- pom.xml의 기본 구조를 이해한다
- 기본 Maven 명령어를 사용할 수 있다
- 프로젝트를 빌드하고 실행할 수 있다

## 사전 요구사항

- Maven 설치 완료
- JDK 설치 완료

---

## 1. Maven Archetype

### 1.1 Archetype이란?

**Archetype**은 Maven의 프로젝트 템플릿 시스템입니다. 미리 정의된 구조와 설정으로 새 프로젝트를 빠르게 생성할 수 있습니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                     Maven Archetype                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Archetype Catalog                                             │
│       │                                                         │
│       ├── maven-archetype-quickstart     # 기본 Java 프로젝트   │
│       ├── maven-archetype-webapp         # 웹 애플리케이션      │
│       ├── maven-archetype-j2ee-simple    # J2EE 프로젝트       │
│       └── ...                                                   │
│                                                                 │
│   사용:                                                         │
│   mvn archetype:generate -DarchetypeArtifactId=<archetype>     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 주요 Archetype

| Archetype | 설명 |
|-----------|------|
| `maven-archetype-quickstart` | 기본 Java 프로젝트 |
| `maven-archetype-webapp` | 웹 애플리케이션 |
| `maven-archetype-simple` | 가장 단순한 프로젝트 |
| `spring-boot-starter-parent` | Spring Boot 프로젝트 (Spring Initializr 권장) |

---

## 2. 프로젝트 생성

### 2.1 대화형 모드로 생성

```bash
# 대화형 모드로 프로젝트 생성
mvn archetype:generate

# 프롬프트에 응답:
# Choose archetype: (기본값 선택 또는 번호 입력)
# groupId: com.example
# artifactId: my-app
# version: 1.0-SNAPSHOT
# package: com.example
```

### 2.2 한 줄 명령으로 생성

```bash
mvn archetype:generate \
    -DgroupId=com.example \
    -DartifactId=my-app \
    -DarchetypeArtifactId=maven-archetype-quickstart \
    -DarchetypeVersion=1.4 \
    -DinteractiveMode=false
```

### 2.3 생성된 프로젝트 구조

```
my-app/
├── pom.xml
└── src/
    ├── main/
    │   └── java/
    │       └── com/
    │           └── example/
    │               └── App.java
    └── test/
        └── java/
            └── com/
                └── example/
                    └── AppTest.java
```

---

## 3. pom.xml 이해

### 3.1 생성된 pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <!-- POM 모델 버전 (항상 4.0.0) -->
    <modelVersion>4.0.0</modelVersion>

    <!-- 프로젝트 좌표 (GAV) -->
    <groupId>com.example</groupId>
    <artifactId>my-app</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <!-- 프로젝트 메타데이터 -->
    <name>my-app</name>
    <url>http://www.example.com</url>

    <!-- 속성 정의 -->
    <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
    </properties>

    <!-- 의존성 -->
    <dependencies>
        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>4.13.2</version>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

### 3.2 프로젝트 좌표 (GAV)

Maven에서 모든 아티팩트는 **GAV 좌표**로 고유하게 식별됩니다.

| 요소 | 설명 | 예시 |
|------|------|------|
| **G**roupId | 조직/프로젝트 그룹 | `com.example` |
| **A**rtifactId | 프로젝트/모듈 이름 | `my-app` |
| **V**ersion | 버전 | `1.0-SNAPSHOT` |

```xml
<!-- 의존성 선언 시 GAV 사용 -->
<dependency>
    <groupId>org.springframework.boot</groupId>     <!-- G -->
    <artifactId>spring-boot-starter-web</artifactId> <!-- A -->
    <version>3.2.5</version>                         <!-- V -->
</dependency>
```

### 3.3 Packaging 타입

| 타입 | 설명 | 확장자 |
|------|------|--------|
| `jar` | Java Archive (기본값) | .jar |
| `war` | Web Application Archive | .war |
| `pom` | 부모 POM (모듈 없음) | .pom |
| `ear` | Enterprise Archive | .ear |

---

## 4. 소스 코드 작성

### 4.1 메인 클래스 수정

**src/main/java/com/example/App.java**
```java
package com.example;

public class App {
    public static void main(String[] args) {
        System.out.println("Hello, Maven!");

        App app = new App();
        System.out.println("3 + 5 = " + app.add(3, 5));
    }

    public int add(int a, int b) {
        return a + b;
    }
}
```

### 4.2 테스트 클래스 수정

**src/test/java/com/example/AppTest.java**
```java
package com.example;

import static org.junit.Assert.*;
import org.junit.Test;

public class AppTest {

    @Test
    public void testAdd() {
        App app = new App();
        assertEquals(8, app.add(3, 5));
        assertEquals(0, app.add(-1, 1));
    }
}
```

---

## 5. 기본 Maven 명령어

### 5.1 빌드 명령어

```bash
# 프로젝트 디렉토리로 이동
cd my-app

# 컴파일
mvn compile

# 테스트
mvn test

# 패키징 (JAR 생성)
mvn package

# 로컬 저장소에 설치
mvn install

# 빌드 산출물 삭제
mvn clean

# 클린 후 패키징 (자주 사용)
mvn clean package
```

### 5.2 명령어 흐름

```
┌─────────────────────────────────────────────────────────────────┐
│                     Maven 빌드 흐름                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   mvn clean                                                     │
│       │                                                         │
│       ▼                                                         │
│   target/ 디렉토리 삭제                                         │
│                                                                 │
│   mvn compile                                                   │
│       │                                                         │
│       ▼                                                         │
│   src/main/java → target/classes                               │
│                                                                 │
│   mvn test                                                      │
│       │                                                         │
│       ▼                                                         │
│   src/test/java → target/test-classes → 테스트 실행            │
│                                                                 │
│   mvn package                                                   │
│       │                                                         │
│       ▼                                                         │
│   target/my-app-1.0-SNAPSHOT.jar                               │
│                                                                 │
│   mvn install                                                   │
│       │                                                         │
│       ▼                                                         │
│   ~/.m2/repository/com/example/my-app/1.0-SNAPSHOT/            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 5.3 빌드 실행 예시

```bash
# 패키지 빌드
$ mvn clean package

[INFO] Scanning for projects...
[INFO]
[INFO] -----------------------< com.example:my-app >-----------------------
[INFO] Building my-app 1.0-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO]
[INFO] --- maven-clean-plugin:3.2.0:clean (default-clean) @ my-app ---
[INFO] Deleting /path/to/my-app/target
[INFO]
[INFO] --- maven-resources-plugin:3.3.1:resources (default-resources) @ my-app ---
[INFO] Copying 0 resource
[INFO]
[INFO] --- maven-compiler-plugin:3.11.0:compile (default-compile) @ my-app ---
[INFO] Compiling 1 source file to /path/to/my-app/target/classes
[INFO]
[INFO] --- maven-resources-plugin:3.3.1:testResources (default-testResources) @ my-app ---
[INFO] Copying 0 resource
[INFO]
[INFO] --- maven-compiler-plugin:3.11.0:testCompile (default-testCompile) @ my-app ---
[INFO] Compiling 1 source file to /path/to/my-app/target/test-classes
[INFO]
[INFO] --- maven-surefire-plugin:3.1.2:test (default-test) @ my-app ---
[INFO]
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running com.example.AppTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
[INFO]
[INFO] --- maven-jar-plugin:3.3.0:jar (default-jar) @ my-app ---
[INFO] Building jar: /path/to/my-app/target/my-app-1.0-SNAPSHOT.jar
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
```

---

## 6. 애플리케이션 실행

### 6.1 JAR 파일 실행

```bash
# 패키지 빌드
mvn clean package

# JAR 실행
java -cp target/my-app-1.0-SNAPSHOT.jar com.example.App

# 출력
Hello, Maven!
3 + 5 = 8
```

### 6.2 실행 가능한 JAR 만들기

pom.xml에 플러그인 설정 추가:

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-jar-plugin</artifactId>
            <version>3.3.0</version>
            <configuration>
                <archive>
                    <manifest>
                        <mainClass>com.example.App</mainClass>
                    </manifest>
                </archive>
            </configuration>
        </plugin>
    </plugins>
</build>
```

이제 간단하게 실행 가능:

```bash
mvn clean package
java -jar target/my-app-1.0-SNAPSHOT.jar
```

### 6.3 exec-maven-plugin으로 실행

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.codehaus.mojo</groupId>
            <artifactId>exec-maven-plugin</artifactId>
            <version>3.1.1</version>
            <configuration>
                <mainClass>com.example.App</mainClass>
            </configuration>
        </plugin>
    </plugins>
</build>
```

```bash
# Maven으로 직접 실행
mvn exec:java
```

---

## 7. 프로젝트 정보 확인

### 7.1 유용한 정보 명령어

```bash
# 유효 POM 확인 (상속 포함된 전체 POM)
mvn help:effective-pom

# 유효 설정 확인
mvn help:effective-settings

# 프로젝트 정보 요약
mvn help:describe -Dplugin=compiler

# 의존성 트리
mvn dependency:tree

# 사용하지 않는 의존성 분석
mvn dependency:analyze
```

### 7.2 의존성 트리 예시

```bash
$ mvn dependency:tree

[INFO] com.example:my-app:jar:1.0-SNAPSHOT
[INFO] \- junit:junit:jar:4.13.2:test
[INFO]    \- org.hamcrest:hamcrest-core:jar:1.3:test
```

---

## 8. 완성된 pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>my-app</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <name>my-app</name>
    <description>My First Maven Project</description>

    <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
        <junit.version>4.13.2</junit.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>${junit.version}</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-jar-plugin</artifactId>
                <version>3.3.0</version>
                <configuration>
                    <archive>
                        <manifest>
                            <mainClass>com.example.App</mainClass>
                        </manifest>
                    </archive>
                </configuration>
            </plugin>
            <plugin>
                <groupId>org.codehaus.mojo</groupId>
                <artifactId>exec-maven-plugin</artifactId>
                <version>3.1.1</version>
                <configuration>
                    <mainClass>com.example.App</mainClass>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

---

## 정리

### 핵심 포인트

1. **Maven Archetype**
   - 프로젝트 템플릿 시스템
   - `mvn archetype:generate`로 생성
   - 다양한 프로젝트 유형 지원

2. **pom.xml**
   - Project Object Model
   - GAV 좌표로 프로젝트 식별
   - 의존성, 빌드 설정 정의

3. **기본 명령어**
   - `mvn compile` - 컴파일
   - `mvn test` - 테스트
   - `mvn package` - 패키징
   - `mvn clean` - 정리

### 다음 단계

다음 챕터에서는 Maven 빌드 라이프사이클을 상세히 학습합니다.

---

## 연습 문제

1. `mvn archetype:generate` 명령으로 새 프로젝트를 생성하고 빌드해보세요.

2. GAV 좌표에서 각 요소의 역할을 설명하세요.

3. `mvn test`와 `mvn package`의 차이점은 무엇인가요?

4. 생성된 JAR 파일의 위치와 이름 규칙을 설명하세요.

---

## 참고 자료

- [Maven in 5 Minutes](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html)
- [Archetype 사용법](https://maven.apache.org/archetype/maven-archetype-plugin/usage.html)
- [POM Reference](https://maven.apache.org/pom.html)

---

이전: [Chapter 02: Installation & Setup](02-installation-and-setup.md) | 다음: [Chapter 04: Build Lifecycle](04-build-lifecycle.md)
