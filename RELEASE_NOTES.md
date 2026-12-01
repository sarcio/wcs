# 릴리스 노트

각 버전의 실행 파일은 같은 이름의 태그와 [wcs 저장소](https://github.com/sarcio/wcs)에 있습니다. 버전 번호는 버그 수정이면 끝자리, 기능이나 동작이 바뀌면 가운데 자리를 올립니다.

wcs는 WAS Configuration Scanner입니다. Apache httpd 전용이던 acval에서 확장되어 나왔고, httpd와 Tomcat, JEUS, WebtoB, WebLogic, WebSphere, iPlanet 설정을 분석합니다.

## v0.7.2 (2026-12-01)

제품별로 설정 파일의 형식이 조금 달라도 값을 빠뜨리지 않도록 고쳤습니다. 제품 지원 범위는 v0.7.0과 같습니다.

### Fixed
- WebLogic 8, iPlanet 6: 한 줄로 된 XML이나 작은따옴표를 쓴 속성에서 서버와 리스너가 빠지거나 오류로 끝나던 문제. 실제 XML 파서로 읽습니다.
- WebLogic 9: `w:server`처럼 이름 공간 접두어를 쓴 `config.xml`에서 서버가 빠지던 문제
- JEUS 6: 노드 디렉터리 경로로 `WEBMain.xml`을 찾지 못하던 문제, JVM 옵션이 하나뿐이면 오류로 끝나던 문제, DB 비밀번호를 그대로 출력하던 문제(이제 `(set, hidden)`). `WEBMain.xml`이 없으면 경고하고 넘어갑니다.
- JEUS 7, 8: `listen-port`, `listen-address`, `network-address`, `server-listener-ref`로 적힌 리스너의 포트와 주소가 빠지던 문제
- WebSphere 6: 마지막 데이터소스가 빠지던 문제, 서버 디렉터리(`nodes/NODE/servers/SERVER`)를 주면 오류로 끝나던 문제
- WebSphere 8.5: `resources.xml`의 루트가 `JDBCProvider`이면 데이터소스가 빠지던 문제, 데이터소스 URL의 `${변수}`를 치환하지 않던 문제
- Tomcat: `SSLEnabled`가 `true`가 아니어도 `secure="true"`이면 TLS가 켜졌다고 표시하던 문제
- WebLogic 12, 14: `<ssl>`에 `<enabled>`가 없으면 SSL이 켜졌다고 표시하던 문제
- Apache: include된 파일의 `Define`이 그 뒤의 줄에 적용되지 않던 문제, 탭으로 구분한 `Define`을 읽지 못하던 문제
- 없는 `-f`, `-sd` 경로나 끊긴 입력에도 성공(종료 코드 0)으로 끝나던 문제. 이제 각각 종료 코드 `1`, `2`입니다.

### Tested
- 로컬 JVM에서 `tests/audit_parsers.py` 64건(제품별 형식 차이, 오류 처리, 비밀값 미출력)과 `tests/verify.py` 12개 통과
- 실제 Java 5(Sun JRE 1.5.0_14)에서 `tests/java5/verify.sh` 통과, 이번에 고친 WebLogic 8, iPlanet 6, JEUS 6, WebSphere 6, WebLogic 9, JEUS 8, Apache 입력도 Java 5에서 확인
- 원래 읽히던 입력의 출력은 v0.7.1과 비교했습니다. WebLogic 8, iPlanet 6, WebLogic 9는 같고, WebSphere 6은 빠졌던 데이터소스가 추가된 것만 다릅니다.
- 샘플은 직접 만든 것이고 실제 서버의 설정 파일로는 확인하지 못했습니다.

## v0.7.1 (2026-12-01)

명령행 오류 처리와 Apache 설정 분석을 고쳤습니다. 제품 지원 범위는 v0.7.0과 같습니다.

### Changed
- 명령행: 알 수 없는 옵션이나 제품, 값이 빠진 옵션, 숫자가 아닌 PID와 표 너비는 오류 메시지를 출력하고 종료 코드 `2`로 끝납니다. 이전에는 오류 없이 넘어가거나 스택 트레이스가 나왔습니다.
- 동작하지 않는 `-ws`, `-wp`를 지정하면 오류로 종료합니다.
- 제품 이름은 로케일과 상관없이 대문자로 바꿉니다(터키어 로케일 대응).

### Fixed
- `httpd`: `Include`한 디렉터리 안의 심볼릭 링크가 순환하면 끝나지 않던 문제
- `httpd`: 줄 끝 `\`로 이어 쓴 지시자의 처리 오류와, 앞 파일의 이어 쓰기 상태가 다음 파일로 넘어가던 문제

### Tested
- 로컬 JVM에서 `tests/verify.py` 12개 통과(명령행 오류, Apache 이어 쓰기와 include 순환, 제품 샘플 10개와 비밀값 미출력)
- 실제 Java 5(Sun JRE 1.5.0_14)에서 `tests/java5/verify.sh` 통과
- 실제 서버의 설정 파일로는 확인하지 못한 제품은 v0.7.0과 같습니다. 자세한 내용은 아래 v0.7.0을 보세요.

## v0.7.0 (2026-12-01)

지원 제품을 넓혔습니다. 새로 추가한 제품은 공식 문서와 웹 자료를 근거로 만들었고, 실제 서버의 설정 파일로는 아직 확인하지 못했습니다(아래 Tested 참고).

### Added
- Apache HTTP Server 2.4: `IncludeOptional`, `Include`의 와일드카드와 디렉터리, `Define`과 `${NAME}` 치환, 서로를 include하는 경우 한 번만 읽기, 상대 경로를 `ServerRoot`와 설정 파일 폴더 기준으로 찾기
- Tomcat 9, 10.1 (`-t tomcat`, 7 이상): `server.xml`을 XML로 읽어 Connector(스레드, acceptCount, TLS, HTTP/2, AJP), Executor, 데이터소스 Resource, Host, Valve, Context를 표로 보여주고 기본값은 `(default)`로 표시. `-sd`로 `setenv.sh`의 JVM 옵션과 `catalina.jar`의 버전 읽기. AJP에 시크릿이 없거나 모든 주소에서 열려 있는 경우 등을 Check 표에 표시
- WebLogic 12c, 14c (`-t wls12`, `wls14`): `config.xml`, `config/jdbc/*-jdbc.xml`의 데이터소스, 동적 클러스터와 서버 템플릿, self-tuning 스레드 풀, JMS, `setDomainEnv.sh`의 JVM 옵션. `config.xml`에 없는 기본값은 `(default)`로 표시
- JEUS 7, 8 (`-t jus7`, `jus8`): `domain.xml`의 서버, 리스너와 스레드 풀, 클러스터, 데이터소스, 애플리케이션
- WebtoB 5 (`-t webtob5`): `http.m`의 NODE, SVRGROUP, SERVER, URI, VHOST, ALIAS, LOGGING, EXT
- WebSphere 8.0, 8.5 (`-t wsp85`): 셀, 노드, 서버, 포트, 스레드 풀, JVM, 로그, 클러스터, 데이터소스, 애플리케이션. `variables.xml` 변수 치환
- 새 제품 공통: 비밀번호와 암호화된 값은 출력하지 않고 설정 여부만 표시

### Changed
- 도움말(`-h`)의 제품 목록과 `-sd`의 긴 이름(`--serverdirectory`)을 실제와 맞췄습니다. 동작하지 않는 `-ws`, `-wp`는 표시했습니다.
- `httpd`: 파일이 없는 `Include`는 경고하고 넘어갑니다.

### Fixed
- `httpd`: `IncludeOptional`을 `Include`로 잘못 읽어 종료되던 문제, include된 파일이 다시 include하면 오류로 종료되던 문제, 없는 파일에서 오류로 종료되던 문제

### Tested
- 실제 Java 5(Sun JRE 1.5.0_14)에서 `tests/java5/verify.sh` 통과: httpd 2.4, Tomcat 9와 10.1, WebLogic 9, 12, 14, JEUS 7과 8, WebtoB 5, WebSphere 8.5의 샘플 설정과 비밀값이 출력되지 않는지 확인
- 샘플은 공식 문서와 웹 자료를 보고 직접 만든 것이라 **실제 서버의 설정 파일로는 확인하지 못했습니다.** 특히 JEUS 7과 8, WebtoB 5, WebSphere 8.5는 공식 문서 본문을 읽지 못했습니다. 실제 파일과 요소 이름이 다르면 값이 `(X) N/A`로 나오거나 빠질 수 있습니다.

## v0.6.4 (2026-12-01)

패키지 이름을 다른 sarc.io 도구와 같은 `io.sarc` 아래로 맞췄습니다.

### Changed
- 패키지를 `io.sarc.wcs`로 변경했습니다. 실행 클래스는 `io.sarc.wcs.Main`이고, 리소스(DTD, `httpdElements.properties`)는 `/io/sarc/wcs/...`에서 읽습니다. 기능과 출력은 그대로입니다.

### Tested
- 실제 Java 5(Sun JRE 1.5.0_14)에서 `tests/java5/verify.sh` 통과: 배너 버전, httpd, WebLogic 9

## v0.6.2 (2026-12-01)

v0.6.1에서 리소스를 찾지 못하던 문제를 고친 버전입니다.

### Fixed
- DTD와 `httpdElements.properties`를 acval 시절 경로(`/io/sarc/acval/...`)에서 찾아 실제 위치와 맞지 않던 문제

### Added
- `tests/java5/verify.sh`: Docker의 실제 Java 5에서 배너 버전, httpd, WebLogic 9를 확인합니다.

## v0.6.1 (2026-12-01)

2018-05-08 소스(버전 0.6.1, 빌드 20180508)를 처음 GitHub에 올린 버전입니다. 2017-04의 0.5.8에 WebSphere 6 지원(`wsp6`)이 더해진 상태입니다.

### Changed
- 소스를 `src/main/java`로 옮기고 `build.sh`, `VERSION`을 추가했습니다. 소스 내용은 그대로입니다.
- 원본처럼 Java 5 클래스 파일(버전 49)로 빌드합니다. JDK 9 이상에서는 `--release 7`로 컴파일한 뒤 클래스 버전을 패치하고, `tools/check-java5.sh`가 Java 6 이상 문법과 API를 막습니다.

### Not tested
- httpd와 WebLogic 9만 확인했습니다. Tomcat, JEUS 6, WebLogic 8, WebSphere 6, iPlanet 6/7, Java 프로세스(`-p`)는 아직 확인하지 않았습니다.
