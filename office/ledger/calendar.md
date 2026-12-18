# 办公室日历 [演练]

> 这本账只记办公室哪天开了门,不是会议日程。日历默认为空这件事不变。
>
> - 每个模拟日登记一行。开工第 0 步由主会话运行 `python3 tools/office_tool.py gap <date>`,把结果填进「距上次开门」列;间隔大于 1 时,先在「断档记录」追加一行,再登记当天。
> - 工作日 = 周一到周五,不考虑节假日。「距上次开门」= 上次开门日(含)到今天(不含)之间的工作日数。相邻两个工作日开门记 1;大于 1 说明中间有没开门的工作日。
> - 断档是运行环境的事,不是决策欠账。不补跑缺失的日子,不补写那些天的裁决。断档期间到期的复核,原因码写"运行断档"。
> - 「调用岗位」按当天实际产出的备忘录和 `decisions.md` 条目登记。2026-08-09 至 2026-11-11 各行均按 `office/memos/` 与 `decisions.md` 补登,子代理当天是否真的被调用,没有单独核实。

| 模拟日 | 触发 | 距上次开门（工作日） | 调用岗位 | 备注 |
|---|---|---|---|---|
| 2026-08-09 | 手动 | — | chief-of-staff、deal-screener、investment-analyst、vice-chairman-skeptic、chairman | 日志第一天(周日,手动开工);补登 |
| 2026-09-24 | 例行 | 33 | chief-of-staff、deal-screener、investment-analyst、vice-chairman-skeptic、chairman | 断档后第一天,2026-08-10 至 2026-09-23 共 33 个工作日没开门,见断档记录;补登 |
| 2026-09-25 | 例行 | 1 | chief-of-staff、deal-screener、general-counsel、investment-analyst、chairman | general-counsel 首次上场;今日无提案进入证伪席;补登 |
| 2026-09-28 | 例行 | 1 | chief-of-staff、deal-screener、investment-analyst、chairman | 按 memos 与 decisions.md 补登 |
| 2026-09-29 | 例行 | 1 | chief-of-staff、deal-screener、ops-noninsurance、investment-analyst、chairman | 按 memos 与 decisions.md 补登 |
| 2026-09-30 | 例行 | 1 | chief-of-staff、deal-screener、general-counsel、ops-noninsurance、investment-analyst、chairman | 按 memos 与 decisions.md 补登 |
| 2026-10-01 | 例行 | 1 | chief-of-staff、deal-screener、general-counsel、ops-noninsurance、investment-analyst、chairman | 按 memos 与 decisions.md 补登 |
| 2026-10-02 | 例行 | 1 | chief-of-staff、cfo-controller、deal-screener、general-counsel、ops-noninsurance、investment-analyst、chairman | 按 memos 与 decisions.md 补登 |
| 2026-10-05 | 例行 | 1 | chief-of-staff、deal-screener、ops-noninsurance、investment-analyst、chairman | 按 memos 与 decisions.md 补登 |
| 2026-10-06 | 例行 | 1 | chief-of-staff、deal-screener、ops-noninsurance、investment-analyst、chairman | 按 memos 与 decisions.md 补登 |
| 2026-10-07 | 例行 | 1 | chief-of-staff、deal-screener、general-counsel、ops-noninsurance、investment-analyst、chairman | 按 memos 与 decisions.md 补登 |
| 2026-10-08 | 例行 | 1 | chief-of-staff、cfo-controller、deal-screener、ops-noninsurance、investment-analyst、chairman | 按 memos 与 decisions.md 补登 |
| 2026-10-09 | 例行 | 1 | chief-of-staff、cfo-controller、deal-screener、general-counsel、ops-insurance、ops-noninsurance、investment-analyst、treasury-desk、chairman | 按 memos 与 decisions.md 补登 |
| 2026-10-12 | 例行 | 1 | chief-of-staff、deal-screener、ops-noninsurance、investment-analyst、chairman | 按 memos 与 decisions.md 补登 |
| 2026-10-13 | 例行 | 1 | chief-of-staff、cfo-controller、deal-screener、general-counsel、ops-insurance、ops-noninsurance、investment-analyst、chairman | 按 memos 与 decisions.md 补登 |
| 2026-10-14 | 例行 | 1 | chief-of-staff、cfo-controller、deal-screener、general-counsel、ops-insurance、ops-noninsurance、investment-analyst、chairman | 按 memos 与 decisions.md 补登 |
| 2026-10-15 | 例行 | 1 | chief-of-staff、cfo-controller、chairman、deal-screener、ops-noninsurance、investment-analyst | 按 memos 与 decisions.md 补登 |
| 2026-10-22 | 例行 | 5 | chief-of-staff、deal-screener、general-counsel、ops-noninsurance、investment-analyst、vice-chairman-skeptic、chairman | 断档后第一天,2026-10-16 至 2026-10-21 共 4 个工作日没开门,见断档记录;补登 |
| 2026-10-23 | 例行 | 1 | chief-of-staff、cfo-controller、deal-screener、general-counsel、ops-insurance、ops-noninsurance、investment-analyst、chairman | 按 memos 与 decisions.md 补登 |
| 2026-10-29 | 例行 | 4 | chief-of-staff、cfo-controller、deal-screener、general-counsel、ops-insurance、ops-noninsurance、investment-analyst、chairman | 断档后第一天,2026-10-26 至 2026-10-28 共 3 个工作日没开门,见断档记录;补登 |
| 2026-10-30 | 例行 | 1 | chief-of-staff、cfo-controller、deal-screener、general-counsel、ops-noninsurance、investment-analyst、vice-chairman-skeptic、treasury-desk、chairman | 按 memos 与 decisions.md 补登 |
| 2026-11-02 | 例行 | 1 | chief-of-staff、deal-screener、general-counsel、ops-noninsurance、investment-analyst、chairman | 按 memos 与 decisions.md 补登 |
| 2026-11-03 | 例行 | 1 | chief-of-staff、deal-screener、general-counsel、ops-noninsurance、investment-analyst、chairman | 按 memos 与 decisions.md 补登 |
| 2026-11-04 | 例行 | 1 | chief-of-staff、cfo-controller、deal-screener、general-counsel、ops-noninsurance、investment-analyst、treasury-desk、chairman | 按 memos 与 decisions.md 补登 |
| 2026-11-05 | 例行 | 1 | chief-of-staff、cfo-controller、chairman、deal-screener、general-counsel、ops-noninsurance、investment-analyst | 按 memos 与 decisions.md 补登 |
| 2026-11-06 | 例行 | 1 | chief-of-staff、cfo-controller、deal-screener、general-counsel、ops-insurance、ops-noninsurance、investment-analyst、shareholder-scribe、chairman | 按 memos 与 decisions.md 补登 |
| 2026-11-09 | 例行 | 1 | chief-of-staff、cfo-controller、deal-screener、general-counsel、ops-insurance、investment-analyst、treasury-desk、chairman | 按 memos 与 decisions.md 补登 |
| 2026-11-10 | 例行 | 1 | chief-of-staff、cfo-controller、deal-screener、general-counsel、investment-analyst、shareholder-scribe、vice-chairman-skeptic、chairman | 按 memos 与 decisions.md 补登 |
| 2026-11-11 | 例行 | 1 | chief-of-staff、deal-screener、general-counsel、ops-noninsurance、investment-analyst、vice-chairman-skeptic、chairman | 按 memos 与 decisions.md 补登 |

## 断档记录

- 2026-08-10 至 2026-09-23：未开门,运行环境故障,不是决策;期间不补跑、不补裁决。
- 2026-10-16 至 2026-10-21：未开门（4 个工作日）,原因不明;期间不补跑、不补裁决。
- 2026-10-26 至 2026-10-28：未开门（3 个工作日）,原因不明;期间不补跑、不补裁决。
