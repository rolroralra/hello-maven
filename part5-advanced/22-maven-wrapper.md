# Chapter 22: Maven Wrapper

> Maven Wrapper 설정과 활용

## 학습 목표

- Maven Wrapper의 필요성을 이해한다
- Maven Wrapper를 생성하고 설정할 수 있다
- 팀 프로젝트에서 Wrapper를 활용할 수 있다
- Wrapper 업그레이드를 수행할 수 있다

## 사전 요구사항

- Chapter 21 완료
- Maven 기본 사용법 이해

---

## 1. Maven Wrapper 개요

### 1.1 Wrapper란?

**Maven Wrapper**는 프로젝트에 Maven을 내장하여 별도 설치 없이 빌드할 수 있게 해주는 도구입니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                   Maven Wrapper 동작                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Maven 미설치 환경                                              │
│   ┌──────────────────────────────────────────┐                 │
│   │  $ ./mvnw clean install                  │                 │
│   │                                          │                 │
│   │  1. maven-wrapper.properties 읽기        │                 │
│   │     → Maven 버전 확인                    │                 │
│   │                                          │                 │
│   │  2. ~/.m2/wrapper/dists/ 확인           │                 │
│   │     → Maven 바이너리 존재 여부           │                 │
│   │                                          │                 │
│   │  3. 없으면 자동 다운로드                 │                 │
│   │     → 지정된 버전 Maven 설치             │                 │
│   │                                          │                 │
│   │  4. 다운로드된 Maven으로 빌드 실행       │                 │
│   └──────────────────────────────────────────┘                 │
│                                                                 │
│   장점:                                                         │
│   • Maven 사전 설치 불필요                                       │
│   • 모든 개발자/CI가 동일 버전 사용                               │
│   • 프로젝트와 함께 버전 관리                                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 Wrapper vs 설치형 Maven

| 항목 | 설치형 Maven | Maven Wrapper |
|------|-------------|---------------|
| 설치 | 필요 | 불필요 |
| 버전 관리 | 개별 관리 | 프로젝트별 관리 |
| 버전 일관성 | 보장 안됨 | 보장됨 |
| CI/CD | Maven 설치 필요 | 바로 사용 가능 |
| 업그레이드 | 각자 수동 | 프로젝트와 함께 |

---

## 2. Wrapper 생성

### 2.1 wrapper:wrapper 명령

```bash
# 기본 Wrapper 생성 (최신 버전)
mvn wrapper:wrapper

# 특정 Maven 버전 지정
mvn wrapper:wrapper -Dmaven=3.9.6

# 배포 URL 지정 (사설 저장소)
mvn wrapper:wrapper \
    -Dmaven=3.9.6 \
    -DdistributionUrl=https://nexus.company.com/repository/maven-dist/apache-maven-3.9.6-bin.zip
```

### 2.2 생성되는 파일

```
my-project/
├── .mvn/
│   └── wrapper/
│       ├── maven-wrapper.jar          # Wrapper 실행 JAR
│       └── maven-wrapper.properties   # Wrapper 설정
├── mvnw                               # Unix/Linux/macOS 스크립트
└── mvnw.cmd                           # Windows 스크립트
```

### 2.3 maven-wrapper.properties

```properties
# Maven 다운로드 URL
distributionUrl=https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven/3.9.6/apache-maven-3.9.6-bin.zip

# 체크섬 검증 (선택)
distributionSha256Sum=6eedd2cae3626d6ad3a5c9ee324bd265853d64297f07f033430755200f19c13b

# Wrapper JAR 다운로드 URL (선택)
wrapperUrl=https://repo.maven.apache.org/maven2/org/apache/maven/wrapper/maven-wrapper/3.2.0/maven-wrapper-3.2.0.jar
```

---

## 3. Wrapper 사용

### 3.1 기본 사용

```bash
# Unix/Linux/macOS
./mvnw clean install

# Windows
mvnw.cmd clean install

# 또는
mvnw clean install
```

### 3.2 실행 권한 (Unix 계열)

```bash
# 실행 권한 부여
chmod +x mvnw

# 또는 Git에서 관리
git update-index --chmod=+x mvnw
```

### 3.3 Wrapper 옵션

```bash
# 상세 출력
./mvnw -X clean install

# 오프라인 모드
./mvnw -o clean install

# 병렬 빌드
./mvnw -T 1C clean install

# 모든 일반 Maven 옵션 사용 가능
./mvnw clean install -DskipTests -Pproduction
```

---

## 4. Wrapper 구성

### 4.1 다운로드 캐시

```
~/.m2/wrapper/dists/
└── apache-maven-3.9.6-bin/
    └── 2vp97j3p7ls8tn8ad2b7f7h6/
        └── apache-maven-3.9.6/
            ├── bin/
            ├── lib/
            └── ...
```

### 4.2 사설 저장소 설정

```properties
# maven-wrapper.properties
distributionUrl=https://nexus.company.com/repository/maven-dist/apache-maven-3.9.6-bin.zip
```

### 4.3 프록시 설정

```bash
# 환경 변수로 프록시 설정
export MAVEN_OPTS="-Dhttp.proxyHost=proxy.company.com -Dhttp.proxyPort=8080"
./mvnw clean install
```

### 4.4 인증이 필요한 경우

```xml
<!-- settings.xml -->
<servers>
    <server>
        <id>maven-wrapper</id>
        <username>user</username>
        <password>password</password>
    </server>
</servers>
```

```properties
# maven-wrapper.properties
distributionUrl=https://nexus.company.com/repository/maven-dist/apache-maven-3.9.6-bin.zip
wrapperAuthentication=maven-wrapper
```

---

## 5. Wrapper 업그레이드

### 5.1 Maven 버전 업그레이드

```bash
# 최신 버전으로 업그레이드
mvn wrapper:wrapper -Dmaven=3.9.6

# 또는 properties 파일 직접 수정
# distributionUrl의 버전 변경
```

### 5.2 Wrapper 자체 업그레이드

```bash
# Wrapper JAR 및 스크립트 업데이트
mvn wrapper:wrapper

# 변경 확인
git diff .mvn/wrapper/
git diff mvnw mvnw.cmd
```

### 5.3 체크섬 업데이트

```bash
# SHA256 체크섬 계산
sha256sum apache-maven-3.9.6-bin.zip

# maven-wrapper.properties에 추가
distributionSha256Sum=6eedd2cae3626d6ad3a5c9ee324bd265853d64297f07f033430755200f19c13b
```

---

## 6. 팀 프로젝트에서 Wrapper

### 6.1 Git 설정

```gitignore
# .gitignore
# Wrapper 파일은 커밋해야 함
# 아래는 Wrapper가 아닌 일반 파일 제외
target/
*.class
*.log
.idea/
*.iml
```

### 6.2 커밋할 파일

```bash
# Wrapper 파일 커밋
git add .mvn/wrapper/maven-wrapper.jar
git add .mvn/wrapper/maven-wrapper.properties
git add mvnw
git add mvnw.cmd

git commit -m "Add Maven Wrapper 3.9.6"
```

### 6.3 CI/CD에서 Wrapper 사용

```yaml
# GitHub Actions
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

      # Maven 설정 불필요 - Wrapper 사용
      - name: Build with Maven Wrapper
        run: ./mvnw -B verify
```

```groovy
// Jenkinsfile
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                // Maven 설치 불필요
                sh './mvnw -B clean install'
            }
        }
    }
}
```

---

## 7. 문제 해결

### 7.1 일반적인 문제

| 문제 | 해결책 |
|------|--------|
| Permission denied | `chmod +x mvnw` |
| Connection refused | 프록시/방화벽 확인 |
| Checksum mismatch | `distributionSha256Sum` 확인 |
| Download failed | URL/인증 설정 확인 |

### 7.2 디버깅

```bash
# 상세 로그 출력
./mvnw -X clean install

# Wrapper 다운로드만 테스트
./mvnw --version

# 환경 확인
./mvnw help:system
```

### 7.3 캐시 클리어

```bash
# Wrapper 캐시 삭제
rm -rf ~/.m2/wrapper/dists/

# 다시 다운로드
./mvnw --version
```

---

## 8. 실습: Wrapper 설정

### 8.1 새 프로젝트에 Wrapper 추가

```bash
# 프로젝트 생성
mvn archetype:generate \
    -DgroupId=com.example \
    -DartifactId=my-app \
    -DarchetypeArtifactId=maven-archetype-quickstart \
    -DinteractiveMode=false

cd my-app

# Wrapper 생성
mvn wrapper:wrapper -Dmaven=3.9.6

# 확인
./mvnw --version
# Apache Maven 3.9.6
```

### 8.2 기존 프로젝트에 Wrapper 추가

```bash
cd existing-project

# Wrapper 생성
mvn wrapper:wrapper -Dmaven=3.9.6

# Git 커밋
git add .mvn/ mvnw mvnw.cmd
git commit -m "Add Maven Wrapper 3.9.6

- Ensures consistent Maven version across all environments
- No pre-installed Maven required"

# 푸시
git push
```

### 8.3 사설 저장소 Wrapper

```bash
# 사설 저장소 URL로 Wrapper 생성
mvn wrapper:wrapper \
    -Dmaven=3.9.6 \
    -DdistributionUrl=https://nexus.company.com/repository/maven-dist/apache-maven-3.9.6-bin.zip

# maven-wrapper.properties 확인
cat .mvn/wrapper/maven-wrapper.properties
```

---

## 9. Best Practices

### 9.1 Wrapper 사용 권장 사항

```
┌─────────────────────────────────────────────────────────────────┐
│                  Wrapper Best Practices                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ✅ 권장                                                        │
│   • 모든 프로젝트에 Wrapper 포함                                 │
│   • Wrapper 파일 Git 커밋                                        │
│   • CI/CD에서 Wrapper 사용                                       │
│   • 체크섬 검증 활성화                                           │
│   • README에 Wrapper 사용법 문서화                               │
│                                                                 │
│   ❌ 피해야 함                                                    │
│   • Wrapper 파일 .gitignore에 추가                              │
│   • 개발자마다 다른 Maven 버전 사용                              │
│   • CI에서 설치형 Maven 사용                                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 9.2 README 템플릿

```markdown
# My Project

## Prerequisites

- JDK 21+
- (Maven is included via Maven Wrapper)

## Building

```bash
# Unix/Linux/macOS
./mvnw clean install

# Windows
mvnw.cmd clean install
```

## Maven Version

This project uses Maven Wrapper with Maven 3.9.6.
No local Maven installation required.
```

---

## 정리

### 핵심 포인트

1. **Maven Wrapper 장점**
   - Maven 사전 설치 불필요
   - 팀 전체 동일 버전 보장
   - CI/CD 환경 단순화

2. **생성 및 사용**
   - `mvn wrapper:wrapper` 로 생성
   - `./mvnw` 로 실행
   - `.mvn/wrapper/` 디렉토리 관리

3. **팀 프로젝트**
   - Wrapper 파일 Git 커밋
   - CI/CD에서 Wrapper 사용
   - 체크섬으로 무결성 검증

### Part 5 완료

Part 5에서 고급 주제를 학습했습니다. 다음 Part에서는 실습 프로젝트를 진행합니다.

---

## 연습 문제

1. Maven Wrapper의 장점 3가지를 설명하세요.

2. `mvn wrapper:wrapper -Dmaven=3.9.6` 명령이 생성하는 파일들을 나열하세요.

3. 사설 저장소를 사용하는 Wrapper 설정 방법을 설명하세요.

4. CI/CD 파이프라인에서 Wrapper를 사용하는 것이 권장되는 이유는?

---

## 참고 자료

- [Maven Wrapper](https://maven.apache.org/wrapper/)
- [Wrapper Plugin](https://maven.apache.org/plugins/maven-wrapper-plugin/)
- [GitHub - takari/maven-wrapper](https://github.com/takari/maven-wrapper) (Legacy)

---

이전: [Chapter 21: CI/CD Integration](21-ci-cd-integration.md) | 다음: [Part 6: Practice](../part6-practice/23-practice-project.md)
