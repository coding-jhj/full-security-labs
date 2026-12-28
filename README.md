# Full-Security Labs
### 보안 인프라 구축·로그 수집·공격 실습

## 요약

네트워크와 서버를 직접 구축하고, 로그 수집 과정을 확인했으며, 공격 실습까지 수행한 **개인 과제**입니다.

- **구축:** 네트워크, 방화벽, VPN, 서버 모니터링
- **로그 수집:** 서버 로그가 웹 조회 화면까지 전달되는 것을 확인
- **공격 실습:** 대상 서버의 **관리자 권한(Root Flag) 획득**

---

- **내 역할:** 전체 구축과 검증 (개인 과제)
- **기간:** 2026.09
- **환경:** GNS3, VirtualBox

## 실습 환경

![네트워크 구성도](images/1-topology.png)

네트워크는 **GNS3**, 서버와 공격 실습은 **VirtualBox**에서 따로 구성했습니다.

- **네트워크:** 라우터 R1~R4, 스위치, ASAv 방화벽 (VLAN, OSPF)
- **원격 접속:** pfSense (OpenVPN)
- **모니터링:** Wazuh, OSSEC, Zabbix, PMM, Snort 3
- **주요 서버:** DNS, Web-DB
- **공격:** Kali Linux → Earth(취약 서버)

## 구축 결과

| 구분 | 구축 내용 | 확인 결과 |
| --- | --- | --- |
| 네트워크 | OSPF, VLAN | OSPF 이웃 FULL, VLAN 간 ping 성공 |
| 원격 접속 | pfSense OpenVPN | VPN 연결, AES-256-GCM 암호화 |
| 서버 | DNS, Web-DB | 이름 조회 성공, 웹 응답 200 OK |
| 보안 모니터링 | Wazuh, OSSEC | 대시보드 경보 확인, OSSEC 매니저 구동 |
| 상태 모니터링 | Zabbix, PMM | 서버·DB 연결 정상 |

![VPN 연결 상태](images/2-vpn.png)

## 로그 추적

DNS 서버의 로그 서비스를 재시작한 기록이 **각 단계에 도착하는지** 따라갔습니다.

**DNS 서버 → Web-DB 서버 → MariaDB → LogAnalyzer(웹 조회)**

Web-DB 서버에 수신된 로그

![Web-DB 서버 수신 로그](images/3-log-received.png)

LogAnalyzer에서 조회한 같은 로그

![LogAnalyzer 검색 결과](images/4-loganalyzer.png)

## Snort IDS 설정

Snort 3를 source build로 설치하고 rule 3개를 작성한 뒤, **설정 검증**을 통과했습니다.

| 탐지 대상 | 조건 |
| --- | --- |
| 취약 서버로 향하는 ping | ICMP |
| 웹 서버의 계정 파일 접근 시도 | HTTP 요청의 `/etc/passwd` |
| 취약 서버에서 Kali로의 SSH 접속 | TCP 22 |

## 공격 실습

### 1. 정찰
port **22·80·443**과 관리자 페이지를 확인했습니다.

![port 스캔](images/5-portscan.png)

![웹 경로 탐색](images/6-webpath.png)

### 2. 계정 확보
XOR 암호의 key를 복구해 **관리자로 로그인**했습니다.

### 3. 침투
명령 차단 filter를 **base64 인코딩으로 우회**해 원격 접속했습니다.

![원격 접속과 User Flag](images/7-reverse-shell.png)

### 4. 권한 상승
SUID 실행 파일을 분석해 **관리자 권한**을 얻었습니다.

![Root Flag](images/8-root.png)

## 문제 해결

| 문제 | 원인 | 해결 |
| --- | --- | --- |
| 로그 검색 결과가 엉뚱함 | 검색어가 서버 이름이 아닌 본문에 일치 | 메시지 내용으로 재검색 |
| 웹 경로 탐색 실패 | 도메인 이름 미등록 | `/etc/hosts`에 추가 |
| 원격 접속 명령 차단 | 서버의 명령 filter | base64 인코딩으로 우회 |

## 한계

- 방화벽 ACL이 **모든 통신을 허용**해 접근 통제 효과는 없었습니다. 필요한 port만 허용해야 합니다.
- Snort rule의 **탐지 결과는 확인 자료를 남기지 못했습니다.**
- 공격 실습 중 관제 장비가 탐지하는지는 확인하지 않았습니다.

## 배운 점

- **로그는 검색 조건까지 확인해야 한다:**\
  서버 이름으로 검색했더니 관계없는 기록이 나왔습니다. 검색어가 **어느 항목에 일치했는지** 봐야 한다는 점을 배웠습니다.
- **문자열 차단만으로는 부족하다:**\
  막혔던 명령이 인코딩만으로 실행됐습니다. 탐지에서도 **실제 실행된 행위**를 함께 봐야 한다고 생각했습니다.
