# wcs

WAS Configuration Scanner (v0.7.2)

WAS와 웹서버의 설정 파일을 읽어 호스트, JVM 옵션, 포트, 스레드, 데이터소스, 애플리케이션 같은 구성을 표 하나로 정리해 보여주는 도구입니다. 서버에 들어가 설정 파일을 하나씩 열어보지 않고 구성을 빠르게 파악하거나 점검할 때 씁니다. Apache httpd 설정만 보던 acval에서 확장되어 나왔습니다.

## 이럴 때 유용합니다
- **처음 맡은 서버의 구성 파악**: 설정 파일 여러 개를 열지 않고 포트, 스레드, 데이터소스, 애플리케이션을 한 번에 봅니다.
- **APM이나 모니터링 도입 전 사전 조사**: 서버 수와 포트, JVM 옵션, 이미 쓰고 있는 APM 도구(`-p`)를 미리 확인합니다.
- **점검 보고서, 인수인계 문서 작성**: 결과를 파일로 저장해 구성 정리에 그대로 쓸 수 있습니다.
- **서버 간 설정 비교**: 같은 명령으로 뽑은 결과를 나란히 놓고 차이를 봅니다.
- **장애 대응 중 설정 확인**: 스레드 풀, 커넥션 풀 크기, 타임아웃 같은 값을 빠르게 찾습니다.

## 특징
- **설치 없이 jar 하나**: 외부 라이브러리 없이 Java 5 이상에서 실행되므로 오래된 서버에도 그대로 가져가 쓸 수 있습니다.
- **읽기만 합니다**: 설정 파일이나 서버를 바꾸지 않고, 외부로 접속하거나 결과를 전송하지 않습니다.
- **비밀값을 출력하지 않습니다**: 비밀번호, 시크릿, 암호화된 값은 설정 여부만 표시하므로 결과를 공유하기 쉽습니다.
- **한 도구로 여러 제품**: 국내 환경에 많은 JEUS, WebtoB를 Apache, Tomcat, WebLogic, WebSphere와 같은 방식으로 봅니다.
- **기본값 표시**: 설정 파일에 적혀 있지 않아 기본값으로 동작하는 항목을 `(default)`로 구분합니다(Tomcat, WebLogic 12와 14, WebtoB 5 등).
- **확인할 항목 안내**: 시크릿 없는 AJP 커넥터, 운영 모드가 아닌 도메인 같은 항목을 Check 표로 보여줍니다(일부 제품).

## 할 수 없는 것
- 설정 파일 기준입니다. 실행 중에 바뀐 값이나 환경 변수, 시작 스크립트로 넘긴 최종 값은 알 수 없습니다(`-p`로 프로세스 정보 일부만 읽습니다).
- 보안 점검 도구가 아닙니다. Check 표는 참고용이고 점검 기준 전체를 다루지 않습니다.
- 새로 추가한 제품은 실제 서버의 설정 파일로 확인하지 못했습니다. 아래 "확인 범위"를 보세요.
- 결과는 콘솔 표로만 나옵니다. JSON 같은 형식은 아직 없습니다.

## 요구사항
- Java 5 이상 (외부 라이브러리 불필요, jar 하나로 실행)

## 지원 제품
`-t`로 제품을 고르고(기본 `httpd`), 제품마다 설정 파일 하나(`-f`)나 설치 디렉터리(`-sd`)를 줍니다.

| `-t` | 제품 | 입력 | 읽는 파일 |
|---|---|---|---|
| `httpd` | Apache HTTP Server 2.2, 2.4 | `-f httpd.conf 경로` | `httpd.conf`와 `Include`, `IncludeOptional` 파일 |
| `tomcat` | Apache Tomcat 7 ~ 10.1 | `-sd CATALINA_BASE` 또는 `-f server.xml 경로` | `conf/server.xml`, `bin/setenv.sh`, `lib/catalina.jar`(버전) |
| `jus7`, `jus8` (`jeus7`, `jeus8`) | TmaxSoft JEUS 7, 8 | `-sd` 도메인 디렉터리 또는 `-f domain.xml` | `config/domain.xml` |
| `jus6` (`jeus6`) | TmaxSoft JEUS 6 | `-sd` 도메인 디렉터리 | `JEUSMain.xml`, `WEBMain.xml` |
| `webtob5` (`webtob`) | TmaxSoft WebtoB 5 | `-f http.m 경로` 또는 `-sd WEBTOB_HOME` | `config/http.m` |
| `wls12`, `wls14` (`weblogic12`, `weblogic14`) | Oracle WebLogic 12c, 14c | `-sd` 도메인 디렉터리 또는 `-f config.xml` | `config/config.xml`, `config/jdbc/*-jdbc.xml`, `bin/setDomainEnv.sh` |
| `wls9` (`weblogic9`) | Oracle WebLogic 9 이상 | `-sd` 도메인 디렉터리 | `config/config.xml`과 JDBC 설정 |
| `wls8` (`weblogic8`) | Oracle WebLogic 8 | `-sd` 도메인 디렉터리 | `config.xml` |
| `wsp85` (`websphere85`, `wsp8`) | IBM WebSphere 8.0, 8.5 | `-sd` 프로파일 디렉터리(또는 `config`, 셀 디렉터리) | `cells/*/` 아래 `cell.xml`, `security.xml`, `variables.xml`, `resources.xml`, `nodes/*/serverindex.xml`, `servers/*/server.xml`, `clusters`, `applications` |
| `wsp6` (`websphere6`) | IBM WebSphere 6 | `-sd` 서버 디렉터리 | `server.xml`, `serverindex.xml`, `resources.xml` |
| `ipl6` (`iplanet6`) | iPlanet (Sun Web Server) 6 | `-sd` 인스턴스 디렉터리 | `config/server.xml`, `config/magnus.conf`, obj 파일 |
| `ipl7` (`iplanet7`) | iPlanet (Sun Web Server) 7 | `-sd` 인스턴스 디렉터리 | `config/server.xml`, obj 파일 |
| `java_process` | 실행 중인 Java 프로세스 | `-p PID` | 프로세스 정보 |

### 확인 범위 (꼭 읽어주세요)
- 아래 제품은 **샘플 설정 파일로 실제 Java 5에서 실행해 확인**했습니다: httpd 2.4, tomcat 9와 10.1, jus7(8), webtob5, wls9, wls12(14), wsp85.
- **새로 추가한 제품(Apache 2.4, Tomcat 9와 10, JEUS 7과 8, WebtoB 5, WebLogic 12와 14, WebSphere 8.5)은 실제 서버의 설정 파일로는 아직 확인하지 못했습니다.** 제품 공식 문서와 웹 자료를 근거로 만들었고, 샘플도 그 자료를 보고 직접 만든 것입니다. 특히 JEUS 7과 8, WebtoB 5, WebSphere 8.5는 공식 문서 본문을 읽지 못한 채 만들어서, 실제 파일과 요소 이름이 다르면 값이 `(X) N/A`로 나오거나 빠질 수 있습니다. 새 파서는 요소를 이름으로 찾고 모든 요소를 선택 사항으로 다뤄서 중단되지는 않습니다.
- jus6, wls8, wsp6, ipl6, ipl7은 직접 만든 샘플로 확인했습니다(한 줄 XML, 작은따옴표, XML 접두어 같은 형식 차이 포함). 실제 서버의 설정 파일로는 확인하지 못했습니다. java_process는 확인하지 않았습니다.

## 실행

Apache httpd:
```
java -jar wcs.jar -t httpd -f /etc/httpd/conf/httpd.conf
```

WebLogic 9 (도메인 디렉터리를 주면 `config/config.xml`을 읽습니다):
```
java -jar wcs.jar -t wls9 -sd /u01/domains/mydomain
```

결과는 표준 출력으로 나오므로 파일로 저장할 수 있습니다.
```
java -jar wcs.jar -t wls9 -sd /u01/domains/mydomain > result.txt
```

### 제품별 실행 예
```
java -jar wcs.jar -t httpd   -f /etc/httpd/conf/httpd.conf                       # Apache 2.2, 2.4
java -jar wcs.jar -t tomcat  -sd /opt/tomcat                                      # Tomcat 7 ~ 10.1 (-f server.xml 도 가능)
java -jar wcs.jar -t jus8    -sd /opt/tmax/jeus8/domains/jeus_domain              # JEUS 7, 8 (jus7도 같음)
java -jar wcs.jar -t webtob5 -f /opt/tmax/webtob/config/http.m                    # WebtoB 5
java -jar wcs.jar -t wls14   -sd /u01/domains/mydomain                            # WebLogic 12, 14 (wls12도 같음)
java -jar wcs.jar -t wsp85   -sd /opt/IBM/WebSphere/AppServer/profiles/AppSrv01   # WebSphere 8.0, 8.5
```
위 경로는 예시이고, 서버의 실제 경로를 주세요. `-sd`는 해당 제품의 설치 또는 도메인 디렉터리입니다.

`-f`나 `-sd`를 생략하면 경로를 물어봅니다. 스크립트에서 쓸 때는 항상 지정하세요.

실행 중인 WAS의 JVM 옵션, 메모리, 인코딩, APM 도구 사용 여부까지 같이 보려면 프로세스 ID를 줍니다.
```
java -jar wcs.jar -t wls9 -sd /u01/domains/mydomain -p 12345
```
(`-p` 없이 실행하면 JVM과 APM 표는 비어 있고 `N/A`로 나옵니다.)

## 옵션
| 옵션 | 설명 |
|---|---|
| `-h`, `--help` | 도움말 |
| `-t`, `--type` | 제품 종류 (위 표, 기본 `httpd`) |
| `-f`, `--filename` | 설정 파일 경로 (httpd, tomcat, jus7, webtob5, wls12) |
| `-sd`, `--serverdirectory` | 서버, 도메인, 프로파일 디렉터리 |
| `-p`, `--pid` | 프로세스 ID. JVM 옵션, 메모리, APM 정보를 추가로 읽습니다 |
| `-o`, `--output` | 콘솔에 출력 (기본 동작과 같아 생략해도 됩니다) |
| `-twk`, `--tablewidthkey` / `-twv`, `--tablewidthvalue` | 표의 키 칸, 값 칸 너비 (기본 40, 70) |
| `-d`, `--debug` | 디버그 로그 |

`-ws`, `-wp`(웹 서버로 결과 보기)는 비활성화되어 있어 지정하면 오류로 종료합니다. 알 수 없는 옵션이나 제품, 누락된 옵션 값, 잘못된 PID와 표 너비는 종료 코드 `2`로 알려줍니다. `-f`나 `-sd`로 준 경로가 없으면 종료 코드 `1`, 경로를 묻는 입력이 끊기면(파이프, 스크립트) 종료 코드 `2`로 끝납니다. PID와 표 너비에는 양의 정수를 지정하세요. `-`로 시작하는 상대 파일 경로는 `./`를 붙여 주세요.

## 제품별 메모
- **Apache 2.4**: `Include`, `IncludeOptional`은 와일드카드와 디렉터리를 펼치고, 상대 경로는 `ServerRoot`를 기준으로 찾습니다. 스캔하는 서버에 `ServerRoot`가 없으면 `httpd.conf`가 있는 폴더와 그 상위 폴더에서도 찾습니다. 파일에 있는 `Define`은 `${NAME}`으로 치환하고, 파일에 없는 변수(환경 변수 등)는 그대로 둡니다. `Include`는 Apache처럼 그 자리에서 읽으므로, include된 파일의 `Define`은 그 아래 줄부터 적용됩니다. 서로를 include하는 경우는 한 번만 읽습니다. `<If>`, `<IfDefine>` 같은 조건 구역은 평가하지 않고 안의 지시자를 그대로 보여줍니다.
- **Tomcat**: `server.xml`의 Connector(스레드, acceptCount, TLS, AJP), Executor, Resource(데이터소스), Host, Valve, Context를 보여주고, 기본값을 쓰는 항목은 `(default)`로 표시합니다. `-sd`를 주면 `bin/setenv.sh`의 `JAVA_OPTS`와 `lib/catalina.jar`의 버전도 읽습니다. TLS는 `SSLEnabled="true"`일 때만 `on`으로 표시하고, `secure`나 `scheme="https"`만 있는 커넥터는 TLS 프록시 뒤에 있는 것으로 따로 표시합니다.
- **WebLogic 12, 14**: `config.xml`에는 기본값이 적혀 있지 않아 값이 없으면 `(default)`로 표시합니다. 동적 클러스터의 서버는 `config.xml`에 개별로 나오지 않아 클러스터 줄에 최대 개수, 템플릿, 접두어로 보여줍니다. SSL은 `<ssl>`에 `<enabled>true</enabled>`가 있을 때만 켜진 것으로 표시합니다. JVM 옵션은 `server-start`의 인자와 `bin/setDomainEnv.sh`의 해당 줄을 텍스트로 보여주며 실행 시점의 최종 값은 아닙니다.
- **WebSphere 8.5**: `variables.xml`의 `${변수}`를 서버, 노드, 셀 순서로 치환합니다. 데이터소스 사용자는 `security.xml`의 별칭에서 찾습니다.
- **WebtoB 5**: `*NODE`, `*SVRGROUP`, `*SERVER`, `*URI`, `*ALIAS`, `*LOGGING` 등을 읽고 알 수 없는 구역은 그대로 보여줍니다. 속성 이름의 대소문자는 구분하지 않습니다.
- **비밀값**: 비밀번호, 시크릿, 암호화된 값은 출력하지 않고 설정 여부만 `(set, hidden)`으로 표시합니다.

## 결과 예
WebLogic 9 도메인 하나를 읽은 결과의 일부입니다.
```
  *** Host ***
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
+----------------------+-----------+----------------------+-------+--------------------+
| Server Name          | Version   | Address              | Port  | Cluster            |
+----------------------+-----------+----------------------+-------+--------------------+
| AdminServer          | (X) N/A   | (X) N/A              | 7001  | off                |
| ms1                  | (X) N/A   | (X) N/A              | 7003  | off                |
+----------------------+-----------+----------------------+-------+--------------------+
```
값이 설정 파일에 없으면 `(X) N/A`로 표시합니다.

## 결과 항목
- Host: 호스트 이름, OS 버전
- JVM, APM Tool: JVM 옵션, 사용 중인 APM 도구 (`-p`를 준 경우)
- Component Count: 서버, 클러스터, 애플리케이션, 데이터소스 개수
- Configuration: 서버(주소, 포트, 클러스터), 로그, 스레드 풀, 데이터소스, 애플리케이션 등 제품별 설정
- 이슈: 확인이 필요한 항목 (예: 데이터소스 비밀번호를 설정 파일에서 확인할 수 없음)

httpd는 `httpd.conf`의 지시자(`ServerRoot`, `Listen`, `ServerName`, `IfModule`, `VirtualHost` 등)를 파일별 표로 보여줍니다.

## 주의
- 설정 파일을 읽기만 하고 서버나 파일을 바꾸지 않으며, 외부로 접속하거나 전송하지 않습니다. 호스트와 프로세스 정보를 얻으려고 OS 명령을 실행하고, 포트 사용 여부는 이 서버에서 확인합니다.
- 출력에는 호스트 이름, 경로, 데이터소스 URL 같은 서버 정보가 들어 있으니 공유할 때 확인하세요.
- 이 저장소에는 실행 파일(`wcs.jar`)만 있습니다. 소스는 별도 저장소에서 관리합니다.
- 버전별 변경 내용은 [RELEASE_NOTES.md](RELEASE_NOTES.md)를 보세요.
