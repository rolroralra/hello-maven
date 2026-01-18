# Maven 완벽 가이드

> 체계적인 Maven 학습 교재

## 교재 소개

이 교재는 Maven 빌드 도구를 처음 접하는 개발자부터 멀티 모듈 프로젝트를 구축하려는 개발자까지, 단계별로 Maven을 학습할 수 있도록 구성되었습니다.

### 특징

- **XML 기반 설정**: 선언적이고 표준화된 빌드 설정
- **실습 중심**: 실제 프로젝트(settlement)를 기반으로 한 예제
- **단계별 학습**: 기초부터 고급까지 체계적인 커리큘럼
- **Maven 3.9.x 기준**: 최신 기능과 모범 사례 반영

### 대상 독자

- Java/Kotlin 개발자 중 Maven 입문자
- Gradle에서 Maven으로 전환하려는 개발자
- 멀티 모듈 프로젝트 구축을 원하는 개발자
- Maven 빌드 설정을 더 잘 이해하고 싶은 개발자

### 사전 요구사항

- Java 기본 문법 이해
- 터미널/명령줄 기본 사용법
- IDE 사용 경험 (IntelliJ IDEA 권장)

---

## 학습 로드맵

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Maven 학습 로드맵                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Week 1          Week 2          Week 3          Week 4             │
│  ┌─────┐        ┌─────┐        ┌─────┐        ┌─────┐              │
│  │Part1│   →    │Part2│   →    │Part3│   →    │Part4│              │
│  │기초 │        │핵심 │        │ POM │        │멀티 │              │
│  │     │        │개념 │        │심화 │        │모듈 │              │
│  └─────┘        └─────┘        └─────┘        └─────┘              │
│     │              │              │              │                  │
│     ▼              ▼              ▼              ▼                  │
│                                                                     │
│                     Week 5          Week 6                          │
│                    ┌─────┐        ┌─────┐                          │
│                    │Part5│   →    │Part6│                          │
│                    │고급 │        │실습 │                          │
│                    │주제 │        │    │                          │
│                    └─────┘        └─────┘                          │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 목차

### Part 1: Maven 기초 (Fundamentals)

Maven의 기본 개념과 동작 원리를 이해합니다.

| 챕터 | 제목 | 설명 |
|:---:|------|------|
| 01 | [Introduction](part1-fundamentals/01-introduction.md) | Maven이란 무엇인가, Gradle과의 비교 |
| 02 | [Installation & Setup](part1-fundamentals/02-installation-and-setup.md) | Maven 설치와 환경 설정 |
| 03 | [First Project](part1-fundamentals/03-first-project.md) | 첫 번째 Maven 프로젝트 만들기 |
| 04 | [Build Lifecycle](part1-fundamentals/04-build-lifecycle.md) | Maven 빌드 라이프사이클 이해 |
| 05 | [Standard Directory Layout](part1-fundamentals/05-standard-directory-layout.md) | Maven 표준 디렉토리 구조 |

### Part 2: 핵심 개념 (Core Concepts)

Maven 빌드 설정의 핵심 요소들을 학습합니다.

| 챕터 | 제목 | 설명 |
|:---:|------|------|
| 06 | [POM Basics](part2-core-concepts/06-pom-basics.md) | pom.xml 기본 구조 |
| 07 | [Dependencies](part2-core-concepts/07-dependencies.md) | 의존성 선언과 관리 |
| 08 | [Plugins](part2-core-concepts/08-plugins.md) | 플러그인 시스템 이해 |
| 09 | [Repositories](part2-core-concepts/09-repositories.md) | 저장소 설정과 관리 |
| 10 | [Properties](part2-core-concepts/10-properties.md) | 속성 정의와 활용 |

### Part 3: POM 심화 (POM Advanced)

POM 파일의 고급 기능을 학습합니다.

| 챕터 | 제목 | 설명 |
|:---:|------|------|
| 11 | [Dependency Management](part3-pom-advanced/11-dependency-management.md) | 의존성 관리 심화 |
| 12 | [Build Profiles](part3-pom-advanced/12-build-profiles.md) | 빌드 프로파일 활용 |
| 13 | [POM Inheritance](part3-pom-advanced/13-pom-inheritance.md) | POM 상속과 집합 |

### Part 4: 멀티 모듈 프로젝트 (Multi-Module)

대규모 프로젝트를 위한 멀티 모듈 구성을 학습합니다.

| 챕터 | 제목 | 설명 |
|:---:|------|------|
| 14 | [Multi-Module Introduction](part4-multi-module/14-multi-module-intro.md) | 멀티 모듈의 필요성과 설계 원칙 |
| 15 | [Project Structure](part4-multi-module/15-project-structure.md) | 효과적인 프로젝트 구조 설계 |
| 16 | [Module Dependencies](part4-multi-module/16-module-dependencies.md) | 모듈 간 의존성 관리 |
| 17 | [Parent POM](part4-multi-module/17-parent-pom.md) | Parent POM으로 중복 제거 |
| 18 | [BOM (Bill of Materials)](part4-multi-module/18-bom.md) | BOM을 통한 버전 관리 |

### Part 5: 고급 주제 (Advanced)

Maven의 고급 기능을 학습합니다.

| 챕터 | 제목 | 설명 |
|:---:|------|------|
| 19 | [Custom Plugins](part5-advanced/19-custom-plugins.md) | 커스텀 플러그인 개발 |
| 20 | [Build Optimization](part5-advanced/20-build-optimization.md) | 빌드 성능 최적화 |
| 21 | [CI/CD Integration](part5-advanced/21-ci-cd-integration.md) | CI/CD 파이프라인 통합 |
| 22 | [Maven Wrapper](part5-advanced/22-maven-wrapper.md) | Maven Wrapper 활용 |

### Part 6: 실습 프로젝트 (Practice)

실제 프로젝트를 분석하고 직접 구성해봅니다.

| 챕터 | 제목 | 설명 |
|:---:|------|------|
| 23 | [Settlement 프로젝트 분석](part6-practice/23-practice-settlement-analysis.md) | 실제 멀티 모듈 프로젝트 분석 |
| 24 | [Hands-on Practice](part6-practice/24-practice-hands-on.md) | 직접 멀티 모듈 프로젝트 구성 |
| 25 | [Exercises](part6-practice/25-practice-exercises.md) | 종합 연습 문제 |

### Appendix: 부록

| 부록 | 제목 | 설명 |
|:---:|------|------|
| A | [CLI Reference](appendix/A-cli-reference.md) | Maven 명령어 레퍼런스 |
| B | [Troubleshooting](appendix/B-troubleshooting.md) | 흔한 문제와 해결 방법 |
| C | [Best Practices](appendix/C-best-practices.md) | Maven 모범 사례 |

---

## 실습 환경

### 필수 요구사항

| 도구 | 버전 | 용도 |
|-----|------|------|
| JDK | 21 이상 | Java 컴파일 및 실행 |
| Maven | 3.9 이상 | 빌드 도구 (Wrapper 사용 권장) |
| IDE | IntelliJ IDEA | 코드 편집 및 Maven 지원 |

### 선택 요구사항

| 도구 | 버전 | 용도 |
|-----|------|------|
| Git | 최신 | 버전 관리 |
| Docker | 최신 | 컨테이너 빌드 실습 |

### 환경 확인

```bash
# Java 버전 확인
java -version

# Maven 버전 확인 (설치된 경우)
mvn -v

# 또는 Wrapper 사용
./mvnw -v
```

---

## 실습 프로젝트 소개

이 교재에서는 **settlement** 프로젝트를 실습 예제로 활용합니다.

### 프로젝트 구조

```
settlement/
├── pom.xml                       # 루트 POM 파일
├── .mvn/wrapper/                 # Maven Wrapper
└── subprojects/
    ├── server/
    │   ├── pom.xml
    │   ├── settlement-api/       # REST API 서버
    │   ├── api-gateway/          # API Gateway
    │   └── settlement-batch/     # 배치 처리
    ├── repository/
    │   ├── pom.xml
    │   └── settlement-r2dbc-repository/  # 데이터 접근
    ├── client/
    │   ├── pom.xml
    │   ├── transfer-api-client/  # 외부 API 클라이언트
    │   └── fcm-client/           # FCM 클라이언트
    └── common/                   # 공통 모듈
        └── pom.xml
```

### 기술 스택

- **Java 21** + **Spring Boot 3.2.5**
- **Spring WebFlux** (리액티브)
- **R2DBC** + **MariaDB**
- **Maven 3.9** (XML)

---

## 학습 방법 권장

### 1. 순차적 학습

Part 1부터 순서대로 학습하는 것을 권장합니다. 각 파트는 이전 파트의 지식을 기반으로 합니다.

### 2. 실습 병행

각 챕터의 예제 코드를 직접 타이핑하고 실행해보세요. 복사-붙여넣기보다 직접 작성하는 것이 학습 효과가 높습니다.

### 3. 프로젝트 적용

학습한 내용을 자신의 프로젝트에 적용해보세요. 실제 문제를 해결하면서 깊이 있게 이해할 수 있습니다.

### 4. 공식 문서 참조

이 교재는 입문서입니다. 더 자세한 내용은 [Maven 공식 문서](https://maven.apache.org/guides/)를 참조하세요.

---

## 참고 자료

### 공식 문서

- [Maven Getting Started Guide](https://maven.apache.org/guides/getting-started/)
- [POM Reference](https://maven.apache.org/pom.html)
- [Maven Plugins](https://maven.apache.org/plugins/)

### 추가 학습

- [Maven Repository](https://mvnrepository.com/)
- [Maven Central](https://central.sonatype.com/)
- [Sonatype Blog](https://blog.sonatype.com/)

---

## 버전 정보

| 항목 | 버전 |
|-----|------|
| 교재 버전 | 1.0.0 |
| 작성일 | 2025-01 |
| Maven 기준 버전 | 3.9.x |
| Java 기준 버전 | 21 |

---

다음 챕터: [Chapter 01: Introduction](part1-fundamentals/01-introduction.md)
