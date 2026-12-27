<cursor_untrusted_data_1337 source="CallDynamicTool">

# Report 02 — Registrar DNS Abuse escalation: when hosting macros block RAA 3.18.2 / 보고서 02 — 도메인 등록기관 DNS 악용 에스컬레이션: 호스팅 매크로가 RAA 3.18.2를 가로막을 때

*By Elyra Koreana. Based on passive verification through 26 December 2026, 21:45 PT (America/Vancouver).* / *작성자: Elyra Koreana. 아메리카/밴쿠버 기준 2026년 12월 26일 21시 45분까지의 수동 검증 결과 기반.*

Data: [takedowns.csv](../takedowns.csv) and [takedowns.md](../takedowns.md). Rules: [METHODOLOGY.md](../METHODOLOGY.md). / 데이터: [takedowns.csv](../takedowns.csv) 및 [takedowns.md](../takedowns.md). 규칙: [METHODOLOGY.md](../METHODOLOGY.md).

---

## 1. Summary / 요약

This report documents a public security case study examining the systemic friction encountered when reporting active malware-distributing domains whose sponsoring registrar and hosting infrastructure are separated. Specifically, `benzica[.]online` and `benzicavs[.]online` were registered through `HOSTINGER operations, UAB` (IANA Registrar ID `1636`) but delegated to `ns1.vercel-dns.com` and `ns2.vercel-dns.com` for hosting. When reported to registrar abuse support, the intake handlers repeatedly rejected the tickets by deploying automated hosting-provider macros ("The reported domain is not pointing to our network"), fundamentally misinterpreting a sponsoring registrar's legal and contractual obligations under ICANN's 2013 Registrar Accreditation Agreement (RAA) Section 3.18.2 (DNS Abuse Amendments effective 5 April 2024).

본 보고서는 스폰서링 등록기관(Registrar)과 호스팅 인프라가 분리된 활성 악성코드 배포 도메인을 신고할 때 발생하는 구조적 마찰을 다룬 공개 보안 사례 연구입니다. 구체적으로 `benzica[.]online` 및 `benzicavs[.]online`은 `HOSTINGER operations, UAB`(IANA 등록기관 ID `1636`)를 통해 등록되었으나, 호스팅을 위해 `ns1.vercel-dns.com` 및 `ns2.vercel-dns.com`으로 위임되었습니다. 등록기관 남용 대응팀에 신고했을 때, 접수 담당자는 자동화된 호스팅 제공업체 매크로("신고된 도메인이 당사 네트워크를 가리키고 있지 않습니다")를 사용하여 티켓을 반복적으로 기각함으로써, 2024년 4월 5일 발효된 ICANN 2013년 등록기관 인증 협약(RAA) 제3.18.2조(DNS 악용 개정안)에 따른 스폰서링 등록기관의 법적 및 계약적 의무를 근본적으로 오인했습니다.

---

## 2. The split-infrastructure pattern & technical evidence / 인프라 분리 패턴과 기술 근거

The core operational failure pattern analyzed here is the separation of registrar-level authority from hosting-level execution. Both domains were registered with Hostinger but used Vercel nameservers. Attackers abused GitHub repositories as initial lures, embedding hidden `.vscode/settings.json` configurations that leveraged whitespace padding and file concealment (`files.exclude`) to override default VS Code terminal profiles. These profiles were configured to fetch and execute remote shell scripts directly from `benzica[.]online/608` and `benzicavs[.]online/settings/{linux,mac}?flag=...`. The technical mechanism of the VS Code terminal-profile loader aligns with patterns documented in public threat intelligence (e.g., Apiiro's analysis of keylogger database infrastructure); no specific nation-state attribution is claimed for these specific domains beyond active malware distribution.

본 분석에서 다루는 핵심 운영 실패 패턴은 등록기관 수준의 권한과 호스팅 수준의 실행이 분리되어 있다는 점입니다. 두 도메인 모두 Hostinger에 등록되었으나 Vercel 네임서버를 사용했습니다. 공격자는 초기 미끼로 GitHub 저장소를 악용하여, 공백 패딩과 파일 숨기기(`files.exclude`)를 활용하고 기본 VS Code 터미널 프로필을 무단 변경하는 숨겨진 `.vscode/settings.json` 설정을 심었습니다. 이 프로필들은 `benzica[.]online/608` 및 `benzicavs[.]online/settings/{linux,mac}?flag=...`에서 원격 쉘 스크립트를 직접 가져와 실행하도록 설정되었습니다. VS Code 터미널 프로필 로더의 기술적 메커니즘은 공개 위협 인텔리전스(예: Apiiro의 키로거 데이터베이스 인프라 분석)에 기록된 패턴과 일치하며, 본 도메인들에 대해서는 활성 악성코드 배포 외에 특정 국가 배후설(attribution)을 주장하지 않습니다.

| Domain / 도메인 | Registration Date / 등록일 | Sponsoring Registrar / 스폰서링 등록기관 | Nameservers / 네임서버 | Associated GitHub Lure Repositories (SHA-256 `.vscode/settings.json`) / 연관 GitHub 미끼 저장소 | GitHub Status / GitHub 상태 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `benzica[.]online` | 2026-12-08T12:26:52.979Z | HOSTINGER operations, UAB (IANA 1636) | `ns1.vercel-dns.com`<br>`ns2.vercel-dns.com` | `software-A04/skill-test` (`7bb7961e78a2580becae137d3e459f2397b185ee381de26677afd124b27b55a3`)<br>`software-A02/3Dchess-game` (`a0065c6d9636c6a88e6a68eaac053dc79144233ef7904f61883e3f14104695f3`) | Removed (HTTP 404)<br>Removed (HTTP 404) |
| `benzicavs[.]online` | 2026-12-08T12:50:02.264Z | HOSTINGER operations, UAB (IANA 1636) | `ns1.vercel-dns.com`<br>`ns2.vercel-dns.com` | `zhenghua314/landlayer_PoC_v1` (`c8d6c503ba773d98f37a293d1ec997646fd8dc92ce35c8ec9f99e66f853866e6`)<br>`crypto-million/Landlayer` (`53d8ed6450f4b49ef628b2bc9535a765144235509090bed3122d28554fd24101`) | Removed (HTTP 404)<br>Removed (HTTP 404) |

---

## 3. Escalation timeline / 에스컬레이션 타임라인

All timestamps are recorded in Pacific Time (America/Vancouver, PT). / 모든 타임스탬프는 태평양 시간(아메리카/밴쿠버, PT) 기준입니다.

| Timestamp (PT) / 시간 (PT) | Event Description / 이벤트 설명 |
| :--- | :--- |
| **2026-12-18** | Initial abuse report sent to Hostinger official abuse contact (`abuse@hostinger.com`), opening ticket `[PKG-JJPVC-530]`. / Hostinger 공식 남용 신고 창구(`abuse@hostinger.com`)로 초기 남용 신고 발송, 티켓 `[PKG-JJPVC-530]` 생성. |
| **2026-12-19 23:15** | Registrar abuse support rejected the ticket alleging insufficient evidence. / 등록기관 남용 지원팀이 증거 불충분을 주장하며 티켓 기각. |
| **2026-12-20 01:04** | Reply sent with complete registrar-level evidence pack (live RDAP, Cloudflare DoH, SHA-256 hashes, Apiiro technical reference, explicit clarification that Hostinger is the sponsoring registrar and Vercel hosts DNS). / 전체 등록기관 수준 증거 팩(실시간 RDAP, Cloudflare DoH, SHA-256 해시, Apiiro 기술 참고자료, Hostinger가 스폰서링 등록기관이고 Vercel이 DNS를 호스팅함을 명시하는 설명)을 포함하여 회신 발송. |
| **2026-12-20 20:16** | Registrar abuse support rejected the ticket a second time using a hosting-provider macro ("The reported domain is not pointing to our network"), failing to address registrar obligations. / 등록기관 남용 지원팀이 등록기관의 의무를 다루지 못한 채 호스팅 제공업체 매크로("신고된 도메인이 당사 네트워크를 가리키고 있지 않습니다")를 사용하여 두 번째로 티켓 기각. |
| **2026-12-20 20:31** | Formal escalation sent in ticket `[PKG-JJPVC-530]` (cc `compliance@hostinger.com`, `domains@hostinger.com`) citing ICANN 2013 RAA Section 3.18.2 and Hostinger Abuse Policy Section 4. `domains@hostinger.com` returned an unmonitored-inbox auto-reply. / ICANN 2013 RAA 제3.18.2조 및 Hostinger 남용 정책 제4조를 인용하여 티켓 `[PKG-JJPVC-530]`에 정식 에스컬레이션 발송 (참조: `compliance@hostinger.com`, `domains@hostinger.com`). `domains@hostinger.com`은 모니터링되지 않는 받은편지함 자동 응답 반환. |
| **2026-12-23 16:10** | (~72 hours post-escalation) No human reply from Hostinger; both domains remained active without `clientHold`. / (에스컬레이션 후 약 72시간 경과) Hostinger의 사람의 답변 없음; 두 도메인 모두 `clientHold` 없이 활성 상태 유지. |
| **2026-12-23 16:18** | Formal EU Digital Services Act (DSA) complaint sent to the Communications Regulatory Authority of the Republic of Lithuania (RRT, Digital Services Coordinator, `rrt@rrt.lt`). / 리투아니아 공화국 통신규제청(RRT, 디지털 서비스 코디네이터, `rrt@rrt.lt`)에 정식 EU 디지털서비스법(DSA) 민원 발송. |
| **2026-12-23 16:28** | Formal Registrar DNS Abuse complaint submitted to ICANN Contractual Compliance — **Case `01713948`** (with full 6-email correspondence log attached). / ICANN 계약 준수부에 정식 등록기관 DNS 악용 신고 접수 — **사건 `01713948`** (전체 6통의 이메일 서신 로그 첨부). |
| **2026-12-23 17:44** | Follow-up sent to Vercel (`TNS_01cohJv6YOUOBjLB`) noting all 5 GitHub repos were 404 and referencing ICANN Case `01713948` and the RRT DSA complaint. / 모든 5개 GitHub 저장소가 404 상태임을 알리고 ICANN 사건 `01713948` 및 RRT DSA 민원을 참조하여 Vercel(`TNS_01cohJv6YOUOBjLB`)에 후속 조치 발송. |
| **2026-12-26 21:44** | (8 days post-initial report; 3 days post-ICANN/DSA escalation) Passive Cloudflare DoH + Radix RDAP verification confirmed both domains still resolve (`benzica[.]online`: `64.29.17.1`, `216.198.79.1`; `benzicavs[.]online`: `216.198.79.65`, `64.29.17.1`) with RDAP status `client transfer prohibited` (no `clientHold`, `last changed` 2026-12-13). / (초기 신고 후 8일, ICANN/DSA 에스컬레이션 후 3일 경과) 수동 Cloudflare DoH + Radix RDAP 검증 결과 두 도메인 모두 여전히 해결됨을 확인 (`benzica[.]online`: `64.29.17.1`, `216.198.79.1`; `benzicavs[.]online`: `216.198.79.65`, `64.29.17.1`), RDAP 상태는 `client transfer prohibited` (`clientHold` 없음, `마지막 변경일` 2026-12-13). |

---

## 4. Operational lessons for abuse reporters & registrars / 신고자와 등록기관을 위한 실무 교훈

When investigating and reporting split-infrastructure threats, automated registrar intake filters frequently fail because support agents rely on default hosting-check scripts. When a registrar script queries its own internal routing tables and fails to find the domain resolving to its own IP space, it automatically mislabels the report as out-of-scope ("not hosting on our network"). To bypass this friction, security operators must structure email #1 with absolute clarity: explicitly separating the **Sponsoring Registrar** role (holding contractual authority under ICANN RAA 3.18) from the **Hosting Provider** role. Furthermore, reporters must supply live RDAP data proving registrar sponsorship, paired with cryptographic hashes of malicious payloads and documented technical references. Registrars, in turn, must update their abuse handling procedures to recognize that DNS abuse mitigation (such as applying `clientHold`) is a registrar-level contractual mandate independent of where the domain's nameservers resolve.

분리된 인프라 위협을 조사하고 신고할 때, 자동화된 등록기관 접수 필터는 지원 상담원이 기본 호스팅 확인 스크립트에 의존하기 때문에 빈번하게 실패합니다. 등록기관 스크립트가 자체 내부 라우팅 테이블을 조회했을 때 도메인이 자체 IP 대역으로 해결되지 않는 것을 확인하면, 해당 신고를 담당 구역 외("당사 네트워크에서 호스팅되지 않음")로 잘못 분류합니다. 이러한 마찰을 우회하기 위해 보안 운영자는 첫 번째 이메일을 명확하게 작성해야 합니다. 즉, **스폰서링 등록기관** 역할(ICANN RAA 3.18에 따른 계약상 권한 보유)과 **호스팅 제공업체** 역할을 명시적으로 구분해야 합니다. 나아가 신고자는 등록기관 스폰서십을 증명하는 실무 RDAP 데이터와 함께 악성 페이로드의 암호화 해시 및 문서화된 기술 참고자료를 제공해야 합니다. 반대로 등록기관은 도메인의 네임서버가 어디로 해결되는지와 무관하게 DNS 악용 완화(예: `clientHold` 적용)가 등록기관 수준의 계약상 의무임을 인지하도록 남용 대응 절차를 갱신해야 합니다.

---

## 5. Status and limits / 현재 상태와 한계

**Observed post-report status; causation is not claimed.** / **신고 이후 관찰된 상태일 뿐이며, 인과관계는 주장하지 않습니다.**

As of 26 December 2026, despite formal escalation to Hostinger compliance channels, the Communications Regulatory Authority of the Republic of Lithuania (RRT) under the Digital Services Act, and ICANN Contractual Compliance (Case `01713948`), both `benzica[.]online` and `benzicavs[.]online` remain active in the DNS root without registry- or registrar-level `clientHold` restrictions. This case study highlights the systemic enforcement gaps that persist when ICANN-accredited registrars fail to execute their RAA Section 3.18 obligations upon initial notification.

2026년 12월 26일 현재, Hostinger 준수(compliance) 채널, 디지털서비스법(DSA)에 따른 리투아니아 통신규제청(RRT), 그리고 ICANN 계약 준수부(사건 `01713948`)에 대한 정식 에스컬레이션에도 불구하고, `benzica[.]online` 및 `benzicavs[.]online`은 레지스트리 또는 등록기관 수준의 `clientHold` 제한 없이 DNS 루트에서 계속 활성 상태를 유지하고 있습니다. 본 사례 연구는 ICANN 인증 등록기관이 초기 통지 시 RAA 제3.18조 의무를 이행하지 못할 때 지속되는 구조적 집행 공백을 조명합니다.

</cursor_untrusted_data_1337>
