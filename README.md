# wcs

WAS Configuration Scanner (v0.7.18)

> **마지막 버전 안내:** v0.7.18이 wcs의 마지막 버전입니다. 앞으로 wcs는 [appscan](https://github.com/sarcio/appscan)과 하나로 통합되어 `appscan.jar`로 제공됩니다(appscan v0.6.18부터). 옵션과 결과는 같으므로 `java -jar wcs.jar ...` 대신 `java -jar appscan.jar wcs ...`로 실행하면 됩니다. 이 기능은 지금처럼 Java 5 이상에서 동작합니다(같은 jar의 애플리케이션 분석은 Java 7 이상 필요). 사용법은 [appscan README](https://github.com/sarcio/appscan)에 있습니다.

WAS와 웹 서버의 설정 파일을 읽어 호스트, JVM 옵션, 포트, 스레드, 데이터소스, 애플리케이션 구성을 표로 보여주는 도구입니다. Apache HTTP Server 설정을 분석하는 acval에서 확장되었습니다.

이 저장소는 배포 파일(`wcs.jar`)과 사용 문서를 제공합니다.

## 목차

- [이럴 때 유용합니다](#이럴-때-유용합니다)
- [주요 기능](#주요-기능)
- [요구사항](#요구사항)
- [사용법](#사용법)
- [실행 옵션](#실행-옵션)
- [결과](#결과)
- [제한 사항](#제한-사항)
- [변경 이력](#변경-이력)
- [관련 문서](#관련-문서)

## 이럴 때 유용합니다

- 처음 맡은 서버의 구성을 빠르게 파악할 때: 설정 파일을 하나씩 열지 않고 포트, 스레드, 데이터소스, 애플리케이션을 한 번에 봅니다.
- APM 도입이나 성능 점검 전에 사전 조사를 할 때: JVM 옵션, 메모리, 사용 중인 APM 도구를 함께 확인합니다.
- 점검 보고서나 인수인계 문서를 쓸 때: 표 형태 출력을 그대로 옮겨 쓸 수 있습니다.
- 여러 서버의 설정을 비교할 때: 같은 형식으로 출력하므로 차이를 찾기 쉽습니다.
- 장애 대응 중 설정을 확인할 때: 설치 없이 jar 하나로 바로 실행하고, 설정 파일은 바꾸지 않습니다.

## 주요 기능

- Apache HTTP Server, nginx, Tomcat, JEUS, WebtoB, WebLogic, WebSphere, iPlanet의 설정을 분석합니다.
- 포트, 스레드 풀, 데이터소스, 애플리케이션 구성을 콘솔 표로 출력합니다.
- httpd의 mod_jk 로드밸런서는 분배 비율, 세션 고정, 장애 전환, 재시도, 복구 규칙을 설정값과 함께 문장으로 풀어 보여줍니다.
- nginx는 `-url`로 요청 URL이 가는 server와 location, 결과를 보여주고, `-diff`로 설정을 바꾸기 전후에 결과가 달라지는 URL을 찾습니다.
- `-p`로 지정한 프로세스의 JVM 옵션과 APM 도구 정보를 읽습니다.
- 일부 제품은 기본값을 `(default)`로 구분하고, 확인이 필요한 설정을 Check 표에 표시합니다.
- 비밀번호, 시크릿, 암호화된 값은 값 대신 설정 여부를 표시합니다. JVM 옵션이나 URL 안에 적힌 비밀값도 가립니다.

## 요구사항

- Java 5 이상 (외부 라이브러리 불필요, 단일 JAR로 실행)

### 지원 제품

`-t`로 제품을 고르고(기본 `httpd`), 제품마다 설정 파일 하나(`-f`)나 설치 디렉터리(`-sd`)를 줍니다.

| `-t` | 제품 | 입력 | 읽는 파일 |
|---|---|---|---|
| `httpd` | Apache HTTP Server 2.2, 2.4 | `-f httpd.conf 경로` | `httpd.conf`와 `Include`, `IncludeOptional` 파일 |
| `tomcat` | Apache Tomcat 7 ~ 10.1 | `-sd CATALINA_BASE` 또는 `-f server.xml 경로`, 설치본이 따로 있으면 `-home CATALINA_HOME` | `conf/server.xml`, `bin/setenv.sh`, `lib/catalina.jar`(버전) |
| `jus7`, `jus8` (`jeus7`, `jeus8`) | TmaxSoft JEUS 7, 8 | `-sd` 도메인 디렉터리 또는 `-f domain.xml` | `config/domain.xml` |
| `jus6` (`jeus6`) | TmaxSoft JEUS 5, 6 | `-sd` 노드 디렉터리(`JEUS_HOME/config/노드 이름`) | `JEUSMain.xml`, servlet 엔진마다 `노드_servlet_엔진/WEBMain.xml` |
| `webtob5` (`webtob`) | TmaxSoft WebtoB 5 | `-f http.m 경로` 또는 `-sd WEBTOB_HOME` | `config/http.m` |
| `nginx` | nginx | `-f nginx.conf 경로`, `-f nginx -T 출력 파일` 또는 `-sd` 설정 디렉터리(`/etc/nginx`, nginx 설치 디렉터리) | `nginx.conf`와 `include`한 파일 |
| `wls12`, `wls14` (`weblogic12`, `weblogic14`) | Oracle WebLogic 12c, 14c | `-sd` 도메인 디렉터리 또는 `-f config.xml` | `config/config.xml`, `config/jdbc/*-jdbc.xml`, `bin/setDomainEnv.sh` |
| `wls9` (`weblogic9`) | Oracle WebLogic 9 이상 | `-sd` 도메인 디렉터리 | `config/config.xml`과 JDBC 설정 |
| `wls8` (`weblogic8`) | Oracle WebLogic 8 | `-sd` 도메인 디렉터리 | `config.xml` |
| `wsp85` (`websphere85`, `wsp8`) | IBM WebSphere 8.0, 8.5 | `-sd` 프로파일 디렉터리(또는 `config`, 셀 디렉터리) | `cells/*/` 아래 `cell.xml`, `security.xml`, `variables.xml`, `resources.xml`, `nodes/*/serverindex.xml`, `servers/*/server.xml`, `clusters`, `applications` |
| `wsp6` (`websphere6`) | IBM WebSphere 6 | `-sd` 서버 디렉터리 | `server.xml`, `serverindex.xml`, `resources.xml` |
| `ipl6` (`iplanet6`) | iPlanet (Sun Web Server) 6 | `-sd` 인스턴스 디렉터리 | `config/server.xml`, `config/magnus.conf`, obj 파일 |
| `ipl7` (`iplanet7`) | iPlanet (Sun Web Server) 7 | `-sd` 인스턴스 디렉터리 | `config/server.xml`, obj 파일 |
| `java_process` | 실행 중인 Java 프로세스 | 없음(모든 Java 프로세스) 또는 `-p PID` | `ps`로 읽은 명령줄: 제품, Java 경로와 버전, 힙, GC 옵션, CLASSPATH, 시스템 속성 |
| `host` | wcs를 실행한 서버의 사양 | 없음 | 호스트 이름, OS, CPU 모델, 물리 코어, 논리 CPU, 메모리 |
| `process` | 실행 중인 프로세스의 상태 | `-p PID` | PID, 부모 PID, 계정, 상태, 경과 시간, CPU 사용률, RSS, 명령 |

## 사용법

Apache httpd:

```sh
java -jar wcs.jar -t httpd -f /etc/httpd/conf/httpd.conf

```

WebLogic 9 (도메인 디렉터리를 주면 `config/config.xml`을 읽습니다):

```sh
java -jar wcs.jar -t wls9 -sd /u01/domains/mydomain

```

결과는 표준 출력으로 나오므로 파일로 저장할 수 있습니다.

```sh
java -jar wcs.jar -t wls9 -sd /u01/domains/mydomain > result.txt

```

### 제품별 실행 예

```sh
java -jar wcs.jar -t httpd   -f /etc/httpd/conf/httpd.conf                       # Apache 2.2, 2.4
java -jar wcs.jar -t httpd   -f /opt/lena/servers/web01/conf/httpd.conf          # LENA (env.sh 자동, -env 로 지정 가능)
java -jar wcs.jar -t tomcat  -sd /opt/tomcat                                      # Tomcat 7 ~ 10.1 (-f server.xml 도 가능)
java -jar wcs.jar -t tomcat  -sd /srv/tomcat/inst1 -home /opt/tomcat              # 설치본(CATALINA_HOME)을 여러 인스턴스가 공유
java -jar wcs.jar -t jus8    -sd /opt/tmax/jeus8/domains/jeus_domain              # JEUS 7, 8 (jus7도 같음)
java -jar wcs.jar -t webtob5 -f /opt/tmax/webtob/config/http.m                    # WebtoB 5
java -jar wcs.jar -t nginx   -f /etc/nginx/nginx.conf                              # nginx
sudo nginx -T > nginx-T.txt 2>&1; java -jar wcs.jar -t nginx -f nginx-T.txt       # nginx -T 출력
java -jar wcs.jar -t nginx   -f /etc/nginx/nginx.conf -url https://example.com/pay # 이 URL이 가는 location
java -jar wcs.jar -t nginx   -f old/nginx.conf -diff new/                        # 변경 전후로 결과가 달라지는 URL
java -jar wcs.jar -t wls14   -sd /u01/domains/mydomain                            # WebLogic 12, 14 (wls12도 같음)
java -jar wcs.jar -t wsp85   -sd /opt/IBM/WebSphere/AppServer/profiles/AppSrv01   # WebSphere 8.0, 8.5
java -jar wcs.jar -t host                                                         # 이 서버의 사양(OS, CPU, 메모리)
java -jar wcs.jar -t process -p 12345                                             # 프로세스 상태만
java -jar wcs.jar -t tomcat  -sd /opt/tomcat --host-info -p 12345                 # 설정, 서버 사양, 프로세스 상태를 함께

```

위 경로는 예시입니다. 실행할 때 서버의 실제 경로를 지정합니다. `-sd`는 해당 제품의 설치 또는 도메인 디렉터리입니다.

`-f`나 `-sd`를 생략하면 경로를 물어봅니다. 스크립트에서는 경로를 명시해야 합니다.

실행 중인 WAS의 JVM 옵션, 메모리, 인코딩, APM 도구 사용 여부까지 같이 보려면 프로세스 ID를 줍니다.

```sh
java -jar wcs.jar -t wls9 -sd /u01/domains/mydomain -p 12345

```

(`-p` 없이 실행하면 JVM과 APM 표는 비어 있고 `N/A`로 나옵니다.)

### 제품별 처리 방식

- **Apache 2.4**: `Include`, `IncludeOptional`은 와일드카드와 디렉터리를 펼치고, 상대 경로는 `ServerRoot`를 기준으로 찾습니다. `httpd.conf`가 `ServerRoot` 밖에 있으면(다른 서버에서 복사한 파일) `httpd.conf`가 있는 폴더와 그 상위 폴더에서 먼저 찾습니다. 이때 절대 경로라도 그 경로에 파일이 없고 원래 `ServerRoot`로 시작하면(`Include /etc/httpd/conf.d/*.conf`) 복사본 폴더에서 찾습니다. 지시자와 값은 공백이나 탭으로 구분하고, 섹션은 깊이에 상관없이 읽어 3단계보다 깊은 섹션은 두 번째 부모 열에 이어 붙입니다. 분석하지 못한 줄이 있으면 나머지를 읽은 뒤 종료 코드 `1`로 끝납니다. `${NAME}`은 파일의 `Define`, 시작 스크립트의 변수, 실행한 셸의 환경 변수 순서로 찾아 치환하고, 어디에도 없으면 그대로 두고 경고합니다. `Include`는 Apache처럼 그 자리에서 읽으므로, include된 파일의 `Define`은 그 아래 줄부터 적용됩니다. 서로를 include하는 경우는 한 번만 읽습니다. `<If>`, `<IfDefine>` 같은 조건 구역은 평가하지 않고 안의 지시자를 그대로 보여줍니다.
- **Apache 시작 스크립트 변수**: LENA처럼 `Include ${INSTALL_PATH}/conf/extra/httpd-ssl.conf`, `Listen ${SERVICE_PORT}`의 값을 시작 스크립트가 정하는 경우, `httpd.conf` 폴더의 상위 폴더에 있는 `env.sh`(LENA, 이어서 `bin/customenv.sh`), 같은 폴더의 `env.sh`나 `envvars`(Debian, Ubuntu), 상위 폴더의 `bin/envvars`(Apache 빌드) 중 처음 찾은 파일을 읽습니다. 다른 파일이면 `-env`로 지정합니다. `export NAME=값`, `${X}`, `${X:-기본값}`, 따옴표, `` `expr ${A} + N` ``을 처리하고, `cd ...; pwd`, `` `hostname` `` 같은 명령이나 `if` 블록 안의 값은 실행하거나 짐작하지 않고 그대로 두며, 대입한 파일과 줄을 `value not known` 경고로 알려줍니다. 어디에도 대입이 없는 변수는 `not defined`로 알려줍니다. 다른 서버에서 복사한 설정이면 이 PC에 없는 절대 경로(`/engn/servers/WEB_8080/conf/extra/*.conf`)를 경로 뒷부분(`extra/*.conf`)으로 복사본 폴더에서 찾습니다.
- **Apache 요약 표**: 지시자 목록 뒤에 Listen(어느 `IfModule` 안인지 포함), VirtualHost(ServerName, ServerAlias, DocumentRoot, SSL 인증서, 적용되는 SSLProtocol), Log, WAS connection 표를 보여줍니다. WAS connection 표는 `ProxyPass`(`<Location>` 안의 형식 포함), `BalancerMember`, `JkMount`, `RewriteRule [P]`와 `JkMountFile`(uriworkermap.properties)의 매핑을 모으고, `JkWorkersFile`(기본 `conf/workers.properties`)을 읽어 JK worker 표(type, host:port, balance_workers)를 만듭니다. 여러 줄로 나눠 쓴 `balance_workers`, `worker.list`는 mod_jk처럼 이어 붙이고, `reference`로 물려받은 값도 반영합니다. `worker.list`의 lb worker마다 JK load balancing 표(멤버, route, 분배 비율, 상태)와 JK behavior 표(분배 방식, 세션 고정, 세션의 서버가 죽었을 때, 재시도 횟수, 복구 시점, 서버가 내려갔을 때 기다리는 시간, CPing, 응답 지연, 유휴 연결)를 보여줍니다. 기본값은 mod_jk 1.2.44 이후 기준이며, 실제 mod_jk 1.2.49의 status worker와 Tomcat 두 대로 장애 전환, 복구를 확인했습니다. Check 표는 workers 파일에 없는 worker를 쓰는 `JkMount`, `BalancerMember`가 없는 `balancer://`, 그리고 `sticky_session_force=true`, `socket_connect_timeout` 없음(서버가 내려간 직후 요청이 약 75초 기다림), 활성 멤버 하나뿐, `max_reply_timeouts` 없는 `reply_timeout`, 같은 route, 멤버가 아닌 redirect를 알려줍니다.
- **Tomcat**: `server.xml`의 Connector(스레드, acceptCount, TLS, AJP), Executor, Resource(데이터소스), Host, Valve, Context를 보여주고, 기본값을 쓰는 항목은 `(default)`로 표시합니다. `-sd`를 주면 `conf/context.xml`과 `server.xml`에 선언된 Engine과 Host의 `conf/ENGINE/HOST/*.xml`(Host에 `xmlBase`가 있으면 그 폴더)의 Resource, `bin/setenv.sh`의 `JAVA_OPTS`, `lib/catalina.jar`의 버전도 읽습니다. Tomcat이 읽지 않는 폴더(예: 백업으로 둔 `conf/unused/`)는 읽지 않습니다. 버전이 들어 있는 `lib/catalina.jar`는 `CATALINA_HOME`에서 읽습니다. `CATALINA_HOME`은 `-home`, `CATALINA_BASE` 자체(jar가 있으면), `CATALINA_BASE/bin`의 스크립트에 적힌 `CATALINA_HOME=`, 실행한 셸의 환경 변수 순서로 찾고, 어디서 찾았는지 함께 표시합니다. 찾지 못하면 Version 행에 이유를 표시합니다. `setenv.sh`는 Tomcat처럼 `CATALINA_BASE/bin`에 없으면 `CATALINA_HOME/bin`에서 읽습니다. Resource 표의 `defined in` 열이 정의된 파일을 알려줍니다. TLS 열은 `SSLEnabled="true"`일 때만 `on`이고, `scheme`과 `secure`는 extra 열에 적힌 값 그대로(`scheme=https secure=true`) 보여줍니다. Server의 `shutdown` 명령은 종료 포트의 비밀번호 역할을 하므로 기본값(`SHUTDOWN`)인지만 표시하고, 직접 정한 값은 `(custom, hidden)`으로 가립니다. 요약 표 외에 파일에 명시한 값만 모은 Connector settings(포트별 `keepAliveTimeout`, `maxPostSize`, `maxHttpHeaderSize`, `maxHeaderCount`, `proxyName`, `proxyPort` 등 13개), Executor settings(이름별 `maxQueueSize`, `maxIdleTime`, `threadPriority` 등 6개), Host settings(이름별 `deployOnStartup`, `deployIgnore`, `xmlBase` 등 7개) 표를 보여줍니다. 지정하지 않은 항목은 나오지 않습니다.
- **WebLogic 12, 14**: `config.xml`에는 기본값이 적혀 있지 않아 값이 없으면 `(default)`로 표시합니다. 동적 클러스터의 서버는 `config.xml`에 개별로 나오지 않아 클러스터 줄에 크기와 최대 개수, 템플릿, 접두어로 보여줍니다. 서버의 네트워크 채널과 공유 라이브러리도 표로 보여줍니다. SSL은 `<ssl>`에 `<enabled>true</enabled>`가 있을 때만 켜진 것으로 표시합니다. JVM 옵션은 `server-start`의 인자와 `bin/setDomainEnv.sh`의 해당 줄을 텍스트로 보여주며 실행 시점의 최종 값은 아닙니다.
- **WebSphere 8.5**: `variables.xml`의 `${변수}`를 서버, 노드, 셀 순서로 치환합니다. 데이터소스 사용자는 `security.xml`의 별칭에서 찾습니다. 데이터소스는 셀, 클러스터, 노드, 서버 범위의 `resources.xml`을 모두 읽고, 노드의 호스트 이름은 `serverindex.xml`에서 읽습니다.
- **nginx -T 출력**: `nginx -T`는 nginx가 실제로 읽은 모든 설정 파일을 한 파일로 내보냅니다. 이 출력을 `-f`로 주면 자동으로 알아보고, `include`를 디스크 대신 출력 안의 파일에서 찾습니다. 복사, 심볼릭 링크, 권한 문제가 없어 운영 서버에서 가장 정확한 방법입니다. `nginx -T`는 인증서 파일까지 열어 검사하므로 root로 실행해야 합니다(`sudo nginx -T`). 실패한 출력을 주면 원인과 실행 방법을 알려주고 종료합니다.
- **nginx**: `include`는 그 자리에서 읽고 와일드카드를 펼치며, 상대 경로는 `nginx.conf`가 있는 폴더를 기준으로 찾습니다. 다른 서버에서 복사한 설정이면 `include /etc/nginx/conf.d/*.conf` 같은 절대 경로를 복사본 폴더에서 찾고, 복사본 밖을 가리키는 심볼릭 링크(예: `sites-enabled/default`)는 경고하고 건너뜁니다. 결과는 Main, HTTP, Server, Location, Security header, Upstream, Stream server 표로 보여주고, 파일에 없는 값은 nginx 문서의 기본값을 `(default)`로 표시합니다. Server 표에는 `server_name`을 여러 줄로 나눠 적어도 모든 이름을 적힌 순서대로 보여주고, 다른 표에서는 서버를 첫 이름과 포트(예: `example.com:443`)로 구분합니다. `ssl_protocols`와 `add_header`는 서버마다 실제로 적용되는 값(server에 없으면 http 값)으로 판단합니다. Location 표는 `deny`, `internal`, server 안의 `if` 블록에 있는 `return`(certbot의 80 포트 리다이렉트)도 보여줍니다. 여러 서버가 include한 스니펫은 서버마다 읽지만 `files read`에는 한 번만 셉니다. Check 표는 `server_tokens`가 꺼져 있지 않은 경우, `autoindex on`, SSL 서버가 받는 TLSv1과 TLSv1.1, 인증서 없는 `ssl` 리스너, upstream이 아닌 이름으로 보내는 `proxy_pass`, HSTS 헤더가 없는 SSL 서버(리다이렉트만 하는 서버 제외), 자체 `add_header`가 있어 서버의 보안 헤더를 물려받지 못하는 location을 알려줍니다. `if`, `map` 같은 조건과 변수는 평가하지 않습니다.
- **nginx 요청 경로(`-url`, `-diff`)**: `-url`은 URL이 가는 server 블록, location, 결과(`proxy_pass`와 upstream 서버, `return`, 정적 파일, 301 리다이렉트)와 그렇게 정한 설정 줄을 Request routing 표로 보여줍니다. server는 포트, 정확한 이름, 가장 긴 앞 와일드카드, 가장 긴 뒤 와일드카드, 첫 정규식, `default_server` 순서로, location은 `=`, 가장 긴 접두사와 중첩 location, `^~`, 첫 정규식 순서로 nginx와 같이 고릅니다. `proxy_pass`가 있는 `location /pay/`는 `/pay` 요청을 `/pay/`로 301 리다이렉트한다는 것도 반영합니다. `-diff`는 `-f`나 `-sd`의 설정을 변경 전, `-diff`의 파일이나 폴더를 변경 후로 보고, 두 설정의 location과 server_name에서 만든 URL(`/pay/`에서 `/pay`, `/pay/`, `/pay/x` 등)과 `-url`로 준 URL 중 결과가 달라지는 것을 Routing changes 표로 보여줍니다. 같은 이유로 바뀐 URL은 하나로 묶고 개수를 표시하며, `-d`를 붙이면 비교한 모든 URL을 보여줍니다. 실제 nginx 1.27과 결과를 비교해 확인했습니다. `rewrite`, `if`, `try_files`, `error_page`는 따라가지 않고 "not followed"로 표시하며, `listen`의 IP 주소는 비교하지 않습니다.
- **WebtoB 5**: `*NODE`, `*SVRGROUP`, `*SERVER`, `*URI`, `*ALIAS`, `*LOGGING` 등을 읽고 알 수 없는 구역은 그대로 보여줍니다. 속성 이름의 대소문자는 구분하지 않습니다.
- **비밀값**: 비밀번호, 시크릿, 암호화된 값은 출력하지 않고 설정 여부만 `(set, hidden)`으로 표시합니다. JVM 옵션, URL, 속성 목록처럼 긴 값 안에 적힌 `...password=값`, `secret=값`, `://사용자:비밀번호@`는 값만 `(hidden)`으로 가립니다. 이름에 password, secret, pwd가 들어가면 비밀값이 아니어도 가려질 수 있습니다.
- **문자셋**: 설정 파일은 UTF-8로 읽을 수 있으면 UTF-8로, 아니면 실행 환경의 기본 문자셋이나 MS949로 읽습니다.

## 실행 옵션

| 옵션 | 설명 |
|---|---|
| `-h`, `--help` | 도움말 |
| `-t`, `--type` | 제품 종류 (위 표, 기본 `httpd`) |
| `-f`, `--filename` | 설정 파일 경로 (httpd, nginx, tomcat, jus7, webtob5, wls12) |
| `-sd`, `--serverdirectory` | 서버, 도메인, 프로파일 디렉터리 |
| `-home`, `--homedirectory` | Tomcat의 `CATALINA_HOME`이 `CATALINA_BASE`(`-sd`)와 다를 때 설치 디렉터리 |
| `-env`, `--envfile` | httpd의 `${변수}` 값을 정하는 시작 스크립트 파일(`env.sh`, `envvars`). 없으면 자동으로 찾습니다 |
| `-p`, `--pid` | 이 서버의 프로세스 ID. 결과 끝에 Local process snapshot 표(상태, 경과 시간, CPU 사용률, RSS)를 붙이고, wls8, wls9, wsp6은 JVM 옵션, 메모리, APM 정보도 읽습니다. PID가 없거나 읽을 권한이 없으면 경고하고 설정 분석 결과는 그대로 보여줍니다 |
| `--host-info` | 결과 앞에 이 서버의 사양(Local host 표)을 붙입니다 |
| `-url`, `--url` | nginx: 이 URL이 가는 server, location, 결과. 여러 번 줄 수 있습니다 (`http://host/path`, `https://host:8443/path`, `/path`) |
| `-diff`, `--diff` | nginx: 변경 후 설정 파일이나 폴더. `-f`, `-sd`의 설정과 비교해 결과가 달라지는 URL을 보여줍니다 |
| `-o`, `--output` | 콘솔에 출력 (기본 동작과 같아 생략해도 됩니다) |
| `-twk`, `--tablewidthkey` / `-twv`, `--tablewidthvalue` | 표의 키 칸, 값 칸 너비 (기본 40, 70) |
| `-d`, `--debug` | 디버그 로그 |

`-url`과 `-diff`를 nginx가 아닌 제품에 주면 종료 코드 `2`, `-diff` 경로가 없으면 종료 코드 `1`로 끝납니다. `-ws`, `-wp`(웹 서버로 결과 보기)는 비활성화되어 있어 지정하면 오류로 종료합니다. 알 수 없는 옵션이나 제품, 누락된 옵션 값, 잘못된 PID와 표 너비는 종료 코드 `2`로 알려줍니다. `-f`나 `-sd`로 준 경로가 없으면 종료 코드 `1`, 경로를 묻는 입력이 끊기면(파이프, 스크립트) 종료 코드 `2`로 끝납니다. PID와 표 너비에는 양의 정수를 지정합니다. `-`로 시작하는 상대 파일 경로에는 `./`를 붙입니다.

## 결과

- Host: 호스트 이름, OS 버전
- JVM, APM Tool: JVM 옵션, 사용 중인 APM 도구 (`-p`를 준 경우)
- Local host: wcs를 실행한 서버의 OS, CPU 모델, 물리 코어, 논리 CPU, 메모리. Linux는 소켓 수와 가용 메모리도 표시합니다. 가상 머신이나 컨테이너에서는 그 환경에 보이는 값입니다 (`-t host`, `--host-info`)
- Local process snapshot: `-p`로 준 프로세스의 상태, 경과 시간, CPU 사용률, RSS(KiB, JVM을 포함한 프로세스 전체의 상주 메모리) (`ps`로 읽음)
- Component Count: 서버, 클러스터, 애플리케이션, 데이터소스 개수
- Configuration: 서버(주소, 포트, 클러스터), 로그, 스레드 풀, 데이터소스, 애플리케이션 등 제품별 설정
- 이슈: 확인이 필요한 항목 (예: 데이터소스 비밀번호를 설정 파일에서 확인할 수 없음)

httpd는 `httpd.conf`의 지시자(`ServerRoot`, `Listen`, `ServerName`, `IfModule`, `VirtualHost` 등)를 파일별 표로 보여주고, 그 뒤에 Listen, VirtualHost, Log, WAS connection, JK worker, JK load balancing, JK behavior 요약 표를 보여줍니다.

### 출력 예

WebLogic 9 도메인 하나를 읽은 결과의 일부입니다.

```text
  *** Host (machine running wcs, not from the configuration) ***
+----------------------+--------------------------------+
| Hostname             | myhost                         |
| OS Version Info      | Linux 3.10.0                   |
+----------------------+--------------------------------+

  *** Component Count ***
+----------------------+---------------------------------------------------------------+
| Name                 | Value / Count                                                 |
+----------------------+---------------------------------------------------------------+
| Server / Thread      | 2                                                             |
| Cluster              | 0                                                             |
| Application          | 0                                                             |
| DataSource           | 0                                                             |
+----------------------+---------------------------------------------------------------+

  *** Server (2) ***
+----------------------+-----------+----------------------+----------------+--------------------+
| Server Name          | Version   | Address              | Port           | Cluster            |
+----------------------+-----------+----------------------+----------------+--------------------+
| AdminServer          | 9.2.3.0   | (default) all        | (default) 7001 | off                |
| ms1                  | 9.2.3.0   | (default) all        | 7003           | off                |
+----------------------+-----------+----------------------+----------------+--------------------+

```

설정 파일에 없는 값은 제품 기본값이 정해져 있으면 `(default) 값`으로, 아니면 `(X) N/A`로 표시합니다.

## 제한 사항

- 설정 파일 기준입니다. 실행 중에 바뀐 값이나 시작 스크립트로 넘긴 최종 값은 알 수 없습니다(`-p`로 프로세스 정보 일부만 읽습니다). httpd의 `${변수}`는 시작 스크립트의 단순한 대입만 읽습니다.
- 보안 점검 도구가 아닙니다. Check 표는 참고용이고 점검 기준 전체를 다루지 않습니다.
- 새로 추가한 제품은 실제 서버의 설정 파일로 확인하지 못했습니다. 아래 검증 범위를 참고하세요.
- 결과는 콘솔 표로 출력하며 JSON 출력은 지원하지 않습니다.
- 네트워크에 접속하지 않고, 결과를 외부로 보내지 않으며, 설정 파일을 바꾸지 않습니다. 분석하는 PC에서 OS 명령을 실행하는 경우는 다음과 같습니다. wls8, wls9, ipl6, ipl7 결과의 Host 표와 `-t host`, `--host-info`의 Local host 표는 wcs를 실행한 PC의 값(`hostname`, `uname`, Linux는 `lscpu`, `getconf`와 `/proc/meminfo`, macOS는 `system_profiler`)이고, `-p`로 준 프로세스와 `-t java_process`의 Java 프로세스는 `ps`로 읽습니다. `-t java_process`는 Java 버전을 알기 위해 그 프로세스의 `java`(절대 경로로 실행된 경우만)를 셸 없이 `-fullversion`으로 실행합니다. 다른 서버에서 복사한 설정을 분석하면 이 표들은 그 서버가 아니라 분석한 PC의 값입니다.
- 출력에는 호스트 이름, 경로, 데이터소스 URL이 포함됩니다. 공유 전에 내용을 확인해야 합니다.

### 검증 범위

- 샘플 설정 파일을 실제 Java 5에서 실행해 확인한 제품: httpd 2.4, nginx, tomcat 9와 10.1, jus7(8), webtob5, wls9, wls12(14), wsp85.
- nginx는 공식 Docker 이미지(nginx 1.27)와 Ubuntu 24.04 패키지의 기본 설정 파일과 `nginx -T` 출력, 그리고 nginx 1.27의 `nginx -t`를 통과한 테스트 설정으로 확인했습니다. Apache 요약 표는 공식 httpd 2.4 이미지와 Ubuntu 24.04 apache2 패키지의 기본 설정, 그리고 Ubuntu apache2와 mod_jk의 `apache2 -t`를 통과한 테스트 설정(LENA 형식의 `env.sh`를 읽어 실행한 설정 포함)으로 확인했습니다. 시작 스크립트 변수는 Ubuntu 24.04의 `/etc/apache2/envvars`로도 확인했습니다. 운영 중인 서버의 설정 파일로는 확인하지 못했습니다.
- 실제 설치한 서버의 설정 파일로 확인한 제품: WebLogic 8.1.6(`wls8`), 9.2.3(`wls9`), 10.3.6(`wls9`, `wls12`), WebSphere 8.5.5.31과 9.0.5.29(`wsp85`, 서버 디렉터리는 `wsp6`). 모두 설치 직후의 기본 도메인과 프로파일이라 클러스터, 데이터소스 같은 구성은 거의 없습니다.
- Apache 2.4, Tomcat 9와 10, JEUS 7과 8, WebtoB 5, WebLogic 12와 14, WebSphere 8.5는 문서와 웹 자료를 바탕으로 작성한 샘플로 검증했으며, 실제 서버 설정 파일로는 검증하지 않았습니다. JEUS 7과 8, WebtoB 5, WebSphere 8.5는 공식 문서 본문과의 대조도 수행하지 못했습니다. 실제 파일의 요소 이름이나 구조가 다르면 값이 `(X) N/A`로 표시되거나 누락될 수 있습니다. 새 파서는 각 요소를 선택 사항으로 처리합니다.
- jus6, wsp6, ipl6, ipl7은 직접 만든 샘플로도 확인했습니다(한 줄 XML, 작은따옴표, XML 접두어 같은 형식 차이 포함). jus6은 실제 설치한 JEUS 5.0과 6.0의 설정 파일로도 확인했고, ipl6, ipl7은 실제 서버의 설정 파일로는 확인하지 못했습니다.
- java_process는 실제 설치한 서버에서 실행 중인 Tomcat 9, JEUS 5와 6, JBoss 5.1과 EAP 6.2, WebLogic 8.1, WebSphere 9.0 프로세스로 확인했습니다(Java 5 ~ 8, Sun, Zulu(OpenJDK), IBM JDK).

## 변경 이력

버전별 변경 내역은 [RELEASE_NOTES.md](RELEASE_NOTES.md)에 있습니다.

## 관련 문서

- [배포 파일](https://github.com/sarcio/wcs): `wcs.jar`
- [소스 저장소](https://github.com/sarcio/wcs-src)
- [릴리스 노트](RELEASE_NOTES.md)
