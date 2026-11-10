Chrome 154 在 2026 年 9 月推出了 Responsive Iframes（自适应 iframe）功能。

这是一个很实用的 Web 平台更新：iframe 现在可以直接根据内部网页的实际内容高度调整自身高度，不再必须依赖 `postMessage`、`scrollHeight` 等传统 JavaScript 方案。

Google 于 2026 年 9 月 16 日发布介绍，Chrome 154 从 9 月 22 日起支持该能力。

[Goolgle-Blog](https://developer.chrome.com/blog/responsive-iframes)

## 一、解决了什么问题？

过去 iframe 的高度通常是固定的。

传统 iframe 固定高度，内容溢出时产生内部滚动条。常见的处理流程是：

`ResizeObserver → postMessage → 父页面监听 → iframe.style.height`

现在支持新特性的浏览器可以直接使用：

```css
iframe {
  width: 100%;
  frame-sizing: content-height;
}
```

但需要被嵌入的网页明确授权。

## 二、三个核心技术

### 1. CSS：`frame-sizing`

这是最重要的新 CSS 属性，用于指定 iframe 的尺寸是否由内部内容决定。

| 属性值                | 作用                           |
| --------------------- | ------------------------------ |
| `auto`                | 默认行为，不根据内容自动调整   |
| `content-height`      | 高度根据内部内容调整           |
| `content-width`       | 宽度根据内部内容调整           |
| `content-block-size`  | 根据逻辑块方向的内容尺寸调整   |
| `content-inline-size` | 根据逻辑行内方向的内容尺寸调整 |

对于大多数常规网页表单，使用 `content-height` 即可。

[MDN frame-sizing 介绍](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/frame-sizing)

### 2. HTML：`responsive-embedded-sizing`

被嵌入的网页必须主动允许父页面读取其布局尺寸。

例如在 iframe 内部网页的 `<head>` 中添加：

```html
<meta
  name="responsive-embedded-sizing"
  content="allow-origins=*"
>
```

其中 `*` 表示允许所有来源使用内容尺寸信息。

如果是正式项目，建议限制来源：

```html
<meta
  name="responsive-embedded-sizing"
  content="allow-origins=https://www.example.com"
>
```

只有来自 `https://www.example.com` 的页面才获得该尺寸共享授权。

**注意：** 这个 meta 必须在嵌入文档加载时就存在，不能等页面加载完成后再通过 JS 动态插入。

### 3. JavaScript：`window.requestResize()`

这是配套的新 API。

当 iframe 内部内容发生变化时，可以主动要求浏览器重新计算尺寸：

```js
window.requestResize();
```

例如，用户点击“展开更多”，内容高度从 300px 增加到 700px：

```js
const button = document.querySelector("#expand");
const details = document.querySelector("#details");

button.addEventListener("click", () => {
  details.hidden = false;

  if ("requestResize" in window) {
    window.requestResize();
  }
});
```

浏览器在收到请求后，会重新计算嵌入文档尺寸，并据此调整父页面中的 iframe。

**注意：** 这项新功能不会持续自动观察内部所有 DOM 或布局变化。 对于 AJAX 加载、折叠面板展开、异步表单提示等变化，仍需要由内部页面主动调用 `requestResize()`。

## 三、完整接入示例

### 父页面

```html
<style>
  .child-iframe {
    width: 100%;
    height: 500px;
    border: 0;
  }

  /* 支持新特性的浏览器 */
  @supports (frame-sizing: content-height) {
    .child-iframe {
      height: auto;
      frame-sizing: content-height;
    }
  }
</style>

<iframe
  class="child-iframe"
  src="https://child.example.com"
  title="Child Page"
  loading="lazy">
</iframe>
```

### 子页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">

  <meta
    name="responsive-embedded-sizing"
    content="allow-origins=https://www.example.com"
  >
</head>
<body>

  <form id="form">
    <input type="email" required>
    <button type="submit">Submit</button>
  </form>

  <script>
    document.querySelector("#form")
      .addEventListener("submit", (event) => {
        event.preventDefault();

        // 演示：实际项目应先等待接口成功
        event.target.hidden = true;
        document.querySelector("#success").hidden = false;

        if ("requestResize" in window) {
          window.requestResize();
        }
      });
  </script>

</body>
</html>
```

这样，支持该功能的浏览器可以在初始加载时根据内容高度布局，并在报名表单切换为成功提示后重新计算高度。

## 四、浏览器兼容性

截至 2026 年 11 月

| 浏览器              | 支持情况 |
| ------------------- | -------- |
| Chrome 154+         | 支持     |
| Edge 154+           | 支持     |
| Chrome Android 154+ | 支持     |
| Firefox             | 暂不支持 |
| Safari macOS        | 暂不支持 |
| Safari iOS          | 暂不支持 |

![caniuse-frame-sizing](https://oilinil.cn/api/files/2026/11/794743367ab4234ee3ecb6d952f2bb81)

因此目前还不能完全删除旧的高度同步代码，尤其是面向 iPhone 用户较多的网站。

### 推荐兼容策略

```css
.child-iframe {
  width: 100%;
  height: 500px; /* 旧浏览器回退高度 */
  border: 0;
}

@supports (frame-sizing: content-height) {
  .child-iframe {
    height: auto;
    frame-sizing: content-height;
  }
}
```

这能够避免新属性导致不兼容浏览器出现异常，但旧浏览器仍然是固定 500px 高度。如果需要所有浏览器都根据内容动态伸缩，应继续保留 `ResizeObserver + postMessage` 作为回退方案。

## 五、跨域 iframe 是否支持？

支持，这是此次更新非常重要的价值之一。

| 场景                            | 是否可用             |
| ------------------------------- | -------------------- |
| 父子页面同域                    | 可以                 |
| Shopify 页面嵌入其他域名        | 可以                 |
| Shopify 页面嵌入自建活动系统    | 可以                 |
| 嵌入无法修改源码的第三方网站    | 取决于第三方是否授权 |
| 单纯在父页面加入 `frame-sizing` | 不够                 |

由于安全和隐私设计，子页面必须主动通过 meta 授权尺寸共享。父页面不能单方面启用这个能力，也不能用它绕过浏览器的同源安全限制。

## 六、实际项目中需要注意的问题

1. CLS 页面布局偏移

由于 iframe 的真实高度可能在加载后才能确定，页面下方内容可能被推开，从而影响 Core Web Vitals 中的 CLS。

建议使用预留空间、合理的加载占位方式，并测试首屏布局变化。

1. 不要以为所有动态变化都自动同步

表单错误提示、图片异步加载、更多内容展开，都可能导致 iframe 高度变化。需要结合业务逻辑调用 `requestResize()`。

3. 新 API 不等于无需维护兼容性

当前 Safari 和 Firefox 仍不支持。对于正式电商站点，建议渐进增强，而不是全面替换旧实现。

4. 第三方网页不一定支持

即使你控制父页面，如果 iframe 来源方没有设置 `responsive-embedded-sizing`，新属性也无法正常发挥作用。

### 参考资料

* [Chrome 官方：Responsive iframes in Chrome 154](https://developer.chrome.com/blog/responsive-iframes?utm_source=chatgpt.com)

* [MDN：frame-sizing CSS 属性](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/frame-sizing?utm_source=chatgpt.com)

* [MDN：Window.requestResize()](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestResize?utm_source=chatgpt.com)

总结：这次更新让跨域 iframe 自适应高度成为浏览器原生能力。 它最大的价值是减少父子页面之间为尺寸同步而编写的 JavaScript 通信逻辑。但截至目前，生产环境仍应保留 Safari、Firefox 的回退方案。
