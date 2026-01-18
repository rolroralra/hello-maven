# Appendix A: CLI Reference

> Maven 명령행 도구 레퍼런스

---

## 1. 기본 명령어 구조

```bash
mvn [options] [<goal(s)>] [<phase(s)>]
```

---

## 2. 생명주기 페이즈

### 2.1 Clean 생명주기

| 페이즈 | 설명 |
|--------|------|
| `pre-clean` | 클린 전 작업 |
| `clean` | 빌드 산출물 삭제 |
| `post-clean` | 클린 후 작업 |

### 2.2 Default 생명주기

| 페이즈 | 설명 |
|--------|------|
| `validate` | 프로젝트 유효성 검증 |
| `initialize` | 빌드 상태 초기화 |
| `generate-sources` | 소스 생성 |
| `process-sources` | 소스 처리 |
| `generate-resources` | 리소스 생성 |
| `process-resources` | 리소스를 대상 디렉토리로 복사 |
| `compile` | 소스 코드 컴파일 |
| `process-classes` | 컴파일된 클래스 후처리 |
| `generate-test-sources` | 테스트 소스 생성 |
| `process-test-sources` | 테스트 소스 처리 |
| `generate-test-resources` | 테스트 리소스 생성 |
| `process-test-resources` | 테스트 리소스 복사 |
| `test-compile` | 테스트 소스 컴파일 |
| `process-test-classes` | 테스트 클래스 후처리 |
| `test` | 단위 테스트 실행 |
| `prepare-package` | 패키징 준비 |
| `package` | JAR/WAR 등으로 패키징 |
| `pre-integration-test` | 통합 테스트 전 설정 |
| `integration-test` | 통합 테스트 실행 |
| `post-integration-test` | 통합 테스트 후 정리 |
| `verify` | 패키지 검증 |
| `install` | 로컬 저장소에 설치 |
| `deploy` | 원격 저장소에 배포 |

### 2.3 Site 생명주기

| 페이즈 | 설명 |
|--------|------|
| `pre-site` | 사이트 생성 전 |
| `site` | 프로젝트 사이트 생성 |
| `post-site` | 사이트 생성 후 |
| `site-deploy` | 사이트 배포 |

---

## 3. 주요 옵션

### 3.1 일반 옵션

| 옵션 | 설명 | 예시 |
|------|------|------|
| `-h, --help` | 도움말 출력 | `mvn -h` |
| `-v, --version` | 버전 정보 | `mvn -v` |
| `-B, --batch-mode` | 배치 모드 (비대화형) | `mvn -B install` |
| `-q, --quiet` | 오류만 출력 | `mvn -q install` |
| `-X, --debug` | 디버그 출력 | `mvn -X install` |
| `-e, --errors` | 오류 스택트레이스 | `mvn -e install` |

### 3.2 빌드 옵션

| 옵션 | 설명 | 예시 |
|------|------|------|
| `-DskipTests` | 테스트 실행 스킵 | `mvn package -DskipTests` |
| `-Dmaven.test.skip=true` | 테스트 컴파일/실행 스킵 | `mvn package -Dmaven.test.skip=true` |
| `-Dtest=TestName` | 특정 테스트만 실행 | `mvn test -Dtest=UserServiceTest` |
| `-T, --threads` | 병렬 빌드 스레드 | `mvn install -T 4` |
| `-o, --offline` | 오프라인 모드 | `mvn -o package` |
| `-U, --update-snapshots` | SNAPSHOT 강제 업데이트 | `mvn -U install` |

### 3.3 프로파일 옵션

| 옵션 | 설명 | 예시 |
|------|------|------|
| `-P, --activate-profiles` | 프로파일 활성화 | `mvn package -Pproduction` |
| `-P !profile` | 프로파일 비활성화 | `mvn package -P !dev` |

### 3.4 프로젝트 선택 옵션

| 옵션 | 설명 | 예시 |
|------|------|------|
| `-pl, --projects` | 특정 모듈 선택 | `mvn install -pl api,web` |
| `-am, --also-make` | 의존 모듈 포함 | `mvn install -pl api -am` |
| `-amd, --also-make-dependents` | 의존받는 모듈 포함 | `mvn install -pl core -amd` |
| `-rf, --resume-from` | 특정 모듈부터 시작 | `mvn install -rf :web` |

### 3.5 설정 파일 옵션

| 옵션 | 설명 | 예시 |
|------|------|------|
| `-s, --settings` | settings.xml 지정 | `mvn install -s custom-settings.xml` |
| `-gs, --global-settings` | 전역 settings.xml | `mvn install -gs /path/to/settings.xml` |
| `-f, --file` | POM 파일 지정 | `mvn install -f other-pom.xml` |

---

## 4. 자주 사용하는 명령어

### 4.1 빌드 명령어

```bash
# 클린 빌드
mvn clean install

# 빠른 빌드 (테스트 스킵)
mvn clean install -DskipTests

# 병렬 빌드
mvn clean install -T 1C

# 오프라인 빌드
mvn clean install -o

# 디버그 빌드
mvn clean install -X
```

### 4.2 테스트 명령어

```bash
# 전체 테스트
mvn test

# 특정 테스트
mvn test -Dtest=UserServiceTest

# 패턴 매칭
mvn test -Dtest=*ServiceTest

# 테스트 제외
mvn test -Dtest=!SlowTest

# 통합 테스트
mvn verify

# 테스트 그룹 (JUnit 5 태그)
mvn test -Dgroups=fast
```

### 4.3 의존성 명령어

```bash
# 의존성 트리
mvn dependency:tree

# 특정 의존성 필터
mvn dependency:tree -Dincludes=org.springframework

# 의존성 분석
mvn dependency:analyze

# 의존성 해결
mvn dependency:resolve

# 오프라인용 다운로드
mvn dependency:go-offline

# 의존성 복사
mvn dependency:copy-dependencies
```

### 4.4 플러그인 명령어

```bash
# 플러그인 도움말
mvn help:describe -Dplugin=compiler

# 플러그인 골 목록
mvn help:describe -Dplugin=compiler -Ddetail

# 유효 POM 출력
mvn help:effective-pom

# 유효 설정 출력
mvn help:effective-settings

# 시스템 속성 출력
mvn help:system
```

### 4.5 프로젝트 생성

```bash
# 아키타입으로 프로젝트 생성
mvn archetype:generate

# quickstart 아키타입
mvn archetype:generate \
    -DarchetypeGroupId=org.apache.maven.archetypes \
    -DarchetypeArtifactId=maven-archetype-quickstart \
    -DarchetypeVersion=1.4

# 웹앱 아키타입
mvn archetype:generate \
    -DarchetypeGroupId=org.apache.maven.archetypes \
    -DarchetypeArtifactId=maven-archetype-webapp \
    -DarchetypeVersion=1.4
```

---

## 5. Maven Wrapper

### 5.1 생성

```bash
# Wrapper 생성
mvn wrapper:wrapper

# 특정 버전
mvn wrapper:wrapper -Dmaven=3.9.6
```

### 5.2 사용

```bash
# Unix/Linux/macOS
./mvnw clean install

# Windows
mvnw.cmd clean install
```

---

## 6. 시스템 속성

### 6.1 빌드 관련

| 속성 | 설명 | 기본값 |
|------|------|--------|
| `maven.compiler.source` | 소스 버전 | - |
| `maven.compiler.target` | 타겟 버전 | - |
| `maven.compiler.release` | 릴리스 버전 (Java 9+) | - |
| `project.build.sourceEncoding` | 소스 인코딩 | 플랫폼 기본 |

### 6.2 테스트 관련

| 속성 | 설명 | 기본값 |
|------|------|--------|
| `skipTests` | 테스트 실행 스킵 | false |
| `maven.test.skip` | 테스트 컴파일/실행 스킵 | false |
| `maven.test.failure.ignore` | 실패 무시 | false |
| `surefire.useFile` | 파일 리포트 | true |

### 6.3 배포 관련

| 속성 | 설명 | 기본값 |
|------|------|--------|
| `maven.deploy.skip` | 배포 스킵 | false |
| `maven.install.skip` | 설치 스킵 | false |
| `maven.javadoc.skip` | Javadoc 스킵 | false |
| `maven.source.skip` | 소스 JAR 스킵 | false |

---

## 7. 환경 변수

| 변수 | 설명 | 예시 |
|------|------|------|
| `MAVEN_HOME` | Maven 설치 디렉토리 | `/usr/local/maven` |
| `M2_HOME` | Maven 설치 (레거시) | `/usr/local/maven` |
| `MAVEN_OPTS` | JVM 옵션 | `-Xmx2g -XX:+UseG1GC` |
| `MAVEN_ARGS` | 기본 Maven 인자 | `-B -q` |

---

## 8. 종료 코드

| 코드 | 의미 |
|------|------|
| 0 | 성공 |
| 1 | 빌드 실패 |
| 2 | POM 오류 |

---

## 참고 자료

- [Maven CLI Reference](https://maven.apache.org/ref/current/maven-embedder/cli.html)
- [Maven Plugins](https://maven.apache.org/plugins/)
- [Maven Properties](https://maven.apache.org/pom.html#Properties)

---

다음: [Appendix B: Troubleshooting](B-troubleshooting.md)
