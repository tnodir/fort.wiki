# Glossary: Arabic

The translations of the [Glossary](Glossary)'s terms in `src/ui/i18n/i18n_ar.ts`: see there the terms' meaning and the rules. A note names the `.ts` strings to be brought in line with the glossary.

## Style

- Commands and buttons: a verbal noun (masdar), e.g. «نسخ المسار» (*Copy Path*).
- Address the user in the singular: «هل تريد…؟», «قرارك».
- Quotes: "…", as in the reasons' «"نبهني عند محاولة الاتصال"».
- The tray is «الدُرج».

## Filtering

| Term | Translation | Note |
|---|---|---|
| Filter Enabled | تفعيل المرشّح |  |
| Filter Mode | نمط المرشّح | «أسلوب المرشّح» in *Show Filter Mode Menu*. The `.ts` also has: «نمط المرّشح» (IfacePage, OptionsPage). |
| Auto-Learn | تعلم تلقائي |  |
| Ask to Connect | نبهني عند محاولة الاتصال |  |
| Block, if not allowed | حظر، إن لم يكن مسموح |  |
| Allow, if not blocked | سماح، إن لم يكن محظور |  |
| Ignore, if not blocked or allowed | تجاهل، إن لم يكن محظورًا أو مسموحًا |  |
| Block Traffic | حظر حركة المرور | With «حظر» as **Block**; the sentences use it already. The `.ts` also has: «منع حركة المرور» (IfacePage, OptionsPage, TrayIcon). |
| No Block | إلغاء الحظر |  |
| Block All Traffic (incl. Localhost) | حظر كافة حركة المرور (بما في ذلك المضيف المحلي) | As **Block Traffic**. The `.ts` also has: «منع كافة حركة المرور (بما في ذلك المضيف المحلي)» (FirewallConf). |
| Block Internet Traffic | حظر حركة المرور على الإنترنت | As **Block Traffic**. The `.ts` also has: «منع حركة المرور على الإنترنت» (AppListModel, FirewallConf); «إيقاف حركة الإنترنت» (ProgNetworkPage). |
| Block LAN Traffic | حظر حركة مرور LAN | As **Block Traffic**: a verbal noun. The `.ts` also has: «احظر حركة مرور LAN» (FirewallConf). |

## Actions and alerts

| Term | Translation | Note |
|---|---|---|
| Allow | سماح |  |
| Block | حظر |  |
| Ask | اسأل |  |
| Drop | إسقاط |  |
| Kill Process | إنهاء العملية | The `.ts` also has: «إنهاء البرنامج» (AppListModel); «انهاء العملية» (ProgramsWindow). |
| Alert | تنبيه | Not «تحذير» (a warning), used in the Alert Window's strings. |
| Alerts | التنبيهات |  |
| Alert Program | تحذير محاولة اتصال |  |
| Alerted only | التي تم التحذير عنها |  |
| Snooze Alerts | تأجيل التنبيهات |  |
| Paused Connections | الاتصالات المتوقفة مؤقتًا |  |
| Allow once | السماح مرة واحدة |  |
| Block once | الحظر مرة واحدة |  |
| Allow Process | السماح للعملية |  |
| Allowed | مسموح |  |
| Blocked | محظور |  |
| Inherited | موروث | Not «متأثر» (affected); *Inherited from:* has «موروث من» already. The `.ts` also has: «متأثر» (ConnListModel). |

## Programs

| Term | Translation | Note |
|---|---|---|
| Program | البرنامج |  |
| Programs | البرامج | The `.ts` also has: «البرامج التي تحاول الاتصال» (OptionsPage); «برامج» (ProgramsWindow); «قائمة البرامج» (TrayIcon). |
| Wildcard Paths | مسارات البدل | The `.ts` also has: «مسار حرف الاستبدال (Wildcard)» (ProgGeneralPage). |
| Network Filters | مرشّحات الشبكة |  |
| Parked | تأجيل |  |
| Purge Obsolete | التخلص من البرامج المفقودة |  |

## Groups, Zones, Rules

| Term | Translation | Note |
|---|---|---|
| Group | مجموعة |  |
| Groups | المجموعات |  |
| Exclusive | حصري | Not «استثناء» (an exception); the Groups' hints use «الحصرية». The `.ts` also has: «استثناء» (GroupEditDialog). |
| Zone | المنطقة |  |
| Zones | المناطق |  |
| Inline Zones | مناطق نصية |  |
| Hosts Zones | مناطق المضيفين |  |
| Usages | الاستخدامات |  |
| Rule | قاعدة | The `.ts` also has: «القاعدة» (FilterSimWindow, GroupEditDialog). |
| Rules | القواعد |  |
| Application Rules | قواعد التطبيقات |  |
| Preset Rules | القواعد المعدّة مسبقًا | As in *Add Default Preset Rules*; not «الأساسية» (basic). The `.ts` also has: «القواعد الأساسية» (RuleListModel). |
| Global Rules, applied before App Rules | جعل الأولوية للقواعد العامة قبل قواعد التطبيقات |  |
| Global Rules, applied after App Rules | جعل الأولوية لقواعد التطبيقات قبل القواعد العامة |  |
| Terminating Rule | قاعدة الإنهاء |  |
| Speed Limit | حد السرعة |  |
| Speed Limits | حدود السرعة |  |
| Time Period | الفترة الزمنية |  |
| Time Periods | الفترات الزمنية |  |
| Intervals | الفواصل |  |

## Connections and addresses

| Term | Translation | Note |
|---|---|---|
| Connections | الاتصالات |  |
| Connections History | سجل الاتصالات |  |
| Inbound | وارد |  |
| Outbound | صادر |  |
| Local IP | عنوان IP المحلي |  |
| Remote IP | عنوان IP البعيد |  |
| LAN | LAN | *Block Internet and LAN Traffic* has «الشبكة المحلية». |
| Local Area Network | شبكة المنطقة المحلية |  |
| Internet | الإنترنت |  |
| Localhost | المضيف المحلي |  |
| IP Addresses | عناوين الـ IP |  |
| Network Profile | ملف تعريف الشبكة |  |
| Filter Simulator | محاكي المرشّح |  |

## DNS

| Term | Translation | Note |
|---|---|---|
| DNS Forwarder | مُعيد توجيه DNS |  |
| Filter DNS | تصفية DNS |  |
| Block Zones | مناطق الحظر |  |
| Upstream DNS servers | خوادم DNS العليا |  |
| DNS Client | عميل DNS |  |

## Proxies

| Term | Translation | Note |
|---|---|---|
| Proxy | الوكيل |  |
| Proxies | الوكلاء |  |
| Default Proxy | الوكيل الافتراضي |  |
| No Proxy | بلا وكيل |  |
| Proxy UDP | وكيل UDP |  |
| Proxy IPv6 | وكيل IPv6 |  |
| Proxy DNS | وكيل DNS |  |
| Filter Localhost | تفعيل المرشّح للمضيف المحلي |  |
| Proxy Enabled | تفعيل الوكيل |  |
| Relay | المُرحِّل |  |

## Interfaces

| Term | Translation | Note |
|---|---|---|
| Interfaces | الواجهات |  |
| Network Interface | واجهة الشبكة |  |
| Any Interface | أي واجهة |  |
| Bind UDP | ربط UDP |  |

## Traffic

| Term | Translation | Note |
|---|---|---|
| Traffic | حركة المرور | As in **Block Traffic**. The `.ts` also has: «حركة البيانات» (OptionsPage, StatisticsPage); «حركة الشبكة» (TrafficWindow, TrayIcon). |
| Statistics | الإحصائيات |  |
| Traffic Graph | مخطط حركة البيانات |  |
| Graph | المخطط |  |
| Graphs | المخططات |  |
| Activity | النشاط |  |
| Group by Programs | تجميع حسب البرامج |  |
| All Processes | كل العمليات |  |
| Quota Alert | تنبيه حصة الاستهلاك |  |

## Application

| Term | Translation | Note |
|---|---|---|
| My Fort | Fort الخاص بي |  |
| Main Window | النافذة الرئيسية |  |
| Dock to Main Window | إرساء في النافذة الرئيسية |  |
| Undock from Main Window | فك الإرساء من النافذة الرئيسية |  |
| Panel | لوحة |  |
| Tool Bar | شريط الأدوات |  |
| Reset Layout | إعادة ضبط التخطيط |  |
| Fort Firewall's Service | خدمة Fort Firewall |  |
| Options | الخيارات | Not «الإعدادات», used in some sentences. |
| Services | الخدمات |  |
| Make Trackable | قابلة للتتبع |  |
| Tray Menu | قائمة الدُرج | The tray is «الدُرج»: not «علبة النظام» or «أيقونة الإشعارات». |
| Taskbar | شريط المهام |  |
| Self Protection | الحماية الذاتية |  |
| Password | كلمة المرور |  |
| Command Line | سطر الأوامر |  |
| Full | كامل | The Command Line's mode. |
| Confirmed | مع التأكيد | The Command Line's mode. |
| Read-only | للقراءة فقط | The Command Line's mode. |
| Schedule | الجدولة |  |
| Driver | برنامج التشغيل | As in the sentences; not «التعريفات» (definitions). The `.ts` also has: «التعريفات» (HomePage). |
