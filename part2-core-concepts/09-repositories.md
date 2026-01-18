# Chapter 09: Repositories

> 저장소 설정과 관리

## 학습 목표

- Maven 저장소의 종류를 이해한다
- 저장소 설정 방법을 익힌다
- 사설 저장소(Nexus)를 설정할 수 있다
- 배포 설정을 이해한다

## 사전 요구사항

- Chapter 08 완료
- 의존성 해결 과정 이해

---

## 1. 저장소 개요

### 1.1 저장소란?

Maven **저장소**는 의존성(아티팩트)을 저장하고 공유하는 장소입니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                     Maven 저장소 구조                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   의존성 요청                                                    │
│       │                                                         │
│       ▼                                                         │
│   ┌──────────────────┐                                         │
│   │   로컬 저장소     │  ~/.m2/repository                       │
│   │   (Local)        │  캐시 역할                               │
│   └────────┬─────────┘                                         │
│            │ 없으면                                              │
│            ▼                                                    │
│   ┌──────────────────┐                                         │
│   │   원격 저장소     │                                         │
│   │   (Remote)       │                                         │
│   │                  │                                         │
│   │  ┌────────────┐  │                                         │
│   │  │ Central    │  │  repo.maven.apache.org                  │
│   │  │ Repository │  │  (기본 원격 저장소)                      │
│   │  └────────────┘  │                                         │
│   │                  │                                         │
│   │  ┌────────────┐  │                                         │
│   │  │ 사설 저장소 │  │  Nexus, Artifactory                     │
│   │  │ (Private)  │  │  회사 내부 저장소                        │
│   │  └────────────┘  │                                         │
│   │                  │                                         │
│   └──────────────────┘                                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 저장소 종류

| 종류 | 설명 | 위치 |
|------|------|------|
| **Local** | 로컬 캐시 | `~/.m2/repository` |
| **Central** | Maven 공식 저장소 | `repo.maven.apache.org` |
| **Remote** | 기타 원격 저장소 | 사설, 서드파티 등 |

---

## 2. 로컬 저장소

### 2.1 위치

```bash
# 기본 위치
~/.m2/repository/

# 위치 확인
mvn help:evaluate -Dexpression=settings.localRepository -q -DforceStdout
```

### 2.2 구조

```
~/.m2/repository/
├── org/
│   ├── springframework/
│   │   └── spring-core/
│   │       └── 6.1.5/
│   │           ├── spring-core-6.1.5.jar
│   │           ├── spring-core-6.1.5.pom
│   │           ├── spring-core-6.1.5.jar.sha1
│   │           └── _remote.repositories
│   └── apache/
│       └── maven/
└── com/
    └── example/
        └── my-lib/
            └── 1.0.0/
```

### 2.3 위치 변경

```xml
<!-- settings.xml -->
<settings>
    <localRepository>/custom/path/repository</localRepository>
</settings>
```

---

## 3. 원격 저장소

### 3.1 Central Repository

Maven의 기본 원격 저장소입니다.

```xml
<!-- Super POM에 정의됨 (자동 적용) -->
<repositories>
    <repository>
        <id>central</id>
        <name>Central Repository</name>
        <url>https://repo.maven.apache.org/maven2</url>
    </repository>
</repositories>
```

### 3.2 추가 저장소 설정

```xml
<!-- pom.xml -->
<repositories>
    <!-- Spring 마일스톤/스냅샷 -->
    <repository>
        <id>spring-milestones</id>
        <name>Spring Milestones</name>
        <url>https://repo.spring.io/milestone</url>
        <snapshots>
            <enabled>false</enabled>
        </snapshots>
    </repository>

    <!-- JBoss 저장소 -->
    <repository>
        <id>jboss-public</id>
        <url>https://repository.jboss.org/nexus/content/groups/public/</url>
    </repository>
</repositories>
```

### 3.3 플러그인 저장소

```xml
<pluginRepositories>
    <pluginRepository>
        <id>spring-plugins</id>
        <url>https://repo.spring.io/plugins-release/</url>
    </pluginRepository>
</pluginRepositories>
```

---

## 4. 저장소 설정 상세

### 4.1 설정 요소

```xml
<repository>
    <id>my-repo</id>                 <!-- 고유 ID -->
    <name>My Repository</name>       <!-- 표시 이름 -->
    <url>https://repo.example.com/maven2</url>
    <layout>default</layout>         <!-- 저장소 레이아웃 -->

    <!-- 릴리스 정책 -->
    <releases>
        <enabled>true</enabled>
        <updatePolicy>daily</updatePolicy>
        <checksumPolicy>warn</checksumPolicy>
    </releases>

    <!-- 스냅샷 정책 -->
    <snapshots>
        <enabled>true</enabled>
        <updatePolicy>always</updatePolicy>
        <checksumPolicy>fail</checksumPolicy>
    </snapshots>
</repository>
```

### 4.2 업데이트 정책

| 정책 | 설명 |
|------|------|
| `always` | 항상 최신 확인 |
| `daily` | 하루에 한 번 (기본값) |
| `interval:X` | X분마다 확인 |
| `never` | 확인 안 함 |

### 4.3 체크섬 정책

| 정책 | 설명 |
|------|------|
| `ignore` | 체크섬 무시 |
| `warn` | 경고만 출력 (기본값) |
| `fail` | 불일치 시 빌드 실패 |

---

## 5. 사설 저장소 (Nexus)

### 5.1 Nexus 저장소

회사 내부에서 사용하는 사설 저장소입니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                     Nexus 저장소 구성                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌──────────────────┐                                         │
│   │   maven-public   │ ← Group (통합 저장소)                    │
│   │   (group)        │                                         │
│   └────────┬─────────┘                                         │
│            │ 포함                                                │
│            ├──────────────────┐                                │
│            ▼                  ▼                                 │
│   ┌──────────────┐   ┌──────────────┐                         │
│   │maven-central │   │maven-releases│                         │
│   │  (proxy)     │   │  (hosted)    │                         │
│   └──────────────┘   └──────────────┘                         │
│            │                  │                                 │
│            ▼                  ▼                                 │
│   외부 Central 캐시   회사 내부 라이브러리                        │
│                                                                 │
│   ┌──────────────┐                                             │
│   │maven-snapshots│                                            │
│   │  (hosted)    │ ← 개발 중인 라이브러리                       │
│   └──────────────┘                                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 Nexus 설정

```xml
<!-- settings.xml -->
<settings>
    <mirrors>
        <mirror>
            <id>nexus</id>
            <mirrorOf>*</mirrorOf>  <!-- 모든 저장소를 Nexus로 -->
            <url>https://nexus.company.com/repository/maven-public/</url>
        </mirror>
    </mirrors>

    <servers>
        <server>
            <id>nexus</id>
            <username>deploy-user</username>
            <password>deploy-password</password>
        </server>
    </servers>
</settings>
```

### 5.3 mirrorOf 설정

| 값 | 설명 |
|----|------|
| `*` | 모든 저장소 |
| `central` | Central만 |
| `external:*` | 로컬이 아닌 모든 저장소 |
| `*,!repo1` | repo1 제외 모든 저장소 |

---

## 6. 배포 설정

### 6.1 distributionManagement

```xml
<!-- pom.xml -->
<distributionManagement>
    <!-- 릴리스 배포 -->
    <repository>
        <id>nexus-releases</id>
        <name>Releases Repository</name>
        <url>https://nexus.company.com/repository/maven-releases/</url>
    </repository>

    <!-- 스냅샷 배포 -->
    <snapshotRepository>
        <id>nexus-snapshots</id>
        <name>Snapshots Repository</name>
        <url>https://nexus.company.com/repository/maven-snapshots/</url>
    </snapshotRepository>
</distributionManagement>
```

### 6.2 인증 설정

```xml
<!-- settings.xml -->
<servers>
    <server>
        <id>nexus-releases</id>  <!-- pom의 repository id와 일치 -->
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

### 6.3 배포 실행

```bash
# 원격 저장소에 배포
mvn deploy

# 특정 저장소에만 배포
mvn deploy -DaltDeploymentRepository=id::url
```

---

## 7. 의존성 해결 순서

### 7.1 해결 프로세스

```
┌─────────────────────────────────────────────────────────────────┐
│                   의존성 해결 순서                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   1. 로컬 저장소 확인                                           │
│      ~/.m2/repository/                                          │
│            │                                                    │
│            ├── 있음 → 사용                                       │
│            │                                                    │
│            └── 없음 ↓                                           │
│                                                                 │
│   2. 원격 저장소 순회                                           │
│      pom.xml에 정의된 순서대로                                   │
│            │                                                    │
│            ├── Repository 1 → 없음                               │
│            ├── Repository 2 → 없음                               │
│            └── Repository 3 → 발견! → 다운로드                   │
│                                                                 │
│   3. 로컬 저장소에 캐시                                          │
│      다음 빌드부터는 로컬에서 사용                                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 7.2 캐시 갱신

```bash
# 강제로 원격 저장소에서 다운로드
mvn dependency:resolve -U

# SNAPSHOT 업데이트 강제
mvn clean install -U
```

---

## 8. settings.xml 종합

### 8.1 완성된 settings.xml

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
        <proxy>
            <id>company-proxy</id>
            <active>true</active>
            <protocol>http</protocol>
            <host>proxy.company.com</host>
            <port>8080</port>
            <nonProxyHosts>localhost|*.company.com</nonProxyHosts>
        </proxy>
    </proxies>

    <!-- 서버 인증 -->
    <servers>
        <server>
            <id>nexus-releases</id>
            <username>${env.NEXUS_USER}</username>
            <password>${env.NEXUS_PASSWORD}</password>
        </server>
        <server>
            <id>nexus-snapshots</id>
            <username>${env.NEXUS_USER}</username>
            <password>${env.NEXUS_PASSWORD}</password>
        </server>
    </servers>

    <!-- 미러 설정 -->
    <mirrors>
        <mirror>
            <id>nexus-mirror</id>
            <mirrorOf>*</mirrorOf>
            <url>https://nexus.company.com/repository/maven-public/</url>
        </mirror>
    </mirrors>

    <!-- 프로파일 -->
    <profiles>
        <profile>
            <id>nexus</id>
            <repositories>
                <repository>
                    <id>central</id>
                    <url>https://nexus.company.com/repository/maven-public/</url>
                    <releases><enabled>true</enabled></releases>
                    <snapshots><enabled>true</enabled></snapshots>
                </repository>
            </repositories>
            <pluginRepositories>
                <pluginRepository>
                    <id>central</id>
                    <url>https://nexus.company.com/repository/maven-public/</url>
                </pluginRepository>
            </pluginRepositories>
        </profile>
    </profiles>

    <!-- 활성 프로파일 -->
    <activeProfiles>
        <activeProfile>nexus</activeProfile>
    </activeProfiles>
</settings>
```

---

## 정리

### 핵심 포인트

1. **저장소 종류**
   - Local: 로컬 캐시
   - Central: Maven 공식
   - Remote: 사설, 서드파티

2. **사설 저장소**
   - Nexus, Artifactory 사용
   - 미러로 모든 요청 중앙화
   - 내부 라이브러리 관리

3. **배포 설정**
   - distributionManagement
   - servers로 인증 정보 설정
   - mvn deploy로 배포

### 다음 단계

다음 챕터에서는 속성(Properties) 활용을 학습합니다.

---

## 연습 문제

1. 로컬 저장소와 원격 저장소의 역할 차이를 설명하세요.

2. 회사 내 Nexus 저장소를 모든 요청의 미러로 설정하는 settings.xml을 작성하세요.

3. SNAPSHOT 의존성과 릴리스 의존성의 업데이트 정책 차이는?

4. `mvn deploy` 실행 시 필요한 설정을 나열하세요.

---

## 참고 자료

- [Introduction to Repositories](https://maven.apache.org/guides/introduction/introduction-to-repositories.html)
- [Settings Reference](https://maven.apache.org/settings.html)
- [Deploy Plugin](https://maven.apache.org/plugins/maven-deploy-plugin/)

---

이전: [Chapter 08: Plugins](08-plugins.md) | 다음: [Chapter 10: Properties](10-properties.md)
