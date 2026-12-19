# Report 01 — Platform response times after abuse reports / 보고서 01 — 악용 신고 이후 플랫폼 대응 시간

*By Elyra Koreana. Based on the takedowns table snapshot of 18 December 2026 (latest recorded status check 18 December 2026, 18:30 PT, America/Vancouver).*
*작성: Elyra Koreana. 2026년 12월 18일 차단 표 스냅샷 기준(마지막으로 기록된 상태 확인: 2026년 12월 18일 18:30 PT, America/Vancouver).*

Data: [takedowns.csv](../takedowns.csv) and [takedowns.md](../takedowns.md). Rules: [METHODOLOGY.md](../METHODOLOGY.md).
데이터: [takedowns.csv](../takedowns.csv) 및 [takedowns.md](../takedowns.md). 규칙: [METHODOLOGY.md](../METHODOLOGY.md).

**Observed post-report removal; causation is not claimed.**
**신고 이후 관찰된 제거일 뿐이며, 인과관계는 주장하지 않습니다.**

## 1. Summary / 요약

Between 3 and 18 December 2026, **47 removals were verified after our abuse reports**, across five platform groups: 23 on npm, 18 on GitHub, 4 at domain registrars, 1 on GitLab and 1 on Codeberg. Every figure in this report is computed from the timestamps recorded in [takedowns.csv](../takedowns.csv).

2026년 12월 3일부터 18일까지, 다섯 개 플랫폼 그룹에서 **신고 이후 검증된 제거 47건**이 있었습니다: npm 23건, GitHub 18건, 도메인 등록기관 4건, GitLab 1건, Codeberg 1건. 이 보고서의 모든 수치는 [takedowns.csv](../takedowns.csv)에 기록된 시각에서 계산했습니다.

| Platform / 플랫폼 | Verified removals / 검증된 제거 | Timing evidence / 시간 근거 | Observed elapsed time, report to removal / 신고부터 제거까지 관찰 시간 |
|---|---:|---|---|
| npm | 23 | Exact registry timestamp (\`time.modified\`) / 정확한 레지스트리 시각(\`time.modified\`) | 0.17 h – 1.70 h; median 0.60 h; mean 0.70 h |
| GitHub | 18 | Observation windows (HTTP 404 checks) / 관찰 구간(HTTP 404 확인) | Earliest possible 0.00 h – 13.14 days; latest possible 2.00 h – 13.30 days (details in section 3) |
| Domain registrars / 도메인 등록기관 | 4 | RDAP "last changed" timestamp of the registry hold / 레지스트리 hold의 RDAP "last changed" 시각 | 3.27 h – 6.08 days; median 3.70 days |
| Codeberg | 1 | Platform confirmation reply + HTTP 404 / 플랫폼 확인 답변 + HTTP 404 | 1.35 days (by the confirmation) |
| GitLab | 1 | HTTP 404, exact removal time not recorded / HTTP 404, 정확한 제거 시각 미기록 | Unknown |

npm was the fastest and the most consistent: all 23 packages were replaced by \`0.0.1-security\` holding versions within 1.70 hours of the report, and 18 of the 23 within 1 hour. GitHub ranged from about 2 hours to about 13.3 days. Domain holds ranged from about 3.3 hours to about 6.1 days.

npm이 가장 빠르고 일관되었습니다. 23개 패키지 모두 신고 후 1.70시간 안에 \`0.0.1-security\` holding 버전으로 대체되었고, 그중 18개는 1시간 안에 대체되었습니다. GitHub는 약 2시간에서 약 13.3일까지 분포했습니다. 도메인 hold는 약 3.3시간에서 약 6.1일까지 분포했습니다.

## 2. How elapsed time is measured / 경과 시간 측정 방법

Not every platform leaves an exact removal timestamp, so the rows fall into four kinds of evidence:

모든 플랫폼이 정확한 제거 시각을 남기지는 않으므로, 각 행은 네 가지 근거 유형으로 나뉩니다.

1. **Exact registry timestamps (npm, 23 rows).** The elapsed time is the difference between our report time and the registry \`time.modified\` of the change to the \`0.0.1-security\` holding version. These values are points, not ranges.
   **정확한 레지스트리 시각(npm, 23행).** 경과 시간은 신고 시각과 \`0.0.1-security\` holding 버전으로 변경된 레지스트리 \`time.modified\` 시각의 차이입니다. 이 값은 구간이 아니라 단일 값입니다.
2. **Registry "last changed" timestamps (domain registrars, 4 rows).** The elapsed time is the difference between our report time and the RDAP "last changed" time of the client or server hold, confirmed together with NXDOMAIN. It marks when the registration record last changed, which may be later than the moment the domain stopped resolving.
   **레지스트리 "last changed" 시각(도메인 등록기관, 4행).** 경과 시간은 신고 시각과 client hold 또는 server hold의 RDAP "last changed" 시각의 차이이며, NXDOMAIN과 함께 확인했습니다. 이 시각은 등록 기록이 마지막으로 변경된 때를 나타내며, 도메인 조회가 중단된 시점보다 늦을 수 있습니다.
3. **Observation windows (GitHub, 18 rows).** A removal is bracketed by the last check that found the item online and the first check that found HTTP 404. Where no last-online check is recorded after the report (K014, K016), the lower bound is the report itself. Where a recorded minute is incomplete (written as \`5x\`), the earliest bound uses minute 0 and the latest bound uses minute 9. Each row therefore has an *earliest possible* and a *latest possible* elapsed time.
   **관찰 구간(GitHub, 18행).** 제거 시점은 해당 항목이 온라인임을 확인한 마지막 확인과 HTTP 404를 확인한 첫 확인 사이에 있습니다. 신고 이후 온라인 확인 기록이 없는 경우(K014, K016)에는 하한을 신고 시각으로 둡니다. 기록된 분이 불완전한 경우(\`5x\`로 표기)에는 가장 이른 경계에 0분, 가장 늦은 경계에 9분을 사용합니다. 따라서 각 행에는 *가능한 가장 이른* 경과 시간과 *가능한 가장 늦은* 경과 시간이 있습니다.
4. **Platform confirmation or unknown (Codeberg, GitLab).** For Codeberg (K036), the time is taken from Codeberg's confirmation that the account was suspended and the repository removed, so the removal happened at or before that time. For GitLab (K035), the exact removal time was not recorded.
   **플랫폼 확인 또는 미상(Codeberg, GitLab).** Codeberg(K036)의 경우 Codeberg가 계정 정지와 저장소 제거를 확인한 시각을 사용하므로, 제거는 그 시각 또는 그 이전에 일어났습니다. GitLab(K035)의 경우 정확한 제거 시각은 기록되지 않았습니다.

All elapsed times are measured from the first recorded report of the item. Follow-up reports are noted where they exist (K037, K046, K047).

모든 경과 시간은 해당 항목의 첫 신고 기록부터 측정합니다. 후속 신고가 있는 경우(K037, K046, K047) 이를 따로 적습니다.

## 3. Results by platform / 플랫폼별 결과

### 3.1 npm — 23 packages / npm — 패키지 23개

| Batch / 묶음 | Packages / 패키지 | Min | Median / 중앙값 | Max | Mean / 평균 |
|---|---:|---:|---:|---:|---:|
| Reported 3 December / 12월 3일 신고 (K017–K031) | 15 | 0.17 h | 0.45 h | 1.37 h | 0.51 h |
| Reported 17 December / 12월 17일 신고 (K038–K045) | 8 | 0.60 h | 0.87 h | 1.70 h | 1.06 h |
| **All npm / npm 전체** | **23** | **0.17 h** | **0.60 h** | **1.70 h** | **0.70 h** |

Distribution / 분포: 10 packages within 0.50 h; 8 between 0.50 h and 1.00 h; 5 between 1.00 h and 1.70 h.
분포: 0.50시간 이내 10개, 0.50~1.00시간 8개, 1.00~1.70시간 5개.

The 17 December batch, which includes the six PromptMink packages named by ReversingLabs, took longer than the 3 December batch (median 0.87 h versus 0.45 h), but every package in both batches was replaced within 1.70 hours.

ReversingLabs가 지목한 PromptMink 패키지 6개를 포함한 12월 17일 묶음은 12월 3일 묶음보다 오래 걸렸지만(중앙값 0.87시간 대 0.45시간), 두 묶음의 모든 패키지가 1.70시간 안에 대체되었습니다.

### 3.2 GitHub — 18 accounts and repositories / GitHub — 계정 및 저장소 18개

| ID | Indicator / 지표 | Reported (PT) / 신고(PT) | Removal observed (PT) / 제거 관찰(PT) | Earliest possible / 가장 이른 경우 | Latest possible / 가장 늦은 경우 |
|---|---|---|---|---:|---:|
| K001–K010 | 10 lure accounts reported on 3 December / 12월 3일 신고된 미끼 계정 10개 | 2026-12-03 06:05–07:17 | between 2026-12-07 14:5x and 2026-12-08 22:5x | 4.31–4.36 days | 5.65–5.70 days |
| K011 | \`github[.]com/vana-aipro\` | 2026-12-03 07:18 | between 2026-12-06 06:58 and 14:5x | 2.99 days | 3.32 days |
| K012 | \`github[.]com/Outtaini\` | 2026-12-03 23:25 | first seen 404 2026-12-04 01:25 (200 at 00:20) | 0.92 h | 2.00 h |
| K013 | \`github[.]com/josephjackson57\` | 2026-12-11 00:03 | first seen 404 2026-12-11 05:54 (200 at 01:18) | 1.25 h | 5.85 h |
| K014 | \`github[.]com/dontreplyf5d\` | 2026-12-12 08:12 | first seen 404 2026-12-13 08:16 | 0.00 h (report) | 24.07 h |
| K015 | \`github[.]com/storagerdownload30\` | 2026-12-12 08:12 | first seen 404 2026-12-13 23:30 (200 at 16:1x) | 31.97 h | 39.30 h |
| K016 | \`github[.]com/careers-coder/daam-repo\` | 2026-12-14 08:17 | 404 at 2026-12-14 10:36 | 0.00 h (report) | 2.32 h |
| K037 | \`github[.]com/nemotomui\` | 2026-12-03 23:22 (follow-up 2026-12-17 02:38) | between 2026-12-17 02:37 and 06:33 | 13.14 days | 13.30 days |
| K046 | \`github[.]com/starangel0620-pro\` | 2026-12-18 06:11 (repo reported 08:18) | between 2026-12-18 08:13 and 10:07 | 2.03 h | 3.93 h |

Across the 18 GitHub rows, the median earliest-possible elapsed time is 4.33 days and the median latest-possible elapsed time is 5.67 days. Both medians fall inside the wide window of the ten accounts K001–K010, so they describe that batch more than GitHub as a whole.

GitHub 18개 행 전체에서 가능한 가장 이른 경과 시간의 중앙값은 4.33일, 가능한 가장 늦은 경과 시간의 중앙값은 5.67일입니다. 두 중앙값 모두 계정 10개(K001–K010)의 넓은 관찰 구간 안에 있으므로, GitHub 전체보다는 해당 묶음을 더 잘 나타냅니다.

Distribution / 분포:

- 4 items were first seen removed within 6 hours of the report: K012, K013, K016 and K046.
  4개 항목은 신고 후 6시간 안에 처음 제거가 확인되었습니다: K012, K013, K016, K046.
- 2 items were removed after roughly 1 to 1.6 days: K014 and K015.
  2개 항목은 약 1~1.6일 뒤에 제거되었습니다: K014, K015.
- 11 items were removed after roughly 3 to 5.7 days: K001–K011.
  11개 항목은 약 3~5.7일 뒤에 제거되었습니다: K001–K011.
- 1 item, K037, was removed about 13.1–13.3 days after the first report. It was still online at 02:37 PT on 17 December, one minute before the follow-up report at 02:38 PT, and was 404 by 06:33 PT, less than 4 hours after that follow-up.
  1개 항목(K037)은 첫 신고 후 약 13.1~13.3일 뒤에 제거되었습니다. 12월 17일 02:37 PT, 즉 02:38 PT 후속 신고 1분 전까지 온라인이었고, 후속 신고 후 4시간이 채 지나지 않은 06:33 PT까지 404가 되었습니다.

For K046, whether GitHub removed the account or the owner deleted it is not known.

K046의 경우 GitHub가 계정을 제거했는지 소유자가 삭제했는지는 알 수 없습니다.

### 3.3 Domain registrars — 4 domains / 도메인 등록기관 — 도메인 4개

| ID | Domain / 도메인 | Registrar / 등록기관 | Reported (PT) / 신고(PT) | Hold recorded (PT) / hold 기록(PT) | Elapsed / 경과 |
|---|---|---|---|---|---:|
| K047 | \`tanxilabs[.]com\` | Unstoppable Domains | 2026-12-17 11:14 (form resubmission 13:44) | 2026-12-17 14:30, client hold | 3.27 h (0.77 h after the form) |
| K034 | \`dist-cdn[.]net\` | Porkbun (reported to Cloudflare) | 2026-12-11 00:00 | 2026-12-13 04:00, client hold | 2.17 days |
| K033 | \`room-in[.]online\` | Namecheap | 2026-12-04 01:02 | 2026-12-09 06:25, server hold | 5.22 days |
| K032 | \`weekly-up[.]online\` | Hostinger | 2026-12-04 19:59 | 2026-12-10 21:49, client hold | 6.08 days |

Minimum 3.27 h, median 3.70 days, maximum 6.08 days. For K034 the report went to Cloudflare, not to the registrar, so the hold cannot be tied to the registrar that received a report from us.

최소 3.27시간, 중앙값 3.70일, 최대 6.08일입니다. K034의 경우 신고는 등록기관이 아니라 Cloudflare로 갔으므로, hold를 우리의 신고를 접수한 등록기관의 조치와 연결할 수 없습니다.

### 3.4 GitLab and Codeberg — 1 each / GitLab과 Codeberg — 각 1건

- **K036, Codeberg**, \`codeberg[.]org/improbable-Hub/World-bat\`: reported 2026-12-04 01:05 PT; Codeberg confirmed the account suspended and the repository removed at 2026-12-05 09:23 PT, 1.35 days later.
  **K036, Codeberg**, \`codeberg[.]org/improbable-Hub/World-bat\`: 2026-12-04 01:05 PT에 신고되었고, Codeberg는 1.35일 뒤인 2026-12-05 09:23 PT에 계정 정지와 저장소 제거를 확인했습니다.
- **K035, GitLab**, \`gitlab[.]com/sasa109/realtime\`: reported 2026-12-04 03:28 PT and still online at 04:25 PT the same day; confirmed 404 by 13 December, but the exact removal time was not recorded, so no elapsed time is given.
  **K035, GitLab**, \`gitlab[.]com/sasa109/realtime\`: 2026-12-04 03:28 PT에 신고되었고 같은 날 04:25 PT까지 온라인이었습니다. 12월 13일까지 404로 확인되었지만 정확한 제거 시각이 기록되지 않아 경과 시간을 제시하지 않습니다.

## 4. What the comparison shows, and what it does not / 비교가 보여주는 것과 보여주지 않는 것

- On exact registry timestamps, npm replaced reported malicious packages within 0.17 to 1.70 hours. No other platform group in this table has exact per-item removal timestamps for every row.
  정확한 레지스트리 시각 기준으로, npm은 신고된 악성 패키지를 0.17~1.70시간 안에 대체했습니다. 이 표의 다른 플랫폼 그룹 중에는 모든 행에 대해 항목별 정확한 제거 시각이 있는 곳이 없습니다.
- GitHub observation windows are often wide because checks were not continuous. A wide window means the removal time is uncertain, not that GitHub was slow for the whole window.
  GitHub의 관찰 구간은 확인이 연속적이지 않았기 때문에 넓은 경우가 많습니다. 구간이 넓다는 것은 제거 시각이 불확실하다는 뜻이지, GitHub가 구간 내내 느렸다는 뜻이 아닙니다.
- Platform groups with one to four rows (registrars, GitLab, Codeberg) are too small for general conclusions.
  행이 1~4개뿐인 플랫폼 그룹(등록기관, GitLab, Codeberg)은 일반적인 결론을 내리기에 너무 작습니다.
- The table only contains items that were removed. Items still online after a report are not in it, so these figures describe removed items only and are not a success rate.
  표에는 제거된 항목만 있습니다. 신고 후에도 온라인인 항목은 포함되지 않으므로, 이 수치는 제거된 항목만을 설명하며 성공률이 아닙니다.

## 5. Attribution and caveats / 귀속과 주의 사항

Attribution follows the standard in [METHODOLOGY.md](../METHODOLOGY.md): an item is attributed to DPRK or a named group only where a named public source states it. Each row in the takedowns table cites its source.

귀속은 [METHODOLOGY.md](../METHODOLOGY.md)의 기준을 따릅니다. 명시된 공개 출처가 밝힌 경우에만 항목을 북한 또는 특정 그룹에 귀속합니다. 차단 표의 각 행은 해당 출처를 인용합니다.

| Classification / 분류 | Rows / 행 수 | IDs |
|---|---:|---|
| Named by a public source that attributes the item or its campaign to DPRK or a named group / 해당 항목 또는 캠페인을 북한이나 특정 그룹에 귀속한 공개 출처가 지목 | 20 | K012–K015, K021, K030–K043, K047 |
| Campaign-level only: the source attributes the campaign but does not name this indicator / 캠페인 수준만 해당: 출처가 캠페인은 귀속하지만 이 지표는 지목하지 않음 | 12 | K017–K020, K022–K029 |
| Malware or lure, no country attribution / 악성코드 또는 미끼, 국가 귀속 없음 | 15 | K001–K011, K016, K044–K046 |

Caveats / 주의 사항:

- **Observed post-report removal; causation is not claimed.** A removal recorded after our report may result from the platform's own detection, from reports by vendors or other researchers, or from the owner deleting or renaming content.
  **신고 이후 관찰된 제거일 뿐이며, 인과관계는 주장하지 않습니다.** 신고 이후 기록된 제거는 플랫폼의 자체 탐지, 보안 업체나 다른 연구자의 신고, 또는 소유자의 삭제나 이름 변경으로 인한 것일 수 있습니다.
- For domains, a registry hold is not necessarily the action of the provider that received the report.
  도메인의 경우 레지스트리 hold가 반드시 신고를 접수한 제공자의 조치라는 뜻은 아닙니다.
- Campaign-level rows are not claimed as individually attributed to DPRK.
  캠페인 수준 행은 개별적으로 북한에 귀속되었다고 주장하지 않습니다.

## 6. What remained open as of 18 December 2026 / 2026년 12월 18일 기준 아직 열려 있던 항목

These items are not counted in the 47 removals.
이 항목들은 제거 47건에 포함되지 않습니다.

- Three domains named by Atlassian in its Contagious Interview report, \`ipcheck[.]cloud\`, \`regioncheck[.]net\` and \`isillegalregion[.]com\`, still resolved with no registry hold on 18 December 2026, after reports to their registrars.
  Atlassian이 Contagious Interview 보고서에서 지목한 도메인 세 개, \`ipcheck[.]cloud\`, \`regioncheck[.]net\`, \`isillegalregion[.]com\`은 등록기관 신고 이후인 2026년 12월 18일에도 레지스트리 hold 없이 여전히 조회되었습니다.
- One hosting deployment reported on 18 December returned HTTP 451 (deployment disabled) at 18:30 PT, but its status before the report was checked only through DNS, so it is left out as inconclusive.
  12월 18일에 신고된 호스팅 배포 1건은 18:30 PT에 HTTP 451(배포 비활성화)을 반환했지만, 신고 전 상태를 DNS로만 확인했으므로 판단 불가로 제외합니다.
- Several providers replied that they accept reports only through a web form, or asked for more information; those follow-ups are still pending.
  여러 제공자가 웹 양식으로만 신고를 받는다고 답하거나 추가 정보를 요청했으며, 해당 후속 조치는 아직 진행 중입니다.

## 7. Time zone and license / 시간대와 라이선스

All times are PT (America/Vancouver, UTC-7). Content and data are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

모든 시각은 PT(America/Vancouver, UTC-7) 기준입니다. 콘텐츠와 데이터는 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 라이선스를 따릅니다.
