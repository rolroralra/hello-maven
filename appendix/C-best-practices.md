# Appendix C: Best Practices

> Maven 모범 사례

---

## 1. POM 구성

### 1.1 필수 메타데이터

```xml
<project>
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>my-project</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <!-- 프로젝트 정보 (권장) -->
    <name>My Project</name>
    <description>Project description</description>
    <url>https://github.com/example/my-project</url>

    <licenses>
        <license>
            <name>MIT License</name>
            <url>https://opensource.org/licenses/MIT</url>
        </license>
    </licenses>

    <developers>
        <developer>
            <name>Developer Name</name>
            <email>dev@example.com</email>
        </developer>
    </developers>

    <scm>
        <connection>scm:git:git://github.com/example/my-project.git</connection>
        <developerConnection>scm:git:ssh://github.com:example/my-project.git</developerConnection>
        <url>https://github.com/example/my-project</url>
    </scm>
</project>
```

### 1.2 속성 사용

```xml
<!-- 좋은 예: 속성으로 버전 관리 -->
<properties>
    <!-- Java 버전 -->
    <java.version>21</java.version>
    <maven.compiler.release>${java.version}</maven.compiler.release>

    <!-- 인코딩 -->
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>

    <!-- 의존성 버전 -->
    <spring-boot.version>3.2.0</spring-boot.version>
    <junit.version>5.10.0</junit.version>
</properties>

<!-- 나쁜 예: 버전 하드코딩 -->
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-core</artifactId>
    <version>6.1.0</version>  <!-- 직접 버전 기입 피함 -->
</dependency>
```

### 1.3 POM 요소 순서

```xml
<project>
    <!-- 1. 모델 버전 -->
    <modelVersion>4.0.0</modelVersion>

    <!-- 2. 부모 -->
    <parent>...</parent>

    <!-- 3. 좌표 -->
    <groupId>...</groupId>
    <artifactId>...</artifactId>
    <version>...</version>
    <packaging>...</packaging>

    <!-- 4. 프로젝트 정보 -->
    <name>...</name>
    <description>...</description>

    <!-- 5. 모듈 (집계자인 경우) -->
    <modules>...</modules>

    <!-- 6. 속성 -->
    <properties>...</properties>

    <!-- 7. 의존성 관리 -->
    <dependencyManagement>...</dependencyManagement>

    <!-- 8. 의존성 -->
    <dependencies>...</dependencies>

    <!-- 9. 빌드 -->
    <build>...</build>

    <!-- 10. 프로파일 -->
    <profiles>...</profiles>
</project>
```

---

## 2. 의존성 관리

### 2.1 스코프 올바르게 사용

```xml
<!-- 컴파일 + 런타임 (기본) -->
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-context</artifactId>
    <scope>compile</scope>  <!-- 생략 가능 -->
</dependency>

<!-- 테스트만 -->
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <scope>test</scope>
</dependency>

<!-- 컴파일만, 런타임에는 컨테이너 제공 -->
<dependency>
    <groupId>jakarta.servlet</groupId>
    <artifactId>jakarta.servlet-api</artifactId>
    <scope>provided</scope>
</dependency>

<!-- 런타임만 -->
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

### 2.2 BOM 활용

```xml
<!-- Spring Boot BOM 사용 -->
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

<!-- 버전 생략 가능 -->
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
</dependencies>
```

### 2.3 불필요한 의존성 제거

```bash
# 정기적으로 분석
mvn dependency:analyze

# 결과 확인
# [WARNING] Unused declared dependencies
# [WARNING] Used undeclared dependencies
```

---

## 3. 플러그인 관리

### 3.1 버전 명시

```xml
<!-- 항상 플러그인 버전 명시 -->
<build>
    <pluginManagement>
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
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-jar-plugin</artifactId>
                <version>3.3.0</version>
            </plugin>
        </plugins>
    </pluginManagement>
</build>
```

### 3.2 pluginManagement vs plugins

```xml
<!-- pluginManagement: 설정 정의만, 실행 X -->
<build>
    <pluginManagement>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.12.1</version>
                <configuration>
                    <release>21</release>
                </configuration>
            </plugin>
        </plugins>
    </pluginManagement>

    <!-- plugins: 실제 실행 -->
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <!-- 버전과 설정은 pluginManagement에서 상속 -->
        </plugin>
    </plugins>
</build>
```

---

## 4. 멀티 모듈

### 4.1 프로젝트 구조

```
my-project/
├── pom.xml                 # 부모 POM (packaging: pom)
├── my-common/              # 공통 모듈
│   └── pom.xml
├── my-core/                # 핵심 비즈니스
│   └── pom.xml
└── my-api/                 # API 레이어
    └── pom.xml
```

### 4.2 부모 POM 패턴

```xml
<!-- 부모 POM -->
<project>
    <groupId>com.example</groupId>
    <artifactId>my-project</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <modules>
        <module>my-common</module>
        <module>my-core</module>
        <module>my-api</module>
    </modules>

    <!-- 공통 속성 -->
    <properties>
        <java.version>21</java.version>
    </properties>

    <!-- 내부 모듈 버전 관리 -->
    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>${project.groupId}</groupId>
                <artifactId>my-common</artifactId>
                <version>${project.version}</version>
            </dependency>
            <dependency>
                <groupId>${project.groupId}</groupId>
                <artifactId>my-core</artifactId>
                <version>${project.version}</version>
            </dependency>
        </dependencies>
    </dependencyManagement>
</project>
```

### 4.3 자식 POM 패턴

```xml
<!-- 자식 POM -->
<project>
    <parent>
        <groupId>com.example</groupId>
        <artifactId>my-project</artifactId>
        <version>1.0.0-SNAPSHOT</version>
        <relativePath>../pom.xml</relativePath>
    </parent>

    <artifactId>my-core</artifactId>
    <!-- groupId와 version은 부모에서 상속 -->

    <dependencies>
        <dependency>
            <groupId>${project.groupId}</groupId>
            <artifactId>my-common</artifactId>
            <!-- 버전은 부모의 dependencyManagement에서 -->
        </dependency>
    </dependencies>
</project>
```

---

## 5. 버전 관리

### 5.1 시맨틱 버저닝

```
MAJOR.MINOR.PATCH[-QUALIFIER]

예시:
1.0.0          - 첫 정식 릴리스
1.0.1          - 버그 수정
1.1.0          - 하위 호환 기능 추가
2.0.0          - 하위 호환성 깨짐
1.0.0-SNAPSHOT - 개발 중
1.0.0-RC1      - 릴리스 후보
1.0.0-M1       - 마일스톤
```

### 5.2 SNAPSHOT vs Release

```xml
<!-- 개발 중: SNAPSHOT -->
<version>1.0.0-SNAPSHOT</version>

<!-- 릴리스: 고정 버전 -->
<version>1.0.0</version>
```

### 5.3 버전 범위 (피해야 함)

```xml
<!-- 피해야 함: 버전 범위 -->
<dependency>
    <groupId>com.example</groupId>
    <artifactId>lib</artifactId>
    <version>[1.0,2.0)</version>  <!-- 비결정적 -->
</dependency>

<!-- 권장: 정확한 버전 -->
<dependency>
    <groupId>com.example</groupId>
    <artifactId>lib</artifactId>
    <version>1.5.0</version>
</dependency>
```

---

## 6. 빌드 최적화

### 6.1 병렬 빌드

```bash
# CPU 코어당 1스레드
mvn clean install -T 1C
```

### 6.2 선택적 빌드

```bash
# 특정 모듈과 의존 모듈만
mvn install -pl my-api -am

# 변경된 모듈부터
mvn install -rf :my-api
```

### 6.3 테스트 전략

```bash
# 개발 중: 테스트 스킵
mvn package -DskipTests

# PR: 전체 테스트
mvn verify

# CI: 통합 테스트 포함
mvn verify -Pintegration-tests
```

### 6.4 Maven Daemon

```bash
# mvnd 설치 후 사용
mvnd clean install

# 30-50% 빌드 시간 단축
```

---

## 7. CI/CD 설정

### 7.1 Maven Wrapper 사용

```bash
# Wrapper 생성
mvn wrapper:wrapper -Dmaven=3.9.6

# CI에서 사용
./mvnw clean install
```

### 7.2 캐시 설정 (GitHub Actions)

```yaml
- name: Cache Maven packages
  uses: actions/cache@v4
  with:
    path: ~/.m2/repository
    key: ${{ runner.os }}-maven-${{ hashFiles('**/pom.xml') }}
    restore-keys: |
      ${{ runner.os }}-maven-
```

### 7.3 배치 모드

```bash
# CI에서 비대화형 실행
./mvnw -B clean verify
```

---

## 8. 보안

### 8.1 민감 정보 관리

```xml
<!-- settings.xml에 자격 증명 (암호화 권장) -->
<servers>
    <server>
        <id>nexus-releases</id>
        <username>${env.NEXUS_USER}</username>
        <password>${env.NEXUS_PASS}</password>
    </server>
</servers>
```

```bash
# Maven 패스워드 암호화
mvn --encrypt-master-password <master-password>
mvn --encrypt-password <password>
```

### 8.2 의존성 보안 스캔

```xml
<plugin>
    <groupId>org.owasp</groupId>
    <artifactId>dependency-check-maven</artifactId>
    <version>9.0.7</version>
    <executions>
        <execution>
            <goals>
                <goal>check</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

---

## 9. 문서화

### 9.1 사이트 생성

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-site-plugin</artifactId>
            <version>4.0.0-M13</version>
        </plugin>
    </plugins>
</build>

<reporting>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-javadoc-plugin</artifactId>
            <version>3.6.3</version>
        </plugin>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-surefire-report-plugin</artifactId>
            <version>3.2.5</version>
        </plugin>
    </plugins>
</reporting>
```

### 9.2 README 템플릿

```markdown
# Project Name

## Prerequisites
- JDK 21+
- Maven 3.9+ (or use Maven Wrapper)

## Building
```bash
./mvnw clean install
```

## Testing
```bash
./mvnw test
```

## Maven Version
This project uses Maven Wrapper with Maven 3.9.6.
```

---

## 10. 체크리스트

### 10.1 새 프로젝트

- [ ] Maven Wrapper 설정
- [ ] Java 버전 명시
- [ ] 인코딩 설정 (UTF-8)
- [ ] 플러그인 버전 고정
- [ ] .gitignore 설정 (`target/`, `*.iml` 등)

### 10.2 의존성 추가 시

- [ ] 적절한 스코프 지정
- [ ] BOM 활용 가능 여부 확인
- [ ] 버전 충돌 확인 (`dependency:tree`)
- [ ] 라이센스 호환성 확인

### 10.3 릴리스 전

- [ ] SNAPSHOT 의존성 제거
- [ ] 버전 범위 제거
- [ ] 불필요 의존성 정리 (`dependency:analyze`)
- [ ] 보안 취약점 스캔
- [ ] 테스트 통과 확인

---

## 참고 자료

- [Maven Best Practices](https://maven.apache.org/guides/mini/guide-best-practices.html)
- [Maven Release Plugin](https://maven.apache.org/maven-release/maven-release-plugin/)
- [OWASP Dependency Check](https://owasp.org/www-project-dependency-check/)

---

이전: [Appendix B: Troubleshooting](B-troubleshooting.md) | [README로 돌아가기](../README.md)
