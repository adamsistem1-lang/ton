# TON Bug Bounty Self-Check Report — UAF в OverlayImpl

## Short Assessment

Status: partially correct.
Confidence: 72.
Fit bug bounty confidence: 55.
Component: overlay / Full Node.
Class: any node crashes other node.
Self-check report: /home/user/ton/self-check-uaf.md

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

- Target component: overlay (OverlayImpl) — часть Full Node / Validator Node
- In scope: yes
- Eligible category: yes — краш/повреждение памяти в сетевом компоненте
- Redirect required: none
- Relevant exclusions or warnings:
  - Программа в целом не награждает DoS-only отчёты без сетевого impact; данный баг выходит за рамки чистого DoS (UAF = потенциальная memory corruption), поэтому исключение не применяется

## Technical Finding Summary

В `OverlayImpl::check_signature_from_peer` (overlay/overlay.cpp:810–815) при получении сообщения с невалидной подписью создаётся корутина с сырым указателем `this` и немедленно отвязывается через `detach_silent()`. Корутина засыпает на 5 секунд (`REJECT_SIGNATURES_DURATION = 5.0`), после чего обращается к `self->reject_signatures_from_`. Если актор `OverlayImpl` уничтожается до истечения 5 секунд, разыменовывается освобождённая память.

## Vulnerability Existence

- Exact files/functions: overlay/overlay.cpp:810–815, `OverlayImpl::check_signature_from_peer`
- Verified code path: подтверждено статическим анализом исходного кода на коммите 200a6e6
- Attacker-controlled input path: атакующий отправляет broadcast с невалидной подписью — это контролируемо сетевым пиром без каких-либо привилегий. Однако уничтожение актора (shutdown узла) — НЕ контролируется атакующим напрямую.
- Assumptions:
  - VERIFIED: код с уязвимостью присутствует в master (введён в 33ebbd8, не исправлен)
  - VERIFIED: `REJECT_SIGNATURES_DURATION = 5.0` секунд
  - ASSUMPTION: для срабатывания UAF требуется совпадение: невалидная подпись + shutdown узла в 5-секундном окне
  - ASSUMPTION: в сценарии штатной эксплуатации атакующий не контролирует момент shutdown
- Already fixed: no

## Reproducibility

- Reproduced: not attempted
- Reproduction method: static analysis
- Reproduction confidence: 80
- Missing reproduction evidence:
  - Нет PoC-скрипта
  - Нет stack trace или crash log
  - Нет репродукции через ton-bug-triage или local validator-engine
  - Нет доказательства, что UAF достигается без coincidental shutdown
- Live-target testing avoided: yes — анализ только статический

## Bug Bounty Eligibility

- Technical validity: valid — UAF подтверждён статически
- Bounty eligibility: uncertain — ключевой вопрос в полноте attacker control
- Realistic attacker prerequisites: uncertain
  - Установка: любой пир оверлея (барьер низкий)
  - Для UAF: нужен shutdown в 5-секундном окне — не контролируется атакующим в изоляции
  - Исключение: если атакующий может вызвать другой краш (chained attack) или знает расписание обслуживания — окно становится реальным
- Security impact: crash (DoS) или тихое повреждение памяти при UAF

## Severity and Claim Validation

- Claimed impact/severity: High (UAF → crash / memory corruption)
- Validated impact: crash при UAF подтверждён; memory corruption возможна но не доказана
- Overclaiming or downgrade notes:
  - Severity не завышена технически
  - Exploitability ограничена: атакующий контролирует только первую половину условия (невалидная подпись), вторая половина (shutdown) — внешний фактор
  - Реалистичный сценарий: автоматизированная атака + мониторинг сети + ожидание плановых рестартов

## Report Completeness Check

- Title: present
- Summary: present
- Affected component: present
- Affected commit: missing — в отчёте не указан (latest analyzed: 200a6e6)
- Affected files/functions: present
- Attack prerequisites: present
- Trigger conditions: present
- Reproduction steps: missing — нет пошаговых шагов воспроизведения
- Expected result: present (inferred)
- Actual result: present (inferred)
- Proof of concept or evidence: missing — нет PoC-кода или crash log
- Security impact: present
- Suggested remediation: present
- Environment details: missing

## Common Error Scan

1. **Неполный attacker control** — вторая часть условия (shutdown узла) не контролируется атакующим; это снижает exploitability, но не делает баг невалидным
2. **Отсутствует PoC** — нет скрипта или репродукции через ton-bug-triage; без этого статус не может быть `correct`
3. **Отсутствует affected commit** в тексте отчёта
4. **Отсутствует environment details** (ОС, версия компилятора, конфигурация)
5. **Нет stack trace** — репродукция не подтверждена артефактами

## Final Verdict

Final verdict: PASS WITH WARNINGS

Detailed reasoning: Уязвимость технически подтверждена статически на актуальном master (200a6e6). Компонент overlay входит в scope. UAF не является чистым DoS — потенциальная memory corruption делает его eligible. Основные блокеры: неполный attacker control (shutdown не контролируется), отсутствие PoC и репродукции через ton-bug-triage. Для перевода в `correct` необходимо добавить PoC, affected commit, environment и либо показать chained attack либо обосновать реалистичность 5-секундного окна.

Submission guidance: НЕ отправлять в текущем виде — добавить PoC, affected commit (33ebbd8), environment details, и шаги воспроизведения.

Note: This self-check is not an official TON triage decision and does not guarantee a bounty. Invalid or low-quality reports may reduce reviewer trust and review priority.
