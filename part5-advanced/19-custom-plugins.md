# Chapter 19: Custom Plugins

> Maven 플러그인 개발

## 학습 목표

- Maven 플러그인 구조를 이해한다
- 간단한 커스텀 플러그인을 작성할 수 있다
- Mojo 개발 방법을 익힌다
- 플러그인을 빌드하고 사용할 수 있다

## 사전 요구사항

- Part 4 완료
- Maven 플러그인 사용 경험
- Java 기본 지식

---

## 1. Maven 플러그인 구조

### 1.1 플러그인과 Mojo

```
┌─────────────────────────────────────────────────────────────────┐
│                   Maven 플러그인 구조                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌──────────────────────────────────────────────────────────┐ │
│   │                     Plugin                               │ │
│   │                (maven-xxx-plugin)                        │ │
│   ├──────────────────────────────────────────────────────────┤ │
│   │                                                          │ │
│   │   ┌──────────┐  ┌──────────┐  ┌──────────┐             │ │
│   │   │  Mojo 1  │  │  Mojo 2  │  │  Mojo 3  │             │ │
│   │   │ (goal-a) │  │ (goal-b) │  │ (goal-c) │             │ │
│   │   └──────────┘  └──────────┘  └──────────┘             │ │
│   │                                                          │ │
│   │   Plugin = Mojo 집합                                     │ │
│   │   Mojo = Maven plain Old Java Object                    │ │
│   │        = 단일 Goal 실행 단위                             │ │
│   │                                                          │ │
│   └──────────────────────────────────────────────────────────┘ │
│                                                                 │
│   예: maven-compiler-plugin                                    │
│       ├── compile (Mojo)                                       │
│       └── testCompile (Mojo)                                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 플러그인 명명 규칙

| 유형 | 패턴 | 예시 |
|------|------|------|
| Apache 공식 | `maven-xxx-plugin` | maven-compiler-plugin |
| 서드파티 | `xxx-maven-plugin` | spring-boot-maven-plugin |
| 커스텀 | `xxx-maven-plugin` | my-maven-plugin |

---

## 2. 플러그인 프로젝트 생성

### 2.1 프로젝트 구조

```
my-maven-plugin/
├── pom.xml
└── src/
    └── main/
        └── java/
            └── com/
                └── example/
                    └── plugin/
                        └── GreetMojo.java
```

### 2.2 pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>greet-maven-plugin</artifactId>
    <version>1.0.0</version>
    <packaging>maven-plugin</packaging>  <!-- 필수: maven-plugin -->

    <name>Greet Maven Plugin</name>
    <description>A simple greeting plugin</description>

    <properties>
        <java.version>21</java.version>
        <maven.version>3.9.6</maven.version>
        <maven-plugin-api.version>3.9.6</maven-plugin-api.version>
        <maven-plugin-annotations.version>3.11.0</maven-plugin-annotations.version>
    </properties>

    <dependencies>
        <!-- Maven Plugin API -->
        <dependency>
            <groupId>org.apache.maven</groupId>
            <artifactId>maven-plugin-api</artifactId>
            <version>${maven-plugin-api.version}</version>
            <scope>provided</scope>
        </dependency>

        <!-- Plugin Annotations -->
        <dependency>
            <groupId>org.apache.maven.plugin-tools</groupId>
            <artifactId>maven-plugin-annotations</artifactId>
            <version>${maven-plugin-annotations.version}</version>
            <scope>provided</scope>
        </dependency>

        <!-- Maven Core (프로젝트 정보 접근용) -->
        <dependency>
            <groupId>org.apache.maven</groupId>
            <artifactId>maven-core</artifactId>
            <version>${maven.version}</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <!-- 컴파일러 설정 -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.12.1</version>
                <configuration>
                    <release>${java.version}</release>
                </configuration>
            </plugin>

            <!-- 플러그인 디스크립터 생성 -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-plugin-plugin</artifactId>
                <version>3.11.0</version>
                <executions>
                    <execution>
                        <id>default-descriptor</id>
                        <phase>process-classes</phase>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```

---

## 3. Mojo 작성

### 3.1 기본 Mojo

```java
package com.example.plugin;

import org.apache.maven.plugin.AbstractMojo;
import org.apache.maven.plugin.MojoExecutionException;
import org.apache.maven.plugins.annotations.Mojo;
import org.apache.maven.plugins.annotations.Parameter;

/**
 * 인사말을 출력하는 Mojo
 */
@Mojo(name = "greet")  // goal 이름
public class GreetMojo extends AbstractMojo {

    /**
     * 인사할 이름
     */
    @Parameter(property = "greet.name", defaultValue = "World")
    private String name;

    /**
     * 인사말 메시지
     */
    @Parameter(property = "greet.message", defaultValue = "Hello")
    private String message;

    @Override
    public void execute() throws MojoExecutionException {
        getLog().info(message + ", " + name + "!");
    }
}
```

### 3.2 어노테이션 설명

| 어노테이션 | 용도 |
|-----------|------|
| `@Mojo` | Mojo 클래스 지정, goal 이름 정의 |
| `@Parameter` | 설정 파라미터 정의 |
| `@Component` | Maven 컴포넌트 주입 |
| `@Execute` | 다른 goal 먼저 실행 |

### 3.3 @Parameter 속성

| 속성 | 설명 | 예시 |
|------|------|------|
| `property` | 시스템 속성으로 설정 가능 | `-Dgreet.name=John` |
| `defaultValue` | 기본값 | `"World"` |
| `required` | 필수 여부 | `true` |
| `readonly` | 읽기 전용 | `true` |
| `alias` | 대체 이름 | `"user"` |

---

## 4. 고급 Mojo

### 4.1 프로젝트 정보 접근

```java
package com.example.plugin;

import org.apache.maven.plugin.AbstractMojo;
import org.apache.maven.plugin.MojoExecutionException;
import org.apache.maven.plugins.annotations.Mojo;
import org.apache.maven.plugins.annotations.Parameter;
import org.apache.maven.project.MavenProject;

import java.io.File;

@Mojo(name = "info")
public class ProjectInfoMojo extends AbstractMojo {

    /**
     * Maven 프로젝트 정보
     */
    @Parameter(defaultValue = "${project}", readonly = true, required = true)
    private MavenProject project;

    /**
     * 빌드 디렉토리
     */
    @Parameter(defaultValue = "${project.build.directory}", readonly = true)
    private File buildDirectory;

    /**
     * 베이스 디렉토리
     */
    @Parameter(defaultValue = "${basedir}", readonly = true)
    private File baseDir;

    @Override
    public void execute() throws MojoExecutionException {
        getLog().info("=== Project Information ===");
        getLog().info("GroupId: " + project.getGroupId());
        getLog().info("ArtifactId: " + project.getArtifactId());
        getLog().info("Version: " + project.getVersion());
        getLog().info("Packaging: " + project.getPackaging());
        getLog().info("Build Directory: " + buildDirectory.getAbsolutePath());
        getLog().info("Base Directory: " + baseDir.getAbsolutePath());
    }
}
```

### 4.2 파일 처리 Mojo

```java
package com.example.plugin;

import org.apache.maven.plugin.AbstractMojo;
import org.apache.maven.plugin.MojoExecutionException;
import org.apache.maven.plugins.annotations.LifecyclePhase;
import org.apache.maven.plugins.annotations.Mojo;
import org.apache.maven.plugins.annotations.Parameter;

import java.io.File;
import java.io.IOException;
import java.nio.file.Files;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

@Mojo(name = "generate-build-info", defaultPhase = LifecyclePhase.GENERATE_RESOURCES)
public class BuildInfoMojo extends AbstractMojo {

    @Parameter(defaultValue = "${project.build.outputDirectory}", required = true)
    private File outputDirectory;

    @Parameter(property = "buildInfo.fileName", defaultValue = "build-info.txt")
    private String fileName;

    @Parameter(defaultValue = "${project.version}", readonly = true)
    private String version;

    @Override
    public void execute() throws MojoExecutionException {
        try {
            // 출력 디렉토리 생성
            if (!outputDirectory.exists()) {
                outputDirectory.mkdirs();
            }

            // 빌드 정보 파일 생성
            File outputFile = new File(outputDirectory, fileName);
            String content = String.format(
                "Build Time: %s%nVersion: %s%n",
                LocalDateTime.now().format(DateTimeFormatter.ISO_LOCAL_DATE_TIME),
                version
            );

            Files.writeString(outputFile.toPath(), content);
            getLog().info("Generated: " + outputFile.getAbsolutePath());

        } catch (IOException e) {
            throw new MojoExecutionException("Failed to generate build info", e);
        }
    }
}
```

### 4.3 라이프사이클 바인딩

```java
// 특정 페이즈에 자동 바인딩
@Mojo(
    name = "process",
    defaultPhase = LifecyclePhase.PROCESS_RESOURCES,  // 기본 바인딩 페이즈
    requiresDependencyResolution = ResolutionScope.COMPILE  // 의존성 해결 필요
)
public class ProcessMojo extends AbstractMojo {
    // ...
}
```

| defaultPhase | 설명 |
|--------------|------|
| `VALIDATE` | 검증 단계 |
| `COMPILE` | 컴파일 후 |
| `TEST` | 테스트 단계 |
| `PACKAGE` | 패키징 단계 |
| `VERIFY` | 검증 단계 |
| `INSTALL` | 설치 단계 |

---

## 5. 플러그인 빌드 및 설치

### 5.1 빌드

```bash
# 플러그인 빌드
mvn clean install

# 결과 확인
ls target/*.jar
# greet-maven-plugin-1.0.0.jar
```

### 5.2 로컬 저장소 설치

```bash
# 로컬 저장소에 설치
mvn install

# 설치 확인
ls ~/.m2/repository/com/example/greet-maven-plugin/1.0.0/
```

---

## 6. 플러그인 사용

### 6.1 다른 프로젝트에서 사용

```xml
<!-- 사용하는 프로젝트의 pom.xml -->
<build>
    <plugins>
        <plugin>
            <groupId>com.example</groupId>
            <artifactId>greet-maven-plugin</artifactId>
            <version>1.0.0</version>
            <configuration>
                <name>Maven</name>
                <message>Welcome</message>
            </configuration>
            <executions>
                <execution>
                    <phase>validate</phase>
                    <goals>
                        <goal>greet</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

### 6.2 명령줄 실행

```bash
# goal 직접 실행
mvn com.example:greet-maven-plugin:1.0.0:greet

# 파라미터 전달
mvn com.example:greet-maven-plugin:1.0.0:greet -Dgreet.name=John

# 플러그인 접두사 사용 (pluginGroups 설정 필요)
mvn greet:greet -Dgreet.name=John
```

### 6.3 플러그인 접두사 설정

```xml
<!-- settings.xml -->
<pluginGroups>
    <pluginGroup>com.example</pluginGroup>
</pluginGroups>
```

---

## 7. 에러 처리

### 7.1 MojoExecutionException

```java
@Override
public void execute() throws MojoExecutionException {
    try {
        // 작업 수행
        processFiles();
    } catch (IOException e) {
        // 빌드 실패시켜야 하는 에러
        throw new MojoExecutionException("Failed to process files", e);
    }
}
```

### 7.2 MojoFailureException

```java
@Override
public void execute() throws MojoExecutionException, MojoFailureException {
    if (!validateInput()) {
        // 예상된 실패 (테스트 실패 등)
        throw new MojoFailureException("Validation failed");
    }
}
```

### 7.3 로깅

```java
@Override
public void execute() throws MojoExecutionException {
    // 로그 레벨별 출력
    getLog().debug("Debug message");    // -X 옵션 필요
    getLog().info("Info message");      // 기본 출력
    getLog().warn("Warning message");   // 경고
    getLog().error("Error message");    // 에러
}
```

---

## 8. 플러그인 테스트

### 8.1 테스트 의존성 추가

```xml
<dependencies>
    <!-- 테스트 -->
    <dependency>
        <groupId>org.apache.maven.plugin-testing</groupId>
        <artifactId>maven-plugin-testing-harness</artifactId>
        <version>3.3.0</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>5.10.2</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

### 8.2 단위 테스트

```java
package com.example.plugin;

import org.apache.maven.plugin.testing.MojoRule;
import org.junit.Rule;
import org.junit.Test;

import java.io.File;

import static org.junit.Assert.*;

public class GreetMojoTest {

    @Rule
    public MojoRule rule = new MojoRule();

    @Test
    public void testGreetMojo() throws Exception {
        File pom = new File("src/test/resources/test-pom.xml");
        assertNotNull(pom);
        assertTrue(pom.exists());

        GreetMojo mojo = (GreetMojo) rule.lookupMojo("greet", pom);
        assertNotNull(mojo);

        mojo.execute();
    }
}
```

---

## 정리

### 핵심 포인트

1. **플러그인 구조**
   - Plugin = Mojo 집합
   - Mojo = 단일 Goal 실행 단위
   - `@Mojo`, `@Parameter` 어노테이션 활용

2. **개발 순서**
   - pom.xml에 `packaging=maven-plugin`
   - Mojo 클래스 작성
   - `mvn install`로 설치
   - 다른 프로젝트에서 사용

3. **주요 어노테이션**
   - `@Mojo`: goal 정의
   - `@Parameter`: 설정 파라미터
   - `defaultPhase`: 자동 바인딩

### 다음 단계

다음 챕터에서는 빌드 최적화를 학습합니다.

---

## 연습 문제

1. Mojo란 무엇이며, Plugin과의 관계를 설명하세요.

2. `@Parameter`의 property 속성의 용도를 설명하세요.

3. MojoExecutionException과 MojoFailureException의 차이는?

4. 커스텀 플러그인을 만들어 프로젝트의 파일 수를 출력하는 goal을 작성해 보세요.

---

## 참고 자료

- [Plugin Development Guide](https://maven.apache.org/guides/plugin/guide-java-plugin-development.html)
- [Plugin Annotations](https://maven.apache.org/plugin-tools/maven-plugin-annotations/)
- [Mojo API](https://maven.apache.org/developers/mojo-api-specification.html)

---

다음: [Chapter 20: Build Optimization](20-build-optimization.md)
