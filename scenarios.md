# 八个场景看懂系统行为

[项目首页](README.md)　·　[Sheen Style](sheen-style.md)　·　[AdOps](adops.md)

点击问题，展开对应的处理结果与实现说明。

## Sheen Style

<details>
<summary>1. 开袋已结算，响应途中断网。用原编号重试会怎样？</summary>

返回同一个 play_id，只扣一次机会。事务里先查历史局，再检查新局的剩余次数。

[查看处理流程](sheen-style.md#开袋结算)

</details>

<details>
<summary>2. 同一玩家有 2 次机会，同时发出 16 个不同编号的开袋请求呢？</summary>

这些是 16 次新尝试。事务内最多批准 2 次，其余 14 次返回 429。若是 16 人争最后一份奖，库存条件更新只允许发出 1 份。

[查看处理流程](sheen-style.md#开袋结算)

</details>

<details>
<summary>3. 复制到沙特站但要求保留时间，验收只看日期够吗？</summary>

还要比对时区、起止时间和偏移量。M03-site 曾把迪拜时区换成利雅得时区，导致时间窗口发生变化。

[查看处理流程](sheen-style.md#回归记录)

</details>

<details>
<summary>4. 巴西站要查金券面额，却只有美国站金额表，可以直接换算吗？</summary>

保留通用规则并请求巴西站价格表和活动版本。站点自己的审批金额无法从美国券额推出。

[查看处理流程](sheen-style.md#站点知识库)

</details>

## AdOps

<details>
<summary>5. “下单送礼包”被改写成“电饭煲海报”，赠品信息怎么保留？</summary>

保留原文独立检索，扩展词走权重 0.5 的查询路径。当前参数下，改写独有的第一名分数低于原句第五名。

[查看处理流程](adops.md#两层排名融合)

</details>

<details>
<summary>6. Verifier 通过了，条款仍可能选错吗？</summary>

会。050 的引用来自候选，引用文字也真实，但选了 ART-15，标注是 ART-17。出处和适用性是两项检查。

[查看处理流程](adops.md#评测结果)

</details>

<details>
<summary>7. 30 条明确违规只拒绝了 28 条，另两条被放行了吗？</summary>

031 和 044 缺少证据，系统弃权并交给人工。明确违规召回是 28/30，应拒绝却判通过的样本是 0/30。

[查看处理流程](adops.md#评测结果)

</details>

<details>
<summary>8. 同编号写请求仍在处理，这时再发一次会怎样？</summary>

内容相同且原租约有效时返回 503，稍后可以重放已完成的结果。同编号更换请求体则返回 422。

[查看处理流程](adops.md#请求防重)

</details>
