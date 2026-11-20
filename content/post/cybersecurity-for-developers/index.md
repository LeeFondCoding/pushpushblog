---
title: "网络安全入门：从一次订单请求看懂安全边界"
date: 2026-11-18T09:57:30+08:00
draft: false
description: "沿着一个虚构商城的登录、查订单与提交备注，理解 HTTPS、对象授权和参数绑定各自保护什么、又止于哪里。"
slug: cybersecurity-for-developers
categories:
  - 技术笔记
tags:
  - 网络安全
  - Web开发
  - 安全边界
image: "imgs/cover-gpt-e.png"
---

用户 7 登录商城，打开订单 101，填了一句“门口自取”。页面显示正常，数据库也保存成功。到这里，功能测试可以通过；安全检查才刚有了一个起点。

用户 7 的权限是否只覆盖自己的订单？备注里即使带有引号，数据库是否仍执行原定的查询？这些问题发生在应用内部，通信加密和登录成功还不能给出答案。

下面的商城、用户和订单均为**教学构造**。用这条很短的业务路径，已经能区分 Web 开发中几项容易混淆的保证：通信对端是否正确，请求以谁的身份出现，这个身份能访问什么，以及输入会被当作数据还是指令。

![同一商城请求要分别确认通信对端、当前身份对订单的权限，以及输入能否改变执行语法](imgs/04-framework-request-map.png)

图底部按登录、查看、保存排列，是为了跟踪业务，不是给三项防护分工：查看订单仍需保护通信，保存备注仍需检查权限。每到一个处理位置，都要重新看清哪些保证已经成立、哪些还没有。不能直接沿用输入一侧的保证，必须验证或限制其能力的位置，就是**信任边界**。

主机、供应链和可用性也属于网络安全。这篇先收窄到一次 Web 请求，重点解释防护为什么生效，以及它在哪里停下。

## 一、密码发出之前，先确认连接到了谁

登录请求提交到 `https://shop.example/login`。HTTPS 用 TLS（传输层安全协议）保护 HTTP 通信，使网络路径上的旁观者难以读取或篡改内容，并让客户端验证服务端身份。只有加密还不够：如果对端认错了，密码仍会完整地送到错误的人手里。

以 TLS 1.3 的一次常规证书认证完整握手为例。**握手**是建立保护前双方交换信息、验证身份并协商密钥的过程。服务器先出示证书，把 `shop.example` 这样的服务标识与公钥联系起来；公钥可公开，配对的私钥由服务端保管。

浏览器不能照单全收。它从预先信任的证书颁发机构（CA）出发，沿逐级签发关系验证证书来源，这就是信任链检查；还要检查有效期，以及证书里的服务标识是否匹配原本要访问的 `shop.example`。这些检查分别见 [RFC 5280 的证书模型](https://www.rfc-editor.org/rfc/rfc5280.html#section-3)与 [RFC 9525 的服务身份验证](https://www.rfc-editor.org/rfc/rfc9525.html#section-6)。

不过，证书本身是公开的。要把证书里的身份与眼前这个通信对端联系起来，还差一次证明。

![浏览器先检查证书的可信签发关系和目标域名，再用公钥验证服务端以私钥生成的本次握手签名](imgs/05-framework-tls-identity.png)

这里有两种签名，不能混为一谈。签发方的签名用于验证证书来源；服务端则用自己的私钥对本次握手信息签名，由浏览器用已经验证的证书公钥检查。后一项是 TLS 1.3 的 [CertificateVerify](https://www.rfc-editor.org/rfc/rfc8446.html#section-4.4.3)。复制有效证书却没有对应私钥，不能仅凭副本生成这次握手所需的有效签名。

双方还通过临时密钥交换得到共享秘密，结合本次交换的信息派生密钥，并验证握手结束消息，确认密钥与握手内容一致。随后，HTTP 内容被装进 TLS **记录**，也就是组织传输内容的数据单元。记录使用认证加密，同时保护机密性与完整性；接收方无法通过完整性校验，就会终止连接，不再继续处理被改过的内容。机制可查 [TLS 1.3 的握手认证、密钥计划和记录保护](https://www.rfc-editor.org/rfc/rfc8446.html#section-4.4)。

这里没有展开密码学推导，也没有覆盖恢复连接等其他握手路径。开发时应使用维护中的 TLS 实现与托管配置，保留证书验证。“关闭校验才能连上”意味着连接虽然可能加密，对端身份的保证却被拿掉了。

### 地址栏看不到入口后面的连接

商城前面常有入口代理：浏览器先连代理，代理解密 HTTP，再按路径转给应用。第一条 TLS 连接到此结束，之后的流量需要单独安排保护。

![浏览器到入口代理使用TLS，入口解密后若通过HTTP连接应用，该段是明文；也可以另建TLS连接](imgs/01-framework-tls-termination.png)

代理到应用若走 HTTP，这段就是明文；若另建 TLS，那是第二条受保护的连接，还需配置后端身份验证。浏览器直接验证的是自己连接的 TLS 对端，无法从地址栏推断后面所有跳的状态。[RFC 9421 的引言](https://www.rfc-editor.org/rfc/rfc9421.html#section-1)用 TLS 终止网关说明了这一边界；[NGINX 上游 TLS 文档](https://docs.nginx.com/nginx/admin-guide/security-controls/securing-http-traffic-upstream/)则给出了第二段连接的配置方式。

简单部署可以让应用直接终止 TLS，少维护一段转发关系；需要统一证书、负载均衡或入口防护时，代理终止更方便，代价是逐段配置、续期和检查。“在内网”不能代替这项判断。

即使每一段都配好了，代理和应用依然能读到请求。密码若被完整写进日志，泄露就在解密之后；数据库里的密码也不会因为开启 HTTPS 就自动加密。有效证书支持服务身份验证，不能证明经营者可信，更不负责判断订单属于谁。部署时可按 [OWASP TLS 指南](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html)沿数据路径检查。

## 二、登录成功以后，订单仍要逐张检查

密码到达应用后，商城用现成框架核验登录凭据。成功后，服务端创建一个难以猜测的随机会话标识，通过 Cookie 发给浏览器，同时保存“这个会话对应用户 7、何时过期”等状态。后续请求带回标识，就能延续这次登录，不必每次重新输入密码。这套机制称为**会话**。

这里选择“不透明会话标识＋服务端状态”的模型。浏览器持有索引，身份含义留在服务端；自行添加 `userId=7` 没有同样的效力。这个分工的直接结果是：即使 Cookie 里的字符串没变，服务端也能撤销它。[OWASP 会话管理指南](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html#session-id-content-or-value)解释了标识与服务端状态的关系。

![相同的会话索引在服务端状态有效时映射到用户7，服务端注销后则因状态失效而拒绝认证](imgs/06-comparison-session-state.png)

`R7` 是便于读图的示意值，真实标识必须难以猜测。收到请求时，服务端要检查会话是否存在、是否过期或已被撤销，才能还原可信身份。注销因此必须使服务端状态失效：只清浏览器 Cookie，别人复制走的那份仍可能有效。过期和登录后更新标识等路径也要处理，见 [OWASP 的会话生命周期建议](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html#session-expiration)。

会话标识一旦被盗，服务端通常难以仅凭它区分持有人。Cookie 的 `Secure` 限制经安全连接发送，`HttpOnly` 限制脚本读取，`SameSite` 限制部分跨站携带场景。它们减少泄露或滥用机会，服务端仍要检查会话本身是否有效。

### 用户 7 可以登录，但不能因此读取订单 102

浏览器打开订单时发出：

```http
GET /api/orders/101 HTTP/1.1
Host: shop.example
Cookie: sid=<随机会话标识>
```

会话验证完成，服务端知道请求携带用户 7 的有效凭据。这是**认证**：确认请求以谁的身份出现。订单能否返回，还取决于**授权**：这个身份是否可以对这份资源执行这项操作。

如果代码只检查“已登录”，却没有约束订单与当前用户的关系，用户 8 的订单就可能出现在用户 7 的查询结果中。这叫对象越权。此时 TLS 和登录都可以工作正常，缺的是具体对象上的权限判断。

![服务端先验证会话得到用户7，再判断订单102是否属于该用户；归属不符就拒绝，无效会话提前拒绝](imgs/02-flowchart-session-authorization.png)

实现有两条合理路径：先取订单再检查归属，确保检查前不返回敏感字段；或直接从“当前用户可访问的订单”集合里取数。后一种把取数与权限条件放在一起，可以减少调用方漏检的机会，[OWASP 对象引用防护指南](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)也推荐这样做。

本例只有买家，归属比较足以表达规则。加入客服后，规则可能变成“只能查看指定工单关联的订单”，需要一起考虑主体、资源、动作和业务关系。集中规则有助于复用，但一个笼统的 `isAdmin` 开关未必能表达这些限制。

隐藏按钮不会阻止直接请求，随机订单号也只增加猜测难度。读、改、下载附件和导出都要在服务端逐次检查具体资源，不能从“这个人刚才查过一张订单”推导出下一次也有权限。[OWASP 授权指南](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html#validate-the-permissions-on-every-request)要求默认拒绝并逐请求检查。

## 三、已经限制了归属，SQL 为什么还会返回别人

让用户按备注搜索自己的订单，查询里需要同时包含归属条件与备注匹配条件。但这份约束要生效，还依赖一个前提：请求里的备注只能作为数据值，不能成为查询语法的一部分。

把请求文本直接拼进 SQL，会让程序固定的规则与外部输入一起接受语法解析。输入一旦能够改变语法，数据库执行的查询就可能偏离程序原本写下的归属规则。这就是这里的 SQL 注入风险：授权条件写在代码里，还不等于它一定按原意执行。

### 让值留在值的位置

参数化查询通过数据库接口分开提交 SQL 结构与数据值。`current_user.id` 来自已验证的服务端会话，`keyword` 是请求提供的备注搜索文本：

```python
rows = db.execute(
    "SELECT id, user_id, note FROM orders "
    "WHERE user_id = ? AND note = ?",
    (current_user.id, keyword),
).fetchall()
```

SQLite 将 SQL 准备为语句对象，再向参数位置绑定值。此时 `keyword` 中的引号等字符，只参与“备注是否等于这段文本”的比较，不能新增 SQL 条件。依据见 [SQLite 的准备语句值绑定接口](https://www.sqlite.org/c3ref/bind_blob.html)和 [Python sqlite3 占位符文档](https://docs.python.org/3/library/sqlite3.html#how-to-use-placeholders-to-bind-values-in-sql-queries)。

这段代码用于说明查询的分工，没有搭建真实商城，也不代表已经验证生产性能或完整安全性。只过滤引号既容易损伤正常文本，也可能漏掉其他语法路径；输入来自登录用户或数据库，同样不能成为直接拼接的理由。

参数绑定到这里已经完成了任务，却没有替程序决定哪些订单可以返回。如果查询缺少与可信身份关联的授权条件，即使每个值都独立绑定，数据库仍可能返回当前用户无权访问的数据。前面的对象越权又回来了。

![归属检查与参数绑定构成两个独立维度：只做一项仍会留下对象越权或SQL注入风险](imgs/03-comparison-two-controls.png)

一条查询里，这两项控制必须同时成立：授权限制可访问的数据，参数绑定限制输入改写语法的能力。右下角只是这段查询处理了这两类风险，不包含会话被盗、字段暴露、数据库权限或其他业务规则。

保存备注沿用同样的分工：

```python
# current_user 来自已验证的服务端会话。
cursor = db.execute(
    "UPDATE orders SET note = ? "
    "WHERE id = ? AND user_id = ?",
    (note, order_id, current_user.id),
)
# 未匹配到允许修改的订单时，返回失败。
```

把归属条件放进更新语句，让“允许改哪行”与修改一起执行，避免权限检查与实际修改脱节。这条语句并未设计复杂的退款状态、额度或并发规则，不能从一个条件推出那些保证。

占位符也有明确的位置限制：`?` 表示数据值，不能任意替代表名、列名或 `ASC` / `DESC`。让用户选择排序时，可以把 `newest`、`oldest` 映射到程序固定的排序片段，拒绝其他值；若又把原始排序字符串接回 SQL，前面的保护就管不到那段拼接。ORM（对象关系映射工具）的绑定接口同样如此，其中的原始 SQL 和动态拼接仍要检查。[OWASP SQL 注入防护指南](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html#primary-defenses)区分了参数值与语法结构。

## 四、备注离开数据库以后

备注已通过绑定保存，也检查了订单归属。接下来把它显示到页面，仍有新的解释环节：数据库把它当成文本，不代表浏览器也会如此。

### XSS：解释内容的是用户浏览器

XSS（跨站脚本攻击）可能出现在这里：页面未经安全处理，把含攻击内容的备注作为 HTML 插入，脚本便可能在用户浏览器的商城页面中执行。

![含攻击内容的备注被当作HTML插入后，脚本在用户浏览器的商城页面中执行](imgs/08-flowchart-xss-browser.png)

脚本借用的是商城页面的权限。普通备注应使用框架自动转义，或向普通文本容器设置 `textContent`；确需富文本时，才引入维护中的 HTML 清理器。处理还必须对应输出位置：HTML、属性、URL 和脚本各有规则，不能把一种转义到处套用。参数绑定没有控制浏览器的解释方式，`HttpOnly` 也不能阻止已执行脚本代用户操作页面。具体规则见 [OWASP XSS 防护指南](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)。

### CSRF：会话有效，请求却未必出自用户意愿

另一个情形不要求攻击者读到 Cookie。用户仍登录着商城，却打开了外站页面；这个页面诱导浏览器向商城发送“修改备注”请求。浏览器会不会携带商城 Cookie，要看 Cookie 等规则是否允许。

![攻击者控制的外站页面诱发用户浏览器向商城发送修改请求，Cookie可能随带，若商城仅验会话就可能误处理](imgs/09-framework-csrf-browser.png)

如果 Cookie 被带上，服务端只验会话就执行，请求便可能借用户身份生效。这是 CSRF（跨站请求伪造）。应启用框架 CSRF 防护，由后端验证与会话绑定的令牌等；状态修改不使用 GET，`SameSite` 作为补充。只改 POST 解决不了来源问题，XSS 还可能绕过 CSRF 防护，因此两者要分别处理。详见 [OWASP CSRF 防护指南](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)。

### SSRF：第二次请求由商城服务器发出

商城再加一个“从链接导入图片”。浏览器只负责提交地址，真正取图的是服务器。输入一旦能任意决定抓取目标，就可能借服务器的网络位置访问非预期服务，这叫 SSRF（服务端请求伪造）。

![用户提交待抓取URL后，由商城服务器发起第二次请求；目标不受限制时，可能到达非预期的内部服务](imgs/10-flowchart-ssrf-server.png)

这里不应直接跳到“攻击者获得内部服务管理员权限”：网络可达与目标服务授权是两件事。若只需少数图片源，固定目标允许列表最容易约束；开放任意公网抓取，则还要处理协议、解析后 IP、实际连接目标、重定向及出口限制，维护成本明显更高。一个 `https://` 前缀只能说明协议，不能证明目标允许访问。可沿 [OWASP SSRF 防护指南](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)检查这些环节。

## 五、拿一条请求检查自己的项目

把正常业务路径变成防御性断言，可以先在测试环境建立已知的受控 fixture：固定的测试用户、明确归属的订单，以及分别处于有效、过期和撤销状态的会话。fixture 是测试预先准备的数据与状态，预期权限由测试定义，不依赖猜测真实用户或订单。下面列的是断言设计，本文没有搭建真实商城实测这些路径。

| 受控 fixture | 应当成立的防御性断言 |
| --- | --- |
| 有效会话与本人订单 | 仅返回业务允许的字段；允许的备注修改能正确保存。 |
| 已过期或已撤销会话 | 认证失败，受保护数据不可读，修改不产生效果；不能仅凭页面跳转或清除浏览器 Cookie 判断服务端失效。 |
| 有效会话与无权访问的测试订单 | 读取、修改、附件下载和导出遵守各自的授权规则；拒绝后不泄露敏感字段，也不产生修改。 |
| 批量操作包含归属不同的测试订单 | 每个对象都受权限约束；整批拒绝或仅处理有权部分，应符合事先确定的业务契约。 |

这些断言要落到实际检查点：查询值是否独立绑定，排序是否来自固定映射？备注从数据库回到页面，是否仍按文本处理？状态修改如何验证请求，外部抓取又在哪里限制目标？身份和归属的断言通过后，后续解释环节仍要分别检查。

再把浏览器、入口和应用之间的连接段画出来，标清 TLS 终止点、可信身份来源与解密后的日志位置。这样检查时，每项防护都有对应的处理环节和失败条件；“用了 HTTPS”“已经登录”“通过 ORM”就不再是检查的终点。

后续可用 [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)补齐验证项。起点仍是手边这条请求：每到一个处理环节，系统依据什么确认身份、约束权限，并让输入留在数据的位置。

<style>
.main-inner article img.vh-article-img[src^="/p/cybersecurity-for-developers/imgs/"]:not([src$="/cover.png"]) {
  width: min(100%, 48rem);
  height: auto;
  max-height: none;
}
.main-inner article img.vh-article-img[src="/p/cybersecurity-for-developers/imgs/05-framework-tls-identity.png"],
.main-inner article img.vh-article-img[src="/p/cybersecurity-for-developers/imgs/02-flowchart-session-authorization.png"] {
  width: min(100%, 28.8rem);
}
</style>
