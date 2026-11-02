---
keywords: 实施、at.js非javascript、adbox、重定向器、mbox
description: 了解如何在非JavaScript环境中实施[!DNL Adobe Target]，例如使用AdBox或重定向器。
title: 如何为电子邮件实施[!DNL Target]？
feature: Implement Email
exl-id: dda00b75-5d58-4405-ae58-75e7883a30ed
TQID: https://experienceleague.adobe.com/NeITIa97pW-yiB6EB-ajqRuBgp9mx-uzdwlREdgotj8
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
subfeature_v2:
  - id: c94a34eb-b51c-4dd1-a6a4-46b0d84ccccd
    internal-label: Implement email
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e9001ce2-5245-4a8e-8601-dd958009072f
    internal-label: Web experience
source-git-commit: 07d73101a14b986fa9b016350c1ddeac0df4fdc2
workflow-type: tm+mt
source-wordcount: '443'
ht-degree: 62%
---
# 电子邮件：实施[!DNL Target]

有关在非JavaScript方案（如使用AdBox或重定向器）中实现[!DNL Target]的信息。

您可以跟踪对广告和其他站外内容的访问次数。 您还能识别您站内和站外的同一用户，并根据其全部的网络活动情况展示符合其特点的体验。 AdBox通过使用单个URL来进行测试，而无需使用JavaScript或at.js。

AdBox对于没有at.js的网站（例如联属网站）非常有用。 如果您的活动需要动态创意（例如，您需要在广告中显示已从购物车中放弃的产品），那么您将不能使用 AdBox。

AdBox 广告和重定向器可用于任何类型的活动。 下表比较了 Adbox 和重定向器，同时还介绍了二者分别在何时使用：

| | 用途 | 何时使用 | URL 结构 | 选件类型 | 选件内容 |
|--- |--- |--- |--- |--- |--- |
| AdBox | 向广告返回不同的图像 | 改变广告的内容 | `clientcode&#x200B;.tt.&#x200B;omtrdc&#x200B;.net/&#x200B;m2&#x200B;/&#x200B;clientcode/ubox/&#x200B;image?` | 重定向选件 | 图像 URL |
| 重定向器 | 将访客重新导向另一个网页 | 改变广告的登陆页 | `clientcode&#x200B;.tt.omtrdc.net/&#x200B;m2/clientcode&#x200B;/ubox/page?` | 重定向选件 | 页面 URL |

## 安全最佳实践

请注意，使用重定向器，您可能会面临开放重定向漏洞的风险。 为避免第三方未经授权即使用重定向程序链接，我们建议您使用“授权的主机”来允许列表默认的重定向URL域。 [!DNL Target]使用主机允许列表您要允许重定向的域。 有关详细信息，请参阅[创建允许列表，指定有权将mbox调用发送到&#x200B;*主机*&#x200B;中的 [!DNL Target]](https://experienceleague.adobe.com/docs/target/using/administer/hosts.html?lang=zh-Hans#allowlist)的主机。

## 限制

* 标准 mbox 不存在客户端超时。 如果[!DNL Target]完全关闭，则广告访客将不会看到内容，甚至不会看到默认内容。
* 使用第三方 Cookie 来跟踪访问次数。 如果 PCID 不相同，则默认情况下会将访客的第三方配置文件与任何现有的第一方配置文件合并到一起。
* 要在 AdBox 自身中使用第一方 Cookie，您需要在 URL 中传递 mBox 会话。 请咨询您的客服专员以实现此操作。
* 要使用第一方 Cookie 来跟踪广告点击次数，需在 URL 中传递 mbox 会话。 请咨询您的客服专员以实现此操作。
* 您必须在 URL 中传递 Mbox 会话才能在同一页面上使用多个 AdBox。 请咨询您的客服专员以实现此操作。 同一个页面上可能会具有一个 AdBox 和一个重定向器链接（因为重定向器实际上位于另一个页面上）。
