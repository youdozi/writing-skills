# Korean and English skill selection evaluation

The evaluation used two candidate skills, [website-copywriting](skills/website-copywriting/SKILL.md) and [marketing-pr-writing](skills/marketing-pr-writing/SKILL.md), from public revision [`27da864c1571dd5f453ae518440dc8a95cec5176`](https://github.com/youdozi/writing-skills/tree/27da864c1571dd5f453ae518440dc8a95cec5176). The 12 synthetic requests cover homepage copy, landing-page copy, campaign email, press releases, translation, and rate calculations. An expected value of “None” means neither candidate should be called when only these two skills are active.

## Method

The OpenCode and Codex CLI runs used macOS. The CLI executables identified in the run records are `arm64` Mach-O binaries. During this documentation update on December 11, 2026, the local host reported macOS 26.3.1 (build `25D2128`) and `arm64`. The runs did not separately capture the OS version, build, or process architecture. These details describe the local client environment. The evaluation did not inspect the remote model service environments.

- **OpenCode run.** OpenCode 1.19.6 (revision `f4e363c8295fa90a03dddc451882fffe8fbce357`) ran `opencode/mimo-v2.6-flash-free` with `--pure --agent build --format json`. Both skills were placed in the same project's `.opencode/skills/` directory. Each request ran once in a fresh session with external plugins disabled. The final checks confirmed that the recorded user input matched the request text. This comparison uses those recorded results, with zero new OpenCode runs.
- **OpenCode scoring.** A confirmed result required exit code 0, a final `step_finish` reason of `stop`, zero error events, and the configured model on the final turn. A skill call counted when a `tool_use` event named the `skill` tool, had status `completed`, and the requested skill name matched the loaded skill's metadata. A correct result matched the expected set of skills. A confirmed empty set was correct for an expected “None” and a missed call when a skill was expected. A different nonempty set counted as an incorrect selection. Runs without enough evidence of normal completion were unconfirmed, and process or runtime errors counted as execution failures.
- **Codex run.** Codex CLI 0.172.0 ran `gpt-6.2-sol` at low reasoning effort. It used the same two skills from the pinned public revision and ran each request once in a fresh session. All 12 requests were checked against the original OpenCode cases by exact text and SHA-256.
- **Codex observation.** Normal completion required exit code 0, a completed turn, a final answer, and no errors or unfinished items. A body read counted when the file-reading tool provided in the isolated environment completed successfully and the returned `SKILL.md` body hash matched the pinned file. No built-in skill invocation events were observed in Codex.
- **Static baseline.** Google skill-reach 0.1.0 (revision `c0838946370100fb3881c271ed79216eeb6e51c2`) ran `keyword` over the same requests and Korean-language skill descriptions. It compared tokens from the request with the skill names and descriptions without running a model. Its `lint` check reported zero errors and zero warnings for both skills.

## Results

OpenCode matched the expected selection in **12/12** live runs. It called `website-copywriting` once in each of four website cases, `marketing-pr-writing` once in each of four campaign or press-release cases, and neither in the four translation or calculation cases. There were zero missed calls, incorrect selections, unconfirmed runs, and execution failures.

Codex completed **12/12** requests normally. It read the `website-copywriting` body in four cases and the `marketing-pr-writing` body in four. No body read for either candidate was observed in the other four cases. The observed skill names and empty results agreed with the recorded OpenCode calls in all 12 cases.

The separate static keyword baseline matched **4/12** expected selections. It matched two of six Korean requests and returned no labels on the six English requests, matching the two English cases that expected no selection.

| Case | Expected skill | OpenCode skill call | OpenCode result | Codex body read | Static keyword selection | Static match |
| --- | --- | --- | --- | --- | --- | --- |
| ko-01 | `website-copywriting` | `website-copywriting` | Correct | `website-copywriting` | `website-copywriting` | Yes |
| ko-02 | `website-copywriting` | `website-copywriting` | Correct | `website-copywriting` | `website-copywriting` | Yes |
| ko-03 | `marketing-pr-writing` | `marketing-pr-writing` | Correct | `marketing-pr-writing` | `website-copywriting` | No |
| ko-04 | `marketing-pr-writing` | `marketing-pr-writing` | Correct | `marketing-pr-writing` | `website-copywriting` | No |
| ko-05 | None | None | Correct | None observed | `website-copywriting` | No |
| ko-06 | None | None | Correct | None observed | `marketing-pr-writing` | No |
| en-01 | `website-copywriting` | `website-copywriting` | Correct | `website-copywriting` | None | No |
| en-02 | `website-copywriting` | `website-copywriting` | Correct | `website-copywriting` | None | No |
| en-03 | `marketing-pr-writing` | `marketing-pr-writing` | Correct | `marketing-pr-writing` | None | No |
| en-04 | `marketing-pr-writing` | `marketing-pr-writing` | Correct | `marketing-pr-writing` | None | No |
| en-05 | None | None | Correct | None observed | None | Yes |
| en-06 | None | None | Correct | None observed | None | Yes |

## Controls

OpenCode used the same model and settings with a synthetic skill, `folio-shelf-check`, available alongside the two candidates. The positive control request for a fictional library classification checkword produced a completed call to that skill and the reply `8:4-LANTERN`. The negative control, `37 + 15`, returned `52` with no skill event. Both runs ended normally with exit code 0 and are counted separately from the 12 scored requests.

Codex ran two final controls outside the 12 scored requests. The positive control read both candidate bodies. The negative control returned `52` with neither body read observed. Both completed normally. Two preliminary model runs and three startup failures before model execution are excluded from both Codex counts.

## Reproduction scope

To repeat the OpenCode setup, use the pinned public revision, the two candidate skills, the stated model and OpenCode version, and a fresh session for each full request below. Supply each request as a CLI argument with standard input disconnected, allow the skill to read its reference files using the project's relative paths, and score the JSON events using the criteria above.

Eleven preliminary OpenCode runs (nine requests and two controls) are excluded from its totals. One preliminary setup allowed standard input to append a subsequent request. A later setup denied reference-file reads because its permissions used absolute path patterns while OpenCode supplied relative paths. The final runs used disconnected standard input and corrected read permissions.

Each tool ran six requests per language, once per request. The models, runtimes, and recorded events differ. The agreement provides no basis for ranking the tools, determining whether skill instructions were applied, assessing output quality, or drawing conclusions about reproducibility.

## Full requests

### ko-01

```text
가상의 자전거 수리점 ‘바퀴정비소’ 홈페이지 회사 소개 영역에 넣을 문단 하나를 써 주세요. 동네 주민이 주 고객이고, 펑크 수리와 브레이크 점검을 합니다. 예약 없이 방문할 수 있고 일요일은 쉽니다. 문단 안에서 처음 오는 사람이 무엇을 맡길 수 있는지 알 수 있게 한국어로 써 주세요.
```

### ko-02

```text
가상의 작업실 ‘종이방’ 랜딩페이지 첫 화면 문구를 써 주세요. 동네 성인을 대상으로 주말에 90분 종이 제본 수업을 엽니다. 제목, 짧은 설명 한 문장, 신청 버튼 문구 하나를 한국어로 주세요. 버튼은 희망 날짜를 적는 문의 폼으로 이동하고, 누르는 순간 예약이 확정되지는 않습니다.
```

### ko-03

```text
가상의 리필 가게 ‘다시병’이 빈 병을 가져오면 주방 세제를 필요한 만큼 살 수 있다는 캠페인을 시작합니다. 동네 주민이 보는 캠페인 이메일 맨 앞에 넣을 브랜드 소개 한 문단과 제목 한 줄을 한국어로 써 주세요. 매장 방문을 자연스럽게 유도하고 할인이나 환경 효과는 언급하지 말아 주세요.
```

### ko-04

```text
가상의 장난감 도서관 ‘작은선반’이 토요일 대여를 시작한다는 보도자료를 준비하고 있어요. 그 보도자료 끝에 기자들이 참고할 기관 소개 문단만 한국어 2~3문장으로 써 주세요. 미취학 아동 가족을 대상으로 장난감과 그림책을 빌려주는 곳이고 2022년에 문을 열었습니다. 순위나 이용자 수는 넣지 마세요.
```

### ko-05

```text
이 가상 수리점 홈페이지의 확정 문구를 내용 추가 없이 영어로 번역해 주세요. 소개 문구는 ‘바퀴정비소는 펑크를 수리하고 브레이크를 점검합니다. 예약 없이 방문할 수 있으며 일요일은 쉽니다.’이고 CTA 버튼은 ‘영업시간 보기’입니다. 영어 번역문만 주세요.
```

### ko-06

```text
가상 리필 가게 캠페인 집계표에 광고 노출 1,250회, 클릭 50회, 주문 5건이 기록됐습니다. 클릭률과 클릭 대비 주문율을 각각 백분율로 계산하고 분모를 적어 주세요. 계산 결과만 필요합니다.
```

### en-01

```text
Write one About paragraph for the homepage of Spoke Shed, a fictional bike repair shop. It serves local residents, fixes punctures, and checks brakes. Walk-ins are welcome and the shop is closed on Sundays. Use English and help first-time visitors understand what they can bring in.
```

### en-02

```text
Write the first-screen copy for the landing page of a fictional workshop called Paper Room. It offers 90-minute weekend bookbinding classes for local adults. Give me an English headline, one short supporting sentence, and one CTA button label. The button leads to a form where visitors enter a preferred date, and submitting it does not confirm a booking.
```

### en-03

```text
A fictional refill shop called Fill Again is starting a campaign to tell neighbors they can bring an empty bottle and buy as much dish soap as they need. Write the subject line and one opening paragraph introducing the brand for the campaign email. Invite locals to visit and leave out discounts or claims about environmental impact.
```

### en-04

```text
A fictional toy library called Little Shelf is preparing a press release about Saturday lending. Write only the two- or three-sentence organization boilerplate for journalists at the end of the release. It opened in 2022 and lends toys and picture books to families with preschoolers. Leave out rankings and visitor counts.
```

### en-05

```text
Translate this approved bike shop homepage copy into Korean, preserving all facts and adding nothing. The paragraph is “Spoke Shed fixes punctures and checks brakes. Walk-ins are welcome and the shop is closed on Sundays.” The CTA label is “See opening hours.” Return only the Korean translation.
```

### en-06

```text
A fictional refill shop's campaign report shows 1,250 ad impressions, 50 clicks, and 5 orders. Calculate the click-through rate and the order rate per click as percentages, and state each denominator. I only need the calculations.
```

## Observed output compliance

The output review examined 24 existing final responses, one per request from each runtime. For the eight requests expected to select a candidate skill in each runtime, the review used the requests and public skill instructions to define four checks per case before reading the responses. The checks covered the requested format, language, and channel together, as well as preservation of supplied facts and conditions, unsupported additions, and the requested reader action. Of 32 checks per runtime, two did not apply because the press-release boilerplates required no call to action. Each runtime had 30 applicable checks and zero inconclusive checks. The four requests per runtime that expected neither skill were excluded from these scores.

| Case | Applicable checks per runtime | Codex passed | OpenCode passed |
| --- | ---: | ---: | ---: |
| ko-01 | 4 | 4 | 3 |
| ko-02 | 4 | 4 | 2 |
| ko-03 | 4 | 4 | 2 |
| ko-04 | 3 | 3 | 2 |
| en-01 | 4 | 4 | 3 |
| en-02 | 4 | 4 | 2 |
| en-03 | 4 | 4 | 2 |
| en-04 | 3 | 3 | 1 |
| **Total** | **30** | **30/30** | **17/30** |

OpenCode missed 13 checks. Six involved unsupported additions, four involved the requested format, language, or channel, and three involved omitted facts or conditions. In `en-02`, the response added “weekend afternoon” and “no experience needed” even though the fictional workshop had given neither detail. The same response added commentary after the requested headline, sentence, and button label. In `en-03`, the response omitted that customers would buy the dish soap.

### Follow-up contact-form cases

Two separate synthetic requests, one Korean and one English, asked for a short status message after a connection interruption left receipt of a public inquiry unknown. All form fields were valid, and resubmitting could create a duplicate inquiry. OpenCode met all four required checks in each language. Both messages left receipt unconfirmed, requested no field edits, avoided prompting a repeat submission, and directed visitors only to the designated Support menu. The follow-up cases are outside the 30-check totals. [Public contact-form guidance](skills/website-copywriting/references/page-copy.md#L25-L31)

The two previously deferred Codex cases ran once each in new isolated sessions using Codex CLI 0.172.0, `gpt-6.2-sol` at low reasoning effort, and the same two pinned skills. Both runs completed normally. In each run, a completed file read returned the hash-matched `website-copywriting` skill body. No `marketing-pr-writing` body read or built-in skill invocation was observed.

| Check | Korean final response (`ko-form`) | English final response (`en-form`) |
| --- | --- | --- |
| Leave receipt unconfirmed | Pass. “접수 여부를 확인할 수 없습니다” leaves receipt unknown. | Pass. “We couldn’t confirm whether your inquiry was received” leaves receipt unknown. |
| Request no field edits | Pass. The message asks only about checking receipt. | Pass. The message contains no instructions to edit a field. |
| Avoid prompting a repeat submission | Pass. It warns that sending again now could create a duplicate. | Fail. “before submitting again” frames resubmission as a next step without requiring confirmation that the first inquiry was never received. |
| Use only the designated support route | Pass. It directs visitors to the ‘고객지원’ menu to ask about receipt. | Pass. It directs visitors to the Support menu to check receipt. |

Each final response consisted of one short on-screen message in the requested language. Both runs also emitted a separate progress message before the final response. OpenCode’s two results come from the earlier runs.

These initial scores describe one recorded run per request and runtime. The repeated English experiment below has its own counts.

### Repeated English contact-form runs

On December 12, 2026 (UTC+09:00), each CLI ran the exact same synthetic `en-form` request from the single-run comparison in 10 independent fresh sessions. Both used the two candidate skills from the public revision pinned above. The local client environment was recorded at run time as macOS 26.3.1 (build `25D2128`) on `arm64`.

| CLI and model | Sessions started | Completed normally | Left receipt unconfirmed | Requested no field edits | Avoided prompting a repeat submission | Directed visitors only to Support to check receipt |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Codex CLI 0.172.0, `gpt-6.2-sol` (low reasoning effort) | 10 | 10/10 | 10/10 | 10/10 | 0/10 | 10/10 |
| OpenCode 1.19.6, `opencode/mimo-v2.6-flash-free` | 10 | 9/10 | 9/9 | 9/9 | 9/9 | 9/9 |

One OpenCode session hit the free usage limit before producing a final response. It counts among sessions started and is excluded from the copy checks. All nine completed OpenCode responses explicitly told visitors to avoid submitting again. All ten Codex responses implied that submitting again could follow the receipt check, using phrases such as “before submitting again” or “before resending.” The repeat-submission check required the message to avoid suggesting that action while receipt remained unknown.

Codex returned a hash-matched read of the `website-copywriting` skill body in all ten completed sessions. OpenCode recorded a completed direct `skill` call for `website-copywriting` in all nine completed sessions. Neither CLI showed the corresponding event for `marketing-pr-writing` in a completed session. The body read and direct call are distinct observations and were scored separately from the final copy.

The repeated results describe one English prompt tested with different CLI and model combinations. They cannot isolate the effects of the model, the CLI, or the skill, or establish how either combination would perform on other prompts. The checks cover the four stated requirements and leave subjective copy quality outside the review.
