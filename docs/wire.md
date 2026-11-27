# 数据契约

价格为分，数量为股。连续交易偏离referencePrice超过10%触发中断；被阻断潜在成交保持未成交。首次竞价价格带为20%，边界成交或无可行价格延长一次60秒，至多2次，每次带宽增加10个百分点，随后无成交即结束本轮。竞价目标依次是最大可成交量、最小未匹配量、最接近referencePrice、更低价格。在同价可行配对之间按订单进入序号字典序选择；不可把同控制人订单互配，成交须满足参与单的最小成交数量。无可行配对不得变相执行小于最小量的碎单。不可撤阶段仍允许新单，但不能改旧单。信用不足订单保持等待资格，不移走其原优先序；资金变化只从实际生效事件起影响决定。买单按当前可执行最差价格占额度，卖单需已交收证券；清算接受后的净额同币种同T+2日允许相抵，客户归属不相抵。

session.json 的 entities 为初始登记资料，events 为按 sequence 送达的事实或用户请求。observedAt 是导入观察时间；业务生效时点取载荷中的 date、at、effective、block 等字段，不因数组位置改变这些时点。type 标识记录类别，payload 保留原始业务字段；请求不是已经发生的结果。例中回报用可读 instruction、request、trade、group 等关联键；实际执行可为请求生成稳定身份并在查询中返回映射。

金额和数量采用十进制整数字符串；业务协议明确的小数率、价格和风险值使用十进制字符串，不使用二进制浮点隐式改写输入。Bps为万分比，时间为UTC；未提供业务日期的报价在观察日生效。status中的pending或未知不等于失败，显式的done/paid/settled/accepted依其事件种类解释。

事件种类与载荷字段：
- phase：bandBps, closeAt, phase。
- order：account, id, minQuantity, price, quantity, security, side。
- cancel：order。
- credit_update：credit, member。
- clock：at。
- clearing_report：status, tradeRef。
- settlement_report：member, security, status, units。

这些输入可复制并修改为新的独立会话；它们没有预存成交分配、决策结果或业务账目。

alternative.json 是独立会话，改变了一项实际输入事实；不要把两个会话合并成同一业务事件流。
