# Chapter 20: Build Optimization

> Maven 빌드 최적화

## 학습 목표

- Maven 빌드 성능을 분석할 수 있다
- 빌드 시간을 단축하는 방법을 적용할 수 있다
- 병렬 빌드를 설정할 수 있다
- 증분 빌드와 캐싱을 활용할 수 있다

## 사전 요구사항

- Chapter 19 완료
- 멀티 모듈 프로젝트 경험

---

## 1. 빌드 성능 분석

### 1.1 빌드 시간 측정

```bash
# 기본 시간 측정
time mvn clean install

# 타임스탬프 로깅
mvn clean install | ts '[%Y-%m-%d %H:%M:%S]'

# Maven 내장 타이밍
mvn clean install -Dorg.slf4j.simpleLogger.showDateTime=true
```

### 1.2 프로파일링

```bash
# 상세 로그 출력
mvn clean install -X

# 플러그인 실행 시간 분석
mvn clean install -Dprofile

# 의존성 해결 시간 확인
mvn dependency:resolve -Dverbose
```

### 1.3 빌드 스캔

```xml
<!-- pom.xml에 추가 -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-profiler-extension</artifactId>
    <version>1.0.0</version>
</plugin>
```

---

## 2. 병렬 빌드

### 2.1 멀티 스레드 빌드

```bash
# 4개 스레드 사용
mvn clean install -T 4

# CPU 코어당 1개 스레드
mvn clean install -T 1C

# CPU 코어당 1.5개 스레드
mvn clean install -T 1.5C
```

### 2.2 병렬 빌드 원리

```
┌─────────────────────────────────────────────────────────────────┐
│                     병렬 빌드 예시                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   의존성 그래프:                                                  │
│   app → api → core                                              │
│       → batch → core                                            │
│                                                                 │
│   순차 빌드:                                                     │
│   ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐                         │
│   │ core │→│ api  │→│batch │→│ app  │  총 40초                 │
│   │ 10s  │ │ 10s  │ │ 10s  │ │ 10s  │                         │
│   └──────┘ └──────┘ └──────┘ └──────┘                         │
│                                                                 │
│   병렬 빌드 (-T 2):                                             │
│   ┌──────┐ ┌──────┬──────┐ ┌──────┐                           │
│   │ core │→│ api  │batch │→│ app  │      총 30초              │
│   │ 10s  │ │ 10s  │ 10s  │ │ 10s  │                           │
│   └──────┘ └──────┴──────┘ └──────┘                           │
│            (api, batch 동시 빌드)                               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2.3 스레드 안전성 확인

```xml
<!-- 병렬 빌드에서 안전하지 않은 플러그인 설정 -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-resources-plugin</artifactId>
    <configuration>
        <!-- 스레드 안전 모드 -->
        <useBuildFilters>true</useBuildFilters>
    </configuration>
</plugin>
```

---

## 3. 선택적 빌드

### 3.1 모듈 선택 옵션

| 옵션 | 설명 | 예시 |
|------|------|------|
| `-pl` | 특정 모듈만 | `-pl api,web` |
| `-am` | 의존하는 모듈 포함 | `-pl api -am` |
| `-amd` | 의존받는 모듈 포함 | `-pl core -amd` |
| `-rf` | 특정 모듈부터 시작 | `-rf :api` |

### 3.2 실용 예시

```bash
# api 모듈과 그 의존 모듈만 빌드
mvn install -pl api -am

# core 수정 후 영향받는 모든 모듈 빌드
mvn install -pl core -amd

# 실패한 api부터 이어서 빌드
mvn install -rf :api

# 특정 모듈들만 테스트
mvn test -pl api,web
```

### 3.3 프로파일 활용

```xml
<profiles>
    <!-- 빠른 빌드: 테스트 스킵 -->
    <profile>
        <id>fast</id>
        <properties>
            <skipTests>true</skipTests>
            <maven.javadoc.skip>true</maven.javadoc.skip>
            <maven.source.skip>true</maven.source.skip>
        </properties>
    </profile>

    <!-- CI 빌드: 전체 실행 -->
    <profile>
        <id>ci</id>
        <properties>
            <skipTests>false</skipTests>
        </properties>
    </profile>
</profiles>
```

```bash
# 빠른 빌드
mvn package -Pfast

# CI 빌드
mvn verify -Pci
```

---

## 4. 테스트 최적화

### 4.1 테스트 스킵

```bash
# 테스트 컴파일 및 실행 스킵
mvn package -DskipTests

# 테스트 컴파일만 (실행은 스킵)
mvn package -Dmaven.test.skip.exec=true

# 테스트 완전 스킵
mvn package -Dmaven.test.skip=true
```

### 4.2 테스트 병렬 실행

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <version>3.2.5</version>
    <configuration>
        <!-- 테스트 클래스 병렬 실행 -->
        <parallel>classes</parallel>
        <threadCount>4</threadCount>

        <!-- 또는 메서드 단위 병렬 -->
        <parallel>methods</parallel>
        <useUnlimitedThreads>true</useUnlimitedThreads>

        <!-- 포크 설정 -->
        <forkCount>1C</forkCount>
        <reuseForks>true</reuseForks>
    </configuration>
</plugin>
```

### 4.3 테스트 필터링

```bash
# 특정 테스트만 실행
mvn test -Dtest=UserServiceTest

# 패턴 매칭
mvn test -Dtest=*ServiceTest

# 특정 테스트 제외
mvn test -Dtest=!SlowTest

# 카테고리 기반 (JUnit 5 태그)
mvn test -Dgroups=fast
```

---

## 5. 의존성 최적화

### 5.1 오프라인 모드

```bash
# 오프라인 빌드 (로컬 캐시만 사용)
mvn package -o

# 또는
mvn package --offline
```

### 5.2 의존성 미리 다운로드

```bash
# 모든 의존성 다운로드
mvn dependency:go-offline

# 의존성 해결만
mvn dependency:resolve

# 플러그인 다운로드
mvn dependency:resolve-plugins
```

### 5.3 불필요한 의존성 제거

```bash
# 미사용 의존성 분석
mvn dependency:analyze

# 결과 예시
# [WARNING] Unused declared dependencies found:
#    com.example:unused-lib:jar:1.0.0:compile
```

---

## 6. 컴파일러 최적화

### 6.1 증분 컴파일

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <version>3.12.1</version>
    <configuration>
        <release>21</release>
        <!-- 증분 컴파일 활성화 -->
        <useIncrementalCompilation>true</useIncrementalCompilation>
    </configuration>
</plugin>
```

### 6.2 컴파일러 데몬

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <configuration>
        <!-- 데몬 컴파일러 사용 -->
        <compilerId>javac-with-errorprone</compilerId>
        <fork>true</fork>
        <meminitial>512m</meminitial>
        <maxmem>2048m</maxmem>
    </configuration>
</plugin>
```

---

## 7. Maven Daemon

### 7.1 mvnd 설치

```bash
# macOS
brew install mvndaemon/tap/mvnd

# Linux (SDKMAN)
sdk install mvnd

# 또는 직접 다운로드
# https://github.com/apache/maven-mvnd/releases
```

### 7.2 mvnd 사용

```bash
# Maven Daemon으로 빌드
mvnd clean install

# 병렬 빌드
mvnd clean install -T 1C

# 상태 확인
mvnd --status
```

### 7.3 mvnd 장점

```
┌─────────────────────────────────────────────────────────────────┐
│                    Maven Daemon 장점                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   일반 Maven:                                                   │
│   ┌──────┐ ┌──────────────────────┐ ┌──────┐                  │
│   │ JVM  │→│ 플러그인 로드, 빌드   │→│ 종료 │                  │
│   │시작  │ │                      │ │      │                  │
│   └──────┘ └──────────────────────┘ └──────┘                  │
│   (매번 JVM 시작, 플러그인 로드)                                │
│                                                                 │
│   Maven Daemon:                                                 │
│   ┌──────────────────────────────────────────┐                 │
│   │        데몬 JVM (항상 실행 중)             │                 │
│   │  ┌────────┐ ┌────────┐ ┌────────┐       │                 │
│   │  │ 빌드 1 │ │ 빌드 2 │ │ 빌드 3 │       │                 │
│   │  └────────┘ └────────┘ └────────┘       │                 │
│   └──────────────────────────────────────────┘                 │
│   (JVM 재시작 없음, 캐시 유지)                                   │
│                                                                 │
│   성능 향상: 30-50% 빌드 시간 단축                               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 8. 캐싱

### 8.1 로컬 저장소 캐시

```xml
<!-- settings.xml -->
<settings>
    <!-- 로컬 저장소 위치 (SSD 권장) -->
    <localRepository>/fast-ssd/maven-repo</localRepository>
</settings>
```

### 8.2 CI 캐시 설정

```yaml
# GitHub Actions 예시
- name: Cache Maven packages
  uses: actions/cache@v4
  with:
    path: ~/.m2/repository
    key: ${{ runner.os }}-maven-${{ hashFiles('**/pom.xml') }}
    restore-keys: |
      ${{ runner.os }}-maven-
```

### 8.3 빌드 캐시 (Maven Build Cache Extension)

```xml
<!-- .mvn/extensions.xml -->
<extensions>
    <extension>
        <groupId>org.apache.maven.extensions</groupId>
        <artifactId>maven-build-cache-extension</artifactId>
        <version>1.0.1</version>
    </extension>
</extensions>
```

```xml
<!-- .mvn/build-cache-config.xml -->
<cache>
    <configuration>
        <enabled>true</enabled>
        <hashAlgorithm>SHA-256</hashAlgorithm>
    </configuration>
    <local>
        <maxBuildsCached>10</maxBuildsCached>
    </local>
</cache>
```

---

## 9. 최적화 체크리스트

### 9.1 즉시 적용 가능

| 최적화 | 명령/설정 | 효과 |
|--------|---------|------|
| 병렬 빌드 | `-T 1C` | 30-50% |
| 테스트 스킵 | `-DskipTests` | 20-40% |
| 오프라인 | `-o` | 10-20% |
| 선택적 빌드 | `-pl -am` | 가변적 |

### 9.2 설정 필요

| 최적화 | 설정 | 효과 |
|--------|------|------|
| Maven Daemon | mvnd 설치 | 30-50% |
| 테스트 병렬화 | Surefire 설정 | 20-40% |
| 빌드 캐시 | Extension 설정 | 50-70% |

### 9.3 권장 설정 조합

```bash
# 개발 중 (빠른 피드백)
mvnd clean install -DskipTests -T 1C

# PR 검증
mvnd clean verify -T 1C

# CI 전체 빌드
mvnd clean install -T 1C -Pci
```

---

## 정리

### 핵심 포인트

1. **병렬 빌드**
   - `-T 1C`: CPU 코어당 1스레드
   - 독립 모듈 동시 빌드

2. **선택적 빌드**
   - `-pl`: 특정 모듈
   - `-am/-amd`: 의존 관계 포함

3. **Maven Daemon**
   - JVM 재시작 없음
   - 30-50% 성능 향상

4. **캐싱**
   - 의존성 캐시
   - 빌드 결과 캐시

### 다음 단계

다음 챕터에서는 CI/CD 통합을 학습합니다.

---

## 연습 문제

1. `-T 1C` 옵션의 의미와 효과를 설명하세요.

2. 테스트를 병렬로 실행하는 Surefire 설정을 작성하세요.

3. Maven Daemon의 장점 3가지를 설명하세요.

4. CI 환경에서 의존성 캐싱을 설정하는 방법을 설명하세요.

---

## 참고 자료

- [Parallel Builds](https://cwiki.apache.org/confluence/display/MAVEN/Parallel+builds+in+Maven+3)
- [Maven Daemon](https://github.com/apache/maven-mvnd)
- [Maven Build Cache](https://maven.apache.org/extensions/maven-build-cache-extension/)
- [Surefire Parallel](https://maven.apache.org/surefire/maven-surefire-plugin/examples/fork-options-and-parallel-execution.html)

---

이전: [Chapter 19: Custom Plugins](19-custom-plugins.md) | 다음: [Chapter 21: CI/CD Integration](21-ci-cd-integration.md)
