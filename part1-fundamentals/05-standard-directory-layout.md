# Chapter 05: Standard Directory Layout

> Maven 표준 디렉토리 구조

## 학습 목표

- Maven의 표준 디렉토리 구조를 이해한다
- Convention over Configuration의 실제 적용을 파악한다
- 각 디렉토리의 역할을 이해한다
- 커스텀 디렉토리 설정 방법을 알아본다

## 사전 요구사항

- Chapter 04 완료
- Maven 프로젝트 생성 경험

---

## 1. Convention over Configuration

### 1.1 표준 구조의 의미

Maven은 **표준 디렉토리 구조**를 정의하여 프로젝트 간 일관성을 유지합니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                 Convention over Configuration                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   "규칙을 따르면 설정이 필요 없다"                                │
│                                                                 │
│   ┌─────────────────┐          ┌─────────────────┐            │
│   │  표준 구조 따름  │   vs    │   커스텀 구조    │            │
│   └─────────────────┘          └─────────────────┘            │
│           │                            │                       │
│           ▼                            ▼                       │
│   pom.xml에 설정 불필요         모든 경로를 pom.xml에           │
│   Maven이 알아서 처리           명시적으로 설정해야 함           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 장점

1. **일관성**: 어떤 Maven 프로젝트든 같은 구조
2. **간소화**: 설정 코드 감소
3. **팀 협업**: 새 팀원이 빠르게 적응
4. **IDE 지원**: 자동 인식 및 설정

---

## 2. 표준 디렉토리 구조

### 2.1 기본 구조

```
my-project/
├── pom.xml                          # 프로젝트 설정 파일
├── src/
│   ├── main/                        # 메인 소스
│   │   ├── java/                    # Java 소스 코드
│   │   │   └── com/example/
│   │   │       └── App.java
│   │   ├── resources/               # 리소스 파일
│   │   │   ├── application.properties
│   │   │   └── logback.xml
│   │   ├── filters/                 # 리소스 필터 파일
│   │   └── webapp/                  # 웹 애플리케이션 (WAR)
│   │       ├── WEB-INF/
│   │       │   └── web.xml
│   │       └── index.html
│   └── test/                        # 테스트 소스
│       ├── java/                    # 테스트 Java 소스
│       │   └── com/example/
│       │       └── AppTest.java
│       └── resources/               # 테스트 리소스
│           └── test-data.json
├── target/                          # 빌드 산출물 (자동 생성)
└── .mvn/                            # Maven Wrapper
    └── wrapper/
```

### 2.2 디렉토리 상세 설명

| 디렉토리 | 설명 |
|---------|------|
| `src/main/java` | 애플리케이션 Java 소스 코드 |
| `src/main/resources` | 애플리케이션 리소스 (설정 파일, XML 등) |
| `src/main/filters` | 리소스 필터링에 사용되는 속성 파일 |
| `src/main/webapp` | 웹 애플리케이션 소스 (WAR 패키징 시) |
| `src/test/java` | 테스트 Java 소스 코드 |
| `src/test/resources` | 테스트용 리소스 |
| `src/test/filters` | 테스트 리소스 필터 파일 |
| `target` | 빌드 산출물 디렉토리 |

---

## 3. 소스 디렉토리

### 3.1 src/main/java

메인 소스 코드가 위치하는 디렉토리입니다.

```
src/main/java/
└── com/
    └── example/
        └── myapp/
            ├── Application.java
            ├── controller/
            │   └── UserController.java
            ├── service/
            │   └── UserService.java
            ├── repository/
            │   └── UserRepository.java
            └── model/
                └── User.java
```

패키지 구조는 `groupId`를 따르는 것이 관례입니다:
- groupId: `com.example.myapp`
- 패키지: `com.example.myapp.*`

### 3.2 src/test/java

테스트 소스 코드 디렉토리입니다.

```
src/test/java/
└── com/
    └── example/
        └── myapp/
            ├── ApplicationTest.java
            ├── controller/
            │   └── UserControllerTest.java
            ├── service/
            │   └── UserServiceTest.java
            └── repository/
                └── UserRepositoryTest.java
```

**규칙**: 테스트 클래스는 동일한 패키지에 위치하면 package-private 멤버에 접근 가능합니다.

---

## 4. 리소스 디렉토리

### 4.1 src/main/resources

애플리케이션 리소스가 위치합니다. 빌드 시 `target/classes`로 복사됩니다.

```
src/main/resources/
├── application.properties          # Spring Boot 설정
├── application.yml                 # YAML 설정
├── logback.xml                     # 로깅 설정
├── messages.properties             # 다국어 메시지
├── db/
│   └── migration/                  # Flyway 마이그레이션
│       ├── V1__create_users.sql
│       └── V2__add_email.sql
└── templates/                      # 템플릿 파일
    └── email-template.html
```

### 4.2 src/test/resources

테스트용 리소스입니다. 테스트 실행 시에만 사용됩니다.

```
src/test/resources/
├── application-test.properties     # 테스트용 설정
├── test-data.json                  # 테스트 데이터
└── __files/                        # WireMock 등 목 데이터
    └── response.json
```

### 4.3 리소스 접근

```java
// 클래스패스에서 리소스 로드
InputStream is = getClass().getResourceAsStream("/application.properties");

// Spring에서 리소스 로드
@Value("classpath:messages.properties")
private Resource messagesResource;
```

---

## 5. 빌드 산출물 (target)

### 5.1 target 디렉토리 구조

```
target/
├── classes/                        # 컴파일된 메인 클래스
│   ├── com/example/App.class
│   └── application.properties
├── test-classes/                   # 컴파일된 테스트 클래스
│   └── com/example/AppTest.class
├── surefire-reports/               # 테스트 결과 보고서
│   ├── TEST-com.example.AppTest.xml
│   └── com.example.AppTest.txt
├── maven-status/                   # 증분 빌드 상태
├── maven-archiver/                 # 아카이버 메타데이터
├── my-app-1.0-SNAPSHOT.jar         # 패키지 산출물
└── my-app-1.0-SNAPSHOT.jar.original # shade 플러그인 사용 시
```

### 5.2 target 관리

```bash
# target 삭제
mvn clean

# .gitignore에 추가 (반드시!)
echo "target/" >> .gitignore
```

---

## 6. 웹 애플리케이션 구조

### 6.1 WAR 패키징 구조

```
my-webapp/
├── pom.xml
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/
│   │   │       └── servlet/
│   │   │           └── HelloServlet.java
│   │   ├── resources/
│   │   │   └── application.properties
│   │   └── webapp/                 # 웹 리소스
│   │       ├── WEB-INF/
│   │       │   ├── web.xml         # 배포 디스크립터
│   │       │   └── views/
│   │       │       └── index.jsp
│   │       ├── css/
│   │       │   └── style.css
│   │       ├── js/
│   │       │   └── app.js
│   │       └── index.html
│   └── test/
└── target/
    └── my-webapp-1.0.war           # WAR 산출물
```

### 6.2 WAR 패키징 설정

```xml
<project>
    <packaging>war</packaging>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-war-plugin</artifactId>
                <version>3.4.0</version>
                <configuration>
                    <!-- web.xml이 없는 경우 -->
                    <failOnMissingWebXml>false</failOnMissingWebXml>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

---

## 7. 커스텀 디렉토리 설정

### 7.1 소스 디렉토리 변경

표준 구조를 따르지 않는 경우 명시적으로 설정해야 합니다.

```xml
<build>
    <!-- 메인 소스 디렉토리 -->
    <sourceDirectory>src/java</sourceDirectory>

    <!-- 테스트 소스 디렉토리 -->
    <testSourceDirectory>test/java</testSourceDirectory>

    <!-- 리소스 디렉토리 -->
    <resources>
        <resource>
            <directory>src/resources</directory>
        </resource>
    </resources>

    <!-- 테스트 리소스 디렉토리 -->
    <testResources>
        <testResource>
            <directory>test/resources</directory>
        </testResource>
    </testResources>

    <!-- 빌드 산출물 디렉토리 -->
    <directory>build</directory>
</build>
```

### 7.2 추가 소스 디렉토리

```xml
<plugin>
    <groupId>org.codehaus.mojo</groupId>
    <artifactId>build-helper-maven-plugin</artifactId>
    <version>3.4.0</version>
    <executions>
        <execution>
            <id>add-source</id>
            <phase>generate-sources</phase>
            <goals>
                <goal>add-source</goal>
            </goals>
            <configuration>
                <sources>
                    <source>src/generated/java</source>
                </sources>
            </configuration>
        </execution>
    </executions>
</plugin>
```

---

## 8. 리소스 필터링

### 8.1 필터링이란?

리소스 파일 내의 `${변수}`를 빌드 시점에 실제 값으로 치환합니다.

```properties
# src/main/resources/application.properties
app.name=${project.name}
app.version=${project.version}
build.timestamp=${maven.build.timestamp}
```

### 8.2 필터링 설정

```xml
<build>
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
</build>
```

### 8.3 빌드 후 결과

```properties
# target/classes/application.properties
app.name=my-app
app.version=1.0-SNAPSHOT
build.timestamp=2025-01-18T10:30:00Z
```

---

## 9. 멀티 모듈 프로젝트 구조

### 9.1 표준 멀티 모듈 구조

```
my-project/
├── pom.xml                         # 루트 POM
├── module-core/
│   ├── pom.xml
│   └── src/
│       ├── main/java/
│       └── main/resources/
├── module-api/
│   ├── pom.xml
│   └── src/
│       ├── main/java/
│       └── main/resources/
└── module-web/
    ├── pom.xml
    └── src/
        ├── main/java/
        ├── main/resources/
        └── main/webapp/
```

### 9.2 루트 POM

```xml
<project>
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>my-project</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <modules>
        <module>module-core</module>
        <module>module-api</module>
        <module>module-web</module>
    </modules>
</project>
```

---

## 정리

### 핵심 포인트

1. **표준 디렉토리 구조**
   - `src/main/java`: 메인 소스
   - `src/main/resources`: 메인 리소스
   - `src/test/java`: 테스트 소스
   - `target`: 빌드 산출물

2. **Convention over Configuration**
   - 표준 구조 = 설정 불필요
   - 커스텀 구조 = 명시적 설정 필요

3. **리소스 처리**
   - 빌드 시 target으로 복사
   - 필터링으로 변수 치환 가능

### Part 1 완료

Part 1에서 Maven의 기초를 학습했습니다. 다음 Part에서는 핵심 개념을 더 깊이 학습합니다.

---

## 연습 문제

1. Maven 표준 디렉토리에서 테스트 리소스는 어디에 위치하나요?

2. `src/main/webapp` 디렉토리는 어떤 패키징 타입에서 사용하나요?

3. 리소스 필터링을 활성화하는 설정을 작성하세요.

4. Convention over Configuration의 장점을 3가지 설명하세요.

---

## 참고 자료

- [Standard Directory Layout](https://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html)
- [Resources Plugin](https://maven.apache.org/plugins/maven-resources-plugin/)
- [WAR Plugin](https://maven.apache.org/plugins/maven-war-plugin/)

---

이전: [Chapter 04: Build Lifecycle](04-build-lifecycle.md) | 다음: [Part 2: Core Concepts](../part2-core-concepts/06-pom-basics.md)
