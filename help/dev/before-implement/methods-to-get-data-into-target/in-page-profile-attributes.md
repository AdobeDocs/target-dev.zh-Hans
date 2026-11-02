---
keywords: 实施，实施，设置，设置，页面参数
description: 使用页面内配置文件属性将数据导入[!DNL Target]。
title: 如何使用页面内配置文件属性将数据导入[!DNL Target]？
feature: Implementation
exl-id: c19fd746-21a2-4eb5-8c2a-c24806e09324
TQID: https://experienceleague.adobe.com/jXWNNl7HfrR03tEoMz7KApX3onc1Zc44IAuXy4QF2tU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 07d73101a14b986fa9b016350c1ddeac0df4fdc2
workflow-type: tm+mt
source-wordcount: '313'
ht-degree: 40%
---
# 页面内轮廓属性

[!DNL Adobe Target]中的页面内配置文件属性（也称为“in-mbox”配置文件属性）是直接通过页面代码传递的名称/值对，这些名称/值对存储在访客的配置文件中以供将来使用。

页面内配置文件属性允许将特定于用户的数据存储在 Target 的配置文件中，供以后进行定位和分段。

## 格式

页面内配置文件属性通过服务器调用作为前缀为“profile”的字符串名称/值对传递到[!DNL Target]中。 带有前缀“profile.”。

属性名称和值是可自定义的（但存在一些用于特定用途的“保留名称”）。

以下是有关页面内配置文件属性的一些示例：

* `profile.membershipLevel=silver`
* `profile.visitCount=3`

## 示例用例

* **登录信息**：根据用户的登录信息，将非PII（个人身份信息）数据共享到[!DNL Target]。 此数据可以是成员资格状态、订单历史记录等。
* **存储信息**：跟踪哪个商店是该用户最喜欢的位置。
* **以前的互动**：跟踪用户以前在该网站上的操作，以便为其将来的个性化提供参考依据。

## 方法的优势

数据将实时发送到[!DNL Target]，并可用于数据传入的同一服务器调用。

## 注意事项

需要更新页面代码（直接或通过标记管理系统）。

属性和值在服务器调用中可见，因此访客可以查看这些值。 如果共享信息（如信用范围或其他潜在的私人信息），此方法可能不是最佳方法。

## 代码示例

targetPageParamsAll（将属性附加到页面上的所有 mbox 调用）：

`function targetPageParamsAll() { return "profile.param1=value1&profile.param2=value2&profile.p3=hello%20world"; }`

targetPageParams（将属性附加到页面上的全局 mbox）：

`function targetPageParams() { return profile.param1=value1&profile.param2=value2&profile.p3=hello%20world"; }`

mboxCreate 代码中的属性：

`<div class="mboxDefault"> default content to replace by offer </div> <script> mboxCreate('mboxName','profile.param1=value1','profile.param2=value2'); </script>`

## 相关信息的链接

[配置文件属性](https://experienceleague.adobe.com/docs/target/using/audiences/visitor-profiles/profile-parameters.html?lang=zh-Hans)

[访客轮廓](https://experienceleague.adobe.com/docs/target/using/audiences/create-audiences/categories-audiences/visitor-profile.html?lang=zh-Hans)
