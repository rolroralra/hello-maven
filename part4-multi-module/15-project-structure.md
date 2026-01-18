# Chapter 15: Project Structure

> 멀티 모듈 프로젝트 구조 설계

## 학습 목표

- 효과적인 멀티 모듈 구조를 설계할 수 있다
- 아키텍처 패턴별 모듈 구조를 이해한다
- 모듈 분리 기준을 수립할 수 있다
- 실제 프로젝트에 적용할 구조를 선택할 수 있다

## 사전 요구사항

- Chapter 14 완료
- 멀티 모듈 기본 개념 이해

---

## 1. 모듈 분리 기준

### 1.1 분리 기준 유형

```
┌─────────────────────────────────────────────────────────────────┐
│                    모듈 분리 기준                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────────┐                                          │
│   │  기능(Feature)   │  주문, 결제, 회원, 상품 등                │
│   └─────────────────┘                                          │
│                                                                 │
│   ┌─────────────────┐                                          │
│   │  계층(Layer)     │  도메인, 인프라, 프레젠테이션             │
│   └─────────────────┘                                          │
│                                                                 │
│   ┌─────────────────┐                                          │
│   │ 배포단위(Deploy) │  API, Batch, Admin, Consumer            │
│   └─────────────────┘                                          │
│                                                                 │
│   ┌─────────────────┐                                          │
│   │  기술(Tech)      │  Common, Security, Messaging            │
│   └─────────────────┘                                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 분리 기준 선택

| 기준 | 장점 | 단점 | 적합한 경우 |
|------|------|------|------------|
| **기능별** | 도메인 응집도 높음 | 공통 코드 중복 | 마이크로서비스 전환 |
| **계층별** | 의존성 명확 | 기능 추가 시 여러 모듈 변경 | 클린 아키텍처 |
| **배포별** | 독립 배포 용이 | 코드 중복 가능 | 다양한 배포 형태 |
| **혼합** | 유연함 | 복잡도 증가 | 대규모 프로젝트 |

---

## 2. 계층별 구조 (Layered)

### 2.1 기본 계층 구조

```
my-project/
├── pom.xml
├── domain/           # 도메인 모델, 비즈니스 로직
│   ├── pom.xml
│   └── src/
├── infrastructure/   # 기술 구현 (DB, 외부 API)
│   ├── pom.xml
│   └── src/
├── application/      # 유스케이스, 서비스
│   ├── pom.xml
│   └── src/
└── presentation/     # API, UI
    ├── pom.xml
    └── src/
```

### 2.2 의존성 방향

```
┌─────────────────────────────────────────────────────────────────┐
│                   계층별 의존성 방향                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌──────────────────┐                                         │
│   │  presentation    │  → 사용자 인터페이스                     │
│   └────────┬─────────┘                                         │
│            │ 의존                                                │
│            ▼                                                    │
│   ┌──────────────────┐                                         │
│   │   application    │  → 유스케이스 조합                       │
│   └────────┬─────────┘                                         │
│            │ 의존                                                │
│       ┌────┴────┐                                              │
│       ▼         ▼                                               │
│   ┌────────┐ ┌────────────────┐                                │
│   │ domain │ │ infrastructure │                                │
│   └────────┘ └────────────────┘                                │
│   (핵심)      (기술 구현)                                        │
│                                                                 │
│   ※ domain은 다른 모듈에 의존하지 않음                           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2.3 pom.xml 설정

```xml
<!-- domain/pom.xml - 순수 도메인, 최소 의존성 -->
<project>
    <parent>
        <groupId>com.example</groupId>
        <artifactId>my-project</artifactId>
        <version>1.0.0-SNAPSHOT</version>
    </parent>

    <artifactId>domain</artifactId>

    <!-- 도메인은 외부 의존성 최소화 -->
    <dependencies>
        <dependency>
            <groupId>jakarta.validation</groupId>
            <artifactId>jakarta.validation-api</artifactId>
        </dependency>
    </dependencies>
</project>

<!-- application/pom.xml -->
<project>
    <parent>
        <groupId>com.example</groupId>
        <artifactId>my-project</artifactId>
        <version>1.0.0-SNAPSHOT</version>
    </parent>

    <artifactId>application</artifactId>

    <dependencies>
        <!-- 도메인 의존 -->
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>domain</artifactId>
            <version>${project.version}</version>
        </dependency>
        <!-- 인프라 의존 (구현체 필요) -->
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>infrastructure</artifactId>
            <version>${project.version}</version>
        </dependency>
    </dependencies>
</project>
```

---

## 3. 클린 아키텍처 구조

### 3.1 구조

```
my-project/
├── pom.xml
│
├── core/                      # 비즈니스 핵심
│   ├── domain/                # 엔티티, VO
│   │   └── pom.xml
│   └── usecase/               # 유스케이스, 포트
│       └── pom.xml
│
├── adapter/                   # 외부 연결
│   ├── persistence/           # DB 어댑터
│   │   └── pom.xml
│   ├── web/                   # REST API
│   │   └── pom.xml
│   └── external/              # 외부 API
│       └── pom.xml
│
└── bootstrap/                 # 실행 모듈
    └── pom.xml
```

### 3.2 의존성 규칙

```
┌─────────────────────────────────────────────────────────────────┐
│                  클린 아키텍처 의존성                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                    ┌─────────────┐                             │
│                    │  bootstrap  │  실행 진입점                 │
│                    └──────┬──────┘                             │
│                           │                                     │
│              ┌────────────┼────────────┐                       │
│              ▼            ▼            ▼                        │
│   ┌──────────────┐ ┌──────────┐ ┌──────────────┐              │
│   │  adapter/web │ │ adapter/ │ │adapter/extern│              │
│   │              │ │persistence│ │              │              │
│   └──────┬───────┘ └────┬─────┘ └──────┬───────┘              │
│          │              │              │                        │
│          └──────────────┼──────────────┘                       │
│                         ▼                                       │
│                 ┌───────────────┐                               │
│                 │  core/usecase │  유스케이스                   │
│                 └───────┬───────┘                               │
│                         │                                       │
│                         ▼                                       │
│                 ┌───────────────┐                               │
│                 │  core/domain  │  엔티티 (최내부)              │
│                 └───────────────┘                               │
│                                                                 │
│   ※ 안쪽 모듈은 바깥쪽 모듈을 알지 못함                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3.3 루트 POM

```xml
<project>
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>clean-architecture</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <modules>
        <!-- 빌드 순서: 의존성 기반 자동 정렬 -->
        <module>core/domain</module>
        <module>core/usecase</module>
        <module>adapter/persistence</module>
        <module>adapter/web</module>
        <module>adapter/external</module>
        <module>bootstrap</module>
    </modules>

    <properties>
        <java.version>21</java.version>
        <spring-boot.version>3.2.5</spring-boot.version>
    </properties>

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
</project>
```

---

## 4. 배포 단위별 구조

### 4.1 구조

```
my-project/
├── pom.xml
│
├── common/                # 공통 모듈
│   ├── common-core/       # 기본 유틸리티
│   ├── common-domain/     # 공통 도메인
│   └── common-security/   # 보안 공통
│
├── service/               # 서비스 모듈
│   ├── order-service/     # 주문 서비스
│   ├── payment-service/   # 결제 서비스
│   └── member-service/    # 회원 서비스
│
└── deployment/            # 배포 모듈
    ├── api-server/        # REST API 서버
    ├── batch-server/      # 배치 서버
    ├── admin-server/      # 관리자 서버
    └── consumer/          # 메시지 컨슈머
```

### 4.2 배포 모듈 POM

```xml
<!-- deployment/api-server/pom.xml -->
<project>
    <parent>
        <groupId>com.example</groupId>
        <artifactId>my-project</artifactId>
        <version>1.0.0-SNAPSHOT</version>
        <relativePath>../../pom.xml</relativePath>
    </parent>

    <artifactId>api-server</artifactId>
    <packaging>jar</packaging>

    <dependencies>
        <!-- 공통 모듈 -->
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>common-core</artifactId>
            <version>${project.version}</version>
        </dependency>
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>common-security</artifactId>
            <version>${project.version}</version>
        </dependency>

        <!-- 서비스 모듈 -->
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>order-service</artifactId>
            <version>${project.version}</version>
        </dependency>
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>payment-service</artifactId>
            <version>${project.version}</version>
        </dependency>

        <!-- Spring Boot Web -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

---

## 5. 기능별 구조 (Feature-based)

### 5.1 구조

```
my-project/
├── pom.xml
│
├── shared/                    # 공유 모듈
│   ├── shared-kernel/         # 공통 커널
│   └── shared-event/          # 이벤트 정의
│
├── order/                     # 주문 기능
│   ├── order-domain/
│   ├── order-application/
│   └── order-infrastructure/
│
├── payment/                   # 결제 기능
│   ├── payment-domain/
│   ├── payment-application/
│   └── payment-infrastructure/
│
└── member/                    # 회원 기능
    ├── member-domain/
    ├── member-application/
    └── member-infrastructure/
```

### 5.2 바운디드 컨텍스트 기반

```
┌─────────────────────────────────────────────────────────────────┐
│                  바운디드 컨텍스트                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌────────────────┐     ┌────────────────┐                    │
│   │     Order      │     │    Payment     │                    │
│   │   Context      │────▶│    Context     │                    │
│   │                │     │                │                    │
│   │ ┌──────────┐   │     │ ┌──────────┐   │                    │
│   │ │ domain   │   │     │ │ domain   │   │                    │
│   │ │ app      │   │     │ │ app      │   │                    │
│   │ │ infra    │   │     │ │ infra    │   │                    │
│   │ └──────────┘   │     │ └──────────┘   │                    │
│   └────────────────┘     └────────────────┘                    │
│           │                      │                              │
│           └──────────┬───────────┘                             │
│                      │                                          │
│                      ▼                                          │
│              ┌───────────────┐                                  │
│              │ shared-kernel │                                  │
│              │ (공통 정의)    │                                  │
│              └───────────────┘                                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 6. 실전 권장 구조

### 6.1 중소규모 프로젝트

```
my-project/
├── pom.xml
├── core/                  # 핵심 비즈니스
│   └── pom.xml
├── api/                   # REST API
│   └── pom.xml
├── batch/                 # 배치 처리 (필요시)
│   └── pom.xml
└── common/                # 공통 유틸
    └── pom.xml
```

### 6.2 대규모 프로젝트

```
my-project/
├── pom.xml
│
├── platform/                      # 플랫폼 공통
│   ├── platform-common/
│   ├── platform-security/
│   └── platform-messaging/
│
├── domain/                        # 도메인
│   ├── order/
│   │   ├── order-api/             # API 정의
│   │   ├── order-domain/          # 도메인 모델
│   │   └── order-service/         # 서비스 구현
│   ├── payment/
│   │   ├── payment-api/
│   │   ├── payment-domain/
│   │   └── payment-service/
│   └── member/
│       ├── member-api/
│       ├── member-domain/
│       └── member-service/
│
├── infrastructure/                # 기술 인프라
│   ├── persistence/
│   ├── cache/
│   └── messaging/
│
└── application/                   # 실행 애플리케이션
    ├── api-gateway/
    ├── order-app/
    ├── payment-app/
    └── batch-app/
```

---

## 7. 구조 설계 체크리스트

### 7.1 설계 시 고려사항

| 항목 | 질문 |
|------|------|
| **팀 구조** | 각 팀이 독립적으로 작업 가능한가? |
| **배포 단위** | 어떤 단위로 배포하는가? |
| **의존성** | 순환 의존성이 없는가? |
| **재사용** | 공통 코드를 적절히 분리했는가? |
| **확장성** | 새 기능 추가가 쉬운가? |
| **테스트** | 모듈별 독립 테스트가 가능한가? |

### 7.2 안티패턴

```
┌─────────────────────────────────────────────────────────────────┐
│                     피해야 할 구조                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ❌ 순환 의존성                                                 │
│      module-a → module-b → module-c → module-a                  │
│                                                                 │
│   ❌ 너무 깊은 계층                                              │
│      root → group1 → group2 → group3 → actual-module           │
│                                                                 │
│   ❌ 거대한 공통 모듈                                            │
│      common 모듈에 모든 것을 넣음                                │
│                                                                 │
│   ❌ 의미 없는 분리                                              │
│      모듈 간 명확한 경계 없음                                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 정리

### 핵심 포인트

1. **분리 기준**
   - 기능별, 계층별, 배포별 또는 혼합
   - 프로젝트 특성에 맞게 선택

2. **의존성 방향**
   - 항상 한 방향으로
   - 순환 의존성 금지

3. **실전 권장**
   - 중소규모: core, api, common
   - 대규모: 도메인별 + 기술별 분리

### 다음 단계

다음 챕터에서는 모듈 간 의존성 관리를 학습합니다.

---

## 연습 문제

1. 계층별 구조와 기능별 구조의 장단점을 비교하세요.

2. 클린 아키텍처에서 domain 모듈이 다른 모듈에 의존하지 않아야 하는 이유는?

3. 순환 의존성이 발생했을 때 해결 방법을 설명하세요.

4. 당신의 프로젝트에 적합한 모듈 구조를 설계해 보세요.

---

## 참고 자료

- [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture/)
- [Domain-Driven Design](https://martinfowler.com/tags/domain%20driven%20design.html)

---

이전: [Chapter 14: Multi-Module Introduction](14-multi-module-intro.md) | 다음: [Chapter 16: Module Dependencies](16-module-dependencies.md)
