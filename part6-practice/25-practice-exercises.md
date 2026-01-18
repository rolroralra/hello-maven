# Chapter 25: Practice Exercises

> 연습 문제 모음

## 학습 목표

- 전체 학습 내용을 복습하고 확인한다
- 실제 시나리오 기반 문제를 해결한다
- Maven 활용 능력을 종합적으로 점검한다

## 사전 요구사항

- Chapter 24 완료
- 전체 학습 과정 이해

---

## 1. 기초 개념 (Part 1-2)

### 연습 1.1: Maven 기본

**문제**: 다음 빈칸을 채우세요.

1. Maven의 핵심 설정 파일은 `_______` 입니다.
2. Maven 좌표는 `_______`, `_______`, `_______` 세 가지로 구성됩니다.
3. 기본 빌드 생명주기의 주요 페이즈는 `validate → _______ → _______ → _______ → install → deploy` 입니다.
4. 로컬 저장소의 기본 위치는 `_______` 입니다.

**정답**:
```
1. pom.xml
2. groupId, artifactId, version
3. compile → test → package
4. ~/.m2/repository
```

### 연습 1.2: 의존성 스코프

**문제**: 각 의존성에 적절한 스코프를 지정하세요.

```xml
<dependencies>
    <!-- 1. 런타임에만 필요한 로깅 구현체 -->
    <dependency>
        <groupId>ch.qos.logback</groupId>
        <artifactId>logback-classic</artifactId>
        <version>1.4.14</version>
        <scope>_______</scope>
    </dependency>

    <!-- 2. 테스트 코드에서만 사용하는 JUnit -->
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>5.10.0</version>
        <scope>_______</scope>
    </dependency>

    <!-- 3. 컴파일 시에만 필요한 Lombok -->
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <version>1.18.30</version>
        <scope>_______</scope>
    </dependency>

    <!-- 4. 서블릿 컨테이너가 제공하는 API -->
    <dependency>
        <groupId>javax.servlet</groupId>
        <artifactId>javax.servlet-api</artifactId>
        <version>4.0.1</version>
        <scope>_______</scope>
    </dependency>
</dependencies>
```

**정답**:
```xml
1. runtime
2. test
3. provided
4. provided
```

### 연습 1.3: 빌드 명령

**문제**: 상황에 맞는 Maven 명령어를 작성하세요.

| 상황 | 명령어 |
|------|--------|
| 프로젝트 컴파일만 수행 | |
| 테스트 없이 JAR 패키징 | |
| 로컬 저장소에 설치 | |
| 전체 클린 빌드 | |
| 특정 테스트만 실행 | |

**정답**:
```bash
mvn compile
mvn package -DskipTests
mvn install
mvn clean install
mvn test -Dtest=UserServiceTest
```

---

## 2. POM 설정 (Part 3)

### 연습 2.1: 속성 활용

**문제**: 다음 POM의 중복을 속성으로 제거하세요.

```xml
<!-- Before -->
<dependencies>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-core</artifactId>
        <version>6.1.0</version>
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-context</artifactId>
        <version>6.1.0</version>
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-web</artifactId>
        <version>6.1.0</version>
    </dependency>
</dependencies>
```

**정답**:
```xml
<properties>
    <spring.version>6.1.0</spring.version>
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
        <groupId>org.springframework</groupId>
        <artifactId>spring-web</artifactId>
        <version>${spring.version}</version>
    </dependency>
</dependencies>
```

### 연습 2.2: 프로파일 설정

**문제**: 개발/운영 환경별 DB 설정이 다른 프로파일을 작성하세요.

요구사항:
- 개발: H2 인메모리 DB, 디버그 로깅
- 운영: PostgreSQL, INFO 로깅
- 개발 프로파일이 기본

**정답**:
```xml
<profiles>
    <profile>
        <id>dev</id>
        <activation>
            <activeByDefault>true</activeByDefault>
        </activation>
        <properties>
            <db.driver>org.h2.Driver</db.driver>
            <db.url>jdbc:h2:mem:devdb</db.url>
            <log.level>DEBUG</log.level>
        </properties>
        <dependencies>
            <dependency>
                <groupId>com.h2database</groupId>
                <artifactId>h2</artifactId>
                <version>2.2.224</version>
            </dependency>
        </dependencies>
    </profile>

    <profile>
        <id>prod</id>
        <properties>
            <db.driver>org.postgresql.Driver</db.driver>
            <db.url>jdbc:postgresql://prod-db:5432/app</db.url>
            <log.level>INFO</log.level>
        </properties>
        <dependencies>
            <dependency>
                <groupId>org.postgresql</groupId>
                <artifactId>postgresql</artifactId>
                <version>42.7.1</version>
            </dependency>
        </dependencies>
    </profile>
</profiles>
```

### 연습 2.3: 리소스 필터링

**문제**: `application.properties`에서 POM 속성을 사용하도록 설정하세요.

```properties
# application.properties
app.name=@project.name@
app.version=@project.version@
db.url=@db.url@
```

**정답**:
```xml
<build>
    <resources>
        <resource>
            <directory>src/main/resources</directory>
            <filtering>true</filtering>
        </resource>
    </resources>
</build>
```

---

## 3. 멀티 모듈 (Part 4)

### 연습 3.1: 모듈 구조 설계

**문제**: 다음 요구사항에 맞는 멀티 모듈 구조를 설계하세요.

요구사항:
- 이커머스 플랫폼
- 공통 DTO와 유틸리티
- 상품 관리 서비스
- 주문 관리 서비스
- 사용자 API 게이트웨이

**정답**:
```
ecommerce-platform/
├── pom.xml                    # 부모 POM (aggregator)
├── ecommerce-common/          # 공통 모듈
│   └── pom.xml
├── ecommerce-product/         # 상품 도메인
│   └── pom.xml
├── ecommerce-order/           # 주문 도메인
│   └── pom.xml
└── ecommerce-gateway/         # API 게이트웨이
    └── pom.xml

의존성 관계:
gateway → product, order
product → common
order → common, product (주문 시 상품 정보 필요)
```

### 연습 3.2: Parent POM 작성

**문제**: 위 구조의 부모 POM을 작성하세요.

**정답**:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example.ecommerce</groupId>
    <artifactId>ecommerce-platform</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <modules>
        <module>ecommerce-common</module>
        <module>ecommerce-product</module>
        <module>ecommerce-order</module>
        <module>ecommerce-gateway</module>
    </modules>

    <properties>
        <java.version>21</java.version>
        <maven.compiler.source>${java.version}</maven.compiler.source>
        <maven.compiler.target>${java.version}</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <spring-boot.version>3.2.0</spring-boot.version>
    </properties>

    <dependencyManagement>
        <dependencies>
            <!-- 내부 모듈 -->
            <dependency>
                <groupId>com.example.ecommerce</groupId>
                <artifactId>ecommerce-common</artifactId>
                <version>${project.version}</version>
            </dependency>
            <dependency>
                <groupId>com.example.ecommerce</groupId>
                <artifactId>ecommerce-product</artifactId>
                <version>${project.version}</version>
            </dependency>
            <dependency>
                <groupId>com.example.ecommerce</groupId>
                <artifactId>ecommerce-order</artifactId>
                <version>${project.version}</version>
            </dependency>

            <!-- Spring Boot BOM -->
            <dependency>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-dependencies</artifactId>
                <version>${spring-boot.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>
</project>
```

### 연습 3.3: 순환 의존성 해결

**문제**: 다음과 같은 순환 의존성을 해결하세요.

```
order → product (상품 가격 조회)
product → order (상품별 주문 통계)
```

**정답**:
```
해결 방법 1: 공통 인터페이스 추출

ecommerce-common/
├── ProductPriceProvider.java   (interface)
└── OrderStatisticsProvider.java (interface)

product → common (인터페이스 구현)
order → common (인터페이스 구현)

해결 방법 2: 이벤트 기반 분리

order: 주문 생성 시 이벤트 발행
product: 이벤트 구독하여 통계 업데이트
→ 직접 의존성 제거, 이벤트로 통신
```

---

## 4. 고급 주제 (Part 5)

### 연습 4.1: 빌드 최적화

**문제**: 다음 빌드 시나리오에 적절한 명령어를 작성하세요.

| 시나리오 | 명령어 |
|---------|--------|
| 4코어 CPU에서 병렬 빌드 | |
| api 모듈과 의존 모듈만 빌드 | |
| 실패한 web 모듈부터 이어서 빌드 | |
| 오프라인 빠른 빌드 | |

**정답**:
```bash
mvn clean install -T 1C           # 또는 -T 4
mvn install -pl api -am
mvn install -rf :web
mvn package -o -DskipTests -T 1C
```

### 연습 4.2: CI/CD 파이프라인

**문제**: GitHub Actions 워크플로우를 작성하세요.

요구사항:
- main 브랜치 푸시 시 실행
- JDK 21 사용
- Maven 캐시 활용
- 테스트 및 빌드 수행

**정답**:
```yaml
name: Maven CI

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'
          cache: 'maven'

      - name: Build and Test
        run: ./mvnw -B verify

      - name: Upload Test Results
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: test-results
          path: '**/target/surefire-reports/'
```

### 연습 4.3: Maven Wrapper

**문제**: Maven Wrapper에 대해 답하세요.

1. Wrapper 생성 명령어는?
2. 생성되는 파일 목록은?
3. Git에 커밋해야 하는 파일은?
4. CI에서 Wrapper 사용의 장점은?

**정답**:
```
1. mvn wrapper:wrapper -Dmaven=3.9.6

2. 생성 파일:
   - .mvn/wrapper/maven-wrapper.jar
   - .mvn/wrapper/maven-wrapper.properties
   - mvnw (Unix)
   - mvnw.cmd (Windows)

3. 모든 Wrapper 파일을 커밋해야 함:
   git add .mvn/wrapper/ mvnw mvnw.cmd

4. CI 장점:
   - Maven 사전 설치 불필요
   - 모든 환경에서 동일 버전 보장
   - 버전 관리가 프로젝트와 함께됨
   - 설정 단순화
```

---

## 5. 종합 실습 문제

### 종합 5.1: 프로젝트 마이그레이션

**시나리오**: 단일 모듈 Spring Boot 프로젝트를 멀티 모듈로 리팩토링하세요.

기존 구조:
```
myapp/
├── src/main/java/
│   ├── domain/
│   ├── repository/
│   ├── service/
│   └── controller/
└── pom.xml
```

**요구사항**:
- 도메인/리포지토리를 core 모듈로
- 서비스를 service 모듈로
- 컨트롤러를 api 모듈로
- 공통 설정을 공유

**정답 구조**:
```
myapp/
├── pom.xml                    # Parent POM
├── myapp-core/
│   ├── src/main/java/
│   │   ├── domain/
│   │   └── repository/
│   └── pom.xml
├── myapp-service/
│   ├── src/main/java/
│   │   └── service/
│   └── pom.xml
└── myapp-api/
    ├── src/main/java/
    │   └── controller/
    └── pom.xml

의존성:
api → service → core
```

**Parent POM**:
```xml
<project>
    <groupId>com.example</groupId>
    <artifactId>myapp</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <modules>
        <module>myapp-core</module>
        <module>myapp-service</module>
        <module>myapp-api</module>
    </modules>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.0</version>
    </parent>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>myapp-core</artifactId>
                <version>${project.version}</version>
            </dependency>
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>myapp-service</artifactId>
                <version>${project.version}</version>
            </dependency>
        </dependencies>
    </dependencyManagement>
</project>
```

### 종합 5.2: 품질 관리 설정

**문제**: 다음 품질 도구를 설정하세요.

요구사항:
- 코드 커버리지 80% 이상
- 정적 분석 (버그 검출)
- 의존성 버전 통일 강제

**정답**:
```xml
<build>
    <plugins>
        <!-- JaCoCo: 코드 커버리지 -->
        <plugin>
            <groupId>org.jacoco</groupId>
            <artifactId>jacoco-maven-plugin</artifactId>
            <version>0.8.11</version>
            <executions>
                <execution>
                    <goals>
                        <goal>prepare-agent</goal>
                    </goals>
                </execution>
                <execution>
                    <id>report</id>
                    <phase>test</phase>
                    <goals>
                        <goal>report</goal>
                    </goals>
                </execution>
                <execution>
                    <id>check</id>
                    <goals>
                        <goal>check</goal>
                    </goals>
                    <configuration>
                        <rules>
                            <rule>
                                <element>BUNDLE</element>
                                <limits>
                                    <limit>
                                        <counter>LINE</counter>
                                        <value>COVEREDRATIO</value>
                                        <minimum>0.80</minimum>
                                    </limit>
                                </limits>
                            </rule>
                        </rules>
                    </configuration>
                </execution>
            </executions>
        </plugin>

        <!-- SpotBugs: 정적 분석 -->
        <plugin>
            <groupId>com.github.spotbugs</groupId>
            <artifactId>spotbugs-maven-plugin</artifactId>
            <version>4.8.2.0</version>
            <executions>
                <execution>
                    <phase>verify</phase>
                    <goals>
                        <goal>check</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>

        <!-- Enforcer: 규칙 강제 -->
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
                                <version>[21,)</version>
                            </requireJavaVersion>
                        </rules>
                    </configuration>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

### 종합 5.3: 배포 자동화

**문제**: GitHub Actions에서 Docker 이미지를 빌드하고 푸시하는 워크플로우를 작성하세요.

요구사항:
- 태그 푸시 시 실행 (v*.*.*)
- Jib으로 이미지 빌드
- Docker Hub에 푸시

**정답**:
```yaml
name: Release

on:
  push:
    tags:
      - 'v*.*.*'

jobs:
  release:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'
          cache: 'maven'

      - name: Extract version
        id: version
        run: echo "VERSION=${GITHUB_REF#refs/tags/v}" >> $GITHUB_OUTPUT

      - name: Build and Push Docker Image
        run: |
          ./mvnw -B compile jib:build \
            -Djib.to.image=docker.io/${{ secrets.DOCKER_USERNAME }}/myapp:${{ steps.version.outputs.VERSION }} \
            -Djib.to.auth.username=${{ secrets.DOCKER_USERNAME }} \
            -Djib.to.auth.password=${{ secrets.DOCKER_PASSWORD }}
```

---

## 6. 트러블슈팅 문제

### 문제 6.1: 의존성 충돌

**상황**: 빌드 시 다음 오류 발생
```
[ERROR] ... NoSuchMethodError: com.google.common.collect.ImmutableMap.of(...)
```

**원인 분석 방법**:
```bash
mvn dependency:tree -Dincludes=com.google.guava
```

**해결책**:
```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.google.guava</groupId>
            <artifactId>guava</artifactId>
            <version>32.1.3-jre</version>
        </dependency>
    </dependencies>
</dependencyManagement>
```

### 문제 6.2: 테스트 실패

**상황**: 로컬에서 성공, CI에서 실패

**가능한 원인**:
1. 환경 차이 (OS, 타임존)
2. 테스트 순서 의존성
3. 리소스 경로 문제

**진단 방법**:
```bash
# 테스트 순서 무작위화
mvn test -Dsurefire.runOrder=random

# 상세 로그
mvn test -X

# 특정 테스트 격리 실행
mvn test -Dtest=FailingTest
```

### 문제 6.3: 메모리 부족

**상황**: `OutOfMemoryError` during build

**해결책**:
```bash
# 환경 변수 설정
export MAVEN_OPTS="-Xmx2g -XX:+UseG1GC"

# 또는 .mvn/jvm.config
-Xmx2g
-XX:+UseG1GC
```

---

## 정리

### 학습 완료 체크리스트

| 항목 | 완료 |
|------|------|
| Maven 기본 개념 이해 | ☐ |
| POM 구조와 설정 | ☐ |
| 의존성 관리 | ☐ |
| 빌드 생명주기 | ☐ |
| 플러그인 설정 | ☐ |
| 프로파일 활용 | ☐ |
| 멀티 모듈 프로젝트 | ☐ |
| Parent POM / BOM | ☐ |
| 빌드 최적화 | ☐ |
| CI/CD 통합 | ☐ |
| Maven Wrapper | ☐ |

### Part 6 완료

모든 실습과 연습 문제를 완료했습니다. 부록에서 참고 자료를 확인하세요.

---

## 참고 자료

- [Maven Documentation](https://maven.apache.org/guides/)
- [Maven in 5 Minutes](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html)
- [Maven by Example](https://books.sonatype.com/mvnex-book/reference/)

---

이전: [Chapter 24: Hands-On Practice](24-practice-hands-on.md) | 다음: [Appendix A: CLI Reference](../appendix/A-cli-reference.md)
