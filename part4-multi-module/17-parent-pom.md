# Chapter 17: Parent POM

> Parent POM 설계와 활용

## 학습 목표

- Parent POM의 역할을 이해한다
- 효과적인 Parent POM을 설계할 수 있다
- 다양한 Parent POM 패턴을 적용할 수 있다
- 멀티 레벨 상속 구조를 설계할 수 있다

## 사전 요구사항

- Chapter 16 완료
- 모듈 간 의존성 관리 이해

---

## 1. Parent POM 역할

### 1.1 중앙 집중 관리

```
┌─────────────────────────────────────────────────────────────────┐
│                    Parent POM 역할                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌──────────────────────────────────────────────────────────┐ │
│   │                     Parent POM                           │ │
│   ├──────────────────────────────────────────────────────────┤ │
│   │                                                          │ │
│   │  • 버전 관리 (dependencyManagement)                       │ │
│   │  • 플러그인 설정 (pluginManagement)                       │ │
│   │  • 공통 속성 (properties)                                 │ │
│   │  • 저장소 설정 (repositories)                             │ │
│   │  • 배포 설정 (distributionManagement)                     │ │
│   │  • 공통 의존성 (dependencies)                             │ │
│   │                                                          │ │
│   └──────────────────────────────────────────────────────────┘ │
│                            │                                    │
│              ┌─────────────┼─────────────┐                     │
│              │             │             │                      │
│              ▼             ▼             ▼                      │
│   ┌──────────────┐ ┌──────────────┐ ┌──────────────┐          │
│   │    core      │ │     api      │ │     web      │          │
│   │  (상속받음)   │ │  (상속받음)   │ │  (상속받음)   │          │
│   └──────────────┘ └──────────────┘ └──────────────┘          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 상속되는 요소

| 요소 | 상속 여부 | 설명 |
|------|:-------:|------|
| groupId | O | 자식에서 생략 가능 |
| version | O | 자식에서 생략 가능 |
| artifactId | X | 항상 명시 필요 |
| properties | O | 오버라이드 가능 |
| dependencies | O | 자동 추가됨 |
| dependencyManagement | O | 버전만 상속 |
| pluginManagement | O | 설정 상속 |
| build/plugins | O | 부분 상속 |
| repositories | O | 상속됨 |

---

## 2. Parent POM 설계

### 2.1 기본 구조

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>my-parent</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>pom</packaging>  <!-- 필수: pom 패키징 -->

    <name>My Parent POM</name>
    <description>Parent POM for all modules</description>

    <!-- ==================== 속성 ==================== -->
    <properties>
        <!-- 프로젝트 설정 -->
        <java.version>21</java.version>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>

        <!-- 의존성 버전 -->
        <spring-boot.version>3.2.5</spring-boot.version>
        <lombok.version>1.18.32</lombok.version>
        <mapstruct.version>1.5.5.Final</mapstruct.version>

        <!-- 플러그인 버전 -->
        <maven-compiler-plugin.version>3.12.1</maven-compiler-plugin.version>
        <maven-surefire-plugin.version>3.2.5</maven-surefire-plugin.version>
    </properties>

    <!-- ==================== 의존성 관리 ==================== -->
    <dependencyManagement>
        <dependencies>
            <!-- BOM 가져오기 -->
            <dependency>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-dependencies</artifactId>
                <version>${spring-boot.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>

            <!-- 프로젝트 내부 모듈 -->
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>core</artifactId>
                <version>${project.version}</version>
            </dependency>
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>api</artifactId>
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

    <!-- ==================== 공통 의존성 ==================== -->
    <dependencies>
        <!-- 모든 모듈에 공통으로 필요한 의존성 -->
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <scope>provided</scope>
        </dependency>

        <!-- 테스트 의존성 -->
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

    <!-- ==================== 빌드 설정 ==================== -->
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

        <!-- 모든 모듈에 적용할 플러그인 -->
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

### 2.2 자식 POM

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>com.example</groupId>
        <artifactId>my-parent</artifactId>
        <version>1.0.0-SNAPSHOT</version>
    </parent>

    <!-- groupId, version 생략 가능 -->
    <artifactId>my-child</artifactId>

    <dependencies>
        <!-- 버전 생략 - 부모 dependencyManagement에서 관리 -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.mapstruct</groupId>
            <artifactId>mapstruct</artifactId>
        </dependency>
    </dependencies>
</project>
```

---

## 3. Parent POM 패턴

### 3.1 단일 Parent 패턴

```
┌─────────────────────────────────────────────────────────────────┐
│                   단일 Parent 패턴                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                    ┌──────────────┐                            │
│                    │ my-project   │  (Parent + Aggregator)     │
│                    │   pom.xml    │                            │
│                    └──────┬───────┘                            │
│                           │                                     │
│              ┌────────────┼────────────┐                       │
│              │            │            │                        │
│              ▼            ▼            ▼                        │
│         ┌────────┐  ┌────────┐  ┌────────┐                    │
│         │  core  │  │  api   │  │  web   │                    │
│         └────────┘  └────────┘  └────────┘                    │
│                                                                 │
│   장점: 단순함                                                   │
│   단점: Parent가 비대해질 수 있음                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

```xml
<!-- 루트 pom.xml -->
<project>
    <groupId>com.example</groupId>
    <artifactId>my-project</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <!-- 집합: 하위 모듈 -->
    <modules>
        <module>core</module>
        <module>api</module>
        <module>web</module>
    </modules>

    <!-- 상속: 공통 설정 -->
    <properties>...</properties>
    <dependencyManagement>...</dependencyManagement>
    <build>...</build>
</project>
```

### 3.2 분리된 Parent 패턴

```
┌─────────────────────────────────────────────────────────────────┐
│                  분리된 Parent 패턴                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌──────────────────┐       ┌──────────────────┐             │
│   │   my-project     │       │    my-parent     │             │
│   │  (Aggregator)    │       │   (Parent POM)   │             │
│   └────────┬─────────┘       └──────────────────┘             │
│            │                          ▲                        │
│            │ modules                  │ parent                 │
│            │                          │                        │
│   ┌────────┼────────┬────────┐       │                        │
│   ▼        ▼        ▼        ▼       │                        │
│ ┌──────┐┌──────┐┌──────┐┌──────┐     │                        │
│ │parent││ core ││ api  ││ web  │─────┘                        │
│ └──────┘└──────┘└──────┘└──────┘                              │
│                                                                 │
│   장점: 역할 분리, Parent 재사용                                 │
│   단점: 구조 복잡                                                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

```xml
<!-- 루트 pom.xml (Aggregator만) -->
<project>
    <groupId>com.example</groupId>
    <artifactId>my-project</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <modules>
        <module>parent</module>
        <module>core</module>
        <module>api</module>
        <module>web</module>
    </modules>
</project>

<!-- parent/pom.xml (Parent POM) -->
<project>
    <groupId>com.example</groupId>
    <artifactId>my-parent</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <properties>...</properties>
    <dependencyManagement>...</dependencyManagement>
    <build>...</build>
</project>

<!-- core/pom.xml -->
<project>
    <parent>
        <groupId>com.example</groupId>
        <artifactId>my-parent</artifactId>
        <version>1.0.0-SNAPSHOT</version>
        <relativePath>../parent/pom.xml</relativePath>
    </parent>

    <artifactId>core</artifactId>
</project>
```

### 3.3 계층적 Parent 패턴

```
┌─────────────────────────────────────────────────────────────────┐
│                   계층적 Parent 패턴                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                  ┌────────────────┐                            │
│                  │  company-root  │  회사 표준 설정             │
│                  └───────┬────────┘                            │
│                          │                                      │
│            ┌─────────────┼─────────────┐                       │
│            ▼             ▼             ▼                        │
│   ┌───────────────┐ ┌───────────┐ ┌───────────┐               │
│   │ project-parent│ │project-B  │ │project-C  │               │
│   │ (프로젝트 표준)│ │           │ │           │               │
│   └───────┬───────┘ └───────────┘ └───────────┘               │
│           │                                                     │
│     ┌─────┼─────┐                                              │
│     ▼     ▼     ▼                                               │
│  ┌─────┐┌─────┐┌─────┐                                         │
│  │core ││api  ││web  │                                         │
│  └─────┘└─────┘└─────┘                                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

```xml
<!-- company-root (회사 공통) -->
<project>
    <groupId>com.company</groupId>
    <artifactId>company-root</artifactId>
    <version>1.0.0</version>
    <packaging>pom</packaging>

    <properties>
        <java.version>21</java.version>
    </properties>

    <!-- 회사 공통 저장소 -->
    <repositories>
        <repository>
            <id>company-nexus</id>
            <url>https://nexus.company.com/repository/maven-public/</url>
        </repository>
    </repositories>
</project>

<!-- project-parent (프로젝트 표준) -->
<project>
    <parent>
        <groupId>com.company</groupId>
        <artifactId>company-root</artifactId>
        <version>1.0.0</version>
        <relativePath/>  <!-- 로컬이 아닌 저장소에서 찾음 -->
    </parent>

    <groupId>com.company.project</groupId>
    <artifactId>project-parent</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <!-- 프로젝트 특화 설정 -->
    <properties>
        <spring-boot.version>3.2.5</spring-boot.version>
    </properties>
</project>
```

---

## 4. dependencyManagement vs dependencies

### 4.1 차이점

```
┌─────────────────────────────────────────────────────────────────┐
│        dependencyManagement vs dependencies                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   dependencyManagement:                                         │
│   ┌─────────────────────────────────────────┐                  │
│   │ • 버전 정의만 함                         │                  │
│   │ • 실제로 추가되지 않음                    │                  │
│   │ • 자식에서 선언해야 사용                  │                  │
│   │ • 선택적 사용                            │                  │
│   └─────────────────────────────────────────┘                  │
│                                                                 │
│   dependencies:                                                 │
│   ┌─────────────────────────────────────────┐                  │
│   │ • 실제 의존성 추가                        │                  │
│   │ • 모든 자식에 자동 상속                   │                  │
│   │ • 강제 포함                              │                  │
│   │ • 필수 의존성에 사용                      │                  │
│   └─────────────────────────────────────────┘                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2 사용 가이드

```xml
<!-- Parent POM -->
<project>
    <!-- 버전만 관리 - 자식에서 필요한 경우만 사용 -->
    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-starter-web</artifactId>
                <version>${spring-boot.version}</version>
            </dependency>
            <dependency>
                <groupId>mysql</groupId>
                <artifactId>mysql-connector-java</artifactId>
                <version>8.0.33</version>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <!-- 모든 모듈에 필수인 의존성 -->
    <dependencies>
        <!-- 로깅 (모든 모듈 필수) -->
        <dependency>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-api</artifactId>
        </dependency>
        <!-- 테스트 (모든 모듈 필수) -->
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

---

## 5. pluginManagement 활용

### 5.1 플러그인 설정 상속

```xml
<!-- Parent POM -->
<build>
    <pluginManagement>
        <plugins>
            <!-- 컴파일러 설정 -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.12.1</version>
                <configuration>
                    <release>${java.version}</release>
                    <annotationProcessorPaths>
                        <path>
                            <groupId>org.projectlombok</groupId>
                            <artifactId>lombok</artifactId>
                            <version>${lombok.version}</version>
                        </path>
                    </annotationProcessorPaths>
                </configuration>
            </plugin>

            <!-- 테스트 설정 -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.2.5</version>
                <configuration>
                    <argLine>-Xmx1024m</argLine>
                </configuration>
            </plugin>

            <!-- Spring Boot -->
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
                <version>${spring-boot.version}</version>
                <executions>
                    <execution>
                        <goals>
                            <goal>repackage</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </pluginManagement>

    <!-- 모든 모듈에 적용 -->
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
        </plugin>
    </plugins>
</build>
```

### 5.2 자식에서 플러그인 사용

```xml
<!-- 자식 POM -->
<build>
    <plugins>
        <!-- 버전/설정은 부모에서 상속, 선언만 하면 됨 -->
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
    </plugins>
</build>
```

---

## 6. 속성 관리

### 6.1 버전 속성 정의

```xml
<!-- Parent POM -->
<properties>
    <!-- Java/인코딩 -->
    <java.version>21</java.version>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>

    <!-- 프레임워크 -->
    <spring-boot.version>3.2.5</spring-boot.version>
    <spring-cloud.version>2023.0.1</spring-cloud.version>

    <!-- 유틸리티 -->
    <lombok.version>1.18.32</lombok.version>
    <mapstruct.version>1.5.5.Final</mapstruct.version>
    <guava.version>33.1.0-jre</guava.version>

    <!-- 테스트 -->
    <testcontainers.version>1.19.7</testcontainers.version>

    <!-- 플러그인 -->
    <maven-compiler-plugin.version>3.12.1</maven-compiler-plugin.version>
    <maven-surefire-plugin.version>3.2.5</maven-surefire-plugin.version>
</properties>
```

### 6.2 자식에서 오버라이드

```xml
<!-- 자식 POM -->
<properties>
    <!-- 특정 모듈만 다른 Java 버전 필요 시 -->
    <java.version>17</java.version>
</properties>
```

---

## 7. 실습: 완성된 Parent POM

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>my-parent</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <name>My Parent POM</name>

    <modules>
        <module>common</module>
        <module>core</module>
        <module>api</module>
        <module>web</module>
    </modules>

    <properties>
        <!-- 기본 설정 -->
        <java.version>21</java.version>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>

        <!-- 버전 관리 -->
        <spring-boot.version>3.2.5</spring-boot.version>
        <lombok.version>1.18.32</lombok.version>
        <mapstruct.version>1.5.5.Final</mapstruct.version>

        <!-- 플러그인 버전 -->
        <maven-compiler-plugin.version>3.12.1</maven-compiler-plugin.version>
        <maven-surefire-plugin.version>3.2.5</maven-surefire-plugin.version>
        <maven-enforcer-plugin.version>3.4.1</maven-enforcer-plugin.version>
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

            <!-- 프로젝트 모듈 -->
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>common</artifactId>
                <version>${project.version}</version>
            </dependency>
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>core</artifactId>
                <version>${project.version}</version>
            </dependency>
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>api</artifactId>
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

    <dependencies>
        <!-- 공통 의존성 -->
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
    </dependencies>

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

            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-enforcer-plugin</artifactId>
                <version>${maven-enforcer-plugin.version}</version>
                <executions>
                    <execution>
                        <id>enforce</id>
                        <goals>
                            <goal>enforce</goal>
                        </goals>
                        <configuration>
                            <rules>
                                <requireJavaVersion>
                                    <version>[${java.version},)</version>
                                </requireJavaVersion>
                                <requireMavenVersion>
                                    <version>[3.9,)</version>
                                </requireMavenVersion>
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

1. **Parent POM 역할**
   - 버전 중앙 관리
   - 공통 설정 상속
   - 빌드 표준화

2. **패턴 선택**
   - 단일 Parent: 단순한 구조
   - 분리 Parent: 역할 분리 필요 시
   - 계층 Parent: 대규모 조직

3. **설정 분리**
   - dependencyManagement: 버전만 관리
   - dependencies: 필수 공통 의존성
   - pluginManagement: 플러그인 설정 템플릿

### 다음 단계

다음 챕터에서는 BOM 활용법을 학습합니다.

---

## 연습 문제

1. Parent POM의 packaging이 pom이어야 하는 이유는?

2. dependencyManagement와 dependencies의 차이를 설명하세요.

3. 계층적 Parent 패턴이 적합한 상황을 설명하세요.

4. pluginManagement의 설정이 자식에게 적용되려면 어떻게 해야 하나요?

---

## 참고 자료

- [POM Reference](https://maven.apache.org/pom.html)
- [Inheritance](https://maven.apache.org/pom.html#Inheritance)
- [Plugin Management](https://maven.apache.org/pom.html#Plugin_Management)

---

이전: [Chapter 16: Module Dependencies](16-module-dependencies.md) | 다음: [Chapter 18: BOM Usage](18-bom.md)
