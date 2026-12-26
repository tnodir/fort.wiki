# Glossary: Korean

The translations of the [Glossary](Glossary)'s terms in `src/ui/i18n/i18n_ko.ts`: see there the terms' meaning and the rules. A note names the `.ts` strings to be brought in line with the glossary.

## Style

- Commands and buttons: a noun phrase, e.g. «경로 복사» (*Copy Path*).
- Polite style: «…하시겠습니까?», «…하세요».
- Quotes: "…".

## Filtering

| Term | Translation | Note |
|---|---|---|
| Filter Enabled | 필터링 활성화됨 |  |
| Filter Mode | 필터 모드 |  |
| Auto-Learn | 자동 학습 |  |
| Ask to Connect | 연결 요청 |  |
| Block, if not allowed | 차단, 허용하지 않을 경우 |  |
| Allow, if not blocked | 허용, 차단하지 않을 경우 |  |
| Ignore, if not blocked or allowed | 무시, 차단 또는 허용하지 않을 경우 |  |
| Block Traffic | 트래픽 차단 |  |
| No Block | 차단 없음 |  |
| Block All Traffic (incl. Localhost) | 모든 트래픽 차단 (로컬 호스트 포함) |  |
| Block Internet Traffic | 인터넷 트래픽 차단 |  |
| Block LAN Traffic | LAN 트래픽 차단 |  |

## Actions and alerts

| Term | Translation | Note |
|---|---|---|
| Allow | 허용 |  |
| Block | 차단 |  |
| Ask | 묻기 |  |
| Drop | 버리기 |  |
| Kill Process | 프로세스 종료 |  |
| Alert | 알림 | Not «경고» (a warning). The `.ts` also has: «경고» (FilterEditDialog, TerminatingRuleSelector). |
| Alerts | 알림 | As **Alert**. The `.ts` also has: «경고» (ProgramsWindow). |
| Alert Program | 경고 프로그램 |  |
| Alerted only | 알림만 | As **Alert**. The `.ts` also has: «경고만» (StatisticsPage). |
| Snooze Alerts | 스누즈 알림 |  |
| Paused Connections | 일시 중지된 연결 |  |
| Allow once | 한 번만 허용 |  |
| Block once | 한 번 차단 |  |
| Allow Process | 프로세스 허용 |  |
| Allowed | 허용됨 |  |
| Blocked | 차단됨 |  |
| Inherited | 상속됨 |  |

## Programs

| Term | Translation | Note |
|---|---|---|
| Program | 프로그램 |  |
| Programs | 프로그램 |  |
| Wildcard Paths | 와일드카드 경로 |  |
| Network Filters | 네트워크 필터 |  |
| Parked | 압축됨 |  |
| Purge Obsolete | 사용되지 않는 항목 정리 | The `.ts` also has: «사용되지 않는 제거» (ProgramsWindow). |

## Groups, Zones, Rules

| Term | Translation | Note |
|---|---|---|
| Group | 그룹 |  |
| Groups | 그룹 |  |
| Exclusive | 독점 | Not «고유», used in the Groups' hints. |
| Zone | 영역 | Not «대역» or «구역». The `.ts` also has: «대역» (ConnListModel, ZoneListModel); «구역» (FilterSimWindow). |
| Zones | 영역 | As **Zone**. The `.ts` also has: «대역» (ZonesSelector, ZonesWindow); «구역» (AppListModel); «대역 관리» (TrayIcon). |
| Inline Zones | 인라인 영역 |  |
| Hosts Zones | 호스트 영역 |  |
| Usages | 사용처 |  |
| Rule | 규칙 |  |
| Rules | 규칙 |  |
| Application Rules | 응용 프로그램 규칙 |  |
| Preset Rules | 사전 설정 규칙 |  |
| Global Rules, applied before App Rules | 앱 규칙 이전에 적용되는 전역 규칙 |  |
| Global Rules, applied after App Rules | 앱 규칙 다음에 적용되는 전역 규칙 |  |
| Terminating Rule | 종료 규칙 | The `.ts` also has: «규칙 종료» (RuleListModel); «규칙 종료 중» (ConnListModel). |
| Speed Limit | 속도 제한 |  |
| Speed Limits | 속도 제한 | The `.ts` also has: «제한 속도» (TrayIcon). |
| Time Period | 기간 | Not «시간대» or «시기». |
| Time Periods | 기간 |  |
| Intervals | 간격 |  |

## Connections and addresses

| Term | Translation | Note |
|---|---|---|
| Connections | 연결 |  |
| Connections History | 연결 기록 |  |
| Inbound | 인바운드 |  |
| Outbound | 아웃바운드 |  |
| Local IP | 로컬 IP | *Invalid local IP address* says «원격» (remote) by mistake. |
| Remote IP | 원격 IP |  |
| LAN | LAN |  |
| Local Area Network | 근거리 통신망 | As in the LAN option's hint; «영역» is **Zone**. The `.ts` also has: «로컬 영역 네트워크» (AddressesPage). |
| Internet | 인터넷 |  |
| Localhost | 로컬 호스트 |  |
| IP Addresses | IP 주소 |  |
| Network Profile | 네트워크 프로필 |  |
| Filter Simulator | 필터 시뮬레이터 |  |

## DNS

| Term | Translation | Note |
|---|---|---|
| DNS Forwarder | DNS 전달자 |  |
| Filter DNS | DNS 필터링 |  |
| Block Zones | 차단 영역 |  |
| Upstream DNS servers | 업스트림 DNS 서버 |  |
| DNS Client | DNS 클라이언트 |  |

## Proxies

| Term | Translation | Note |
|---|---|---|
| Proxy | 프록시 |  |
| Proxies | 프록시 |  |
| Default Proxy | 기본 프록시 |  |
| No Proxy | 프록시 없음 |  |
| Proxy UDP | UDP 프록시 |  |
| Proxy IPv6 | IPv6 프록시 |  |
| Proxy DNS | DNS 프록시 |  |
| Filter Localhost | 로컬 호스트 필터링 |  |
| Proxy Enabled | 프록시 사용 |  |
| Relay | 릴레이 |  |

## Interfaces

| Term | Translation | Note |
|---|---|---|
| Interfaces | 인터페이스 |  |
| Network Interface | 네트워크 인터페이스 |  |
| Any Interface | 모든 인터페이스 |  |
| Bind UDP | UDP 바인딩 |  |

## Traffic

| Term | Translation | Note |
|---|---|---|
| Traffic | 트래픽 |  |
| Statistics | 통계 |  |
| Traffic Graph | 트래픽 그래프 |  |
| Graph | 그래프 |  |
| Graphs | 그래프 목록 | The plural is the same word: «목록» (a list) tells the window from a graph. |
| Activity | 활동 |  |
| Group by Programs | 프로그램별 그룹화 |  |
| All Processes | 모든 프로세스 |  |
| Quota Alert | 할당량 경보 |  |

## Application

| Term | Translation | Note |
|---|---|---|
| My Fort | 내 Fort |  |
| Main Window | 메인 창 |  |
| Dock to Main Window | 메인 창에 도킹 |  |
| Undock from Main Window | 메인 창에서 도킹 해제 |  |
| Panel | 패널 |  |
| Tool Bar | 도구 모음 |  |
| Reset Layout | 레이아웃 재설정 |  |
| Fort Firewall's Service | Fort Firewall 서비스 |  |
| Options | 옵션 |  |
| Services | 서비스 |  |
| Make Trackable | 추적 가능 만들기 |  |
| Tray Menu | 트레이 메뉴 |  |
| Taskbar | 작업 표시줄 |  |
| Self Protection | 자가 보호 |  |
| Password | 암호 |  |
| Command Line | 명령줄 |  |
| Full | 전체 | The Command Line's mode. |
| Confirmed | 확인 후 허용 | The Command Line's mode. |
| Read-only | 읽기 전용 | The Command Line's mode. |
| Schedule | 예약 |  |
| Driver | 드라이버 |  |
