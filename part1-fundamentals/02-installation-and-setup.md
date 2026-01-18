# Chapter 02: Installation & Setup

> Maven 설치와 환경 설정

## 학습 목표

- Maven을 설치하고 환경 변수를 설정할 수 있다
- Maven Wrapper의 개념과 장점을 이해한다
- settings.xml을 통한 Maven 설정을 이해한다
- IDE에서 Maven을 설정할 수 있다

## 사전 요구사항

- JDK 설치 (Java 8 이상, 권장 Java 21)
- 터미널/명령줄 기본 사용법

---

## 1. Maven 설치

### 1.1 설치 방법

Maven을 설치하는 방법은 여러 가지가 있습니다.

#### macOS (Homebrew)

```bash
# Homebrew로 설치 (권장)
brew install maven

# 버전 확인
mvn -v
```

#### Windows (Chocolatey)

```powershell
# Chocolatey로 설치
choco install maven

# 버전 확인
mvn -v
```

#### 수동 설치 (모든 OS)

```bash
# 1. Maven 다운로드
wget https://dlcdn.apache.org/maven/maven-3/3.9.6/binaries/apache-maven-3.9.6-bin.tar.gz

# 2. 압축 해제
tar -xzf apache-maven-3.9.6-bin.tar.gz

# 3. 적절한 위치로 이동
sudo mv apache-maven-3.9.6 /opt/maven

# 4. 환경 변수 설정 (~/.bashrc 또는 ~/.zshrc)
export M2_HOME=/opt/maven
export PATH=$PATH:$M2_HOME/bin
```

### 1.2 설치 확인

```bash
# Maven 버전 확인
mvn -v

# 출력 예시
Apache Maven 3.9.6 (bc0240f3c744dd6b6ec2920b3cd08dcc295161ae)
Maven home: /opt/homebrew/Cellar/maven/3.9.6/libexec
Java version: 21.0.2, vendor: Eclipse Adoptium
Default locale: ko_KR, platform encoding: UTF-8
OS name: "mac os x", version: "14.3", arch: "aarch64", family: "mac"
```

### 1.3 환경 변수

Maven이 사용하는 주요 환경 변수:

| 환경 변수 | 설명 | 기본값 |
|---------|------|--------|
| `JAVA_HOME` | JDK 설치 경로 | - |
| `M2_HOME` | Maven 설치 경로 | - |
| `MAVEN_HOME` | M2_HOME과 동일 | - |
| `MAVEN_OPTS` | JVM 옵션 | - |
| `MAVEN_USER_HOME` | Maven 사용자 디렉토리 | `~/.m2` |

```bash
# MAVEN_OPTS 예시 - 메모리 설정
export MAVEN_OPTS="-Xmx1024m -XX:MaxMetaspaceSize=512m"
```

---

## 2. Maven Wrapper

### 2.1 Maven Wrapper란?

Maven Wrapper는 프로젝트에 Maven을 포함시켜 **동일한 버전**으로 빌드할 수 있게 해주는 도구입니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                     Maven Wrapper 동작 원리                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ./mvnw build                                                  │
│       │                                                         │
│       ▼                                                         │
│   ┌─────────────────────┐                                      │
│   │ Maven 설치 확인      │                                      │
│   └─────────────────────┘                                      │
│       │                                                         │
│       ├── 설치됨 → 지정된 버전의 Maven 사용                      │
│       │                                                         │
│       └── 미설치 → 자동 다운로드 후 사용                         │
│                │                                                │
│                ▼                                                │
│   ~/.m2/wrapper/dists/apache-maven-{version}/                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 Wrapper의 장점

1. **버전 통일**: 팀원 모두 동일한 Maven 버전 사용
2. **환경 독립**: 로컬에 Maven 설치 불필요
3. **CI/CD 편의**: 빌드 서버에서 별도 설치 불필요
4. **프로젝트 이식성**: 프로젝트만 클론하면 바로 빌드 가능

### 2.3 Wrapper 설정

```bash
# 기존 프로젝트에 Wrapper 추가
mvn wrapper:wrapper

# 특정 버전으로 Wrapper 생성
mvn wrapper:wrapper -Dmaven=3.9.6
```

### 2.4 Wrapper 파일 구조

```
project/
├── mvnw                           # Unix 실행 스크립트
├── mvnw.cmd                       # Windows 실행 스크립트
└── .mvn/
    └── wrapper/
        ├── maven-wrapper.jar      # Wrapper JAR
        └── maven-wrapper.properties  # 버전 설정
```

**maven-wrapper.properties**
```properties
distributionUrl=https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven/3.9.6/apache-maven-3.9.6-bin.zip
wrapperUrl=https://repo.maven.apache.org/maven2/org/apache/maven/wrapper/maven-wrapper/3.2.0/maven-wrapper-3.2.0.jar
```

### 2.5 Wrapper 사용

```bash
# Unix/Linux/macOS
./mvnw clean install

# Windows
mvnw.cmd clean install

# 권한 문제 해결 (Unix)
chmod +x mvnw
```

---

## 3. settings.xml 설정

### 3.1 설정 파일 위치

Maven은 두 가지 위치에서 설정을 읽습니다:

| 위치 | 파일 | 범위 |
|-----|------|------|
| 전역 | `${maven.home}/conf/settings.xml` | 모든 사용자 |
| 사용자 | `~/.m2/settings.xml` | 현재 사용자만 |

사용자 설정이 전역 설정을 오버라이드합니다.

### 3.2 settings.xml 기본 구조

```xml
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.2.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.2.0
                              https://maven.apache.org/xsd/settings-1.2.0.xsd">

    <!-- 로컬 저장소 위치 -->
    <localRepository>${user.home}/.m2/repository</localRepository>

    <!-- 오프라인 모드 -->
    <offline>false</offline>

    <!-- 프록시 설정 -->
    <proxies>
        <!-- 프록시 설정 -->
    </proxies>

    <!-- 서버 인증 정보 -->
    <servers>
        <!-- 서버 인증 설정 -->
    </servers>

    <!-- 미러 저장소 -->
    <mirrors>
        <!-- 미러 설정 -->
    </mirrors>

    <!-- 프로파일 -->
    <profiles>
        <!-- 프로파일 설정 -->
    </profiles>

    <!-- 활성화할 프로파일 -->
    <activeProfiles>
        <!-- 활성 프로파일 -->
    </activeProfiles>
</settings>
```

### 3.3 주요 설정 예시

#### 로컬 저장소 변경

```xml
<localRepository>/custom/path/repository</localRepository>
```

#### 프록시 설정

```xml
<proxies>
    <proxy>
        <id>company-proxy</id>
        <active>true</active>
        <protocol>http</protocol>
        <host>proxy.company.com</host>
        <port>8080</port>
        <username>proxyuser</username>
        <password>proxypass</password>
        <nonProxyHosts>localhost|127.0.0.1</nonProxyHosts>
    </proxy>
</proxies>
```

#### 서버 인증 설정

```xml
<servers>
    <server>
        <id>nexus-releases</id>
        <username>deploy-user</username>
        <password>deploy-password</password>
    </server>
    <server>
        <id>nexus-snapshots</id>
        <username>deploy-user</username>
        <password>deploy-password</password>
    </server>
</servers>
```

#### 미러 저장소 설정

```xml
<mirrors>
    <mirror>
        <id>nexus-mirror</id>
        <mirrorOf>central</mirrorOf>
        <name>Nexus Mirror</name>
        <url>https://nexus.company.com/repository/maven-public/</url>
    </mirror>
</mirrors>
```

---

## 4. 로컬 저장소

### 4.1 로컬 저장소란?

로컬 저장소는 Maven이 다운로드한 의존성을 캐시하는 로컬 디렉토리입니다.

```
~/.m2/
├── repository/                    # 로컬 저장소
│   ├── org/
│   │   ├── springframework/
│   │   │   └── spring-core/
│   │   │       └── 6.1.5/
│   │   │           ├── spring-core-6.1.5.jar
│   │   │           ├── spring-core-6.1.5.pom
│   │   │           └── spring-core-6.1.5.jar.sha1
│   │   └── apache/
│   │       └── maven/
│   │           └── plugins/
│   └── com/
│       └── example/
│           └── my-library/
└── settings.xml                   # 사용자 설정
```

### 4.2 저장소 관리

```bash
# 로컬 저장소 위치 확인
mvn help:evaluate -Dexpression=settings.localRepository -q -DforceStdout

# 특정 의존성 삭제 (재다운로드 필요 시)
rm -rf ~/.m2/repository/org/springframework

# 전체 로컬 저장소 삭제 (주의!)
rm -rf ~/.m2/repository/*
```

### 4.3 오프라인 모드

네트워크 없이 빌드해야 할 때:

```bash
# 오프라인 모드로 빌드
mvn -o clean install

# settings.xml에서 설정
<offline>true</offline>
```

---

## 5. IDE 설정

### 5.1 IntelliJ IDEA

IntelliJ IDEA는 Maven을 기본적으로 지원합니다.

#### Maven 설정 확인

1. **File → Settings → Build, Execution, Deployment → Build Tools → Maven**
2. Maven home path 설정
3. User settings file 지정

```
┌─────────────────────────────────────────────────────────────────┐
│                    IntelliJ Maven 설정                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Maven home path:  /opt/homebrew/Cellar/maven/3.9.6/libexec    │
│                    ☑ Use Maven wrapper                          │
│                                                                 │
│  User settings file: ~/.m2/settings.xml                        │
│                      ☑ Override                                 │
│                                                                 │
│  Local repository:  ~/.m2/repository                           │
│                      ☐ Override                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

#### Maven 프로젝트 가져오기

1. **File → Open** 선택
2. `pom.xml` 파일이 있는 디렉토리 선택
3. "Open as Project" 선택
4. Maven 프로젝트로 자동 인식

### 5.2 VS Code

VS Code에서는 확장 프로그램을 설치해야 합니다.

```
Extension Pack for Java
├── Language Support for Java
├── Debugger for Java
├── Test Runner for Java
├── Maven for Java          ← Maven 지원
├── Project Manager for Java
└── IntelliCode
```

---

## 6. 설정 확인

### 6.1 유효 설정 확인

```bash
# 유효한 settings.xml 내용 확인
mvn help:effective-settings

# 특정 설정 값 확인
mvn help:evaluate -Dexpression=settings.localRepository
```

### 6.2 시스템 정보 확인

```bash
# Maven 시스템 정보
mvn -v

# 상세 시스템 속성
mvn help:system
```

### 6.3 의존성 해결 테스트

```bash
# 의존성 다운로드 테스트
mvn dependency:resolve

# 의존성 트리 확인
mvn dependency:tree
```

---

## 정리

### 핵심 포인트

1. **Maven 설치**
   - 패키지 관리자 또는 수동 설치
   - 환경 변수 설정 (M2_HOME, PATH)

2. **Maven Wrapper**
   - 프로젝트별 Maven 버전 고정
   - `./mvnw` 명령으로 사용
   - 팀 협업과 CI/CD에 필수

3. **settings.xml**
   - 전역 설정과 사용자 설정
   - 저장소, 프록시, 인증 설정
   - 프로파일 관리

### 다음 단계

다음 챕터에서는 첫 번째 Maven 프로젝트를 생성합니다.

---

## 연습 문제

1. Maven Wrapper의 장점 3가지를 설명하세요.

2. settings.xml의 전역 설정 파일과 사용자 설정 파일의 경로를 작성하세요.

3. 다음 명령의 차이점을 설명하세요:
   - `mvn clean install`
   - `./mvnw clean install`

4. 프록시 환경에서 Maven을 사용하려면 어떤 설정이 필요한가요?

---

## 참고 자료

- [Maven 설치 가이드](https://maven.apache.org/install.html)
- [Maven Wrapper 가이드](https://maven.apache.org/wrapper/)
- [Settings Reference](https://maven.apache.org/settings.html)

---

이전: [Chapter 01: Introduction](01-introduction.md) | 다음: [Chapter 03: First Project](03-first-project.md)
