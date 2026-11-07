---
keywords: 单页应用程序实施，实施单页应用程序， spa， at.js 2.x， at.js，单页应用程序，单页应用程序， spa， SPA，单页应用程序实施
description: 了解如何使用[!DNL Adobe Target] at.js 2.x为单页应用程序(SPA)实施[!DNL Target]。
title: 我可以为单页应用程序(SPA)实施[!DNL Target]吗？
feature: Implement Server-side
exl-id: d59d7683-0a63-47a9-bbb5-0fe4a5bb7766
TQID: 'https://experienceleague.adobe.com/zFYKCYv740tA3UXvJfJx-eiNst-r0xYlj3RP-LbCcOo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: a8a69496-b9ae-554a-b68e-e92a87809fc5
    internal-label: Implement Server-side
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 5d119ccf18b09b3ba864a69642458597f65c754f
workflow-type: tm+mt
source-wordcount: '2854'
ht-degree: 53%
---
# 单页应用程序实施

传统网站使用的是“页面到页面”导航模型，也称为多页应用程序，其中网站设计与 URL 紧密耦合，并且从一个网页转换到另一个网页时，需要页面加载。 而现代 Web 应用程序（例如单页应用程序 (SPA)）采用的模型可以提高使用浏览器 UI 渲染的速度，这种渲染通常与页面重新加载无关。 这些体验通常通过客户交互触发，例如滚动、点击和光标移动。 随着现代 Web 范例的不断发展，传统的通用事件（例如页面加载）与部署个性化和实验不再具有相关性。

![传统页面生命周期与 SPA 生命周期](assets/trad-vs-spa.png)

at.js 2.x 提供了丰富的功能，使您的企业能够在下一代客户端技术上实现个性化。 此版本着重改进了 at.js，以便与 SPA 进行和谐的交互。

以下是使用 at.js 2.x 的一些好处，这些好处在以前的版本中未提供：

* 能够在页面加载时缓存所有产品建议，将多次服务器调用减少至一次服务器调用。
* 由于产品建议是通过缓存立即显示的，不存在传统服务器调用引入的时间延迟，因此极大地提升了最终用户在您网站上的体验。
* 通过简单的单行代码和一次性开发人员设置，您的营销人员能够通过 VEC 在 SPA 上创建和运行 A/B 和体验定位 (XT) 活动。

## [!DNL Adobe Target]查看次数和单页应用程序

SPA [!DNL Adobe Target] VEC利用了称为“视图”的新概念：视觉元素的逻辑组，这些元素共同构成了SPA体验。 因此，SPA 可以被认为是通过基于用户交互的视图（而不是 URL）进行的转换。 “视图”通常可显示整个站点或某个站点中分组的可视化元素。

为进一步说明视图的概念，让我们浏览一下这个在React中实施的假定的在线电子商务网站，并探索一些视图示例。 单击下面的链接可在新浏览器选项卡中打开此站点。

**链接：[主站点](https://target.enablementadobe.com/react/demo/#/)**

![home 站点](assets/home.png)

导航到主页时，我们可以立即看到展示复活节促销活动的主页横幅，以及网站上销售的最新产品。 在这种情况下，可以将“视图”定义为整个 home 站点。 请注意，这很容易做到，我们将在下面的“实现[!DNL Adobe Target]视图”部分中对此进行详细介绍。

**链接：[产品站点](https://target.enablementadobe.com/react/demo/#/products)**

![产品站点](assets/product-site.png)

当我们对企业销售的产品产生浓厚的兴趣时，我们将决定单击“Products”（产品）链接。 与主页网站类似，可将整个产品站点定义为一个“视图”。 我们可以将此视图命名为“products”（产品），就像 `https://target.enablementadobe.com/react/demo/#/products)` 中的路径名称一样。

![产品网站 2](assets/product-site-2.png)

在本节的开始位置，我们将“视图”定义为整个站点，甚至是站点上的一组可视化元素。 如上所示，可以将站点上显示的四个产品划归一组并将它们视为一个视图。 如果想要命名此视图，则可以将其命名为“products”（产品）。

![产品网站 3](assets/product-site-3.png)

我们决定单击“Load More”（了解更多）按钮，以浏览站点上的更多产品。 在这种情况下，网站 URL 不会发生更改。 但是，这里的视图只能呈现上面显示的第二行产品。 此视图名称可称为“PRODUCTS-PAGE-2”。

**链接： [结帐](https://target.enablementadobe.com/react/demo/#/checkout)**

![结帐页面](assets/checkout.png)

因为喜欢网站上显示的一些产品，因此我们决定购买几个产品。 现在，在结帐站点上，我们可以选择正常递送或快递。 由于视图可以是网站上的任意一组可视化元素，因此我们可以将其命名为“View Delivery Preferences”（查看递送首选项）。

此外，视图的概念可以进一步扩展。 如果营销人员想要根据所选择的递送首选项来对网站上的内容进行个性化，则可以为每个递送首选项创建一个视图。 在这种情况下，当我们选择“Normal Delivery”（普通递送）时，可以将视图命名为“Normal Delivery”（普通递送）。 如果选择了“Express Delivery”（快递），则可以将视图命名为“Express Delivery”（快递）。

现在，营销人员可能想要运行 A/B 测试，以查看与将两个交付选项的按钮颜色保持为蓝色相比，在选择“Express Delivery”（快递）后将按钮颜色从蓝色更改为红色是否可以提高转化率。

## 实施[!DNL Adobe Target]视图

既然我们介绍了[!DNL Adobe Target]查看的内容，我们可以在[!DNL Target]中利用此概念，使营销人员能够通过VEC在SPA上运行A/B和XT测试。 这将需要一次性开发人员设置。 下面我们将完成这些步骤以进行此设置。

1. 安装at.js 2.*x*。

   首先，我们需要安装at.js 2.*x*。 开发此版本的at.js时考虑了SPA。 at.js的早期版本不支持[!DNL Adobe Target]视图和适用于SPA的VEC。

   通过位于&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 实现]**&#x200B;中的[!DNL Adobe Target] UI下载at.js 2.*x*。 at.js 2.*x*&#x200B;也可以通过[!DNL Adobe Experience Platform]中的标记进行部署。

1. 在您的网站上实施at.js 2.*x*&#x200B;函数`[triggerView()](/help/dev/implement/client-side/atjs/atjs-functions/adobe-target-triggerview-atjs-2.md)`。

   在定义要运行A/B或XT测试的SPA视图之后，实施at.js 2.*x* `triggerView()`函数，并将视图作为参数传递。 这允许营销人员使用 VEC 来针对所定义的那些视图设计和运行 A/B 和 XT 测试。 如果没有为这些视图定义 `triggerView()` 函数，则 VEC 将不会检测到视图，因此营销人员将无法使用 VEC 来设计和运行 A/B 和 XT 测试。

   >[!NOTE]
   >
   >要获得at.js中的视图支持，[viewsEnabled](/help/dev/implement/client-side/atjs/atjs-functions/targetglobalsettings.md#viewsenbabled)必须设置为true，否则将禁用所有视图功能。

   **`adobe.target.triggerView(viewName, options)`**

   | 参数 | 类型 | 必需？ | 验证 | 描述 |
   | --- | --- | --- | --- | --- |
   | viewName | 字符串 | 是 | &#x200B;1. 无尾随空格。<br />2。 不能为空。<br />3。 所有页面的视图名称都应是唯一的。<br />4。 **警告**：视图名称不应以 `/` 开头或结尾。 这是因为客户通常会从 URL 路径中提取视图名称。 对于我们，“home”和“`/home`”是不同的。<br />5。 **警告**：不应使用 `{page: true}` 选项连续多次触发同一视图。 | 将任何名称作为要显示视图的字符串类型传递。 此视图名称显示在VEC的&#x200B;**[!UICONTROL 修改]**&#x200B;面板中，供营销人员创建操作并运行其A/B和XT活动。 |
   | options | 对象 | 否 |  |  |
   | options > page | 布尔值 | 否 |  | **TRUE**：page 的默认值为 true。 当`page=true`时，将向Edge服务器发送增加展示次数计数的通知。<br />**FALSE**：当`page=false`时，将不会发送增加展示次数计数的通知。 当您只想在具有产品建议的页面上重新渲染组件时，才应该使用此选项。 |

   现在，我们来查看一些关于如何在React中为假定的电子商务SPA调用`triggerView()`函数的示例用例：

   **链接：[主站点](https://target.enablementadobe.com/react/demo/#/)**

   ![home-react-1](assets/react1.png)

   作为营销人员，如果我们想要在整个主页网站上运行 A/B 测试，那么可能需要将视图命名为“home”。

```
 function targetView() {
   var viewName = window.location.hash; // or use window.location.pathName if router works on path and not hash

   viewName = viewName || 'home'; // view name cannot be empty

   // Sanitize viewName to get rid of any trailing symbols derived from URL
   if (viewName.startsWith('#') || viewName.startsWith('/')) {
     viewName = viewName.substr(1);
   }

   // Validate if the Target Libraries are available on your website
   if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
     adobe.target.triggerView(viewName);
   }
 }

 // react router v4
 const history = syncHistoryWithStore(createBrowserHistory(), store);
 history.listen(targetView);

 // react router v3
 <Router history={hashHistory} onUpdate={targetView} >
```

**链接：[产品站点](https://target.enablementadobe.com/react/demo/#/products)**

现在，让我们来看一个比较复杂的示例。 假设我们是营销人员，想要在用户单击“Load More”（加载更多）按钮后将“Price”（价格）标签颜色更改为红色，以对第二行的产品进行个性化。

![react products](assets/react4.png)

```
 function targetView(viewName) {
   // Validate if the Target Libraries are available on your website
   if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
     adobe.target.triggerView(viewName);
   }
 }

 class Products extends Component {
   render() {
     return (
       <button type="button" onClick={this.handleLoadMoreClicked}>Load more</button>
     );
   }

   handleLoadMoreClicked() {
     var page = this.state.page + 1; // assuming page number is derived from component's state
     this.setState({page: page});
     targetView('PRODUCTS-PAGE-' + page);
   }
 }
```

**链接： [结帐](https://target.enablementadobe.com/react/demo/#/checkout)**

![react checkout](assets/react6.png)

如果营销人员想要根据所选择的递送首选项来对网站上的内容进行个性化，则可以为每个递送首选项创建一个视图。 在这种情况下，当我们选择“Normal Delivery”（普通递送）时，可以将视图命名为“Normal Delivery”（普通递送）。 如果选择了“Express Delivery”（快递），则可以将视图命名为“Express Delivery”（快递）。

现在，营销人员可能想要运行 A/B 测试，以查看与将两个交付选项的按钮颜色保持为蓝色相比，在选择“Express Delivery”（快递）后将按钮颜色从蓝色更改为红色是否可以提高转化率。

```
 function targetView(viewName) {
   // Validate if the Target Libraries are available on your website
   if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
     adobe.target.triggerView(viewName);
   }
 }

 class Checkout extends Component {
   render() {
     return (
       <div onChange={this.onDeliveryPreferenceChanged}>
         <label>
           <input type="radio" id="normal" name="deliveryPreference" value={"Normal Delivery"} defaultChecked={true}/>
           <span> Normal Delivery (7-10 business days)</span>
         </label>

         <label>
           <input type="radio" id="express" name="deliveryPreference" value={"Express Delivery"}/>
           <span> Express Delivery* (2-3 business days)</span>
         </label>
       </div>
     );
   }
   onDeliveryPreferenceChanged(evt) {
     var selectedPreferenceValue = evt.target.value;
     targetView(selectedPreferenceValue);
   }
 }
```

## at.js 2.x 系统图

下图可帮助您了解含有视图的 at.js 2.x 工作流程以及其如何增强 SPA 集成。 要更好地了解 at.js 2.x 中使用的概念，请参阅[单页应用程序实施](/help/dev/implement/client-side/atjs/how-to-deployatjs/target-atjs-single-page-application.md)。

![使用 at.js 2.x 的 Target 流程](../../assets/system-diagram-atjs-20.png)

| 步骤 | 详细信息 |
| --- | --- |
| 1 | 如果用户通过了身份验证，则调用会返回Experience Cloud ID；另一调用会同步客户ID。 |
| 2 | at.js库会同步加载并隐藏文档正文。也可以选择预先隐藏页面上实施的代码段，异步加载<br />at.js。 |
| 3 | 将会发出页面加载请求，其中包括已配置的所有参数（例如，MCID、SDID 和客户 ID）。 |
| 4 | 轮廓脚本在执行后进入轮廓存储区。 存储区向受众库请求符合条件的受众（例如从Adobe Analytics、受众管理等共享的受众）。<br />客户属性会以批量过程发送到配置文件存储区。 |
| 5 | 根据 URL 请求参数和轮廓数据，[!DNL Target] 可决定将哪些活动和体验返回给查看当前页面和未来视图的访客。 |
| 6 | 目标内容会发送回页面，其中可能包含其他个性化的轮廓值。<br />当前页面上的目标内容会在默认内容不发生闪烁的情况下尽快显示。<br />视图中作为 SPA 用户操作结果显示的目标内容会缓存在浏览器中，因此当通过 `triggerView()` 触发视图时，可以立即应用它而无需额外的服务器调用。 |
| 7 | Analytics 数据会发送到数据收集服务器。 |
| 8 | 目标数据通过SDID匹配到[!DNL Analytics]数据，并且已处理到[!DNL Analytics]报表存储中。然后，便可以在[!DNL Analytics]和[!DNL Target]中通过[!DNL Analytics]查看[!DNL Target] (A4T)报表的<br />Analytics数据。 |

现在，无论在 SPA 上的什么位置实施 `triggerView()`，都会从缓存中检索查看次数和操作，并在没有服务器调用的情况下显示给用户。 `triggerView()` 还会向 [!DNL Target] 后端发出通知请求，以增加和记录展示次数计数。

![Target 流程 at.js 2.x triggerView](../../assets/atjs-20-triggerview.png)

| 步骤 | 详细信息 |
| --- | --- |
| 1 | 在 SPA 中调用 `triggerView()` 以渲染视图并应用操作来修改可视化元素。 |
| 2 | 从缓存中读取视图的目标内容。 |
| 3 | 目标内容会在默认内容不发生闪烁的情况下尽快显示。 |
| 4 | 通知请求将发送到 [!DNL Target] 轮廓存储区，以计算活动中的访客和递增量度。 |
| 5 | Analytics 数据会发送到数据收集服务器。 |
| 6 | 目标数据通过SDID与[!DNL Analytics]数据匹配，并且已处理到[!DNL Analytics]报表存储中。 然后，便可以在[!DNL Analytics]和[!DNL Target]中通过A4T报表查看[!DNL Analytics]数据。 |

## 单页应用程序可视化体验编辑器

完成安装 at.js 2.x 并将 `triggerView()` 添加到站点后，便可使用 VEC 来运行 A/B 和 XT 活动。 有关更多信息，请参阅[单页应用程序 (SPA) 可视化体验编辑器](https://experienceleague.adobe.com/docs/target/using/experiences/spa-visual-experience-composer.html?lang=zh-Hans)。

>[!NOTE]
>
>SPA VEC 其实与在常规网页上使用的 VEC 相同，但当您打开实施了 `triggerView()` 的单页应用程序时，还可以使用一些其他功能。

## 使用TriggerView确保A4T与at.js 2.x和SPA一起正常工作

要确保[Analytics for Target](https://experienceleague.adobe.com/docs/target/using/integrate/a4t/a4t.html?lang=zh-Hans) (A4T)与at.js 2.x一起正常工作，请务必在[!DNL Target]请求和[!DNL Analytics]请求中发送相同的SDID。

与 SPA 相关的最佳实践：

* 使用自定义事件来通知应用程序中发生了一些有趣事件
* 在视图开始渲染之前触发自定义事件
* 在视图完成渲染时触发自定义事件

at.js 2.x 添加了一个新的 API [triggerView()](/help/dev/implement/client-side/atjs/atjs-functions/adobe-target-triggerview-atjs-2.md) 函数。 您应该使用 `triggerView()` 来通知 at.js 视图将开始渲染。

要了解如何组合自定义事件、at.js 2.x 和 Analytics，请参阅一个示例。 此示例假设 HTML 页面包含访客 API，其后依次是 at.js 2.x 和 AppMeasurement。

假设存在以下自定义事件：

* `at-view-start` - 当视图开始渲染时
* `at-view-end` - 当视图完成渲染时

要确保结合使用 A4T 与 at.js 2.x，

视图开始处理程序应当如下：

```jsx {line-numbers="true"}
document.addEventListener("at-view-start", function(e) {
  var visitor = Visitor.getInstance("<your Adobe Org ID>");
  
  visitor.resetState();
  adobe.target.triggerView("<view name>");
});
```

视图结束处理程序应当如下：

```jsx {line-numbers="true"}
document.addEventListener("at-view-end", function(e) {
  // s - is the AppMeasurement tracker object
  s.t();
});
```

>[!NOTE]
>
>您必须触发 `at-view-start` 和 `at-view-end` 事件。 这些事件并不是 at.js 自定义事件的一部分。

尽管这些示例使用的是JavaScript代码，但如果您正在使用标签管理器（例如[Adobe Experience Platform](/help/dev/implement/client-side/atjs/how-to-deployatjs/implement-target-using-adobe-launch.md)中的标签），则可以简化所有这些代码。

如果遵循上述步骤，则应该针对 SPA 提供一个强大的 A4T 解决方案。

## 实施最佳实践

at.js 2.x API允许您通过多种方式自定义您的[!DNL Target]实施，但务必要在此过程中遵循正确的操作顺序。

以下信息描述了在浏览器中首次加载单页应用程序时必须遵循的操作的顺序，以及之后发生的任何视图更改。

### 初始页面加载的操作顺序 {#order}

| 步骤 | 操作 | 详细信息 |
| --- | --- | --- |
| 1 | 加载VisitorAPI JS | 此库负责为访客分配ECID。 此ID稍后由网页上的其他Adobe解决方案使用。 |
| 2 | 加载at.js 2.x | at.js 2.x会加载您用于实施[!DNL Target]请求和视图的所有必要API。 |
| 3 | 执行[!DNL Target]请求 | 如果您拥有数据层，我们建议您在执行[!DNL Target]请求之前加载发送至[!DNL Target]所需的关键数据。 这允许您使用`targetPageParams`包含要用于定位的任何数据。<P>当[targetGlobalSettings](/help/dev/implement/client-side/atjs/atjs-functions/targetglobalsettings.md)中的`pageLoadEnabled`和`viewsEnabled`设置为true时，at.js会在步骤2中自动为您请求所有VEC [!DNL Target]选件。<P>请注意，页面加载后，`getOffers`也可用于获取VEC选件。 为此，请确保请求在API调用中包含`execute>pageLoad`和`prefetch>views`。 |
| 4 | 呼叫`triggerView()` | 由于您在步骤3中启动的[!DNL Target]请求可能同时返回页面加载执行和视图的体验，因此请确保在返回[!DNL Target]请求之后调用`triggerView()`，并完成将选件应用到缓存。 每个视图必须只执行此步骤一次。 |
| 5 | 调用[!DNL Analytics]页面查看信标 | 此信标将与步骤3和4关联的SDID发送到[!DNL Analytics]以进行数据拼接。 |
| 6 | 呼叫其他`triggerView({"page": false})` | 这是SPA框架的一个可选步骤，该步骤可能会重新呈现页面上的某些组件，而不会发生视图更改。 在这种情况下，请务必调用此API，以确保在SPA框架重新渲染组件后重新应用[!DNL Target]体验。 您可以根据需要多次执行此步骤，以确保[!DNL Target]体验在SPA视图中持续存在。 |

### SPA视图更改的操作顺序（无全页重新加载）

| 步骤 | 操作 | 详细信息 |
| --- | --- | --- |
| 1 | 呼叫`visitor.resetState()` | 此API可确保在新视图加载时为其重新生成SDID。 |
| 2 | 通过调用`getOffers()` API更新缓存 | 如果此视图更改有可能使当前访客符合更多[!DNL Target]活动的资格或取消其活动的资格，则可以执行此可选步骤。 此时，您还可以选择向[!DNL Target]发送其他数据，以启用进一步的定位功能。 |
| 3 | 呼叫`triggerView()` | 如果您已执行步骤2，则必须等待[!DNL Target]请求并将选件应用到缓存，然后才能执行此步骤。 每个视图必须只执行此步骤一次。 |
| 4 | 呼叫`triggerView()` | 如果尚未执行步骤2，则可以在完成步骤1后立即执行此步骤。 如果已执行了Step 2和Step 3，则应跳过此步骤。 每个视图必须只执行此步骤一次。 |
| 5 | 调用[!DNL Analytics]页面查看信标 | 此信标将与步骤2、3和4关联的SDID发送到[!DNL Analytics]以进行数据拼接。 |
| 6 | 呼叫其他`triggerView({"page": false})` | 这是SPA框架的一个可选步骤，该步骤可能会重新呈现页面上的某些组件，而不会发生视图更改。 在这种情况下，请务必调用此API，以确保在SPA框架重新渲染组件后重新应用[!DNL Target]体验。 您可以根据需要多次执行此步骤，以确保[!DNL Target]体验在SPA视图中持续存在。 |

## 培训视频

以下视频包含更多信息：

### 了解 at.js 2.x 的工作原理

>[!VIDEO](https://video.tv.adobe.com/v/3507933/?captions=chi_hans&quality=12)

有关更多信息，请参阅[了解 at.js 2.x 的工作方式](https://experienceleague.adobe.com/docs/target-learn/tutorials/implementation/understanding-how-atjs-20-works.html?lang=zh-Hans)。

### 在 SPA 中实施 at.js 2.x

>[!VIDEO](https://video.tv.adobe.com/v/34754/?captions=chi_hans&quality=12)

有关更多信息，请参阅[在单页应用程序(SPA)中实施Adobe Target的at.js 2.x](https://experienceleague.adobe.com/docs/target-learn/tutorials/experiences/use-the-visual-experience-composer-for-single-page-applications.html?lang=zh-Hans)。

### 在[!DNL Adobe Target]中使用SPA VEC

>[!VIDEO](https://video.tv.adobe.com/v/34758/?captions=chi_hans&quality=12)

有关详细信息，请参阅[在Adobe Target中使用单页应用程序的可视化体验编辑器(SPA VEC)](https://experienceleague.adobe.com/docs/target-learn/tutorials/experiences/use-the-visual-experience-composer-for-single-page-applications.html?lang=zh-Hans)。



