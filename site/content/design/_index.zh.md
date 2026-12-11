---
title: 设计
linkTitle: 设计
weight: 20
description: >-
  架构决策记录（ADR）：关键取舍、边界与被否决方案。
---

架构决策记录（Architecture Decision Record）记录"为什么这样做"，与代码同等重要。

{{< cards >}}
{{< card link="/design/adr-001/" title="ADR-001">}}INV/R 规则在服务层强制执行，违反统一 SYS1009。{{< /card >}}
{{< card link="/design/adr-002/" title="ADR-002">}}引用同时写本地与中心表；参数派生禁止静默覆写。{{< /card >}}
{{< card link="/design/adr-003/" title="ADR-003">}}不可逆操作必须有人负责，R-10 无豁免。{{< /card >}}
{{< /cards >}}
