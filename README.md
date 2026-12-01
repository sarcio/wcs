# wcs

WAS Configuration Scanner (v0.6.4)

WAS와 웹서버의 설정 파일을 읽어 호스트, JVM 옵션, 포트, 스레드, 데이터소스, 애플리케이션 같은 구성을 표 하나로 정리해 보여주는 도구입니다. 서버에 들어가 설정 파일을 하나씩 열어보지 않고 구성을 빠르게 파악하거나 점검할 때 씁니다. Apache httpd 설정만 보던 acval에서 확장되어 나왔습니다.

## 요구사항
- Java 5 이상 (외부 라이브러리 불필요, jar 하나로 실행)

## 지원 제품
`-t`로 제품을 고르고(기본 `httpd`), 제품마다 설정 파일 하나(`-f`)나 설치 디렉터리(`-sd`)를 줍니다.

| `-t` | 제품 | 입력 | 읽는 파일 |
|---|---|---|---|
| `httpd` | Apache HTTP Server | `-f httpd.conf 경로` | `httpd.conf` |
| `tomcat` | Apache Tomcat | `-f server.xml 경로` | `server.xml` |
| `jus6` (`jeus6`) | TmaxSoft JEUS 6 | `-sd` 도메인 디렉터리 | `JEUSMain.xml`, `WEBMain.xml` |
| `wls8` (`weblogic8`) | Oracle WebLogic 8 | `-sd` 도메인 디렉터리 | `config.xml` |
| `wls9` (`weblogic9`) | Oracle WebLogic 9 이상 | `-sd` 도메인 디렉터리 | `config/config.xml`과 JDBC 설정 |
| `wsp6` (`websphere6`) | IBM WebSphere 6 | `-sd` 서버 디렉터리 | `server.xml`, `serverindex.xml`, `resources.xml` |
| `ipl6` (`iplanet6`) | iPlanet (Sun Web Server) 6 | `-sd` 인스턴스 디렉터리 | `config/server.xml`, `config/magnus.conf`, obj 파일 |
| `ipl7` (`iplanet7`) | iPlanet (Sun Web Server) 7 | `-sd` 인스턴스 디렉터리 | `config/server.xml`, obj 파일 |
| `java_process` | 실행 중인 Java 프로세스 | `-p PID` | 프로세스 정보 |

### 테스트한 제품
복원 후 **httpd와 WebLogic 9만** 실제 Java 5에서 확인했습니다. 나머지 제품은 원본 코드 그대로이고 복원 후에는 확인하지 않았습니다.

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
| `-f`, `--filename` | 설정 파일 경로 (httpd, tomcat) |
| `-sd`, `--serverdirectory` | 서버, 도메인 디렉터리 (WAS, iPlanet) |
| `-p`, `--pid` | 프로세스 ID. JVM 옵션, 메모리, APM 정보를 추가로 읽습니다 |
| `-o`, `--output` | 콘솔에 출력 (기본 동작과 같아 생략해도 됩니다) |
| `-twk`, `--tablewidthkey` / `-twv`, `--tablewidthvalue` | 표의 키 칸, 값 칸 너비 (기본 40, 70) |
| `-d`, `--debug` | 디버그 로그 |

`-ws`, `-wp`(웹 서버로 결과 보기)는 원본 코드에서 비활성화되어 있어 동작하지 않습니다.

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
