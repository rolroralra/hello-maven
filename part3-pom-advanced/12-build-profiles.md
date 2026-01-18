# Chapter 12: Build Profiles

> 빌드 프로파일 활용

## 학습 목표

- 프로파일의 개념과 용도를 이해한다
- 프로파일을 정의하고 활성화할 수 있다
- 환경별 빌드 설정을 구성할 수 있다
- 프로파일 활성화 조건을 설정할 수 있다

## 사전 요구사항

- Chapter 11 완료
- 속성과 리소스 필터링 이해

---

## 1. 프로파일 개요

### 1.1 프로파일이란?

**프로파일(Profile)**은 빌드 설정의 대안적 집합입니다. 환경별로 다른 설정을 적용할 수 있습니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                     빌드 프로파일                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   mvn package                                                   │
│       │                                                         │
│       ├── -Pdev   → 개발 환경 설정                              │
│       │             • 로컬 DB                                   │
│       │             • DEBUG 로깅                                │
│       │                                                         │
│       ├── -Ptest  → 테스트 환경 설정                            │
│       │             • 테스트 DB                                  │
│       │             • INFO 로깅                                 │
│       │                                                         │
│       └── -Pprod  → 운영 환경 설정                              │
│                     • 운영 DB                                   │
│                     • WARN 로깅                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 프로파일 사용 사례

| 사용 사례 | 설명 |
|----------|------|
| **환경별 설정** | dev, test, prod 환경 구분 |
| **OS별 설정** | Windows, Linux, macOS |
| **빌드 타입** | debug, release |
| **기능 토글** | 특정 기능 활성화/비활성화 |

---

## 2. 프로파일 정의

### 2.1 pom.xml에서 정의

```xml
<profiles>
    <!-- 개발 환경 -->
    <profile>
        <id>dev</id>
        <properties>
            <env>development</env>
            <db.url>jdbc:mysql://localhost:3306/devdb</db.url>
            <log.level>DEBUG</log.level>
        </properties>
    </profile>

    <!-- 테스트 환경 -->
    <profile>
        <id>test</id>
        <properties>
            <env>test</env>
            <db.url>jdbc:mysql://test-server:3306/testdb</db.url>
            <log.level>INFO</log.level>
        </properties>
    </profile>

    <!-- 운영 환경 -->
    <profile>
        <id>prod</id>
        <properties>
            <env>production</env>
            <db.url>jdbc:mysql://prod-server:3306/proddb</db.url>
            <log.level>WARN</log.level>
        </properties>
    </profile>
</profiles>
```

### 2.2 settings.xml에서 정의

사용자 레벨의 프로파일:

```xml
<!-- ~/.m2/settings.xml -->
<settings>
    <profiles>
        <profile>
            <id>company-nexus</id>
            <repositories>
                <repository>
                    <id>nexus</id>
                    <url>https://nexus.company.com/repository/maven-public/</url>
                </repository>
            </repositories>
        </profile>
    </profiles>

    <activeProfiles>
        <activeProfile>company-nexus</activeProfile>
    </activeProfiles>
</settings>
```

---

## 3. 프로파일 활성화

### 3.1 명령줄 활성화

```bash
# 단일 프로파일
mvn package -Pdev

# 여러 프로파일
mvn package -Pdev,debug

# 프로파일 비활성화
mvn package -P!prod
```

### 3.2 기본 활성화

```xml
<profile>
    <id>dev</id>
    <activation>
        <activeByDefault>true</activeByDefault>
    </activation>
    <properties>
        <env>development</env>
    </properties>
</profile>
```

### 3.3 조건부 활성화

```xml
<profile>
    <id>windows</id>
    <activation>
        <!-- OS에 따른 활성화 -->
        <os>
            <family>Windows</family>
        </os>
    </activation>
</profile>

<profile>
    <id>jdk21</id>
    <activation>
        <!-- JDK 버전에 따른 활성화 -->
        <jdk>21</jdk>
    </activation>
</profile>

<profile>
    <id>ci</id>
    <activation>
        <!-- 속성 존재 여부 -->
        <property>
            <name>ci</name>
        </property>
    </activation>
</profile>

<profile>
    <id>release</id>
    <activation>
        <!-- 속성 값에 따른 활성화 -->
        <property>
            <name>env</name>
            <value>production</value>
        </property>
    </activation>
</profile>

<profile>
    <id>docker</id>
    <activation>
        <!-- 파일 존재 여부 -->
        <file>
            <exists>Dockerfile</exists>
        </file>
    </activation>
</profile>
```

---

## 4. 프로파일 내용

### 4.1 오버라이드 가능 요소

```xml
<profile>
    <id>custom</id>

    <!-- 속성 -->
    <properties>...</properties>

    <!-- 의존성 -->
    <dependencies>...</dependencies>

    <!-- 의존성 관리 -->
    <dependencyManagement>...</dependencyManagement>

    <!-- 빌드 설정 -->
    <build>
        <plugins>...</plugins>
        <resources>...</resources>
    </build>

    <!-- 저장소 -->
    <repositories>...</repositories>
    <pluginRepositories>...</pluginRepositories>

    <!-- 배포 정보 -->
    <distributionManagement>...</distributionManagement>

    <!-- 리포팅 -->
    <reporting>...</reporting>
</profile>
```

### 4.2 환경별 의존성

```xml
<profiles>
    <profile>
        <id>dev</id>
        <dependencies>
            <!-- H2 인메모리 DB (개발용) -->
            <dependency>
                <groupId>com.h2database</groupId>
                <artifactId>h2</artifactId>
                <scope>runtime</scope>
            </dependency>
        </dependencies>
    </profile>

    <profile>
        <id>prod</id>
        <dependencies>
            <!-- MySQL (운영용) -->
            <dependency>
                <groupId>mysql</groupId>
                <artifactId>mysql-connector-java</artifactId>
                <scope>runtime</scope>
            </dependency>
        </dependencies>
    </profile>
</profiles>
```

### 4.3 환경별 플러그인

```xml
<profiles>
    <profile>
        <id>release</id>
        <build>
            <plugins>
                <!-- 릴리스 시에만 JavaDoc 생성 -->
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-javadoc-plugin</artifactId>
                    <executions>
                        <execution>
                            <id>attach-javadocs</id>
                            <goals>
                                <goal>jar</goal>
                            </goals>
                        </execution>
                    </executions>
                </plugin>

                <!-- 소스 JAR 생성 -->
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-source-plugin</artifactId>
                    <executions>
                        <execution>
                            <id>attach-sources</id>
                            <goals>
                                <goal>jar-no-fork</goal>
                            </goals>
                        </execution>
                    </executions>
                </plugin>
            </plugins>
        </build>
    </profile>
</profiles>
```

---

## 5. 리소스 필터링과 프로파일

### 5.1 환경별 리소스

```xml
<profiles>
    <profile>
        <id>dev</id>
        <build>
            <resources>
                <resource>
                    <directory>src/main/resources</directory>
                    <filtering>true</filtering>
                </resource>
                <resource>
                    <directory>src/main/resources-dev</directory>
                    <filtering>true</filtering>
                </resource>
            </resources>
        </build>
        <properties>
            <spring.profiles.active>dev</spring.profiles.active>
        </properties>
    </profile>
</profiles>
```

### 5.2 필터 파일 활용

```xml
<profiles>
    <profile>
        <id>dev</id>
        <build>
            <filters>
                <filter>src/main/filters/dev.properties</filter>
            </filters>
        </build>
    </profile>
    <profile>
        <id>prod</id>
        <build>
            <filters>
                <filter>src/main/filters/prod.properties</filter>
            </filters>
        </build>
    </profile>
</profiles>
```

**src/main/filters/dev.properties**
```properties
db.url=jdbc:mysql://localhost:3306/devdb
db.username=devuser
db.password=devpass
```

**src/main/filters/prod.properties**
```properties
db.url=jdbc:mysql://prod-server:3306/proddb
db.username=produser
db.password=${env.DB_PASSWORD}
```

---

## 6. 프로파일 확인

### 6.1 활성 프로파일 확인

```bash
# 활성 프로파일 목록
mvn help:active-profiles

# 모든 프로파일 목록
mvn help:all-profiles

# 유효 POM에서 확인
mvn help:effective-pom -Pdev
```

### 6.2 프로파일 디버깅

```bash
# 상세 출력으로 프로파일 확인
mvn package -Pdev -X | grep profile
```

---

## 7. 실습: 종합 프로파일 설정

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project>
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>profile-demo</artifactId>
    <version>1.0.0</version>

    <properties>
        <java.version>21</java.version>
        <!-- 기본값 -->
        <spring.profiles.active>dev</spring.profiles.active>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
    </dependencies>

    <profiles>
        <!-- 개발 환경 -->
        <profile>
            <id>dev</id>
            <activation>
                <activeByDefault>true</activeByDefault>
            </activation>
            <properties>
                <spring.profiles.active>dev</spring.profiles.active>
                <log.level>DEBUG</log.level>
            </properties>
            <dependencies>
                <dependency>
                    <groupId>com.h2database</groupId>
                    <artifactId>h2</artifactId>
                    <scope>runtime</scope>
                </dependency>
            </dependencies>
        </profile>

        <!-- 테스트 환경 -->
        <profile>
            <id>test</id>
            <properties>
                <spring.profiles.active>test</spring.profiles.active>
                <log.level>INFO</log.level>
            </properties>
        </profile>

        <!-- 운영 환경 -->
        <profile>
            <id>prod</id>
            <properties>
                <spring.profiles.active>prod</spring.profiles.active>
                <log.level>WARN</log.level>
            </properties>
            <dependencies>
                <dependency>
                    <groupId>mysql</groupId>
                    <artifactId>mysql-connector-java</artifactId>
                    <scope>runtime</scope>
                </dependency>
            </dependencies>
            <build>
                <plugins>
                    <plugin>
                        <groupId>org.apache.maven.plugins</groupId>
                        <artifactId>maven-source-plugin</artifactId>
                        <executions>
                            <execution>
                                <id>attach-sources</id>
                                <goals>
                                    <goal>jar-no-fork</goal>
                                </goals>
                            </execution>
                        </executions>
                    </plugin>
                </plugins>
            </build>
        </profile>

        <!-- CI 환경 -->
        <profile>
            <id>ci</id>
            <activation>
                <property>
                    <name>env.CI</name>
                </property>
            </activation>
            <properties>
                <skipTests>false</skipTests>
            </properties>
        </profile>
    </profiles>

    <build>
        <resources>
            <resource>
                <directory>src/main/resources</directory>
                <filtering>true</filtering>
            </resource>
        </resources>
    </build>
</project>
```

---

## 정리

### 핵심 포인트

1. **프로파일 용도**
   - 환경별 빌드 설정
   - 조건부 의존성/플러그인
   - 리소스 필터링

2. **활성화 방법**
   - 명령줄: `-P프로파일명`
   - 기본 활성화: `activeByDefault`
   - 조건부: OS, JDK, 속성, 파일

3. **Best Practice**
   - 환경별 속성 분리
   - 필터 파일 활용
   - 기본값은 개발 환경

### 다음 단계

다음 챕터에서는 POM 상속과 집합을 학습합니다.

---

## 연습 문제

1. 프로파일을 활성화하는 방법 3가지를 설명하세요.

2. dev 프로파일을 기본으로 활성화하는 설정을 작성하세요.

3. OS가 Windows일 때만 활성화되는 프로파일 설정을 작성하세요.

4. 프로파일과 리소스 필터링을 함께 사용하는 이유는?

---

## 참고 자료

- [Introduction to Build Profiles](https://maven.apache.org/guides/introduction/introduction-to-profiles.html)
- [Profile Activation](https://maven.apache.org/pom.html#Activation)
- [Maven Help Plugin](https://maven.apache.org/plugins/maven-help-plugin/)

---

이전: [Chapter 11: Dependency Management](11-dependency-management.md) | 다음: [Chapter 13: POM Inheritance](13-pom-inheritance.md)
