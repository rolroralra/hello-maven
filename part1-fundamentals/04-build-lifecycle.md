# Chapter 04: Build Lifecycle

> Maven 빌드 라이프사이클 이해

## 학습 목표

- Maven 빌드 라이프사이클의 개념을 이해한다
- 세 가지 기본 라이프사이클을 구분할 수 있다
- Phase와 Goal의 차이를 이해한다
- 라이프사이클을 활용한 빌드를 수행할 수 있다

## 사전 요구사항

- Chapter 03 완료
- 기본 Maven 명령어 사용 경험

---

## 1. 빌드 라이프사이클 개요

### 1.1 라이프사이클이란?

Maven의 **빌드 라이프사이클**은 프로젝트 빌드의 표준화된 프로세스입니다. 미리 정의된 단계(Phase)를 순서대로 실행합니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                   Maven 빌드 라이프사이클                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌──────────┐    ┌──────────┐    ┌──────────┐                │
│   │  clean   │    │ default  │    │   site   │                │
│   │   빌드   │    │   빌드   │    │   문서   │                │
│   │   정리   │    │  (메인)  │    │   생성   │                │
│   └──────────┘    └──────────┘    └──────────┘                │
│        │               │               │                       │
│        ▼               ▼               ▼                       │
│   • pre-clean     • validate      • pre-site                  │
│   • clean         • compile       • site                      │
│   • post-clean    • test          • post-site                 │
│                   • package       • site-deploy               │
│                   • verify                                     │
│                   • install                                    │
│                   • deploy                                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 세 가지 기본 라이프사이클

| 라이프사이클 | 목적 | 주요 Phase |
|------------|------|-----------|
| **clean** | 빌드 산출물 삭제 | clean |
| **default** | 프로젝트 빌드 | compile, test, package, install, deploy |
| **site** | 프로젝트 문서 생성 | site, site-deploy |

---

## 2. Default 라이프사이클

### 2.1 주요 Phase

default 라이프사이클은 가장 많이 사용되는 라이프사이클입니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                   Default 라이프사이클 Phase                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   validate ──────▶ 프로젝트 유효성 검사                         │
│       │                                                         │
│       ▼                                                         │
│   compile ───────▶ 소스 코드 컴파일                             │
│       │            src/main/java → target/classes              │
│       ▼                                                         │
│   test ──────────▶ 단위 테스트 실행                             │
│       │            src/test/java → target/test-classes         │
│       ▼                                                         │
│   package ───────▶ 패키지 생성 (JAR/WAR)                        │
│       │            target/my-app-1.0.jar                       │
│       ▼                                                         │
│   verify ────────▶ 통합 테스트 결과 검증                        │
│       │                                                         │
│       ▼                                                         │
│   install ───────▶ 로컬 저장소에 설치                           │
│       │            ~/.m2/repository/...                        │
│       ▼                                                         │
│   deploy ────────▶ 원격 저장소에 배포                           │
│                    nexus.company.com/...                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 전체 Phase 목록

| Phase | 설명 |
|-------|------|
| `validate` | 프로젝트가 올바른지, 필요한 정보가 있는지 검증 |
| `initialize` | 빌드 상태 초기화 (속성 설정 등) |
| `generate-sources` | 컴파일에 포함할 소스 코드 생성 |
| `process-sources` | 소스 코드 처리 (필터링 등) |
| `generate-resources` | 패키지에 포함할 리소스 생성 |
| `process-resources` | 리소스를 대상 디렉토리에 복사 |
| `compile` | 프로젝트 소스 코드 컴파일 |
| `process-classes` | 컴파일된 클래스 파일 후처리 |
| `generate-test-sources` | 테스트용 소스 코드 생성 |
| `process-test-sources` | 테스트 소스 코드 처리 |
| `generate-test-resources` | 테스트용 리소스 생성 |
| `process-test-resources` | 테스트 리소스 복사 |
| `test-compile` | 테스트 소스 코드 컴파일 |
| `process-test-classes` | 테스트 클래스 후처리 |
| `test` | 단위 테스트 실행 |
| `prepare-package` | 패키징 전 준비 작업 |
| `package` | 배포 가능한 형식으로 패키징 |
| `pre-integration-test` | 통합 테스트 전 환경 설정 |
| `integration-test` | 통합 테스트 실행 |
| `post-integration-test` | 통합 테스트 후 정리 |
| `verify` | 패키지 품질 검증 |
| `install` | 로컬 저장소에 설치 |
| `deploy` | 원격 저장소에 배포 |

### 2.3 Phase 실행 규칙

특정 Phase를 실행하면 **그 이전의 모든 Phase가 순서대로 실행**됩니다.

```bash
# package를 실행하면...
mvn package

# 다음 순서로 실행됨:
# validate → compile → test → package
```

```bash
# install을 실행하면...
mvn install

# 다음 순서로 실행됨:
# validate → compile → test → package → verify → install
```

---

## 3. Clean 라이프사이클

### 3.1 Clean Phase

```
┌─────────────────────────────────────────────────────────────────┐
│                   Clean 라이프사이클                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   pre-clean ─────▶ clean 전 실행할 작업                         │
│       │                                                         │
│       ▼                                                         │
│   clean ─────────▶ 빌드 산출물 삭제                             │
│       │            target/ 디렉토리 삭제                        │
│       ▼                                                         │
│   post-clean ────▶ clean 후 실행할 작업                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 Clean 사용

```bash
# clean만 실행
mvn clean

# clean 후 패키징 (가장 많이 사용하는 조합)
mvn clean package

# clean 후 설치
mvn clean install
```

---

## 4. Site 라이프사이클

### 4.1 Site Phase

```
┌─────────────────────────────────────────────────────────────────┐
│                   Site 라이프사이클                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   pre-site ──────▶ site 생성 전 준비                           │
│       │                                                         │
│       ▼                                                         │
│   site ──────────▶ 프로젝트 문서 생성                           │
│       │            target/site/ 에 HTML 생성                   │
│       ▼                                                         │
│   post-site ─────▶ site 생성 후 작업                           │
│       │                                                         │
│       ▼                                                         │
│   site-deploy ───▶ 생성된 사이트 배포                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2 Site 생성

```bash
# 프로젝트 문서 사이트 생성
mvn site

# 생성된 사이트 확인
open target/site/index.html
```

생성되는 문서:
- 프로젝트 정보
- 의존성 보고서
- 플러그인 정보
- JavaDoc (설정 시)
- 테스트 결과 보고서

---

## 5. Phase와 Goal

### 5.1 Goal이란?

**Goal**은 플러그인이 수행하는 구체적인 작업 단위입니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                   Phase와 Goal의 관계                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Phase (라이프사이클 단계)                                      │
│       │                                                         │
│       ├── Goal 1 (plugin-a:goal-1)                             │
│       ├── Goal 2 (plugin-b:goal-2)                             │
│       └── Goal 3 (plugin-c:goal-3)                             │
│                                                                 │
│   예시:                                                         │
│   compile Phase                                                 │
│       │                                                         │
│       └── compiler:compile (maven-compiler-plugin의 compile)   │
│                                                                 │
│   test Phase                                                    │
│       │                                                         │
│       └── surefire:test (maven-surefire-plugin의 test)         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 기본 바인딩

JAR 패키징의 기본 Phase-Goal 바인딩:

| Phase | Plugin:Goal |
|-------|-------------|
| `process-resources` | `resources:resources` |
| `compile` | `compiler:compile` |
| `process-test-resources` | `resources:testResources` |
| `test-compile` | `compiler:testCompile` |
| `test` | `surefire:test` |
| `package` | `jar:jar` |
| `install` | `install:install` |
| `deploy` | `deploy:deploy` |

### 5.3 Goal 직접 실행

Phase 없이 Goal을 직접 실행할 수 있습니다.

```bash
# 플러그인:goal 형식으로 직접 실행
mvn compiler:compile

# 의존성 트리 출력 (dependency 플러그인의 tree goal)
mvn dependency:tree

# 유효 POM 출력 (help 플러그인의 effective-pom goal)
mvn help:effective-pom
```

### 5.4 Phase vs Goal 실행 차이

```bash
# Phase 실행: 이전 Phase들도 모두 실행
mvn test
# → validate → compile → test

# Goal 직접 실행: 해당 Goal만 실행
mvn surefire:test
# → surefire:test 만 실행 (컴파일 안 됨!)
```

---

## 6. 커스텀 Goal 바인딩

### 6.1 플러그인 Goal을 Phase에 바인딩

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-antrun-plugin</artifactId>
            <version>3.1.0</version>
            <executions>
                <execution>
                    <id>print-message</id>
                    <!-- compile Phase에 바인딩 -->
                    <phase>compile</phase>
                    <goals>
                        <goal>run</goal>
                    </goals>
                    <configuration>
                        <target>
                            <echo>Compile phase completed!</echo>
                        </target>
                    </configuration>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

### 6.2 여러 Phase에 바인딩

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-antrun-plugin</artifactId>
    <version>3.1.0</version>
    <executions>
        <!-- 첫 번째 실행: compile 단계 -->
        <execution>
            <id>compile-message</id>
            <phase>compile</phase>
            <goals>
                <goal>run</goal>
            </goals>
            <configuration>
                <target>
                    <echo>Compile completed!</echo>
                </target>
            </configuration>
        </execution>
        <!-- 두 번째 실행: package 단계 -->
        <execution>
            <id>package-message</id>
            <phase>package</phase>
            <goals>
                <goal>run</goal>
            </goals>
            <configuration>
                <target>
                    <echo>Package completed!</echo>
                </target>
            </configuration>
        </execution>
    </executions>
</plugin>
```

---

## 7. 빌드 옵션

### 7.1 유용한 옵션

```bash
# 테스트 스킵
mvn package -DskipTests

# 테스트 컴파일도 스킵
mvn package -Dmaven.test.skip=true

# 병렬 빌드 (멀티 모듈에서 유용)
mvn package -T 4        # 4개 스레드
mvn package -T 1C       # CPU 코어당 1개 스레드

# 오프라인 모드
mvn package -o

# 상세 출력
mvn package -X

# 조용한 출력 (에러만)
mvn package -q
```

### 7.2 특정 모듈만 빌드 (멀티 모듈)

```bash
# 특정 모듈만 빌드
mvn package -pl module-name

# 특정 모듈과 의존하는 모듈도 함께 빌드
mvn package -pl module-name -am

# 특정 모듈에서 시작하여 나머지 빌드
mvn package -rf module-name
```

---

## 8. 라이프사이클 실습

### 8.1 Phase별 실행 확인

```bash
# 1. validate만 실행
mvn validate

# 2. compile 실행 (validate 포함)
mvn compile

# 3. test 실행 (validate, compile 포함)
mvn test

# 4. package 실행 (validate, compile, test 포함)
mvn package
```

### 8.2 빌드 결과 확인

```bash
# 빌드
mvn clean package

# 결과 확인
ls -la target/

# 예상 출력:
# classes/           - 컴파일된 클래스
# test-classes/      - 테스트 클래스
# maven-status/      - 빌드 상태
# maven-archiver/    - 아카이버 정보
# my-app-1.0-SNAPSHOT.jar  - 패키지
```

---

## 정리

### 핵심 포인트

1. **세 가지 라이프사이클**
   - clean: 빌드 정리
   - default: 메인 빌드
   - site: 문서 생성

2. **Phase 실행 규칙**
   - Phase 실행 시 이전 Phase 모두 실행
   - Goal은 개별 실행 가능

3. **Phase와 Goal**
   - Phase: 라이프사이클의 단계
   - Goal: 플러그인의 작업 단위
   - Phase에 Goal이 바인딩됨

### 다음 단계

다음 챕터에서는 Maven 표준 디렉토리 구조를 학습합니다.

---

## 연습 문제

1. `mvn install`을 실행하면 어떤 Phase들이 실행되나요?

2. Phase와 Goal의 차이점을 설명하세요.

3. 테스트를 건너뛰고 패키징하는 명령어를 작성하세요.

4. clean 라이프사이클이 default 라이프사이클과 별도인 이유는 무엇인가요?

---

## 참고 자료

- [Maven Build Lifecycle](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html)
- [Plugin Bindings](https://maven.apache.org/ref/current/maven-core/default-bindings.html)
- [Available Plugins](https://maven.apache.org/plugins/)

---

이전: [Chapter 03: First Project](03-first-project.md) | 다음: [Chapter 05: Standard Directory Layout](05-standard-directory-layout.md)
