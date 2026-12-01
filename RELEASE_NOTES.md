# 릴리스 노트

각 버전의 실행 파일은 같은 이름의 태그와 [wcs 저장소](https://github.com/sarcio/wcs)에 있습니다. 버전 번호는 버그 수정이면 끝자리, 기능이나 동작이 바뀌면 가운데 자리를 올립니다.

wcs는 WAS Configuration Scanner입니다. Apache httpd 전용이던 acval에서 확장되어 나왔고, httpd에 더해 Tomcat, JEUS 6, WebLogic 8/9, WebSphere 6, iPlanet 6/7 설정을 분석합니다.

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
