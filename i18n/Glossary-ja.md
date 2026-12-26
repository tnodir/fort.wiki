# Glossary: Japanese

The translations of the [Glossary](Glossary)'s terms in `src/ui/i18n/i18n_ja.ts`: see there the terms' meaning and the rules. A note names the `.ts` strings to be brought in line with the glossary.

## Style

- Commands and buttons: a noun phrase, e.g. «パスをコピー» (*Copy Path*).
- Polite style: «…しますか?», «…してください».
- Katakana compounds without a space, e.g. «フィルターモード» (some strings have one yet).
- Quotes: 「…」.

## Filtering

| Term | Translation | Note |
|---|---|---|
| Filter Enabled | フィルター有効 |  |
| Filter Mode | フィルターモード | The `.ts` also has: «フィルター モード» (ConnListModel). |
| Auto-Learn | 自動学習 |  |
| Ask to Connect | 接続を確認する |  |
| Block, if not allowed | 許可されていない場合はブロックする |  |
| Allow, if not blocked | ブロックされていない場合は許可する |  |
| Ignore, if not blocked or allowed | ブロックまたは許可されていない場合は無視する |  |
| Block Traffic | トラフィックのブロック |  |
| No Block | ブロックしない |  |
| Block All Traffic (incl. Localhost) | すべてのトラフィックをブロック (Localhost を含む) |  |
| Block Internet Traffic | インターネットトラフィックをブロック | The `.ts` also has: «インターネット トラフィックをブロック» (ProgNetworkPage). |
| Block LAN Traffic | LANトラフィックをブロックする |  |

## Actions and alerts

| Term | Translation | Note |
|---|---|---|
| Allow | 許可 |  |
| Block | ブロック |  |
| Ask | 確認 |  |
| Drop | 破棄 |  |
| Kill Process | プロセスの強制終了 |  |
| Alert | 警告 | Not «アラート». |
| Alerts | 警告 |  |
| Alert Program | 警告プログラム |  |
| Alerted only | 警告のみ |  |
| Snooze Alerts | スヌーズ通知 |  |
| Paused Connections | 一時停止中の接続 |  |
| Allow once | 今回のみ許可 |  |
| Block once | 今回のみブロック |  |
| Allow Process | プロセスを許可 |  |
| Allowed | 許可 |  |
| Blocked | ブロック |  |
| Inherited | 継承 |  |

## Programs

| Term | Translation | Note |
|---|---|---|
| Program | プログラム |  |
| Programs | プログラム |  |
| Wildcard Paths | ワイルドカードのパス |  |
| Network Filters | ネットワーク フィルター |  |
| Parked | 停止済み |  |
| Purge Obsolete | 廃止されたものを削除する |  |

## Groups, Zones, Rules

| Term | Translation | Note |
|---|---|---|
| Group | グループ |  |
| Groups | グループ |  |
| Exclusive | 排他的 |  |
| Zone | ゾーン |  |
| Zones | ゾーン |  |
| Inline Zones | インライン ゾーン |  |
| Hosts Zones | ホストゾーン |  |
| Usages | 使用箇所 |  |
| Rule | ルール |  |
| Rules | ルール |  |
| Application Rules | アプリケーションのルール |  |
| Preset Rules | プリセットルール | The `.ts` also has: «プリセット ルール» (RuleListModel). |
| Global Rules, applied before App Rules | グローバルルール、アプリルールの前に適用 |  |
| Global Rules, applied after App Rules | グローバルルール、アプリルールの後に適用 |  |
| Terminating Rule | 終了ルール | Not «強制終了ルール»: 強制終了 is killing a process. The `.ts` also has: «強制終了ルール» (RuleListModel, TerminatingRuleSelector). |
| Speed Limit | 速度制限 |  |
| Speed Limits | 速度制限 |  |
| Time Period | 時間帯 | Not «期間». |
| Time Periods | 時間帯 |  |
| Intervals | 間隔 |  |

## Connections and addresses

| Term | Translation | Note |
|---|---|---|
| Connections | 接続 |  |
| Connections History | 接続履歴 |  |
| Inbound | 受信 |  |
| Outbound | 送信 |  |
| Local IP | ローカル IP |  |
| Remote IP | リモート IP |  |
| LAN | LAN |  |
| Local Area Network | ローカルエリアネットワーク |  |
| Internet | インターネット |  |
| Localhost | Localhost |  |
| IP Addresses | IPアドレス | The `.ts` also has: «IP アドレス» (OptMainPage). |
| Network Profile | ネットワークプロファイル |  |
| Filter Simulator | フィルターシミュレーター |  |

## DNS

| Term | Translation | Note |
|---|---|---|
| DNS Forwarder | DNS フォワーダー |  |
| Filter DNS | DNS をフィルター |  |
| Block Zones | ブロックゾーン |  |
| Upstream DNS servers | 上位 DNS サーバー |  |
| DNS Client | DNS クライアント |  |

## Proxies

| Term | Translation | Note |
|---|---|---|
| Proxy | プロキシ |  |
| Proxies | プロキシ |  |
| Default Proxy | デフォルトのプロキシ |  |
| No Proxy | プロキシなし |  |
| Proxy UDP | UDP をプロキシ経由にする |  |
| Proxy IPv6 | IPv6 をプロキシ経由にする |  |
| Proxy DNS | DNS をプロキシ |  |
| Filter Localhost | Localhost のフィルタリング |  |
| Proxy Enabled | プロキシを有効にする |  |
| Relay | リレー |  |

## Interfaces

| Term | Translation | Note |
|---|---|---|
| Interfaces | インターフェイス |  |
| Network Interface | ネットワーク インターフェイス |  |
| Any Interface | 任意のインターフェイス |  |
| Bind UDP | UDP をバインド |  |

## Traffic

| Term | Translation | Note |
|---|---|---|
| Traffic | トラフィック |  |
| Statistics | 統計 |  |
| Traffic Graph | トラフィックグラフ | The `.ts` also has: «トラフィック グラフ» (OptMainPage, TrayIcon). |
| Graph | グラフ |  |
| Graphs | グラフ一覧 | The plural is the same word: «一覧» (a list) tells the window from a graph. |
| Activity | アクティビティ |  |
| Group by Programs | プログラムでグループ化 |  |
| All Processes | すべてのプロセス |  |
| Quota Alert | 制限警告 |  |

## Application

| Term | Translation | Note |
|---|---|---|
| My Fort | My Fort |  |
| Main Window | メインウィンドウ |  |
| Dock to Main Window | メインウィンドウにドッキング |  |
| Undock from Main Window | メインウィンドウからドッキング解除 |  |
| Panel | パネル |  |
| Tool Bar | ツールバー |  |
| Reset Layout | レイアウトをリセット |  |
| Fort Firewall's Service | Fort Firewall のサービス |  |
| Options | オプション |  |
| Services | サービス |  |
| Make Trackable | 追跡可能にする |  |
| Tray Menu | トレイメニュー |  |
| Taskbar | タスクバー |  |
| Self Protection | セルフ プロテクション |  |
| Password | パスワード |  |
| Command Line | コマンドライン |  |
| Full | フル | The Command Line's mode. |
| Confirmed | 確認あり | The Command Line's mode. |
| Read-only | 読み取り専用 | The Command Line's mode. |
| Schedule | スケジュール |  |
| Driver | ドライバー |  |
