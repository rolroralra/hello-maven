# Chapter 21: CI/CD Integration

> CI/CD 파이프라인과 Maven 통합

## 학습 목표

- Maven을 CI/CD 파이프라인에 통합할 수 있다
- GitHub Actions로 Maven 빌드를 자동화할 수 있다
- Jenkins Pipeline에서 Maven을 사용할 수 있다
- 배포 자동화를 설정할 수 있다

## 사전 요구사항

- Chapter 20 완료
- CI/CD 기본 개념 이해
- Git 사용 경험

---

## 1. CI/CD 개요

### 1.1 Maven과 CI/CD

```
┌─────────────────────────────────────────────────────────────────┐
│                    CI/CD 파이프라인                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌──────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐    │
│   │ Code │───▶│   Build  │───▶│   Test   │───▶│  Deploy  │    │
│   │ Push │    │   (mvn)  │    │  (mvn)   │    │  (mvn)   │    │
│   └──────┘    └──────────┘    └──────────┘    └──────────┘    │
│                                                                 │
│   Maven 역할:                                                   │
│   • Continuous Integration: mvn verify                         │
│   • Continuous Delivery: mvn deploy                            │
│   • Release: mvn release                                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 주요 CI/CD 도구

| 도구 | 특징 |
|------|------|
| **GitHub Actions** | GitHub 통합, YAML 설정 |
| **Jenkins** | 자체 호스팅, 풍부한 플러그인 |
| **GitLab CI** | GitLab 통합, Docker 네이티브 |
| **CircleCI** | 클라우드 기반, 빠른 설정 |

---

## 2. GitHub Actions

### 2.1 기본 워크플로우

```yaml
# .github/workflows/maven.yml
name: Java CI with Maven

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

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
        cache: maven

    - name: Build with Maven
      run: mvn -B verify --file pom.xml

    - name: Upload coverage to Codecov
      uses: codecov/codecov-action@v4
```

### 2.2 캐싱 최적화

```yaml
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

    - name: Cache Maven packages
      uses: actions/cache@v4
      with:
        path: |
          ~/.m2/repository
          ~/.m2/wrapper
        key: ${{ runner.os }}-maven-${{ hashFiles('**/pom.xml') }}
        restore-keys: |
          ${{ runner.os }}-maven-

    - name: Build and Test
      run: mvn -B verify
```

### 2.3 멀티 모듈 빌드

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        module: [core, api, web]

    steps:
    - uses: actions/checkout@v4

    - name: Set up JDK 21
      uses: actions/setup-java@v4
      with:
        java-version: '21'
        distribution: 'temurin'
        cache: maven

    - name: Build module
      run: mvn -B install -pl ${{ matrix.module }} -am
```

### 2.4 릴리스 워크플로우

```yaml
# .github/workflows/release.yml
name: Release

on:
  push:
    tags:
      - 'v*'

jobs:
  release:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v4

    - name: Set up JDK 21
      uses: actions/setup-java@v4
      with:
        java-version: '21'
        distribution: 'temurin'
        cache: maven
        server-id: ossrh
        server-username: MAVEN_USERNAME
        server-password: MAVEN_PASSWORD
        gpg-private-key: ${{ secrets.GPG_PRIVATE_KEY }}
        gpg-passphrase: MAVEN_GPG_PASSPHRASE

    - name: Build and Deploy
      run: mvn -B deploy -P release
      env:
        MAVEN_USERNAME: ${{ secrets.OSSRH_USERNAME }}
        MAVEN_PASSWORD: ${{ secrets.OSSRH_TOKEN }}
        MAVEN_GPG_PASSPHRASE: ${{ secrets.GPG_PASSPHRASE }}

    - name: Create GitHub Release
      uses: softprops/action-gh-release@v1
      with:
        files: target/*.jar
```

---

## 3. Jenkins Pipeline

### 3.1 Declarative Pipeline

```groovy
// Jenkinsfile
pipeline {
    agent any

    tools {
        maven 'Maven-3.9'
        jdk 'JDK-21'
    }

    environment {
        MAVEN_OPTS = '-Xmx1024m'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'mvn -B clean compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn -B test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Package') {
            steps {
                sh 'mvn -B package -DskipTests'
            }
            post {
                success {
                    archiveArtifacts artifacts: 'target/*.jar'
                }
            }
        }

        stage('Deploy') {
            when {
                branch 'main'
            }
            steps {
                sh 'mvn -B deploy -DskipTests'
            }
        }
    }

    post {
        always {
            cleanWs()
        }
        failure {
            mail to: 'team@example.com',
                 subject: "Build Failed: ${currentBuild.fullDisplayName}",
                 body: "Check console output at ${env.BUILD_URL}"
        }
    }
}
```

### 3.2 멀티 모듈 Pipeline

```groovy
pipeline {
    agent any

    stages {
        stage('Build All') {
            parallel {
                stage('Core') {
                    steps {
                        sh 'mvn -B install -pl core'
                    }
                }
                stage('API') {
                    steps {
                        sh 'mvn -B install -pl api -am'
                    }
                }
            }
        }

        stage('Integration Test') {
            steps {
                sh 'mvn -B verify -pl web -am'
            }
        }
    }
}
```

### 3.3 Maven 설정 관리

```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                configFileProvider([
                    configFile(fileId: 'maven-settings', variable: 'MAVEN_SETTINGS')
                ]) {
                    sh 'mvn -B -s $MAVEN_SETTINGS clean deploy'
                }
            }
        }
    }
}
```

---

## 4. GitLab CI

### 4.1 기본 설정

```yaml
# .gitlab-ci.yml
image: maven:3.9-eclipse-temurin-21

variables:
  MAVEN_OPTS: "-Dmaven.repo.local=.m2/repository"
  MAVEN_CLI_OPTS: "-B --errors --fail-at-end"

cache:
  key: ${CI_COMMIT_REF_SLUG}
  paths:
    - .m2/repository/

stages:
  - build
  - test
  - deploy

build:
  stage: build
  script:
    - mvn $MAVEN_CLI_OPTS compile

test:
  stage: test
  script:
    - mvn $MAVEN_CLI_OPTS test
  artifacts:
    reports:
      junit:
        - target/surefire-reports/TEST-*.xml

deploy:
  stage: deploy
  script:
    - mvn $MAVEN_CLI_OPTS deploy
  only:
    - main
```

---

## 5. 배포 자동화

### 5.1 Nexus 배포

```xml
<!-- pom.xml -->
<distributionManagement>
    <repository>
        <id>nexus-releases</id>
        <url>https://nexus.example.com/repository/maven-releases/</url>
    </repository>
    <snapshotRepository>
        <id>nexus-snapshots</id>
        <url>https://nexus.example.com/repository/maven-snapshots/</url>
    </snapshotRepository>
</distributionManagement>
```

```yaml
# GitHub Actions
- name: Deploy to Nexus
  run: mvn -B deploy -DskipTests
  env:
    MAVEN_USERNAME: ${{ secrets.NEXUS_USERNAME }}
    MAVEN_PASSWORD: ${{ secrets.NEXUS_PASSWORD }}
```

### 5.2 Maven Central 배포

```xml
<!-- pom.xml -->
<distributionManagement>
    <snapshotRepository>
        <id>ossrh</id>
        <url>https://s01.oss.sonatype.org/content/repositories/snapshots</url>
    </snapshotRepository>
    <repository>
        <id>ossrh</id>
        <url>https://s01.oss.sonatype.org/service/local/staging/deploy/maven2/</url>
    </repository>
</distributionManagement>

<profiles>
    <profile>
        <id>release</id>
        <build>
            <plugins>
                <!-- GPG 서명 -->
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-gpg-plugin</artifactId>
                    <version>3.1.0</version>
                    <executions>
                        <execution>
                            <id>sign-artifacts</id>
                            <phase>verify</phase>
                            <goals>
                                <goal>sign</goal>
                            </goals>
                        </execution>
                    </executions>
                </plugin>

                <!-- 소스 JAR -->
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-source-plugin</artifactId>
                    <version>3.3.0</version>
                    <executions>
                        <execution>
                            <id>attach-sources</id>
                            <goals>
                                <goal>jar-no-fork</goal>
                            </goals>
                        </execution>
                    </executions>
                </plugin>

                <!-- JavaDoc JAR -->
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-javadoc-plugin</artifactId>
                    <version>3.6.3</version>
                    <executions>
                        <execution>
                            <id>attach-javadocs</id>
                            <goals>
                                <goal>jar</goal>
                            </goals>
                        </execution>
                    </executions>
                </plugin>

                <!-- Nexus Staging -->
                <plugin>
                    <groupId>org.sonatype.plugins</groupId>
                    <artifactId>nexus-staging-maven-plugin</artifactId>
                    <version>1.6.13</version>
                    <extensions>true</extensions>
                    <configuration>
                        <serverId>ossrh</serverId>
                        <nexusUrl>https://s01.oss.sonatype.org/</nexusUrl>
                        <autoReleaseAfterClose>true</autoReleaseAfterClose>
                    </configuration>
                </plugin>
            </plugins>
        </build>
    </profile>
</profiles>
```

### 5.3 Docker 이미지 배포

```yaml
# GitHub Actions
- name: Build Docker Image
  run: |
    mvn -B package -DskipTests
    docker build -t myapp:${{ github.sha }} .

- name: Push to Registry
  run: |
    echo ${{ secrets.DOCKER_PASSWORD }} | docker login -u ${{ secrets.DOCKER_USERNAME }} --password-stdin
    docker push myapp:${{ github.sha }}
```

```xml
<!-- Jib 플러그인 사용 -->
<plugin>
    <groupId>com.google.cloud.tools</groupId>
    <artifactId>jib-maven-plugin</artifactId>
    <version>3.4.1</version>
    <configuration>
        <to>
            <image>registry.example.com/myapp</image>
            <tags>
                <tag>latest</tag>
                <tag>${project.version}</tag>
            </tags>
        </to>
    </configuration>
</plugin>
```

```bash
# Jib으로 Docker 빌드 및 푸시
mvn jib:build
```

---

## 6. 버전 관리

### 6.1 Maven Release Plugin

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-release-plugin</artifactId>
    <version>3.0.1</version>
    <configuration>
        <tagNameFormat>v@{project.version}</tagNameFormat>
        <autoVersionSubmodules>true</autoVersionSubmodules>
        <releaseProfiles>release</releaseProfiles>
    </configuration>
</plugin>
```

```bash
# 릴리스 준비
mvn release:prepare

# 릴리스 수행
mvn release:perform

# 롤백
mvn release:rollback
```

### 6.2 자동 버전 관리

```yaml
# GitHub Actions with semantic versioning
- name: Semantic Release
  uses: cycjimmy/semantic-release-action@v4
  with:
    extra_plugins: |
      @semantic-release/changelog
      @semantic-release/git
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

---

## 7. 품질 게이트

### 7.1 SonarQube 통합

```yaml
# GitHub Actions
- name: SonarQube Scan
  run: |
    mvn -B verify sonar:sonar \
      -Dsonar.projectKey=my-project \
      -Dsonar.host.url=${{ secrets.SONAR_HOST_URL }} \
      -Dsonar.login=${{ secrets.SONAR_TOKEN }}
```

### 7.2 커버리지 게이트

```xml
<!-- JaCoCo 설정 -->
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.11</version>
    <executions>
        <execution>
            <id>prepare-agent</id>
            <goals>
                <goal>prepare-agent</goal>
            </goals>
        </execution>
        <execution>
            <id>check</id>
            <goals>
                <goal>check</goal>
            </goals>
            <configuration>
                <rules>
                    <rule>
                        <element>BUNDLE</element>
                        <limits>
                            <limit>
                                <counter>LINE</counter>
                                <value>COVEREDRATIO</value>
                                <minimum>0.80</minimum>
                            </limit>
                        </limits>
                    </rule>
                </rules>
            </configuration>
        </execution>
    </executions>
</plugin>
```

---

## 8. 완성된 파이프라인 예시

### 8.1 GitHub Actions 전체 워크플로우

```yaml
# .github/workflows/ci-cd.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]
  release:
    types: [published]

env:
  JAVA_VERSION: '21'
  MAVEN_OPTS: '-Xmx1024m'

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK
        uses: actions/setup-java@v4
        with:
          java-version: ${{ env.JAVA_VERSION }}
          distribution: 'temurin'
          cache: maven

      - name: Build
        run: mvn -B compile

      - name: Test
        run: mvn -B test

      - name: Upload coverage
        uses: codecov/codecov-action@v4

  security:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - uses: actions/checkout@v4

      - name: OWASP Dependency Check
        run: mvn -B dependency-check:check

  quality:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - uses: actions/checkout@v4

      - name: SonarQube Analysis
        run: mvn -B sonar:sonar
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}

  deploy-snapshot:
    runs-on: ubuntu-latest
    needs: [build, security, quality]
    if: github.ref == 'refs/heads/develop'
    steps:
      - uses: actions/checkout@v4

      - name: Deploy Snapshot
        run: mvn -B deploy -DskipTests
        env:
          MAVEN_USERNAME: ${{ secrets.NEXUS_USERNAME }}
          MAVEN_PASSWORD: ${{ secrets.NEXUS_PASSWORD }}

  deploy-release:
    runs-on: ubuntu-latest
    needs: [build, security, quality]
    if: github.event_name == 'release'
    steps:
      - uses: actions/checkout@v4

      - name: Deploy Release
        run: mvn -B deploy -P release -DskipTests
        env:
          MAVEN_USERNAME: ${{ secrets.OSSRH_USERNAME }}
          MAVEN_PASSWORD: ${{ secrets.OSSRH_TOKEN }}
          MAVEN_GPG_PASSPHRASE: ${{ secrets.GPG_PASSPHRASE }}
```

---

## 정리

### 핵심 포인트

1. **GitHub Actions**
   - YAML 기반 설정
   - 캐싱으로 빌드 최적화
   - 매트릭스 빌드 지원

2. **Jenkins**
   - Declarative Pipeline
   - 풍부한 플러그인 생태계
   - 자체 호스팅 가능

3. **배포 자동화**
   - Nexus/Maven Central 배포
   - Docker 이미지 빌드
   - 릴리스 자동화

### 다음 단계

다음 챕터에서는 Maven Wrapper를 학습합니다.

---

## 연습 문제

1. GitHub Actions에서 Maven 의존성을 캐싱하는 설정을 작성하세요.

2. Jenkins Pipeline에서 멀티 모듈 프로젝트를 병렬로 빌드하는 방법은?

3. Maven Central에 배포하기 위해 필요한 설정 3가지를 설명하세요.

4. 품질 게이트를 적용하는 CI/CD 파이프라인을 설계해 보세요.

---

## 참고 자료

- [GitHub Actions - Java with Maven](https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-java-with-maven)
- [Jenkins Pipeline](https://www.jenkins.io/doc/book/pipeline/)
- [Maven Release Plugin](https://maven.apache.org/maven-release/maven-release-plugin/)
- [Publishing to Maven Central](https://central.sonatype.org/publish/publish-guide/)

---

이전: [Chapter 20: Build Optimization](20-build-optimization.md) | 다음: [Chapter 22: Maven Wrapper](22-maven-wrapper.md)
