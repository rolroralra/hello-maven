# Chapter 14: Multi-Module Introduction

> 멀티 모듈 프로젝트 소개

## 학습 목표

- 멀티 모듈 프로젝트의 개념을 이해한다
- 멀티 모듈 프로젝트의 장점을 파악한다
- 단일 모듈과 멀티 모듈의 차이를 이해한다
- 멀티 모듈 사용 시기를 판단할 수 있다

## 사전 요구사항

- Part 3 완료
- POM 상속과 집합 개념 이해

---

## 1. 멀티 모듈 프로젝트란?

### 1.1 개념

**멀티 모듈 프로젝트**는 하나의 프로젝트를 여러 개의 하위 모듈로 분리하여 관리하는 구조입니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                  멀티 모듈 프로젝트 구조                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌──────────────────────────────────────────────────────────┐ │
│   │                    Root Project                          │ │
│   │                   (my-application)                       │ │
│   │                      pom.xml                             │ │
│   └──────────────────────────────────────────────────────────┘ │
│                            │                                    │
│              ┌─────────────┼─────────────┐                     │
│              │             │             │                      │
│              ▼             ▼             ▼                      │
│   ┌──────────────┐ ┌──────────────┐ ┌──────────────┐          │
│   │    core      │ │     api      │ │     web      │          │
│   │   module     │ │   module     │ │   module     │          │
│   │   pom.xml    │ │   pom.xml    │ │   pom.xml    │          │
│   └──────────────┘ └──────────────┘ └──────────────┘          │
│                                                                 │
│   • 공통 설정 상속                                               │
│   • 함께 빌드                                                   │
│   • 모듈 간 의존성                                               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 단일 모듈 vs 멀티 모듈

| 구분 | 단일 모듈 | 멀티 모듈 |
|------|----------|----------|
| 구조 | 하나의 pom.xml | 여러 개의 pom.xml |
| 빌드 | 하나의 아티팩트 | 여러 아티팩트 |
| 의존성 | 외부만 | 외부 + 모듈 간 |
| 재사용 | 프로젝트 단위 | 모듈 단위 |
| 복잡도 | 낮음 | 높음 |

---

## 2. 멀티 모듈의 장점

### 2.1 코드 재사용

```
┌─────────────────────────────────────────────────────────────────┐
│                      코드 재사용                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌──────────────────┐                                         │
│   │   common 모듈    │  공통 유틸리티, 모델                     │
│   └────────┬─────────┘                                         │
│            │                                                    │
│      ┌─────┴─────┬─────────┬─────────┐                         │
│      ▼           ▼         ▼         ▼                          │
│   ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐                      │
│   │ API  │  │ Web  │  │Batch │  │Admin │                      │
│   └──────┘  └──────┘  └──────┘  └──────┘                      │
│                                                                 │
│   → 중복 코드 제거                                               │
│   → 일관성 유지                                                  │
│   → 유지보수 용이                                                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 관심사 분리

```
my-application/
├── domain/          ← 비즈니스 로직
├── infrastructure/  ← 기술 구현
├── application/     ← 유스케이스
└── presentation/    ← UI/API
```

### 2.3 독립적 배포

```
┌─────────────────────────────────────────────────────────────────┐
│                     독립 배포 가능                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────┐  ┌─────────┐  ┌─────────┐                       │
│   │ core    │  │ api     │  │ batch   │                       │
│   │ v1.0.0  │  │ v1.2.0  │  │ v1.1.0  │                       │
│   └─────────┘  └─────────┘  └─────────┘                       │
│       │            │            │                               │
│       ▼            ▼            ▼                               │
│   ┌─────────┐  ┌─────────┐  ┌─────────┐                       │
│   │ Nexus   │  │서버 A   │  │서버 B    │                       │
│   │ 저장소  │  │ 배포    │  │ 배포    │                       │
│   └─────────┘  └─────────┘  └─────────┘                       │
│                                                                 │
│   → 각 모듈 독립적 버전 관리                                      │
│   → 영향 범위 최소화                                             │
│   → 빠른 배포 가능                                               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2.4 빌드 최적화

```bash
# 특정 모듈만 빌드
mvn package -pl api

# 의존 모듈 포함 빌드
mvn package -pl api -am

# 변경된 모듈만 빌드
mvn package -pl api -amd
```

---

## 3. 멀티 모듈 적용 시기

### 3.1 적합한 경우

| 상황 | 설명 |
|------|------|
| **코드 공유 필요** | 여러 애플리케이션이 공통 코드 사용 |
| **팀 분리** | 각 팀이 독립적으로 개발 |
| **배포 단위 분리** | API, Batch 등 별도 배포 |
| **기술 스택 분리** | 모듈별 다른 의존성 |
| **마이크로서비스 준비** | 향후 서비스 분리 계획 |

### 3.2 부적합한 경우

| 상황 | 대안 |
|------|------|
| 소규모 프로젝트 | 단일 모듈 유지 |
| 1인 개발 | 패키지로 분리 |
| 프로토타입 | 단순하게 시작 |
| 공유 코드 없음 | 별도 프로젝트 |

---

## 4. 기본 구조

### 4.1 디렉토리 구조

```
my-project/
├── pom.xml                    # 루트 POM (부모 + 집합)
├── core/
│   ├── pom.xml
│   └── src/
│       └── main/java/
├── api/
│   ├── pom.xml
│   └── src/
│       └── main/java/
└── web/
    ├── pom.xml
    └── src/
        └── main/java/
```

### 4.2 루트 POM

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>my-project</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>pom</packaging>  <!-- 중요: pom 패키징 -->

    <name>My Multi-Module Project</name>

    <!-- 집합: 하위 모듈 정의 -->
    <modules>
        <module>core</module>
        <module>api</module>
        <module>web</module>
    </modules>

    <!-- 공통 속성 -->
    <properties>
        <java.version>21</java.version>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>
</project>
```

### 4.3 하위 모듈 POM

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <!-- 부모 참조 -->
    <parent>
        <groupId>com.example</groupId>
        <artifactId>my-project</artifactId>
        <version>1.0.0-SNAPSHOT</version>
    </parent>

    <artifactId>core</artifactId>
    <!-- groupId와 version은 부모에서 상속 -->

    <dependencies>
        <!-- 이 모듈에서 필요한 의존성 -->
    </dependencies>
</project>
```

---

## 5. 빌드 명령어

### 5.1 전체 빌드

```bash
# 루트에서 전체 빌드
mvn clean install

# 빌드 순서 (의존성 기반 자동 결정)
# 1. core
# 2. api (core 의존)
# 3. web (api 의존)
```

### 5.2 모듈 선택 빌드

| 옵션 | 설명 | 예시 |
|------|------|------|
| `-pl` | 특정 모듈 선택 | `mvn package -pl api` |
| `-am` | 의존하는 모듈 포함 | `mvn package -pl api -am` |
| `-amd` | 의존받는 모듈 포함 | `mvn package -pl core -amd` |
| `-rf` | 특정 모듈부터 시작 | `mvn package -rf api` |

### 5.3 예시

```bash
# api 모듈만 빌드
mvn package -pl api

# api와 api가 의존하는 모듈(core) 함께 빌드
mvn package -pl api -am

# core와 core를 의존하는 모듈(api, web) 함께 빌드
mvn package -pl core -amd

# api 모듈부터 이어서 빌드 (실패 후 재시작)
mvn package -rf :api
```

---

## 6. 실습: 간단한 멀티 모듈 생성

### 6.1 루트 프로젝트 생성

```bash
mkdir my-multi-module
cd my-multi-module

# 루트 pom.xml 생성
cat > pom.xml << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>my-multi-module</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <modules>
        <module>core</module>
        <module>app</module>
    </modules>

    <properties>
        <java.version>21</java.version>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.12.1</version>
                <configuration>
                    <release>${java.version}</release>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
EOF
```

### 6.2 core 모듈 생성

```bash
mkdir -p core/src/main/java/com/example/core

# core/pom.xml
cat > core/pom.xml << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>com.example</groupId>
        <artifactId>my-multi-module</artifactId>
        <version>1.0.0-SNAPSHOT</version>
    </parent>

    <artifactId>core</artifactId>
</project>
EOF

# 유틸리티 클래스
cat > core/src/main/java/com/example/core/StringUtils.java << 'EOF'
package com.example.core;

public class StringUtils {
    public static String reverse(String input) {
        if (input == null) {
            return null;
        }
        return new StringBuilder(input).reverse().toString();
    }
}
EOF
```

### 6.3 app 모듈 생성

```bash
mkdir -p app/src/main/java/com/example/app

# app/pom.xml
cat > app/pom.xml << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>com.example</groupId>
        <artifactId>my-multi-module</artifactId>
        <version>1.0.0-SNAPSHOT</version>
    </parent>

    <artifactId>app</artifactId>

    <dependencies>
        <!-- 같은 프로젝트의 core 모듈 의존 -->
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>core</artifactId>
            <version>${project.version}</version>
        </dependency>
    </dependencies>
</project>
EOF

# 메인 클래스
cat > app/src/main/java/com/example/app/Main.java << 'EOF'
package com.example.app;

import com.example.core.StringUtils;

public class Main {
    public static void main(String[] args) {
        String original = "Hello Maven";
        String reversed = StringUtils.reverse(original);
        System.out.println("Original: " + original);
        System.out.println("Reversed: " + reversed);
    }
}
EOF
```

### 6.4 빌드 및 실행

```bash
# 전체 빌드
mvn clean install

# 실행
java -cp "app/target/app-1.0.0-SNAPSHOT.jar:core/target/core-1.0.0-SNAPSHOT.jar" \
     com.example.app.Main
```

---

## 정리

### 핵심 포인트

1. **멀티 모듈 프로젝트**
   - 하나의 프로젝트를 여러 모듈로 분리
   - 코드 재사용과 관심사 분리
   - 독립적 빌드 및 배포 가능

2. **구조**
   - 루트 POM: `packaging=pom`, modules 정의
   - 하위 모듈: parent 참조, 개별 의존성

3. **빌드 옵션**
   - `-pl`: 모듈 선택
   - `-am`: 의존하는 모듈 포함
   - `-amd`: 의존받는 모듈 포함

### 다음 단계

다음 챕터에서는 멀티 모듈 프로젝트 구조 설계를 상세히 학습합니다.

---

## 연습 문제

1. 멀티 모듈 프로젝트의 3가지 장점을 설명하세요.

2. 루트 POM의 packaging 타입이 pom인 이유는?

3. `mvn package -pl api -am` 명령의 의미를 설명하세요.

4. 멀티 모듈 프로젝트가 부적합한 상황을 2가지 이상 설명하세요.

---

## 참고 자료

- [Multi-Module Projects](https://maven.apache.org/guides/mini/guide-multiple-modules.html)
- [Reactor](https://maven.apache.org/guides/mini/guide-multiple-modules-4.html)
- [Project Aggregation](https://maven.apache.org/pom.html#Aggregation)

---

다음: [Chapter 15: Project Structure](15-project-structure.md)
