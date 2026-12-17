# Methodology / 방법론

## 1. Sources / 출처

We use public sources only: vendor and research reports, public threat trackers, public platform APIs and pages, public package registry metadata, RDAP and DNS-over-HTTPS. Every row in the takedowns table cites the public source used for its classification.

공개 출처만 사용합니다: 보안 업체 및 연구 보고서, 공개 위협 추적기, 공개 플랫폼 API와 페이지, 공개 패키지 레지스트리 메타데이터, RDAP, DNS-over-HTTPS. 차단 표의 모든 행은 분류에 사용한 공개 출처를 인용합니다.

## 2. Static analysis only / 정적 분석만 수행

Samples are never executed, cloned into a runtime, or opened in an emulator. Evidence is limited to file hashes (SHA-256), VirusTotal lookups and static reading of public files through platform APIs. Malicious hosts are not visited.

샘플은 절대 실행하지 않으며, 실행 환경에 복제하거나 에뮬레이터로 열지 않습니다. 증거는 파일 해시(SHA-256), VirusTotal 조회, 플랫폼 API를 통한 공개 파일의 정적 열람으로 한정합니다. 악성 호스트에는 접속하지 않습니다.

## 3. Official reporting channels only / 공식 신고 채널만 사용

Reports are submitted only through official abuse channels, such as platform abuse forms and registrar or hosting abuse contacts listed in RDAP. No fake accounts, no impersonation, no engagement manipulation.

신고는 플랫폼 악용 신고 양식, RDAP에 기재된 등록기관 또는 호스팅 악용 신고 연락처 등 공식 채널로만 제출합니다. 가짜 계정, 사칭, 참여 조작은 하지 않습니다.

## 4. Defanging / 무해화

Malicious domains, URLs and hosts are defanged (`example[.]com`, `hxxps://`). Public research sources are linked normally.

악성 도메인, URL, 호스트는 무해화(`example[.]com`, `hxxps://`)합니다. 공개 연구 출처는 일반 링크로 제공합니다.

## 5. Attribution standard / 귀속 기준

An item is attributed to DPRK or to a named group (Lazarus, Kimsuky, Andariel, BlueNoroff, UNC1069, and similar) only when a named public source explicitly states that attribution. Where a source attributes a campaign but does not name the specific indicator, the row says so ("campaign-level"). Where no public source supports attribution, the item is classified only as malware, a lure or a scam, without accusing any country.

특정 항목을 북한 또는 특정 그룹(Lazarus, Kimsuky, Andariel, BlueNoroff, UNC1069 등)에 귀속하는 것은 명시된 공개 출처가 그 귀속을 분명히 밝힌 경우에만 합니다. 출처가 캠페인은 귀속하지만 특정 지표를 지목하지 않은 경우, 해당 행에 그 사실("campaign-level")을 적습니다. 귀속을 뒷받침하는 공개 출처가 없으면 어떤 국가도 지목하지 않고 악성코드, 미끼 또는 사기로만 분류합니다.

## 6. Observed removal versus causation / 관찰된 제거와 인과관계

**Observed post-report removal; causation is not claimed.** A removal recorded after our report may result from the platform's own detection, from reports by vendors or other researchers, or from the owner deleting or renaming content. For domains, a registry hold is not necessarily the action of the provider that received the report.

**신고 이후 관찰된 제거일 뿐이며, 인과관계는 주장하지 않습니다.** 신고 이후 기록된 제거는 플랫폼의 자체 탐지, 보안 업체나 다른 연구자의 신고, 또는 소유자의 삭제나 이름 변경으로 인한 것일 수 있습니다. 도메인의 경우 레지스트리 hold가 반드시 신고를 접수한 제공자의 조치라는 뜻은 아닙니다.

Removal is verified with read-only public checks: HTTP 404 from a platform API and public page, an npm package replaced by a `0.0.1-security` holding version, a registry hold in RDAP together with NXDOMAIN, or a platform confirmation consistent with the public status.

제거 여부는 읽기 전용 공개 확인으로 검증합니다: 플랫폼 API와 공개 페이지의 HTTP 404, `0.0.1-security` holding 버전으로 대체된 npm 패키지, RDAP의 레지스트리 hold와 NXDOMAIN, 또는 공개 상태와 일치하는 플랫폼의 확인.

## 7. Inclusion criteria / 포함 기준

A row is included only if all of the following hold:

다음 조건을 모두 충족하는 경우에만 행을 포함합니다.

1. We reported the item through an official channel, and the submission is recorded with a timestamp.
   공식 채널로 해당 항목을 신고했고, 신고가 시각과 함께 기록되어 있습니다.
2. The item was online at the time of the report.
   신고 시점에 해당 항목이 온라인이었습니다.
3. A removal was verified afterwards.
   이후 제거가 검증되었습니다.
4. A public source URL for the item's classification was verified.
   항목 분류에 사용한 공개 출처 URL이 검증되었습니다.

## 8. Exclusion criteria / 제외 기준

- Items already removed before our report.
  신고 전에 이미 제거된 항목.
- Accounts or repositories that may belong to victims or compromised developers. These are never named.
  피해자 또는 침해된 개발자의 것일 수 있는 계정이나 저장소. 이러한 항목은 절대 이름을 밝히지 않습니다.
- Low-confidence items. These are not named.
  신뢰도가 낮은 항목. 이름을 밝히지 않습니다.
- Items whose report time relative to removal is uncertain. One GitHub account is recorded as reported on 3 December 2026 at 23:27 PT in the submission log, but the monitoring log of 4 December 2026 at 00:25 PT lists it as a candidate not yet sent, and the monitoring log of 4 December 2026 at 01:25 PT calls it an unreported candidate and records it as 404. Because it cannot be established that the account was live when reported, it is excluded.
  제거 대비 신고 시점이 불확실한 항목. GitHub 계정 1개가 신고 기록에는 2026년 12월 3일 23:27 PT에 신고된 것으로 남아 있으나, 2026년 12월 4일 00:25 PT 모니터링 기록은 이를 아직 보내지 않은 후보로 기재하고, 2026년 12월 4일 01:25 PT 기록은 신고되지 않은 후보라고 부르며 404로 기록합니다. 신고 당시 해당 계정이 살아 있었는지 확인할 수 없으므로 제외합니다.
- Items whose public source could not be re-verified at publication time. Two GitHub repositories that were reported and later returned 404 are excluded on this basis until their source is verified.
  게시 시점에 공개 출처를 재확인할 수 없는 항목. 신고 후 404가 된 GitHub 저장소 2개는 출처가 검증될 때까지 이 기준으로 제외합니다.
- Items still online, platform replies without a verifiable removal, and inconclusive checks.
  여전히 온라인인 항목, 검증 가능한 제거가 없는 플랫폼 답변, 판단이 불가능한 확인 결과.
- Personal data of individuals.
  개인의 개인정보.

## 9. Time zone / 시간대

All times are PT (America/Vancouver, UTC-7 unless noted).

모든 시각은 PT (America/Vancouver, 별도 표기가 없으면 UTC-7) 기준입니다.
