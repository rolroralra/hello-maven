# Chapter 07: Dependencies

> 의존성 선언과 관리

## 학습 목표

- 의존성 선언 방법을 이해한다
- 의존성 스코프를 구분할 수 있다
- 전이 의존성의 개념을 파악한다
- 의존성 충돌 해결 방법을 이해한다

## 사전 요구사항

- Chapter 06 완료
- GAV 좌표 이해

---

## 1. 의존성 선언

### 1.1 기본 선언

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-core</artifactId>
        <version>6.1.5</version>
    </dependency>
</dependencies>
```

### 1.2 의존성 요소

| 요소 | 필수 | 설명 |
|------|:---:|------|
| `groupId` | O | 조직/프로젝트 그룹 |
| `artifactId` | O | 아티팩트 이름 |
| `version` | △ | 버전 (dependencyManagement 사용 시 생략 가능) |
| `type` | X | 패키징 타입 (기본값: jar) |
| `scope` | X | 의존성 범위 (기본값: compile) |
| `classifier` | X | 추가 분류자 (sources, javadoc 등) |
| `optional` | X | 선택적 의존성 여부 |
| `exclusions` | X | 제외할 전이 의존성 |

### 1.3 classifier 사용

```xml
<!-- 소스 JAR 다운로드 -->
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-core</artifactId>
    <version>6.1.5</version>
    <classifier>sources</classifier>
</dependency>

<!-- JavaDoc JAR 다운로드 -->
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-core</artifactId>
    <version>6.1.5</version>
    <classifier>javadoc</classifier>
</dependency>
```

---

## 2. 의존성 스코프

### 2.1 스코프 종류

```
┌─────────────────────────────────────────────────────────────────┐
│                      의존성 스코프                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   compile ──────▶ 컴파일/테스트/런타임 모두 사용                 │
│   (기본값)        패키징에 포함                                  │
│                                                                 │
│   provided ─────▶ 컴파일 시 사용, 런타임은 컨테이너 제공         │
│                   패키징에 미포함 (ex: servlet-api)             │
│                                                                 │
│   runtime ──────▶ 런타임/테스트 시 사용                         │
│                   컴파일 불필요 (ex: JDBC 드라이버)              │
│                                                                 │
│   test ─────────▶ 테스트 시에만 사용                            │
│                   (ex: JUnit, Mockito)                         │
│                                                                 │
│   system ───────▶ 로컬 파일 시스템 참조                         │
│                   (사용 비권장)                                  │
│                                                                 │
│   import ───────▶ dependencyManagement에서만 사용               │
│                   BOM 가져오기                                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 스코프별 예시

```xml
<dependencies>
    <!-- compile (기본값): 모든 단계에서 사용 -->
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-context</artifactId>
        <version>6.1.5</version>
    </dependency>

    <!-- provided: 컴파일 시 필요, 런타임은 컨테이너 제공 -->
    <dependency>
        <groupId>jakarta.servlet</groupId>
        <artifactId>jakarta.servlet-api</artifactId>
        <version>6.0.0</version>
        <scope>provided</scope>
    </dependency>

    <!-- runtime: 런타임에만 필요 -->
    <dependency>
        <groupId>org.mariadb.jdbc</groupId>
        <artifactId>mariadb-java-client</artifactId>
        <version>3.3.0</version>
        <scope>runtime</scope>
    </dependency>

    <!-- test: 테스트 시에만 사용 -->
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>5.10.2</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

### 2.3 스코프와 클래스패스

| 스코프 | 컴파일 | 테스트 | 런타임 | 패키징 |
|--------|:------:|:------:|:------:|:------:|
| compile | O | O | O | O |
| provided | O | O | X | X |
| runtime | X | O | O | O |
| test | X | O | X | X |

---

## 3. 전이 의존성

### 3.1 전이 의존성이란?

프로젝트가 의존하는 라이브러리가 다시 의존하는 라이브러리입니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                      전이 의존성                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   my-app (당신의 프로젝트)                                       │
│       │                                                         │
│       ├── spring-webmvc (직접 의존성)                           │
│       │       │                                                 │
│       │       ├── spring-web (전이 의존성)                      │
│       │       │       │                                         │
│       │       │       └── spring-beans                         │
│       │       │                                                 │
│       │       ├── spring-context                               │
│       │       │       │                                         │
│       │       │       ├── spring-aop                           │
│       │       │       └── spring-expression                    │
│       │       │                                                 │
│       │       └── spring-core                                  │
│       │               │                                         │
│       │               └── spring-jcl                           │
│       │                                                         │
│       └── spring-webmvc만 선언해도 위 모든 의존성 자동 해결      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 의존성 트리 확인

```bash
# 의존성 트리 출력
mvn dependency:tree

# 출력 예시
[INFO] com.example:my-app:jar:1.0.0
[INFO] +- org.springframework:spring-webmvc:jar:6.1.5:compile
[INFO] |  +- org.springframework:spring-aop:jar:6.1.5:compile
[INFO] |  +- org.springframework:spring-beans:jar:6.1.5:compile
[INFO] |  +- org.springframework:spring-context:jar:6.1.5:compile
[INFO] |  +- org.springframework:spring-core:jar:6.1.5:compile
[INFO] |  |  \- org.springframework:spring-jcl:jar:6.1.5:compile
[INFO] |  +- org.springframework:spring-expression:jar:6.1.5:compile
[INFO] |  \- org.springframework:spring-web:jar:6.1.5:compile
[INFO] \- org.junit.jupiter:junit-jupiter:jar:5.10.2:test
```

### 3.3 전이 의존성의 스코프 변환

| 직접\전이 | compile | provided | runtime | test |
|-----------|:-------:|:--------:|:-------:|:----:|
| compile | compile | - | runtime | - |
| provided | provided | - | provided | - |
| runtime | runtime | - | runtime | - |
| test | test | - | test | - |

---

## 4. 의존성 제외

### 4.1 exclusions 사용

```xml
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-core</artifactId>
    <version>6.1.5</version>
    <exclusions>
        <!-- spring-jcl 전이 의존성 제외 -->
        <exclusion>
            <groupId>org.springframework</groupId>
            <artifactId>spring-jcl</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

### 4.2 제외 이유

- 다른 버전 사용 필요
- 다른 구현체로 대체
- 충돌 해결
- 불필요한 의존성 제거

### 4.3 와일드카드 제외

```xml
<exclusions>
    <!-- 모든 전이 의존성 제외 (극단적 상황) -->
    <exclusion>
        <groupId>*</groupId>
        <artifactId>*</artifactId>
    </exclusion>
</exclusions>
```

---

## 5. 의존성 충돌

### 5.1 충돌 상황

```
my-app
├── library-a:1.0
│   └── commons-lang3:3.12.0
└── library-b:1.0
    └── commons-lang3:3.8.1   ← 버전 충돌!
```

### 5.2 Maven의 해결 전략

**Nearest Definition (가장 가까운 정의)**
- 의존성 트리에서 루트에 더 가까운 버전 선택
- 같은 깊이면 먼저 선언된 것 선택

```
my-app
├── A → B → C:2.0
└── D → C:1.0       ← 이 버전이 선택됨 (더 가까움)
```

### 5.3 버전 명시로 해결

```xml
<!-- 원하는 버전을 직접 선언 (가장 가까운 정의) -->
<dependencies>
    <dependency>
        <groupId>org.apache.commons</groupId>
        <artifactId>commons-lang3</artifactId>
        <version>3.14.0</version>  <!-- 원하는 버전 지정 -->
    </dependency>
</dependencies>
```

### 5.4 충돌 분석

```bash
# 특정 아티팩트의 의존 경로 확인
mvn dependency:tree -Dincludes=commons-lang3

# 중복 의존성 분석
mvn dependency:analyze-duplicate
```

---

## 6. 선택적 의존성

### 6.1 optional 선언

```xml
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <version>1.18.30</version>
    <optional>true</optional>
</dependency>
```

### 6.2 optional의 의미

- 이 프로젝트를 의존하는 다른 프로젝트에 전이되지 않음
- "있으면 좋지만 필수는 아님"
- 라이브러리 개발 시 유용

```
my-library (optional: lombok)
    │
    └── my-app (my-library 의존)
            └── lombok 전이 안됨 → 필요시 직접 선언
```

---

## 7. 버전 범위

### 7.1 범위 표기법

| 표기 | 의미 |
|------|------|
| `1.0` | 정확히 1.0 (권장) |
| `[1.0]` | 정확히 1.0 |
| `[1.0,2.0]` | 1.0 이상 2.0 이하 |
| `[1.0,2.0)` | 1.0 이상 2.0 미만 |
| `(1.0,2.0)` | 1.0 초과 2.0 미만 |
| `[1.0,)` | 1.0 이상 |
| `(,2.0]` | 2.0 이하 |

### 7.2 예시

```xml
<!-- 1.0 이상 2.0 미만 -->
<dependency>
    <groupId>com.example</groupId>
    <artifactId>my-lib</artifactId>
    <version>[1.0,2.0)</version>
</dependency>
```

**주의**: 버전 범위는 빌드 재현성을 해치므로 사용 비권장

---

## 8. 의존성 분석 도구

### 8.1 유용한 명령어

```bash
# 의존성 트리
mvn dependency:tree

# 사용하지 않는/누락된 의존성 분석
mvn dependency:analyze

# 의존성 목록
mvn dependency:list

# 의존성 다운로드
mvn dependency:resolve

# 소스 다운로드
mvn dependency:sources

# JavaDoc 다운로드
mvn dependency:resolve -Dclassifier=javadoc
```

### 8.2 dependency:analyze 결과

```bash
$ mvn dependency:analyze

[WARNING] Used undeclared dependencies found:
[WARNING]    org.springframework:spring-beans:jar:6.1.5:compile
[WARNING] Unused declared dependencies found:
[WARNING]    org.apache.commons:commons-lang3:jar:3.14.0:compile
```

---

## 9. 실습: 의존성 설정

```xml
<dependencies>
    <!-- Spring Web MVC -->
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-webmvc</artifactId>
        <version>6.1.5</version>
    </dependency>

    <!-- Jackson JSON -->
    <dependency>
        <groupId>com.fasterxml.jackson.core</groupId>
        <artifactId>jackson-databind</artifactId>
        <version>2.17.0</version>
    </dependency>

    <!-- Servlet API (컨테이너 제공) -->
    <dependency>
        <groupId>jakarta.servlet</groupId>
        <artifactId>jakarta.servlet-api</artifactId>
        <version>6.0.0</version>
        <scope>provided</scope>
    </dependency>

    <!-- MariaDB Driver (런타임) -->
    <dependency>
        <groupId>org.mariadb.jdbc</groupId>
        <artifactId>mariadb-java-client</artifactId>
        <version>3.3.0</version>
        <scope>runtime</scope>
    </dependency>

    <!-- JUnit 5 (테스트) -->
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>5.10.2</version>
        <scope>test</scope>
    </dependency>

    <!-- Mockito (테스트) -->
    <dependency>
        <groupId>org.mockito</groupId>
        <artifactId>mockito-core</artifactId>
        <version>5.10.0</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

---

## 정리

### 핵심 포인트

1. **의존성 스코프**
   - compile: 모든 단계
   - provided: 컴파일만
   - runtime: 런타임만
   - test: 테스트만

2. **전이 의존성**
   - 자동으로 해결됨
   - exclusions로 제외 가능
   - 트리로 확인 가능

3. **충돌 해결**
   - Nearest Definition 규칙
   - 직접 선언으로 오버라이드
   - exclusions로 제외

### 다음 단계

다음 챕터에서는 플러그인 시스템을 학습합니다.

---

## 연습 문제

1. compile, provided, runtime 스코프의 차이점을 설명하세요.

2. 전이 의존성 충돌 시 Maven의 해결 전략은 무엇인가요?

3. 특정 전이 의존성을 제외하는 설정을 작성하세요.

4. `mvn dependency:analyze` 명령의 결과를 해석하세요.

---

## 참고 자료

- [Dependency Mechanism](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html)
- [Dependency Management](https://maven.apache.org/guides/introduction/introduction-to-dependency-management.html)
- [Dependency Plugin](https://maven.apache.org/plugins/maven-dependency-plugin/)

---

이전: [Chapter 06: POM Basics](06-pom-basics.md) | 다음: [Chapter 08: Plugins](08-plugins.md)
