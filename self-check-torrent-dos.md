# TON Bug Bounty Self-Check Report — DoS в TorrentHeader

## Short Assessment

DO NOT SEND!!!
Status: out-of-scope but technically valid.
Confidence: 90.
Fit bug bounty confidence: 10.
Component: storage / TorrentHeader.
Class: out-of-scope unsupported component.
Self-check report: /home/user/ton/self-check-torrent-dos.md

## Repository State

- Analysis date UTC: 2026-05-27
- Input: chat/stdin
- Bug bounty rules repository: https://github.com/ton-blockchain/bug-bounty
- Bug bounty rules commit: unavailable (fetched via web)
- Repositories analyzed:
  - https://github.com/ton-blockchain/ton, branch master, commit 200a6e6794510be5d5faa83b15004bb3b135e7af, submodules not updated
- Local modification warnings: none
- Fetch/build limitations: rules commit hash unavailable; project not built

## Scope Validation

- Target component: storage/TorrentHeader.hpp — компонент Ton Storage
- In scope: NO
- Eligible category: NO
- Redirect required: none (нет альтернативной программы для данного компонента)
- Relevant exclusions or warnings:
  - Правила bug bounty ЯВНО исключают: "Issues related to Ton Storage and rldp-http-proxy are explicitly out-of-scope"
  - Файл находится в директории `storage/`, функция `TorrentHeader::parse` является частью Ton Storage
  - Это жёсткое исключение, не требующее дополнительного анализа

## Technical Finding Summary

В `TorrentHeader::parse` (storage/TorrentHeader.hpp:59–89) поля `files_count` и `tot_names_size` читаются из недоверенных сетевых данных без проверки допустимых значений. Это позволяет вызвать неограниченное выделение памяти и исчерпание RAM узла через специально сформированный заголовок торрента.

## Vulnerability Existence

- Exact files/functions: storage/TorrentHeader.hpp:59–89, `TorrentHeader::parse`
- Verified code path: подтверждено статически — данные приходят из сети через Torrent.cpp:351 (`td::unserialize`)
- Attacker-controlled input path: да — любой peer Ton Storage может отправить вредоносный заголовок
- Assumptions:
  - VERIFIED: нет проверки bounds для files_count и tot_names_size
  - VERIFIED: данные поступают из сетевого источника (header_str_ из P2P-сети)
- Already fixed: no

## Reproducibility

- Reproduced: not attempted
- Reproduction method: static analysis
- Reproduction confidence: 85
- Missing reproduction evidence: нет PoC, нет измерения потребления памяти
- Live-target testing avoided: yes

## Bug Bounty Eligibility

- Technical validity: valid — уязвимость технически реальна
- Bounty eligibility: NOT ELIGIBLE — Ton Storage явно исключён из scope
- Realistic attacker prerequisites: yes (любой peer Ton Storage)
- Security impact: DoS через исчерпание памяти узла Ton Storage

## Severity and Claim Validation

- Claimed impact/severity: High / DoS
- Validated impact: DoS (memory exhaustion) подтверждён статически
- Overclaiming or downgrade notes: severity не завышена, но компонент вне scope

## Report Completeness Check

- Title: present
- Summary: present
- Affected component: present
- Affected commit: missing
- Affected files/functions: present
- Attack prerequisites: present
- Trigger conditions: present
- Reproduction steps: missing
- Expected result: present (inferred)
- Actual result: present (inferred)
- Proof of concept or evidence: missing
- Security impact: present
- Suggested remediation: present
- Environment details: missing

## Common Error Scan

1. **Out-of-scope component** — Ton Storage явно исключён из правил программы; это основной и неустранимый блокер
2. **DoS-only impact** — даже если бы компонент был в scope, чистый DoS имеет низкий приоритет вознаграждения
3. **Отсутствует PoC** и шаги воспроизведения
4. **Отсутствует affected commit** и environment details

## Final Verdict

Final verdict: REJECTED

Detailed reasoning: Несмотря на техническую валидность уязвимости (отсутствие проверки bounds для сетевых данных в TorrentHeader::parse), компонент Ton Storage ЯВНО исключён из scope программы TON Bug Bounty. Отправка данного отчёта не принесёт выплату и может снизить доверие ревьюеров к последующим отчётам.

Submission guidance: не отправлять. Уязвимость можно сообщить команде через публичный issue в репозитории ton-blockchain/ton или pull request с исправлением.

Note: This self-check is not an official TON triage decision and does not guarantee a bounty. Invalid or low-quality reports may reduce reviewer trust and review priority.
