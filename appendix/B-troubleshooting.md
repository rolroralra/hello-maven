# Appendix B: Troubleshooting

> Maven 문제 해결 가이드

---

## 1. 의존성 문제

### 1.1 의존성을 찾을 수 없음

**오류 메시지**:
```
[ERROR] Could not resolve dependencies for project com.example:myapp:jar:1.0.0:
Could not find artifact com.example:some-lib:jar:1.0.0 in central
```

**원인**:
- 의존성이 Maven Central에 없음
- 잘못된 좌표 (groupId, artifactId, version)
- 네트워크 문제

**해결책**:

```bash
# 1. 좌표 확인
# https://search.maven.org 에서 검색

# 2. 저장소 추가
```

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

```bash
# 3. 로컬 캐시 정리 후 재시도
rm -rf ~/.m2/repository/com/example/some-lib
mvn clean install -U
```

### 1.2 의존성 버전 충돌

**오류 메시지**:
```
java.lang.NoSuchMethodError: com.google.common.collect.ImmutableMap.of(...)
java.lang.ClassNotFoundException: org.slf4j.LoggerFactory
```

**진단**:
```bash
# 의존성 트리 확인
mvn dependency:tree

# 특정 의존성 필터
mvn dependency:tree -Dincludes=com.google.guava

# 충돌 분석
mvn dependency:analyze
```

**해결책**:

```xml
<!-- 버전 고정 -->
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.google.guava</groupId>
            <artifactId>guava</artifactId>
            <version>32.1.3-jre</version>
        </dependency>
    </dependencies>
</dependencyManagement>

<!-- 또는 특정 의존성 제외 -->
<dependency>
    <groupId>com.example</groupId>
    <artifactId>some-lib</artifactId>
    <version>1.0.0</version>
    <exclusions>
        <exclusion>
            <groupId>com.google.guava</groupId>
            <artifactId>guava</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

### 1.3 SNAPSHOT 업데이트 안됨

**현상**: SNAPSHOT 의존성이 최신 버전으로 업데이트되지 않음

**해결책**:
```bash
# SNAPSHOT 강제 업데이트
mvn clean install -U

# 또는 캐시 삭제
rm -rf ~/.m2/repository/com/example/my-snapshot
```

---

## 2. 컴파일 오류

### 2.1 Java 버전 불일치

**오류 메시지**:
```
[ERROR] Source option 17 is not supported. Use 11 or lower.
[ERROR] Target option 17 is not supported. Use 11 or lower.
```

**해결책**:

```xml
<properties>
    <maven.compiler.source>17</maven.compiler.source>
    <maven.compiler.target>17</maven.compiler.target>
    <!-- 또는 Java 9+ -->
    <maven.compiler.release>17</maven.compiler.release>
</properties>
```

```bash
# JAVA_HOME 확인
echo $JAVA_HOME
java -version

# 올바른 JDK 설정
export JAVA_HOME=/path/to/jdk17
```

### 2.2 인코딩 문제

**오류 메시지**:
```
[WARNING] File encoding has not been set, using platform encoding UTF-8
unmappable character for encoding...
```

**해결책**:

```xml
<properties>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
</properties>
```

### 2.3 어노테이션 프로세서 오류

**오류 메시지**:
```
cannot find symbol: class Generated
java.lang.NoClassDefFoundError: javax/annotation/processing/Processor
```

**해결책**:

```xml
<dependencies>
    <!-- Lombok -->
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <version>1.18.30</version>
        <scope>provided</scope>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>3.12.1</version>
            <configuration>
                <annotationProcessorPaths>
                    <path>
                        <groupId>org.projectlombok</groupId>
                        <artifactId>lombok</artifactId>
                        <version>1.18.30</version>
                    </path>
                </annotationProcessorPaths>
            </configuration>
        </plugin>
    </plugins>
</build>
```

---

## 3. 테스트 문제

### 3.1 테스트 실행 안됨

**현상**: 테스트 클래스가 실행되지 않음

**원인 및 해결책**:

```bash
# 1. 클래스 이름 확인 (기본: *Test.java)
# 파일명: UserServiceTest.java (O)
# 파일명: UserServiceTests.java (X - 기본 패턴 불일치)
```

```xml
<!-- 패턴 커스터마이징 -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <version>3.2.5</version>
    <configuration>
        <includes>
            <include>**/*Test.java</include>
            <include>**/*Tests.java</include>
            <include>**/Test*.java</include>
        </includes>
    </configuration>
</plugin>
```

### 3.2 테스트 타임아웃

**현상**: 테스트가 무한 대기 또는 타임아웃

**해결책**:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <configuration>
        <!-- 포크 타임아웃 (초) -->
        <forkedProcessTimeoutInSeconds>300</forkedProcessTimeoutInSeconds>
        <!-- 개별 테스트 타임아웃 -->
        <systemPropertyVariables>
            <junit.jupiter.execution.timeout.default>60s</junit.jupiter.execution.timeout.default>
        </systemPropertyVariables>
    </configuration>
</plugin>
```

### 3.3 통합 테스트 vs 단위 테스트

**현상**: 통합 테스트가 `mvn test`에서 실행됨

**해결책**:

```xml
<!-- Surefire: 단위 테스트 (*Test.java) -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <configuration>
        <excludes>
            <exclude>**/*IT.java</exclude>
            <exclude>**/*IntegrationTest.java</exclude>
        </excludes>
    </configuration>
</plugin>

<!-- Failsafe: 통합 테스트 (*IT.java) -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-failsafe-plugin</artifactId>
    <executions>
        <execution>
            <goals>
                <goal>integration-test</goal>
                <goal>verify</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

---

## 4. 플러그인 문제

### 4.1 플러그인 버전 경고

**경고 메시지**:
```
[WARNING] Using platform encoding (UTF-8) to copy filtered resources
[WARNING] Plugin version not locked down
```

**해결책**:

```xml
<build>
    <pluginManagement>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.12.1</version>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-resources-plugin</artifactId>
                <version>3.3.1</version>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.2.5</version>
            </plugin>
        </plugins>
    </pluginManagement>
</build>
```

### 4.2 플러그인 골 실행 실패

**오류 메시지**:
```
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.12.1:compile
```

**진단**:
```bash
# 상세 로그
mvn compile -X

# 플러그인 정보
mvn help:describe -Dplugin=compiler -Ddetail
```

---

## 5. 메모리 문제

### 5.1 OutOfMemoryError

**오류 메시지**:
```
java.lang.OutOfMemoryError: Java heap space
java.lang.OutOfMemoryError: GC overhead limit exceeded
java.lang.OutOfMemoryError: Metaspace
```

**해결책**:

```bash
# 환경 변수 설정
export MAVEN_OPTS="-Xmx2g -Xms1g -XX:+UseG1GC"

# 또는 .mvn/jvm.config 파일 생성
-Xmx2g
-Xms1g
-XX:+UseG1GC
-XX:MaxMetaspaceSize=512m
```

### 5.2 테스트 메모리 부족

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <configuration>
        <argLine>-Xmx1g -XX:+UseG1GC</argLine>
    </configuration>
</plugin>
```

---

## 6. 멀티 모듈 문제

### 6.1 모듈 순서 오류

**오류 메시지**:
```
[ERROR] Could not find artifact com.example:core:jar:1.0.0-SNAPSHOT
```

**원인**: 의존 모듈이 먼저 빌드되지 않음

**해결책**:
```bash
# 의존 모듈 포함 빌드
mvn install -pl api -am

# 또는 부모에서 전체 빌드
mvn install
```

### 6.2 순환 의존성

**오류 메시지**:
```
[ERROR] The project has a cyclic dependency: A -> B -> A
```

**해결책**:
1. 공통 모듈로 추출
2. 인터페이스 분리
3. 의존성 방향 재설계

```
Before: A ↔ B (순환)

After:
A → common (interfaces)
B → common (interfaces)
A → B (구현 의존)
```

### 6.3 버전 불일치

**현상**: 모듈 간 버전이 다름

**해결책**:
```xml
<!-- 부모 POM -->
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>${project.groupId}</groupId>
            <artifactId>core</artifactId>
            <version>${project.version}</version>
        </dependency>
    </dependencies>
</dependencyManagement>
```

---

## 7. 네트워크 문제

### 7.1 프록시 설정

**~/.m2/settings.xml**:
```xml
<settings>
    <proxies>
        <proxy>
            <id>http-proxy</id>
            <active>true</active>
            <protocol>http</protocol>
            <host>proxy.company.com</host>
            <port>8080</port>
            <username>user</username>
            <password>pass</password>
            <nonProxyHosts>localhost|127.0.0.1</nonProxyHosts>
        </proxy>
        <proxy>
            <id>https-proxy</id>
            <active>true</active>
            <protocol>https</protocol>
            <host>proxy.company.com</host>
            <port>8080</port>
        </proxy>
    </proxies>
</settings>
```

### 7.2 SSL 인증서 오류

**오류 메시지**:
```
PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException
```

**해결책**:
```bash
# 인증서 가져오기
keytool -import -trustcacerts -file cert.crt \
    -alias company-ca \
    -keystore $JAVA_HOME/lib/security/cacerts \
    -storepass changeit

# 또는 SSL 검증 비활성화 (권장하지 않음)
export MAVEN_OPTS="-Dmaven.wagon.http.ssl.insecure=true"
```

### 7.3 미러 설정

```xml
<settings>
    <mirrors>
        <mirror>
            <id>company-mirror</id>
            <mirrorOf>central</mirrorOf>
            <url>https://nexus.company.com/repository/maven-central/</url>
        </mirror>
    </mirrors>
</settings>
```

---

## 8. 캐시 문제

### 8.1 로컬 저장소 정리

```bash
# 특정 아티팩트 삭제
rm -rf ~/.m2/repository/com/example/corrupted-lib

# 전체 캐시 삭제 (주의)
rm -rf ~/.m2/repository

# Wrapper 캐시 삭제
rm -rf ~/.m2/wrapper/dists
```

### 8.2 강제 업데이트

```bash
# SNAPSHOT 강제 업데이트
mvn clean install -U

# 의존성 재다운로드
mvn dependency:purge-local-repository
mvn dependency:resolve
```

---

## 9. IDE 연동 문제

### 9.1 IntelliJ IDEA

```bash
# Maven 캐시 무효화
File → Invalidate Caches / Restart

# Maven 프로젝트 리임포트
View → Tool Windows → Maven → Reload All Maven Projects

# settings.xml 설정
Settings → Build, Execution, Deployment → Build Tools → Maven
→ User settings file: ~/.m2/settings.xml
```

### 9.2 Eclipse

```bash
# 프로젝트 업데이트
Right-click → Maven → Update Project (Alt+F5)

# 의존성 다운로드
Right-click → Maven → Download Sources
```

---

## 10. 디버깅 명령어 모음

```bash
# 상세 로그
mvn clean install -X

# 유효 POM 확인
mvn help:effective-pom

# 유효 설정 확인
mvn help:effective-settings

# 의존성 트리
mvn dependency:tree

# 의존성 분석
mvn dependency:analyze

# 시스템 정보
mvn help:system

# 플러그인 정보
mvn help:describe -Dplugin=<plugin> -Ddetail

# 빌드 스킵하고 버전만 확인
mvn -v
./mvnw -v
```

---

## 참고 자료

- [Maven FAQ](https://maven.apache.org/general.html)
- [Maven Dependency Plugin](https://maven.apache.org/plugins/maven-dependency-plugin/)
- [Stack Overflow - Maven](https://stackoverflow.com/questions/tagged/maven)

---

이전: [Appendix A: CLI Reference](A-cli-reference.md) | 다음: [Appendix C: Best Practices](C-best-practices.md)
