# 불꽃추적 (Bulkkot-Chujeok)

**Flame Track — public OSINT on malicious infrastructure, and what happened after it was reported.**
**불꽃추적 — 악성 인프라에 대한 공개 OSINT, 그리고 신고 이후의 기록.**

Maintained by Elyra Koreana.
Elyra Koreana가 관리합니다.

## Mission / 미션

This repository tracks malicious accounts, repositories, packages and domains tied to fake job-interview and supply-chain malware campaigns, many of which public researchers attribute to North Korean (DPRK) threat groups such as Lazarus, Kimsuky, Andariel and BlueNoroff. We collect public indicators, report them through official abuse channels, and then record, week after week, whether they were removed.

이 저장소는 가짜 채용 면접 및 공급망 악성코드 캠페인과 연관된 악성 계정, 저장소, 패키지, 도메인을 추적합니다. 그중 상당수는 공개 연구자들이 Lazarus, Kimsuky, Andariel, BlueNoroff 같은 북한(DPRK) 위협 그룹에 귀속한 것입니다. 공개된 지표를 수집하고 공식 악용 신고 채널로 신고한 뒤, 매주 해당 항목이 제거되었는지 기록합니다.

## Boundaries / 원칙

- Public OSINT only, with sources. No intrusion, no "hack back", no social engineering, no posing as a victim.
- 출처가 있는 공개 OSINT만 사용합니다. 침입, "역해킹", 사회공학, 피해자 사칭은 하지 않습니다.
- Samples are never executed. We work only with hashes, VirusTotal lookups and static analysis.
- 샘플은 절대 실행하지 않습니다. 해시, VirusTotal 조회, 정적 분석만 사용합니다.
- Reports go only through official channels (platform abuse forms, registry abuse contacts).
- 신고는 공식 채널(플랫폼 악용 신고 양식, 등록기관 악용 신고 연락처)로만 합니다.
- No private individual is identified or accused on suspicion alone.
- 단순한 의심만으로 개인을 특정하거나 비난하지 않습니다.
- Indicators are defanged (`[.]`, `hxxps://`).
- 지표는 무해화(`[.]`, `hxxps://`) 처리합니다.
- Attribution to DPRK or a named group appears only when a public source explicitly states it; otherwise an item is described as malware or a scam.
- 북한 또는 특정 그룹에 대한 귀속은 공개 출처가 명시적으로 밝힌 경우에만 표기하며, 그렇지 않으면 악성코드 또는 사기로만 기술합니다.
- **Observed post-report removal; causation is not claimed.**
- **신고 이후 관찰된 제거일 뿐이며, 인과관계는 주장하지 않습니다.**

## Live takedown summary / 실시간 차단 요약

Snapshot of 25 December 2026; latest recorded status check 25 December 2026, 18:27 PT (America/Vancouver).
2026년 12월 25일 기준. 마지막으로 기록된 상태 확인: 2026년 12월 25일 18:27 PT (America/Vancouver).

| Platform / 플랫폼 | Verified removals observed after our report / 신고 이후 관찰·검증된 제거 |
|---|---:|
| GitHub | 37 |
| npm | 23 |
| Domain registrars / 도메인 등록기관 | 4 |
| GitLab | 1 |
| Codeberg | 1 |
| **Total / 합계** | **66** |

## Contents / 구성

| File | Description / 설명 |
|---|---|
| [takedowns.md](takedowns.md) | Living takedowns table, English and Korean / 지속 갱신되는 차단 표, 영어와 한국어 |
| [takedowns.csv](takedowns.csv) | Same table, machine-readable (English) / 동일 표의 기계 판독용 버전(영어) |
| [METHODOLOGY.md](METHODOLOGY.md) | Sources, rules, attribution standard, exclusions / 출처, 규칙, 귀속 기준, 제외 기준 |
| [journal/2026-W51.md](journal/2026-W51.md) | Field diary, ISO week 51 of 2026 / 현장 일지, 2026년 ISO 51주차 |
| [journal/2026-W52.md](journal/2026-W52.md) | Field diary, ISO week 52 of 2026 / 현장 일지, 2026년 ISO 52주차 |
| [reports/01-platform-response-times.md](reports/01-platform-response-times.md) | Report 01: platform response times after abuse reports, English and Korean / 보고서 01: 악용 신고 이후 플랫폼 대응 시간, 영어와 한국어 |
| [reports/02-registrar-dns-abuse-escalation.md](reports/02-registrar-dns-abuse-escalation.md) | Report 02: registrar DNS Abuse escalation under ICANN RAA 3.18.2, English and Korean / 보고서 02: ICANN RAA 3.18.2에 따른 도메인 등록기관 DNS 악용 에스컬레이션, 영어와 한국어 |
| [LICENSE](LICENSE) | CC BY 4.0 |

## Coming next / 다음 공개 예정

Report 01, a comparison of how long platforms take to act after an abuse report, is available at [reports/01-platform-response-times.md](reports/01-platform-response-times.md). It uses the snapshot of 18 December 2026 (47 verified removals); later status rechecks may add rows.

악용 신고 이후 플랫폼이 조치하기까지 걸리는 시간을 비교하는 보고서 01은 [reports/01-platform-response-times.md](reports/01-platform-response-times.md)에서 볼 수 있습니다. 2026년 12월 18일 스냅샷(검증된 제거 47건)을 사용하며, 이후 상태 재확인으로 행이 추가될 수 있습니다.

Report 02, a case study on split registrar/hosting DNS Abuse escalation under ICANN RAA 3.18.2 and EU DSA, is available at [reports/02-registrar-dns-abuse-escalation.md](reports/02-registrar-dns-abuse-escalation.md).

ICANN RAA 3.18.2 및 EU DSA에 따른 등록기관/호스팅 분리 DNS 악용 에스컬레이션 사례 연구인 보고서 02는 [reports/02-registrar-dns-abuse-escalation.md](reports/02-registrar-dns-abuse-escalation.md)에서 볼 수 있습니다.

## License / 라이선스

Content and data are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
콘텐츠와 데이터는 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 라이선스를 따릅니다.
