# Chapter 16: Module Dependencies

> 모듈 간 의존성 관리

## 학습 목표

- 모듈 간 의존성을 선언할 수 있다
- 의존성 방향을 올바르게 설계할 수 있다
- 순환 의존성 문제를 해결할 수 있다
- 의존성 최적화 전략을 적용할 수 있다

## 사전 요구사항

- Chapter 15 완료
- 멀티 모듈 프로젝트 구조 이해

---

## 1. 모듈 간 의존성 선언

### 1.1 기본 선언

```xml
<!-- api 모듈의 pom.xml -->
<project>
    <parent>
        <groupId>com.example</groupId>
        <artifactId>my-project</artifactId>
        <version>1.0.0-SNAPSHOT</version>
    </parent>

    <artifactId>api</artifactId>

    <dependencies>
        <!-- 같은 프로젝트의 다른 모듈 -->
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>core</artifactId>
            <version>${project.version}</version>
        </dependency>
    </dependencies>
</project>
```

### 1.2 버전 관리 방법

```xml
<!-- 방법 1: ${project.version} 사용 (권장) -->
<dependency>
    <groupId>com.example</groupId>
    <artifactId>core</artifactId>
    <version>${project.version}</version>
</dependency>

<!-- 방법 2: 루트 POM에서 관리 -->
<!-- 루트 pom.xml -->
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>core</artifactId>
            <version>${project.version}</version>
        </dependency>
    </dependencies>
</dependencyManagement>

<!-- 자식 모듈에서 버전 생략 -->
<dependency>
    <groupId>com.example</groupId>
    <artifactId>core</artifactId>
</dependency>
```

---

## 2. 의존성 흐름

### 2.1 단방향 의존성

```
┌─────────────────────────────────────────────────────────────────┐
│                    단방향 의존성 (올바름)                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌──────────┐     ┌──────────┐     ┌──────────┐              │
│   │   web    │────▶│   api    │────▶│   core   │              │
│   └──────────┘     └──────────┘     └──────────┘              │
│                                                                 │
│   • 의존성이 한 방향으로만 흐름                                   │
│   • 각 모듈의 책임이 명확                                        │
│   • 변경 영향 범위 예측 가능                                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 다이아몬드 의존성

```
┌─────────────────────────────────────────────────────────────────┐
│                   다이아몬드 의존성                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                    ┌──────────┐                                 │
│                    │   app    │                                 │
│                    └────┬─────┘                                 │
│                   ┌─────┴─────┐                                 │
│                   ▼           ▼                                  │
│             ┌──────────┐ ┌──────────┐                          │
│             │  order   │ │ payment  │                          │
│             └────┬─────┘ └────┬─────┘                          │
│                  │            │                                  │
│                  └─────┬──────┘                                 │
│                        ▼                                        │
│                  ┌──────────┐                                   │
│                  │   core   │                                   │
│                  └──────────┘                                   │
│                                                                 │
│   • app → order → core                                         │
│   • app → payment → core                                       │
│   • core는 한 번만 포함됨                                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2.3 순환 의존성 (피해야 함)

```
┌─────────────────────────────────────────────────────────────────┐
│                 순환 의존성 (문제!)                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│           ┌──────────┐                                          │
│           │  order   │                                          │
│           └────┬─────┘                                          │
│                │                                                 │
│                ▼                                                 │
│           ┌──────────┐                                          │
│           │ payment  │                                          │
│           └────┬─────┘                                          │
│                │                                                 │
│                ▼                                                 │
│           ┌──────────┐                                          │
│           │ shipping │──────┐                                   │
│           └──────────┘      │                                   │
│                             │                                    │
│           ┌─────────────────┘                                   │
│           ▼                                                      │
│           order (순환!)                                          │
│                                                                 │
│   ❌ Maven 빌드 실패                                             │
│   ❌ 유지보수 어려움                                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. 순환 의존성 해결

### 3.1 공통 모듈 추출

```
┌─────────────────────────────────────────────────────────────────┐
│                  해결책: 공통 모듈 추출                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Before:                     After:                            │
│                                                                 │
│   order ←──→ payment          order    payment                  │
│   (순환)                         │         │                    │
│                                  │         │                    │
│                                  ▼         ▼                    │
│                              ┌──────────────┐                   │
│                              │ order-common │                   │
│                              │ (공통 인터페이스)│                   │
│                              └──────────────┘                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**구현 예시:**

```xml
<!-- order-common/pom.xml -->
<project>
    <parent>
        <groupId>com.example</groupId>
        <artifactId>my-project</artifactId>
        <version>1.0.0-SNAPSHOT</version>
    </parent>

    <artifactId>order-common</artifactId>

    <!-- 의존성 없음 (순수 인터페이스/DTO) -->
</project>
```

```java
// order-common 모듈
package com.example.order.common;

public interface OrderEvent {
    String getOrderId();
    BigDecimal getAmount();
}
```

```xml
<!-- order/pom.xml -->
<dependencies>
    <dependency>
        <groupId>com.example</groupId>
        <artifactId>order-common</artifactId>
        <version>${project.version}</version>
    </dependency>
</dependencies>

<!-- payment/pom.xml -->
<dependencies>
    <dependency>
        <groupId>com.example</groupId>
        <artifactId>order-common</artifactId>
        <version>${project.version}</version>
    </dependency>
</dependencies>
```

### 3.2 이벤트 기반 통신

```
┌─────────────────────────────────────────────────────────────────┐
│                  이벤트 기반 통신                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌──────────┐         이벤트          ┌──────────┐            │
│   │  order   │ ─────────────────────▶  │ payment  │            │
│   └──────────┘    OrderCreatedEvent    └──────────┘            │
│                                                                 │
│   • 직접 의존성 제거                                             │
│   • 이벤트 발행/구독 패턴                                        │
│   • 느슨한 결합                                                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3.3 인터페이스 분리

```java
// api 모듈 - 인터페이스 정의
package com.example.order.api;

public interface PaymentValidator {
    boolean validate(String orderId, BigDecimal amount);
}

// payment 모듈 - 구현
package com.example.payment;

public class PaymentValidatorImpl implements PaymentValidator {
    @Override
    public boolean validate(String orderId, BigDecimal amount) {
        // 구현
    }
}

// order 모듈 - 사용 (api만 의존)
package com.example.order;

public class OrderService {
    private final PaymentValidator paymentValidator;

    public void processOrder(Order order) {
        if (paymentValidator.validate(order.getId(), order.getAmount())) {
            // 처리
        }
    }
}
```

---

## 4. 전이적 의존성

### 4.1 전이적 의존성 이해

```
┌─────────────────────────────────────────────────────────────────┐
│                   전이적 의존성                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   web                                                           │
│    │                                                            │
│    └─ api (직접 의존)                                           │
│         │                                                       │
│         └─ core (전이적 의존)                                    │
│              │                                                  │
│              └─ commons-lang3 (전이적 의존)                      │
│                                                                 │
│   web 모듈에서 core와 commons-lang3 사용 가능                     │
│   (명시적 선언 없이)                                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2 전이적 의존성 확인

```bash
# 전체 의존성 트리
mvn dependency:tree

# 특정 모듈의 의존성
mvn dependency:tree -pl api

# 결과 예시
[INFO] com.example:web:jar:1.0.0-SNAPSHOT
[INFO] +- com.example:api:jar:1.0.0-SNAPSHOT:compile
[INFO] |  \- com.example:core:jar:1.0.0-SNAPSHOT:compile
[INFO] |     \- org.apache.commons:commons-lang3:jar:3.14.0:compile
```

### 4.3 전이적 의존성 제외

```xml
<dependency>
    <groupId>com.example</groupId>
    <artifactId>api</artifactId>
    <version>${project.version}</version>
    <exclusions>
        <!-- core의 전이적 의존성 중 특정 라이브러리 제외 -->
        <exclusion>
            <groupId>org.apache.commons</groupId>
            <artifactId>commons-lang3</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

---

## 5. Optional 의존성

### 5.1 Optional 선언

```xml
<!-- core/pom.xml -->
<dependencies>
    <!-- 선택적 의존성 -->
    <dependency>
        <groupId>org.slf4j</groupId>
        <artifactId>slf4j-api</artifactId>
        <optional>true</optional>
    </dependency>
</dependencies>
```

### 5.2 Optional 의존성 특성

```
┌─────────────────────────────────────────────────────────────────┐
│                  Optional 의존성 특성                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   core 모듈                                                      │
│   ┌─────────────────────────────────────┐                      │
│   │ <dependency>                         │                      │
│   │   <artifactId>slf4j-api</artifactId>│                      │
│   │   <optional>true</optional>         │                      │
│   │ </dependency>                        │                      │
│   └─────────────────────────────────────┘                      │
│                                                                 │
│   api 모듈 (core 의존)                                          │
│   ┌─────────────────────────────────────┐                      │
│   │ ❌ slf4j-api 전이되지 않음           │                      │
│   │ 필요하면 직접 선언해야 함             │                      │
│   └─────────────────────────────────────┘                      │
│                                                                 │
│   사용 사례:                                                     │
│   • 라이브러리 개발 시                                           │
│   • 선택적 기능 제공 시                                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 6. 의존성 스코프와 모듈

### 6.1 스코프별 전이 규칙

| 직접 \ 전이 | compile | provided | runtime | test |
|------------|---------|----------|---------|------|
| **compile** | compile | - | runtime | - |
| **provided** | provided | - | provided | - |
| **runtime** | runtime | - | runtime | - |
| **test** | test | - | test | - |

### 6.2 테스트 전용 의존성

```xml
<!-- core/pom.xml -->
<dependencies>
    <!-- 테스트 헬퍼 -->
    <dependency>
        <groupId>com.example</groupId>
        <artifactId>test-support</artifactId>
        <version>${project.version}</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

```
api 모듈이 core 의존 시:
- core의 test-support는 전이되지 않음
- api에서 필요하면 직접 선언
```

---

## 7. 빌드 순서 관리

### 7.1 Reactor 빌드 순서

```bash
# 빌드 순서 확인
mvn validate

# 결과 예시
[INFO] Reactor Build Order:
[INFO]
[INFO] my-project (pom)
[INFO] core (jar)
[INFO] api (jar)
[INFO] web (jar)
```

### 7.2 의존성 기반 순서

```
┌─────────────────────────────────────────────────────────────────┐
│                   빌드 순서 결정                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   의존성 그래프:                                                  │
│   web → api → core                                              │
│                                                                 │
│   빌드 순서:                                                     │
│   1. core (의존성 없음)                                          │
│   2. api (core 의존 - core 빌드 완료 후)                         │
│   3. web (api 의존 - api 빌드 완료 후)                           │
│                                                                 │
│   Maven Reactor가 자동으로 순서 결정                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 7.3 병렬 빌드

```bash
# 4개 스레드로 병렬 빌드
mvn clean install -T 4

# CPU 코어 수 기반
mvn clean install -T 1C

# 독립 모듈들은 병렬 빌드됨
```

---

## 8. 실습: 의존성 분석

### 8.1 의존성 분석 명령어

```bash
# 전체 의존성 트리
mvn dependency:tree

# 특정 라이브러리 검색
mvn dependency:tree -Dincludes=*:commons-lang3

# 미사용 의존성 분석
mvn dependency:analyze

# 중복 의존성 분석
mvn dependency:analyze-duplicate
```

### 8.2 의존성 그래프 시각화

```bash
# GraphML 형식으로 출력
mvn dependency:tree -DoutputType=graphml -DoutputFile=deps.graphml

# DOT 형식으로 출력 (Graphviz용)
mvn com.github.ferstl:depgraph-maven-plugin:graph
```

### 8.3 실습 예제

```xml
<!-- 루트 pom.xml에 플러그인 추가 -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-dependency-plugin</artifactId>
    <version>3.6.1</version>
</plugin>
```

```bash
# 의존성 분석 실행
mvn dependency:analyze

# 결과 해석
# [WARNING] Used undeclared dependencies found:
#    → 사용하지만 직접 선언하지 않은 의존성
# [WARNING] Unused declared dependencies found:
#    → 선언했지만 사용하지 않는 의존성
```

---

## 정리

### 핵심 포인트

1. **모듈 간 의존성**
   - `${project.version}` 사용 권장
   - dependencyManagement로 중앙 관리 가능

2. **의존성 방향**
   - 단방향 유지
   - 순환 의존성 금지

3. **순환 의존성 해결**
   - 공통 모듈 추출
   - 인터페이스 분리
   - 이벤트 기반 통신

4. **분석 도구**
   - `dependency:tree`
   - `dependency:analyze`

### 다음 단계

다음 챕터에서는 Parent POM 설계 패턴을 학습합니다.

---

## 연습 문제

1. 모듈 간 의존성 선언 시 `${project.version}`을 사용하는 이유는?

2. 순환 의존성이 발생했을 때 3가지 해결 방법을 설명하세요.

3. Optional 의존성의 특성과 사용 사례를 설명하세요.

4. `mvn dependency:analyze` 결과의 두 가지 경고 의미를 설명하세요.

---

## 참고 자료

- [Dependency Mechanism](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html)
- [Dependency Plugin](https://maven.apache.org/plugins/maven-dependency-plugin/)
- [Reactor](https://maven.apache.org/guides/mini/guide-multiple-modules-4.html)

---

이전: [Chapter 15: Project Structure](15-project-structure.md) | 다음: [Chapter 17: Parent POM](17-parent-pom.md)
