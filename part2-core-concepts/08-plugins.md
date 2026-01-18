# Chapter 08: Plugins

> 플러그인 시스템 이해

## 학습 목표

- Maven 플러그인의 역할을 이해한다
- 플러그인 설정 방법을 익힌다
- 주요 플러그인을 사용할 수 있다
- 플러그인 Goal을 Phase에 바인딩할 수 있다

## 사전 요구사항

- Chapter 07 완료
- 빌드 라이프사이클 이해

---

## 1. 플러그인 개요

### 1.1 플러그인이란?

Maven의 모든 빌드 작업은 **플러그인**에 의해 수행됩니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                      Maven 플러그인                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Maven Core                                                    │
│       │                                                         │
│       │  라이프사이클 정의 + 플러그인 실행                        │
│       │                                                         │
│       ▼                                                         │
│   ┌─────────────────────────────────────────────────┐          │
│   │                 Plugins                          │          │
│   │                                                  │          │
│   │  ┌─────────┐  ┌─────────┐  ┌─────────┐         │          │
│   │  │compiler │  │surefire │  │  jar    │  ...    │          │
│   │  │ plugin  │  │ plugin  │  │ plugin  │         │          │
│   │  └─────────┘  └─────────┘  └─────────┘         │          │
│   │                                                  │          │
│   │  각 플러그인은 하나 이상의 Goal 제공              │          │
│   └─────────────────────────────────────────────────┘          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 플러그인 유형

| 유형 | 설명 | 예시 |
|------|------|------|
| **Build Plugin** | 빌드 과정에서 실행 | compiler, surefire, jar |
| **Reporting Plugin** | 사이트 문서 생성 | javadoc, surefire-report |

---

## 2. 핵심 플러그인

### 2.1 Clean 플러그인

target 디렉토리를 삭제합니다.

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-clean-plugin</artifactId>
    <version>3.3.2</version>
    <configuration>
        <filesets>
            <fileset>
                <directory>logs</directory>  <!-- 추가 삭제 대상 -->
            </fileset>
        </filesets>
    </configuration>
</plugin>
```

### 2.2 Compiler 플러그인

Java 소스 코드를 컴파일합니다.

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <version>3.12.1</version>
    <configuration>
        <source>21</source>
        <target>21</target>
        <encoding>UTF-8</encoding>
        <compilerArgs>
            <arg>-parameters</arg>  <!-- 메서드 파라미터명 유지 -->
        </compilerArgs>
    </configuration>
</plugin>
```

**Java 버전 설정 방법**

```xml
<!-- 방법 1: properties 사용 (권장) -->
<properties>
    <maven.compiler.source>21</maven.compiler.source>
    <maven.compiler.target>21</maven.compiler.target>
</properties>

<!-- 방법 2: release 속성 (Java 9+) -->
<properties>
    <maven.compiler.release>21</maven.compiler.release>
</properties>

<!-- 방법 3: 플러그인 설정 -->
<configuration>
    <release>21</release>
</configuration>
```

### 2.3 Surefire 플러그인

단위 테스트를 실행합니다.

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <version>3.2.5</version>
    <configuration>
        <includes>
            <include>**/*Test.java</include>
            <include>**/*Tests.java</include>
        </includes>
        <excludes>
            <exclude>**/*IntegrationTest.java</exclude>
        </excludes>
        <argLine>-Xmx1024m</argLine>
    </configuration>
</plugin>
```

### 2.4 Failsafe 플러그인

통합 테스트를 실행합니다.

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-failsafe-plugin</artifactId>
    <version>3.2.5</version>
    <executions>
        <execution>
            <goals>
                <goal>integration-test</goal>
                <goal>verify</goal>
            </goals>
        </execution>
    </executions>
    <configuration>
        <includes>
            <include>**/*IT.java</include>
            <include>**/*IntegrationTest.java</include>
        </includes>
    </configuration>
</plugin>
```

### 2.5 JAR 플러그인

JAR 파일을 생성합니다.

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-jar-plugin</artifactId>
    <version>3.3.0</version>
    <configuration>
        <archive>
            <manifest>
                <mainClass>com.example.App</mainClass>
                <addClasspath>true</addClasspath>
            </manifest>
            <manifestEntries>
                <Built-By>My Team</Built-By>
                <Build-Time>${maven.build.timestamp}</Build-Time>
            </manifestEntries>
        </archive>
    </configuration>
</plugin>
```

---

## 3. 플러그인 설정

### 3.1 설정 구조

```xml
<build>
    <plugins>
        <plugin>
            <groupId>그룹ID</groupId>
            <artifactId>아티팩트ID</artifactId>
            <version>버전</version>

            <!-- 전역 설정 -->
            <configuration>
                ...
            </configuration>

            <!-- 실행 설정 -->
            <executions>
                <execution>
                    <id>실행ID</id>
                    <phase>바인딩할 Phase</phase>
                    <goals>
                        <goal>실행할 Goal</goal>
                    </goals>
                    <configuration>
                        <!-- 이 실행에만 적용되는 설정 -->
                    </configuration>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

### 3.2 실행(Execution) 설정

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-antrun-plugin</artifactId>
    <version>3.1.0</version>
    <executions>
        <!-- 컴파일 후 메시지 출력 -->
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

        <!-- 패키징 후 메시지 출력 -->
        <execution>
            <id>package-message</id>
            <phase>package</phase>
            <goals>
                <goal>run</goal>
            </goals>
            <configuration>
                <target>
                    <echo>Package created!</echo>
                </target>
            </configuration>
        </execution>
    </executions>
</plugin>
```

---

## 4. 유용한 플러그인

### 4.1 Resources 플러그인

리소스 파일을 복사하고 필터링합니다.

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-resources-plugin</artifactId>
    <version>3.3.1</version>
    <configuration>
        <encoding>UTF-8</encoding>
        <nonFilteredFileExtensions>
            <nonFilteredFileExtension>pdf</nonFilteredFileExtension>
            <nonFilteredFileExtension>png</nonFilteredFileExtension>
        </nonFilteredFileExtensions>
    </configuration>
</plugin>
```

### 4.2 Source 플러그인

소스 JAR을 생성합니다.

```xml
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
```

### 4.3 JavaDoc 플러그인

JavaDoc을 생성합니다.

```xml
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
    <configuration>
        <doclint>none</doclint>
        <quiet>true</quiet>
    </configuration>
</plugin>
```

### 4.4 Shade 플러그인

의존성을 포함한 Fat JAR을 생성합니다.

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <version>3.5.2</version>
    <executions>
        <execution>
            <phase>package</phase>
            <goals>
                <goal>shade</goal>
            </goals>
            <configuration>
                <transformers>
                    <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                        <mainClass>com.example.App</mainClass>
                    </transformer>
                </transformers>
            </configuration>
        </execution>
    </executions>
</plugin>
```

### 4.5 Exec 플러그인

Java 클래스를 직접 실행합니다.

```xml
<plugin>
    <groupId>org.codehaus.mojo</groupId>
    <artifactId>exec-maven-plugin</artifactId>
    <version>3.1.1</version>
    <configuration>
        <mainClass>com.example.App</mainClass>
        <arguments>
            <argument>arg1</argument>
            <argument>arg2</argument>
        </arguments>
    </configuration>
</plugin>
```

```bash
# 실행
mvn exec:java
```

---

## 5. 플러그인 정보 확인

### 5.1 플러그인 도움말

```bash
# 플러그인 정보 조회
mvn help:describe -Dplugin=compiler

# 상세 정보
mvn help:describe -Dplugin=compiler -Ddetail

# 특정 Goal 정보
mvn help:describe -Dplugin=compiler -Dgoal=compile -Ddetail
```

### 5.2 유효 플러그인 설정

```bash
# Effective POM에서 플러그인 확인
mvn help:effective-pom | grep -A 50 "<plugins>"
```

---

## 6. 플러그인 관리

### 6.1 pluginManagement

부모 POM에서 플러그인 버전을 관리합니다.

```xml
<!-- 부모 POM -->
<build>
    <pluginManagement>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.12.1</version>
                <configuration>
                    <release>21</release>
                </configuration>
            </plugin>
        </plugins>
    </pluginManagement>
</build>

<!-- 자식 POM: 버전 생략 가능 -->
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <!-- version은 부모에서 상속 -->
        </plugin>
    </plugins>
</build>
```

### 6.2 기본 플러그인 바인딩

JAR 패키징의 기본 바인딩:

| Phase | Plugin:Goal |
|-------|-------------|
| process-resources | resources:resources |
| compile | compiler:compile |
| process-test-resources | resources:testResources |
| test-compile | compiler:testCompile |
| test | surefire:test |
| package | jar:jar |
| install | install:install |
| deploy | deploy:deploy |

---

## 7. Spring Boot 플러그인

### 7.1 설정

```xml
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
    <version>3.2.5</version>
    <executions>
        <execution>
            <goals>
                <goal>repackage</goal>
            </goals>
        </execution>
    </executions>
    <configuration>
        <mainClass>com.example.Application</mainClass>
        <layers>
            <enabled>true</enabled>  <!-- Docker 레이어 최적화 -->
        </layers>
    </configuration>
</plugin>
```

### 7.2 사용

```bash
# 실행 가능한 JAR 생성
mvn package

# 애플리케이션 실행
mvn spring-boot:run

# 빌드 정보 생성
mvn spring-boot:build-info
```

---

## 8. 실습: 플러그인 설정

```xml
<build>
    <plugins>
        <!-- Compiler -->
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>3.12.1</version>
            <configuration>
                <release>21</release>
                <compilerArgs>
                    <arg>-parameters</arg>
                </compilerArgs>
            </configuration>
        </plugin>

        <!-- Surefire (단위 테스트) -->
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-surefire-plugin</artifactId>
            <version>3.2.5</version>
        </plugin>

        <!-- JAR -->
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-jar-plugin</artifactId>
            <version>3.3.0</version>
            <configuration>
                <archive>
                    <manifest>
                        <mainClass>com.example.App</mainClass>
                    </manifest>
                </archive>
            </configuration>
        </plugin>

        <!-- Source JAR -->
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
    </plugins>
</build>
```

---

## 정리

### 핵심 포인트

1. **플러그인의 역할**
   - 모든 빌드 작업은 플러그인이 수행
   - Goal: 플러그인의 작업 단위
   - Phase에 바인딩되어 실행

2. **주요 플러그인**
   - compiler: 컴파일
   - surefire: 테스트
   - jar: JAR 생성
   - shade: Fat JAR

3. **플러그인 관리**
   - pluginManagement로 버전 통합
   - execution으로 Phase 바인딩
   - configuration으로 설정

### 다음 단계

다음 챕터에서는 저장소 설정을 학습합니다.

---

## 연습 문제

1. 플러그인의 Goal과 Phase의 관계를 설명하세요.

2. maven-surefire-plugin과 maven-failsafe-plugin의 차이점은?

3. Fat JAR을 생성하는 플러그인과 설정을 작성하세요.

4. pluginManagement의 역할과 사용 이유를 설명하세요.

---

## 참고 자료

- [Maven Plugins](https://maven.apache.org/plugins/)
- [Plugin Developers Centre](https://maven.apache.org/plugin-developers/)
- [Configuring Plugins](https://maven.apache.org/guides/mini/guide-configuring-plugins.html)

---

이전: [Chapter 07: Dependencies](07-dependencies.md) | 다음: [Chapter 09: Repositories](09-repositories.md)
