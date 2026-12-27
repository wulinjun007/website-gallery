<p align="center">
  <a href="https://linjunwu985-alt.github.io/website-gallery/">
    <img src="online.svg" alt="打开网站图鉴" height="56">
  </a>
</p>

# 网站图鉴 · Website Atlas

> 37 个网站，一屏看尽。

一座以 Apple 发布会幻灯片（appleslides.com）的深色便当式语言包装的静态网站视觉图鉴：真实首页截图、左侧视觉分类封面、顶部胶囊筛选与大图卡片网格，让人眼在首屏就能快速扫读、识别并打开每一个站点。

- 在线网站：<https://linjunwu985-alt.github.io/website-gallery/>
- 分类覆盖：设计研究（13）· 副业与经营（12）· 工具与图鉴（3）· 复刻与互动（3）· 知识科普（4）· 作品集（2）

<p align="center">
  <a href="https://linjunwu985-alt.github.io/website-gallery/">
    <img src="preview.jpg" alt="网站图鉴首页预览" width="100%">
  </a>
</p>

## 亮点

- **看图选站**：16:10 大图卡片，编号（D01 / B03…）、分类色点、标题与一句说明直接叠在截图上；桌面首屏可同时看到 6–9 个网站，手机端为双列大图。
- **视觉分类**：左侧每个分类都有对应站点的拼贴封面，顶部胶囊筛选同步展示分类图标与数量，切换时自动居中并回到列表顶部。
- **实时预览**：点击卡片即可在弹窗中加载真实站点首页，支持 `←` / `→` 切换、`Esc` 关闭，加载时以站点截图模糊垫底。
- **快速检索**：`⌘K` / `Ctrl K` 或 `/` 聚焦搜索，匹配名称、英文名、分类、描述与关键词；支持 `?cat=design&q=HMI` 这样的深链。
- **少即是多**：单文件 HTML + 内联 CSS/JS，无框架、无构建、无外部字体依赖；适配 `prefers-reduced-motion`。

## 目录

| 路径 | 说明 |
| --- | --- |
| `index.html` | 页面结构、样式与全部交互 |
| `shots/` | 37 个站点的首页截图（960×600） |
| `covers/` | 7 张分类拼贴封面（全部 + 6 个分类） |
| `favicon.svg` | 四格便当图标 |
| `online.svg` | README 顶部的在线访问按钮 |
| `preview.jpg` | 首页预览图（1440×900） |

## 本地预览

```bash
cd website-gallery
python3 -m http.server 8811
# 打开 http://127.0.0.1:8811/
```

本地默认仍链接各站点的线上地址；如需使用同级的本地站点目录预览，在 URL 后加上 `?local=1`。
