## 家庭联票客服的资料
JSON 文件为 UTF-8。每张表有 `id`，该编号在所属集合中唯一。空字符串表示没有值或不适用。零是明确观测值。除另有说明，数字时间以资料所用当地营业日的零点起算，单位为分钟。带发生与接收时间的记录保留两者，单独给出一项的记录无需再推定另一项。时间窗口含起点、不含到期点，日期另有日期规则。

### `parties.json`
合作渠道确认的身份，authority 和 subject 一起确定渠道主体。
字段为 `id`、`kind`、`authority`、`subject`。

### `lines.json`
各承办方已确认的票行和实收分摊总额，金额单位分。
字段为 `id`、`order`、`product`、`revision`、`net_cents`、`state`。

### `payments.json`
支付方返回的原支付工具引用，只在本方内有意义。
字段为 `id`、`payer`、`instrument`、`total_cents`。
所用外部记录引用为 `payer` 对应 `parties.id`。

### `shares.json`
签约实收份额。行号和修订关联支付，不从折后订单总额推断。
字段为 `id`、`payment`、`line`、`revision`、`cents`。
所用外部记录引用为 `payment` 对应 `payments.id`、`line` 对应 `lines.id`。

### `coordinators.json`
只授予办理行程权，不是原支付人身份。
字段为 `id`、`order`、`actor`、`from_time`、`until_time`。
所用外部记录引用为 `actor` 对应 `parties.id`。

### `claims.json`
支付身份方收到的退款确认依据，尚未表示执行。
字段为 `id`、`payment`、`shares`、`actor`、`at`。
所用外部记录引用为 `payment` 对应 `payments.id`、`actor` 对应 `parties.id`。

### `facts.json`
各渠道的原始账务或票务事实。refunded 与 dispute_reversed 金额均是此次实际金额。
字段为 `id`、`origin`、`target`、`kind`、`happened`、`arrived`、`cents`。

### `channel_ledger.json`
实际资金事实以支付号、票行份额和渠道案件号关联。渠道为 refund 或 dispute。accepted 说明资金仍可能出账，reversed 或 settled 为明确已出账。
字段为 `id`、`payment`、`share`、`case_id`、`channel`、`stage`、`cents`、`happened`、`arrived`。
所用外部记录引用为 `payment` 对应 `payments.id`、`share` 对应 `shares.id`。

### 金额资料
本地支付渠道、票务渠道可以分别提供已验证的回应。已确认的分摊金额按份额行记录，无须推导折扣公式。实际退款、争议冲回和票务取消是三类独立的外部事实。
