# 릴리스 노트

각 버전의 실행 파일은 같은 이름의 태그와 [wcs 저장소](https://github.com/sarcio/wcs)에 있습니다. 버전 번호는 버그 수정이면 끝자리, 기능이나 동작이 바뀌면 가운데 자리를 올립니다.

wcs는 WAS Configuration Scanner입니다. Apache httpd 전용이던 acval에서 확장되어 나왔고, httpd와 Tomcat, JEUS, WebtoB, WebLogic, WebSphere, iPlanet 설정을 분석합니다.

## v0.7.18 (2026-12-07)

JEUS 5, 6(`jus6`)이 실제 설치본에서 오류로 끝나던 문제와 `-t java_process`의 잘못된 동작을 고쳤습니다. 실제 설치한 WebLogic, WebSphere, JEUS, JBoss, Tomcat 15개 버전에서 전수 테스트한 결과입니다.

### Added
- jus6: Context Group의 HTTP 리스너(Id, Port, Output Buffer Size, Thread Pool)를 WebtoB 리스너와 함께 보여줍니다.
- java_process: 제품 인식에 JEUS, WebSphere, JBoss 4 ~ 6을 추가했습니다(main 클래스와 `-Djeus.home`, `-Dwas.install.root`, `-Djboss.home.dir` 같은 시스템 속성).

### Fixed
- jus6: 데이터소스에 `<connection-pool>`이 없으면 NullPointerException으로 끝나던 문제. `Connection Pool : (not set, JEUS defaults)`로 표시합니다.
- jus6: `WEBMain.xml`을 `노드_servlet_컨테이너`에서 찾던 문제. JEUS처럼 `engine-command`의 servlet 엔진 이름(`노드_servlet_엔진`)에서 찾습니다.
- jus6: `<property>`로 준 URL, User, Password, serverName, portNumber, databaseName을 읽지 못하던 문제. 비밀번호는 `(set, hidden)`으로 표시합니다.
- jus6: 노드 디렉터리가 아닌 `-sd`를 주면 스택트레이스를 출력하고 종료 코드 0으로 끝나던 문제. 노드 디렉터리를 안내하고 종료 코드 1로 끝납니다.
- jus6: 값이 없는 Thread Pool 항목을 `null` 대신 `(not set)`으로 표시하고, `Max Idle Tile` 오타를 고쳤습니다.
- java_process: `-p`를 무시하고 모든 Java 프로세스(grep과 wcs 자신 포함)를 보여주던 문제. `-p`를 주면 그 프로세스만, Java 프로세스가 아니면 경고하고 종료 코드 1로 끝납니다. wcs 자신은 목록에서 뺍니다.
- java_process: 명령줄 앞쪽에서 `java`가 들어간 아무 인자(`-Djava.util.logging...`)를 Java 경로로 보여주고, 그 값을 셸(`/bin/sh -c`)로 실행하던 문제. `ps`를 셸 없이 실행하고, 이름이 `java`인 실행 파일을 Java 경로로 고르며, 버전 확인도 그 파일이 절대 경로로 존재할 때만 셸 없이 `-fullversion`으로 실행합니다.
- java_process: Zulu 같은 OpenJDK에서 Version이 빈칸이던 문제(`openjdk full version` 형식).
- java_process: `-ms`, `-mx` 형식의 힙 옵션을 읽지 못하던 문제. `-XX:MaxMetaspaceSize`도 읽습니다.

### Changed
- java_process: Time 행을 Elapsed(경과 시간, `ps`의 etime)로 바꿨습니다. 이전에는 `ps -ef`의 시작 시각이었습니다.
- README: `-p`로 JVM 옵션, 메모리, APM 정보를 읽는 제품을 wls8, wls9, wsp6으로 바로잡았습니다.

### Tested
- test_was에 실제 설치한 15개 버전 전수 테스트: WebLogic 8.1.6, 9.2.3, 10.3.6, WebSphere 8.5.5와 9.0.5, JEUS 5.0과 6.0, JBoss 4.2.2, EAP 4.3, 5.1, 6.1, 7.1, EAP 6.1, 6.2, Tomcat 9. 각 서버의 JDK(Sun 1.5, Zulu 6 ~ 8, IBM Java 8)로 컨테이너 안에서 설정 분석, `-p`, `--host-info`, `-t process`, `-t java_process`, `-t host`를 실행
- jus6: JEUS 5.0과 6.0 설치본에서 종료 코드 0, servlet 엔진, HTTP 리스너(8088), WebtoB 리스너, 데이터소스 URL과 사용자가 실제 설정과 일치
- java_process: Tomcat 9, JEUS 5와 6, JBoss 5.1, EAP 6.2, WebLogic 8.1, WebSphere 9.0에서 제품, Java 경로, 버전(Sun, Zulu, IBM)이 맞고, `-p`는 그 프로세스만, Java가 아닌 PID는 종료 코드 1
- 로컬 JVM에서 `tests/audit_parsers.py` 79건(JEUS 설치 구조, 잘못된 노드 디렉터리 추가)과 `tests/verify.py` 35개(java_process: qemu 형식 명령줄, `grep java`와 셸 명령 제외, 셸로 실행하지 않음, 비밀값 가림 추가) 통과
- 실제 Java 5(Sun JRE 1.5.0_14)에서 `tests/java5/verify.sh` 통과

## v0.7.17 (2026-12-04)

mod_jk 로드밸런서의 분배, 세션 고정, 장애 전환, 재시도, 복구 규칙을 workers.properties에서 풀어 설명합니다. 여러 줄로 나눠 쓴 `balance_workers`를 마지막 줄만 읽던 문제도 고쳤습니다.

### Added
- JK load balancing 표(lb worker마다): 멤버의 host:port, route(Tomcat `jvmRoute`와 같아야 하는 값), lbfactor와 실제 분배 비율, 상태(활성, disabled는 기존 세션만, stopped는 요청 없음, distance가 높으면 대기), domain(route의 `.` 앞부분 포함), redirect
- JK behavior 표: 분배 방식(method), 세션 고정, 세션의 서버가 죽었을 때(`sticky_session_force`), 대기 서버, 재시도(한 요청이 Tomcat에 최대 몇 번 보내지는지), 장애 서버의 복구 시점(`recover_time`과 60초 주기 점검), `fail_on_status`, 서버가 내려갔을 때 기다리는 시간(`socket_connect_timeout` x 멤버 재시도), CPing(`ping_mode`), 응답 지연(`reply_timeout`), 유휴 연결(`connection_pool_timeout`)을 설정값과 함께 문장으로 보여줍니다. 파일에 없는 값은 `(default)`로 표시하며 기본값은 mod_jk 1.2.44 이후 기준입니다.
- Check 항목: `sticky_session_force=true`(서버 장애 시 그 세션 요청은 오류), `socket_connect_timeout` 없음(서버 장애 직후 요청이 OS 연결 타임아웃까지 대기), 활성 멤버가 하나뿐, `max_reply_timeouts` 없는 `reply_timeout`, 같은 route를 쓰는 멤버, 멤버가 아닌 redirect, 정의되지 않은 멤버
- `-d`를 붙이면 계산한 최종 값을 mod_jk status worker와 같은 형식(`jk effective worker.X.Y=값`)으로 출력합니다.

### Fixed
- `worker.lb.balance_workers`와 `worker.list`를 여러 줄에 나눠 쓰면 마지막 줄만 읽던 문제. mod_jk처럼 값을 이어 붙입니다(LENA처럼 멤버를 한 줄에 하나씩 쓰는 설정에서 멤버가 하나만 보였습니다).
- `worker.X.reference=worker.template`으로 물려받은 type, host, port를 `(default)`로 표시하던 문제

### Tested
- 실제 mod_jk 1.2.49(Ubuntu 24.04, Docker)의 status worker가 보여주는 최종 값과 비교(`tests/jk_oracle.py`): 상속, 여러 줄 멤버, 기본값, activation D와 S, route에서 정해지는 domain, `ping_mode=A`일 때 connect와 prepost timeout을 포함해 118개 값이 모두 일치
- Tomcat 두 대(jvmRoute a, b)와 mod_jk 1.2.49로 실제 동작 확인(`tests/jk_runtime.py`): 세션 고정, disabled 멤버(기존 세션만 처리), 장애 전환(세션은 새로 시작), `sticky_session_force=true`의 오류 응답, `recover_time=30`의 복구(60.0초, 예상 30~90초)
- 실측으로 알게 된 내용을 표에 반영: `sticky_session_force=true`의 응답은 문서의 500이 아니라 503이고, `socket_connect_timeout`이 없으면 Tomcat 호스트가 내려간 직후 첫 요청이 74.5초 기다린 뒤 넘어갔으며, 2000ms로 두면 4.1초(2000ms x 멤버 재시도 2회)였습니다.
- 로컬 JVM에서 `tests/audit_parsers.py` 77건과 `tests/verify.py` 34개 통과
- 실제 Java 5(Sun JRE 1.5.0_14)에서 `tests/java5/verify.sh` 통과(JK 표 추가)

## v0.7.16 (2026-12-04)

표 칸이 길면 `...`로 잘리던 것을 다음 줄로 이어 쓰고, 시작 스크립트가 명령으로 정하는 변수의 경고를 바로잡았습니다.

### Fixed
- 100자가 넘는 표 칸(예: httpd Log 표의 `ErrorLog "|.../rotatelogs -l .../error_${INST_NAME}_%Y%m%d.log 86400"`)을 `...`로 잘라 끝부분이 보이지 않던 문제를 고쳤습니다. 같은 행의 다음 줄에 이어 쓰며, 공백이나 `/`, `,` 뒤에서 나눕니다. 모든 제품의 표에 적용됩니다.
- LENA `env.sh`의 `export INST_NAME=${LENA_NAME}_`hostname``처럼 명령으로 값을 정하는 변수를 "not defined"로 표시하고 `-env FILE`을 안내하던 문제를 고쳤습니다. 이제 `value not known : ${INST_NAME} (set by a command or another unknown value in env.sh:24, left as written)`처럼 대입한 파일과 줄을 보여줍니다. 명령은 실행하지 않습니다(다른 서버에서 복사한 설정이면 분석하는 PC의 값이 들어가기 때문입니다). 어디에도 대입이 없는 변수만 `not defined`로 표시합니다.

### Tested
- 로컬 JVM에서 `tests/audit_parsers.py` 77건과 `tests/verify.py` 33개 통과(LENA 형식 샘플에 `INST_NAME=${SERVER_ID}_`hostname``과 rotatelogs 파이프 `ErrorLog` 추가)
- 바꾼 샘플이 Ubuntu 24.04 apache2와 mod_jk의 `apache2 -t`를 `env.sh`를 읽은 뒤 통과하는 것을 확인
- 실제 Java 5(Sun JRE 1.5.0_14)에서 `tests/java5/verify.sh` 통과

## v0.7.15 (2026-12-04)

nginx에서 URL이 어느 server와 location으로 가는지 보여주고, 설정을 바꾸기 전후로 결과가 달라지는 URL을 찾아줍니다.

### Added
- `-url URL`(nginx): 요청 URL이 가는 server 블록, location, 결과(`proxy_pass`와 upstream 서버, `return`, 정적 파일과 root, 301 리다이렉트)와 그렇게 정한 설정 줄(`app.conf:19`)을 Request routing 표로 보여줍니다. 여러 번 줄 수 있고, `/path`만 주면 80 포트의 기본 server로 봅니다.
- `-diff 파일이나 폴더`(nginx): `-f`나 `-sd`로 준 설정을 변경 전, `-diff`로 준 설정을 변경 후로 보고, 결과가 달라지는 URL을 Routing changes 표로 보여줍니다. 비교할 URL은 두 설정의 location 경로와 그 주변 경로(`/pay/`에서 `/pay`, `/pay/`, `/pay/x`), 추정한 뒤 실제로 맞는지 확인한 정규식 경로, 포트별 server_name(와일드카드 이름의 예와 어느 이름에도 맞지 않는 호스트)으로 만들고, `-url`로 준 URL도 함께 비교합니다. 같은 이유로 바뀐 URL은 가장 짧은 URL 하나와 개수로 묶습니다. `-d`를 붙이면 비교한 모든 URL을 보여줍니다.
- 판정은 nginx의 규칙을 따릅니다. server는 포트, 정확한 이름, 가장 긴 앞 와일드카드(`*.example.com`, `.example.com`), 가장 긴 뒤 와일드카드(`mail.*`), 설정 순서상 첫 정규식, `default_server`, 포트의 첫 server 순서입니다. location은 `=`, 가장 긴 접두사와 그 안의 중첩 location, `^~`, 설정 순서상 첫 정규식 순서이고, `proxy_pass` 같은 `*_pass`가 있는 `/pay/` location은 `/pay` 요청을 `/pay/`로 301 리다이렉트합니다. 경로의 `%XX`, `//`, `.`, `..`는 nginx처럼 정리합니다.

### Limitations
- `rewrite`, `if`, `try_files`, `error_page`는 따라가지 않고 결과에 "not followed"로 표시합니다. `listen`의 IP 주소는 비교하지 않고 포트만 봅니다.
- 경로를 추정하지 못한 정규식 location과 정규식 server_name은 `-diff`의 자동 URL에 들어가지 않습니다. 필요하면 `-url`로 더합니다.

### Tested
- 실제 nginx 1.27(Docker)과 비교(`tests/nginx_route_oracle.py`): `-url` 요청 42개의 server, location, 301 여부가 모두 일치했고, `-diff`가 만든 URL 100개를 변경 전후 설정의 nginx에 각각 보내 200개 응답이 모두 일치했습니다.
- 로컬 JVM에서 `tests/audit_parsers.py` 77건과 `tests/verify.py` 33개 통과
- 실제 Java 5(Sun JRE 1.5.0_14)에서 `tests/java5/verify.sh` 통과(`-url`, `-diff` 추가)

## v0.7.14 (2026-12-03)

Tomcat `server.xml`에 명시한 설정 26개를 포트와 이름별로 보여주고, 서버 사양(`-t host`)과 프로세스 상태(`-p`) 조회를 추가했습니다.

### Added
- Tomcat Connector settings 표: 포트별로 `keepAliveTimeout`, `maxKeepAliveRequests`, `asyncTimeout`, `connectionUploadTimeout`, `disableUploadTimeout`, `maxPostSize`, `maxSwallowSize`, `maxParameterCount`, `maxHttpHeaderSize`, `maxHttpRequestHeaderSize`, `maxHeaderCount`, `proxyName`, `proxyPort`
- Tomcat Executor settings 표: 이름별로 `className`, `maxIdleTime`, `maxQueueSize`, `threadPriority`, `daemon`, `threadRenewalDelay`
- Tomcat Host settings 표: 이름별로 `deployOnStartup`, `deployXML`, `copyXML`, `xmlBase`, `createDirs`, `deployIgnore`, `backgroundProcessorDelay`
- 세 표 모두 파일에 명시한 값만 보여주고, 명시한 값이 없으면 표를 출력하지 않습니다. 예를 들어 8080과 8081의 `keepAliveTimeout`이 다르면 각 포트 옆에 따로 나옵니다.
- `-t host`: PID 없이 wcs를 실행한 서버의 사양(호스트 이름, OS와 배포판, 아키텍처, CPU 모델, 물리 코어, 논리 CPU, 총 메모리)을 보여줍니다. Linux는 CPU 소켓 수와 가용 메모리도 보여줍니다. 제품 분석에 `--host-info`를 붙이면 같은 표가 결과 앞에 나옵니다.
- `-p PID`: 설정 분석 결과 끝에 Local process snapshot 표(PID, 부모 PID, 계정, 상태, 경과 시간, CPU 사용률, RSS, 명령)를 붙입니다. PID가 없거나 읽을 권한이 없으면 경고하고 설정 분석 결과는 그대로 보여줍니다. `-t process -p PID`는 이 표만 보여주고, PID를 읽지 못하면 종료 코드 `1`로 끝납니다.

### Changed
- `-p`의 프로세스 조회를 `ps -ef | grep java | grep PID`에서 셸 없이 `ps -ww -p PID -o args=`로 바꿨습니다. PID 번호가 다른 프로세스의 인자에 들어 있어도 그 프로세스를 잘못 고르지 않습니다. `-ww`를 모르는 ps(Solaris, 일부 AIX)에서는 `-ww` 없이 다시 실행합니다.
- 실제 Java 5 검증 스크립트(`tests/java5/verify.sh`): 검증 컨테이너의 `grep`이 가끔 Segmentation fault로 죽어 검사가 건너뛰어지던 문제를 막으려고, `grep`이 죽으면 다시 실행하고 계속 실패하면 FAIL로 처리합니다.

### Tested
- 로컬 JVM에서 `tests/audit_parsers.py` 77건과 `tests/verify.py` 31개 통과(Tomcat 명시 설정, 호스트 사양, 모의 ps 출력으로 프로세스 표와 없는 PID 처리 검증 추가)
- 공식 Docker 이미지 `tomcat:9.0-jre17`(Ubuntu, aarch64)에서 실행 중인 Tomcat의 Java PID로 `-t process`, 없는 PID(종료 코드 1), `-t host`(소켓, 코어, 메모리) 확인. macOS에서도 `-t host` 확인
- 실제 Java 5(Sun JRE 1.5.0_14)에서 `tests/java5/verify.sh` 통과(Tomcat 명시 설정, `-t host`, `--host-info`, `-t process` 추가)

## v0.7.13 (2026-12-03)

분석하는 PC의 정보가 설정 파일의 정보처럼 보이던 표시와 README 설명을 바로잡았습니다.

### Changed
- wls8, wls9, ipl6, ipl7 결과의 Host 표 제목을 `Host (machine running wcs, not from the configuration)`로 바꿨습니다. 이 표의 호스트 이름과 OS는 wcs를 실행한 PC의 값이라, 다른 서버에서 복사한 설정을 분석하면 그 서버의 값이 아닙니다.
- README 제한 사항: "포트 사용 여부는 로컬 서버에서 확인합니다"는 실제 동작과 달라 고쳤습니다. wcs는 네트워크에 접속하지 않고 포트도 확인하지 않습니다. 분석하는 PC에서 OS 명령을 실행하는 경우는 Host 표(`hostname`, `uname`)와 `-p`로 준 프로세스(`ps`) 두 가지입니다.

### Tested
- 로컬 JVM에서 `tests/audit_parsers.py` 77건과 `tests/verify.py` 28개 통과
- 실제 Java 5(Sun JRE 1.5.0_14)에서 `tests/java5/verify.sh` 통과

## v0.7.12 (2026-12-03)

Tomcat 설치본(`CATALINA_HOME`) 하나를 여러 인스턴스(`CATALINA_BASE`)가 함께 쓰는 구성을 지원합니다.

### Added
- `-home`, `--homedirectory` 옵션: `CATALINA_BASE`(`-sd`)와 다른 `CATALINA_HOME`을 지정합니다.
- Tomcat: `-home`이 없으면 `CATALINA_BASE` 자체(`lib/catalina.jar`가 있으면), `CATALINA_BASE/bin`의 스크립트에 적힌 `CATALINA_HOME=`(인스턴스 시작 스크립트), 실행한 셸의 환경 변수 순서로 `CATALINA_HOME`을 찾습니다.
- Tomcat Version / JVM 표: `CATALINA_BASE`, `CATALINA_HOME`(어디서 찾았는지 함께) 행

### Changed
- Tomcat: 버전을 `CATALINA_HOME/lib/catalina.jar`에서 읽습니다. 읽지 못하면 행을 빼지 않고 이유(`no lib/catalina.jar in CATALINA_BASE, give CATALINA_HOME with -home` 등)를 표시합니다.
- Tomcat: `CATALINA_BASE/bin/setenv.sh`가 없으면 Tomcat처럼 `CATALINA_HOME/bin/setenv.sh`를 읽습니다.

### Tested
- 공식 Docker 이미지 `tomcat:9.0-jre17`(9.0.124)에서 `/usr/local/tomcat`을 공유하는 인스턴스를 만들어 `-home`, 인스턴스 시작 스크립트, 환경 변수, 찾지 못한 경우, 설치본 자체를 확인
- 로컬 JVM에서 `tests/audit_parsers.py` 77건과 `tests/verify.py` 28개 통과(공유 설치본 검증 추가)
- 실제 Java 5(Sun JRE 1.5.0_14)에서 `tests/java5/verify.sh` 통과

## v0.7.11 (2026-12-03)

외부 검토에서 재현된 Tomcat 세 건과 nginx 한 건을 고쳤습니다.

### Fixed
- Tomcat: Server의 `shutdown` 명령을 직접 정한 경우 그 값이 결과에 그대로 나오던 문제. 종료 포트의 비밀번호 역할을 하므로 이제 `SHUTDOWN (default)`, `(default) SHUTDOWN`(지정 안 함), `(custom, hidden)`으로만 표시합니다.
- Tomcat: `conf/` 아래의 모든 하위 폴더에서 Resource를 읽어, Tomcat이 읽지 않는 백업 폴더(예: `conf/unused/retired/app.xml`)의 데이터소스까지 Resource 표에 나오던 문제. 이제 `server.xml`에 선언된 Engine과 Host의 `conf/ENGINE/HOST/`만 읽고, Host에 `xmlBase`가 있으면 그 폴더를 읽습니다.
- Tomcat Connector 표: `SSLEnabled="true" secure="true" scheme="https"`인 커넥터에 TLS `on`과 "TLS is not terminated here"가 함께 나오던 문제. TLS 열은 `SSLEnabled`만 따르고, extra 열에는 `scheme=https`, `secure=true`처럼 적힌 값만 보여줍니다. 이 속성만으로 앞단 프록시 구성을 판단하지 않습니다.
- nginx Server 표: 한 server 블록에 `server_name`을 여러 줄로 적으면 첫 줄의 이름만 나오던 문제. 이제 모든 이름을 적힌 순서대로 보여줍니다.

### Tested
- 검토에서 쓴 재현 설정(사용자 지정 shutdown, 백업 폴더의 Resource, `xmlBase`, TLS 커넥터, 여러 줄 `server_name`)을 `tests/verify.py`에 추가. 사용자 지정 shutdown 문자열이 전체 출력에 없는지 확인합니다.
- 로컬 JVM에서 `tests/audit_parsers.py` 77건과 `tests/verify.py` 27개 통과
- 실제 Java 5(Sun JRE 1.5.0_14)에서 `tests/java5/verify.sh` 통과

## v0.7.10 (2026-12-03)

LENA처럼 시작 스크립트(`env.sh`)가 정하는 `${INSTALL_PATH}` 같은 변수를 쓰는 Apache 설정에서 Include가 풀리지 않던 문제를 고쳤습니다.

### Added
- Apache: `httpd.conf` 근처의 시작 스크립트 변수 파일을 자동으로 읽어 `${변수}`를 치환합니다. 상위 폴더의 `env.sh`(LENA, 이어서 `bin/customenv.sh`), 같은 폴더의 `env.sh`나 `envvars`(Debian, Ubuntu), 상위 폴더의 `bin/envvars` 순서로 찾습니다.
- `-env`, `--envfile` 옵션: 시작 스크립트 변수 파일을 직접 지정합니다.
- Apache: 끝까지 값을 찾지 못한 `${변수}`를 한 줄 경고로 알려줍니다.

### Changed
- Apache: `${변수}`는 `Define`, 시작 스크립트 변수, 실행한 셸의 환경 변수 순서로 찾습니다. 이전에는 파일의 `Define`만 썼습니다.
- Apache: 다른 서버에서 복사한 설정에서 `ServerRoot` 밖의 절대 경로(LENA의 `${INSTALL_PATH}/conf/extra/*.conf`)를 경로 뒷부분으로 복사본 폴더에서 찾습니다. `JkWorkersFile`, `JkMountFile`도 같습니다.

### Fixed
- Apache WAS connection 표: VirtualHost 안의 `JkMountFile` 매핑이 `(main server)`로 표시되던 문제

### Tested
- LENA 형식의 테스트 설정(`env.sh`, `bin/customenv.sh`, `conf/extra`)을 Ubuntu 24.04 apache2와 mod_jk에서 `. env.sh` 뒤 `apache2 -t`로 확인한 뒤 wcs 결과와 대조
- Ubuntu 24.04의 `/etc/apache2/envvars`로 `${APACHE_LOG_DIR}`, `${APACHE_RUN_USER}` 치환 확인
- 로컬 JVM에서 `tests/audit_parsers.py` 77건과 `tests/verify.py` 25개 통과(시작 스크립트 변수, `-env` 검증 추가)
- 실제 Java 5(Sun JRE 1.5.0_14)에서 `tests/java5/verify.sh` 통과

## v0.7.9 (2026-12-03)

실제 운영 중인 nginx 서버 두 곳(certbot을 쓰는 여러 사이트 구성)에서 돌려 본 결과로 nginx 분석을 보강했습니다.

### Added
- nginx Security header 표: 서버마다 실제로 적용되는 `add_header`(server에 없으면 http 값)의 HSTS, CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy
- nginx Check: HSTS 헤더가 없는 SSL 서버(리다이렉트만 하는 서버 제외), 자체 `add_header`가 있어 서버의 보안 헤더를 물려받지 못하는 location
- nginx Location 표: `deny`(예: `deny all`)와 `internal`, server 안의 `if` 블록에 있는 `return`(certbot의 80 포트 리다이렉트)
- nginx: 실패한 `nginx -T` 출력(권한 부족 등)을 주면 `[emerg]` 원인과 `sudo nginx -T` 실행 방법을 알려주고 종료 코드 `1`로 끝납니다.

### Changed
- nginx: 서버를 `이름:포트`(예: `example.com:443`)로 표시해 같은 이름의 80, 443 서버를 구분합니다.
- nginx: `files read`는 서로 다른 파일 수를 셉니다. 여러 서버가 include한 스니펫은 `13 (25 reads, ...)`처럼 읽은 횟수를 함께 표시합니다.
- nginx HTTP 표: `ssl_protocols`를 실제로 쓰는 SSL 서버 수를 함께 표시합니다(예: `not used, every ssl server sets its own`).
- README의 `nginx -T` 예시를 `sudo nginx -T`로 고쳤습니다.

### Tested
- 운영 중인 nginx 서버 두 곳의 `sudo nginx -T` 출력과 설정 파일
- 로컬 JVM에서 `tests/audit_parsers.py` 77건과 `tests/verify.py` 23개 통과(헤더, 리다이렉트, 실패한 -T 출력 검증 추가)
- 실제 Java 5(Sun JRE 1.5.0_14)에서 `tests/java5/verify.sh` 통과

## v0.7.8 (2026-12-03)

Apache 요약 표와 nginx `-T` 출력 입력을 추가하고, 실제 nginx 서버에서 돌려 본 결과로 TLS 판단을 고쳤습니다.

### Added
- Apache: 지시자 목록 뒤에 요약 표를 보여줍니다. Listen(어느 `IfModule` 안인지 포함), VirtualHost(ServerName, ServerAlias, DocumentRoot, SSL 인증서, 적용되는 SSLProtocol), Log, WAS connection.
- Apache WAS connection 표: `ProxyPass`(`<Location>` 안의 형식 포함), `BalancerMember`, `JkMount`, `RewriteRule [P]`, `JkMountFile`(uriworkermap.properties)의 매핑. `JkWorkersFile`(기본 `conf/workers.properties`)을 읽어 JK worker 표(type, host:port, balance_workers)를 만듭니다.
- Apache Check 표: workers 파일에 없는 worker를 쓰는 `JkMount`, `BalancerMember`가 없는 `balancer://`
- nginx: `nginx -T` 출력 파일을 `-f`로 받습니다. 자동으로 알아보고, `include`를 디스크 대신 출력 안의 파일에서 찾습니다.

### Changed
- nginx: Server 표에 서버마다 적용되는 `ssl_protocols`와 그 출처(server, http, 기본값)를 표시합니다. 오래된 프로토콜 경고는 SSL로 받는 서버 기준으로 판단해, server 블록에서 덮어쓴 경우(예: certbot의 `options-ssl-nginx.conf`) http 값으로 경고하지 않습니다.

### Tested
- Apache 요약 표: 공식 httpd 2.4 이미지와 Ubuntu 24.04 apache2 패키지의 기본 설정, Ubuntu apache2와 mod_jk의 `apache2 -t`를 통과한 테스트 설정(`tests/data/httpd-was`)
- nginx -T: nginx 1.27과 Ubuntu 24.04 nginx의 실제 `nginx -T` 출력. 같은 설정을 디렉터리로 읽은 결과와 표가 같은지 확인했습니다.
- 로컬 JVM에서 `tests/audit_parsers.py` 77건과 `tests/verify.py` 21개 통과
- 실제 Java 5(Sun JRE 1.5.0_14)에서 `tests/java5/verify.sh` 통과

## v0.7.7 (2026-12-03)

nginx 설정 분석을 추가했습니다.

### Added
- nginx(`-t nginx`): `-f nginx.conf` 또는 `-sd` 설정 디렉터리(`/etc/nginx`, nginx 설치 디렉터리)를 읽습니다. Main, HTTP, Server, Location, Upstream(http와 stream), Stream server 표로 보여주고, 파일에 없는 값은 nginx 문서의 기본값을 `(default)`로 표시합니다.
- nginx: `include`는 그 자리에서 읽고 와일드카드를 펼치며 순환을 막습니다. 다른 서버에서 복사한 설정이면 `include /etc/nginx/conf.d/*.conf` 같은 절대 경로를 복사본 폴더에서 찾고, 복사본 밖을 가리키는 끊긴 심볼릭 링크(예: `sites-enabled/default`)는 경고하고 건너뜁니다.
- nginx Check 표: `server_tokens`가 꺼져 있지 않은 경우, `autoindex on`, TLSv1과 TLSv1.1 같은 오래된 `ssl_protocols`, 인증서 없는 `ssl` 리스너, upstream이 아닌 이름으로 보내는 `proxy_pass`

### Tested
- 공식 nginx 1.27 Docker 이미지와 Ubuntu 24.04 nginx 패키지의 기본 설정 파일로 확인했습니다. 운영 중인 서버의 설정 파일로는 확인하지 못했습니다.
- nginx 1.27의 `nginx -t`를 통과한 테스트 설정(`tests/data/nginx`) 추가
- 로컬 JVM에서 `tests/audit_parsers.py` 77건과 `tests/verify.py` 18개 통과(nginx 샘플과 복사한 설정 검증 추가)
- 실제 Java 5(Sun JRE 1.5.0_14)에서 `tests/java5/verify.sh` 통과(nginx 포함)

## v0.7.6 (2026-12-03)

실제 JEUS 7 서버에서 실행한 결과로 찾은 표시 문제를 고쳤습니다.

### Fixed
- JEUS 7, 8: `domain.xml`에 `<name>`이 없으면 도메인 이름이 `(X) N/A`로 나오던 문제. 이제 도메인 디렉터리 이름을 `jeus_domain (directory name)`처럼 표시합니다.
- JEUS 7, 8: 웹 리스너가 참조하는 서버 리스너에 `listen-address`가 없으면 주소가 `(X) N/A`로 나오던 문제. JEUS는 이때 모든 주소에서 받으므로 `(default) 0.0.0.0`으로 표시합니다.
- JEUS 7, 8: `vendor`, `server-name`, `port-number`, `database-name`으로 적은 데이터소스의 주소가 `others 10.0.0.1:3306/db`처럼 vendor 값이 앞에 붙어 나오던 문제. 이제 `10.0.0.1:3306/db (vendor others)`로 표시합니다.

### Tested
- 로컬 JVM에서 `tests/audit_parsers.py` 77건과 `tests/verify.py` 16개 통과(실제 JEUS 7 domain.xml 구조 검증 추가)
- 실제 Java 5(Sun JRE 1.5.0_14)에서 `tests/java5/verify.sh` 통과

## v0.7.5 (2026-12-02)

실제로 설치한 WebLogic 8.1, 9.2, 10.3.6과 WebSphere 8.5.5, 9.0.5의 설정 파일로 테스트하면서 찾은 WebLogic 9 분석기(`-t wls9`)의 문제를 고쳤습니다.

### Fixed
- WebLogic 9 이상(`wls9`): `config.xml`에 `listen-port`가 없으면(기본값) 포트가 `null`로, Summary에 `"http_port":"null"`로 나오던 문제. 이제 `(default) 7001`로 표시하고 Summary에는 `7001`을 넣습니다.
- WebLogic 9 이상(`wls9`): 비어 있는 `listen-address`, 로그 회전 방식, 접근 로그 파일 이름, Stuck Thread 시간처럼 기본값이라 파일에 없는 값을 `(X) N/A` 대신 `(default) 값`으로 표시합니다. 8.1 방식 큐를 쓰지 않으면 스레드를 Self Tuning `(default) 1/400`으로 표시합니다.
- WebLogic 9 이상(`wls9`): 접근 로그 설정의 `file-name`, `rotation-type`을 읽지 못하던 문제
- WebLogic 9 이상(`wls9`): 데이터소스의 `min-capacity`, `max-capacity`를 읽지 않아 항상 `(X) N/A`로 나오던 문제, Min 항목에 Max 값을 표시하던 문제

### Tested
- 실제 설치한 WebLogic 8.1.6, 9.2.3, 10.3.6과 WebSphere 8.5.5.31, 9.0.5.29의 설정 파일로 실행했습니다. `wls9` 외 제품의 출력은 v0.7.4와 같습니다.
- 로컬 JVM에서 `tests/audit_parsers.py` 77건과 `tests/verify.py` 15개 통과(WebLogic 9 기본값과 데이터소스 용량 검증 추가)
- 실제 Java 5(Sun JRE 1.5.0_14)에서 `tests/java5/verify.sh` 통과

## v0.7.4 (2026-12-02)

Apache 설정을 다른 서버에서 복사해 와서 분석할 때, 절대 경로로 적은 `Include`를 찾지 못하던 문제를 고쳤습니다.

### Fixed
- Apache: 설정 파일이 `ServerRoot` 밖에 있을 때(다른 서버에서 복사한 파일) `Include /etc/httpd/conf.d/*.conf`처럼 원래 `ServerRoot` 아래를 가리키는 절대 경로를 찾지 못하고 건너뛰던 문제. 이제 그 경로에 파일이 없으면 `ServerRoot` 부분을 복사본 폴더로 바꿔 찾습니다. 서버에서 바로 실행할 때와 `ServerRoot` 밖의 절대 경로는 이전과 같습니다.

### Tested
- 로컬 JVM에서 `tests/audit_parsers.py` 77건과 `tests/verify.py` 14개 통과(복사한 설정의 절대 경로 `Include` 검증 추가)
- 실제 Java 5(Sun JRE 1.5.0_14)에서 `tests/java5/verify.sh` 통과
- RHEL 계열(`conf.modules.d`, `conf.d`)과 Debian 계열(`mods-enabled`, `sites-enabled`, `conf-enabled`) 구조의 샘플로 `Include`, `IncludeOptional`을 따라가는지 확인했습니다. Debian의 `/etc/apache2/envvars`에 정의된 `${APACHE_LOG_DIR}` 같은 변수는 치환하지 않고 그대로 표시합니다.

## v0.7.3 (2026-12-01)

설정이 조용히 빠지거나 `(X) N/A`로 나오던 경우와, 비밀값이 그대로 출력되던 경우를 고쳤습니다. 일부 표의 열과 표기가 바뀌었으니 출력을 다른 도구로 읽고 있다면 Changed를 확인하세요. 제품 지원 범위는 v0.7.0과 같습니다.

### Changed
- Apache: 섹션 이름을 파일에 적힌 그대로 표시하고(`DirectoryMatch`, `Files`, `IfDefine` 등 포함), 섹션 인자 앞의 공백 하나를 없앴습니다. 3단계보다 깊은 섹션은 두 번째 부모 열에 `mod_ssl.c > Directory "/var/www"`처럼 이어 붙입니다.
- Apache: 분석하지 못한 줄이나 열지 못한 파일이 있으면 나머지를 계속 읽은 뒤 종료 코드 `1`로 끝납니다.
- Apache: 설정 파일이 `ServerRoot` 밖에 있으면(다른 서버에서 복사한 파일) 상대 경로 `Include`를 설정 파일 폴더에서 먼저 찾습니다.
- Tomcat: Resource 표에 `defined in` 열을 추가했습니다. AJP 커넥터의 타임아웃 기본값을 `-1 (no timeout)`으로 표시합니다.
- WebtoB: Server Group 표의 `node` 열을 `nodename`으로, Node 표의 `worker threads` 열을 `hth processes`로 바꿨습니다. Virtual Host 표의 열은 `nodename`, `hostname`, `hostalias`, `docroot`, `port`, `sslflag`, `sslname`, `logging`입니다.
- WebLogic 12, 14: `-sd`와 `-f`를 같이 주면 `-f`로 지정한 파일을 읽습니다.
- 비밀값: 표의 값이나 JVM 옵션, URL 안에 적힌 `...password=값`, `secret=값`, `pass=값`, `://사용자:비밀번호@`를 `(hidden)`으로 가립니다. 이름에 password, secret, pwd가 들어가면 비밀값이 아니어도 가려질 수 있습니다.

### Added
- Tomcat: `conf/context.xml`과 `conf/ENGINE/HOST/*.xml`에 정의한 Resource(데이터소스)
- WebLogic 12, 14: Network channel 표(`network-access-point`), Library 표(`library`)
- WebSphere 8.5: 클러스터 범위의 `resources.xml`, `variables.xml`
- 설정 파일의 문자셋 판별: UTF-8로 읽을 수 있으면 UTF-8, 아니면 실행 환경의 기본 문자셋이나 MS949로 읽습니다.

### Fixed
- Apache: 탭으로 구분한 지시자와 인자가 없는 지시자가 `null`로 표시되던 문제, 탭으로 구분한 `LoadModule`에서 오류가 나고 그 파일의 나머지 줄을 읽지 않던 문제
- Apache: 3단계보다 깊이 중첩된 섹션의 지시자가 출력에서 빠지던 문제, 소문자로 쓴 섹션이나 인자 없는 섹션의 이름이 비거나 잘리던 문제
- Apache: 이어 쓴 다음 줄의 앞 공백을 없애 값이 붙던 문제, 먼저 정의한 변수를 쓰는 `Define` 값이 치환되지 않던 문제
- Apache: `AuthLDAPBindPassword`처럼 비밀값을 담는 지시자의 값을 그대로 출력하던 문제(이제 `(set, hidden)`)
- Tomcat: `setenv.sh`의 비밀값을 그대로 출력하던 문제, AJP 커넥터의 예전 속성 `requiredSecret`을 인식하지 못하던 문제
- WebLogic 12, 14: 12.2.1 이후의 `dynamic-cluster-size`, `max-dynamic-cluster-size`를 읽지 못해 동적 클러스터 크기가 `(X) N/A`로 나오던 문제, `server-start`의 `arguments`에 적힌 비밀값을 그대로 출력하던 문제
- WebtoB: 서버 그룹의 `NODENAME`을 읽지 못해 노드가 `(X) N/A`로 나오던 문제(`NODE`도 계속 읽습니다)
- WebSphere 8.5: 호스트 이름을 `serverindex.xml`에서 읽지 않아 `(X) N/A`로 나오던 문제(운영체제는 `node-metadata.properties`에서 읽습니다), `databaseName`만 있는 데이터소스가 `null:null/이름`으로 나오던 문제
- JEUS 7, 8: 애플리케이션 타깃 안의 `<cluster>`를 클러스터로 세던 문제, `server-name`, `port-number`, `database-name`으로 적은 데이터소스의 접속 정보가 빠지던 문제, JVM 옵션의 비밀값을 그대로 출력하던 문제. 애플리케이션 목록은 `deployed-applications` 형식도 읽습니다.
- JEUS 6, WebLogic 8과 9, WebSphere 6, iPlanet, `-p` 프로세스 정보: 콘솔로 나가는 모든 줄에 같은 비밀값 가리기를 적용합니다.
- 구형 XML 파서가 설정 파일에 적힌 외부 DTD와 엔티티를 가져오던 문제
- 빌드: `tools/check-java5.sh`가 클래스마다 `javap`를 실행해 오래 걸리던 문제

### Tested
- 로컬 JVM에서 `tests/audit_parsers.py` 77건과 `tests/verify.py` 13개 통과
- 실제 Java 5(Sun JRE 1.5.0_14)에서 `tests/java5/verify.sh` 통과. 이 검증은 제품 샘플 10개만 실행하므로, 이번에 추가한 입력(Tomcat `context.xml`, WebLogic 채널, WebSphere 클러스터 범위 등)은 로컬 JVM에서만 확인했습니다.
- 같은 입력 77건의 출력을 v0.7.2와 비교했습니다. 57건은 같고, 나머지 20건은 위에 적은 변경과 수정에 해당합니다.
- JEUS 7, 8의 `deployed-applications` 구조는 공식 스키마로 확인하지 못했습니다. 실제 서버의 설정 파일로 확인하지 못한 범위는 v0.7.0과 같습니다.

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
