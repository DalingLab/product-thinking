<!-- SPDX-License-Identifier: CC-BY-NC-4.0 -->
<!-- Copyright (c) 2026 大翎 Daling | 本文件采用「署名-非商业性使用 4.0」(CC BY-NC 4.0) 协议，详见 LICENSE；使用/转载须署名，禁止商业用途。 -->

# 可视化与原型产出指南

## 目录
- 选对图：三种图与产出方式
- Mermaid 通用规范
- 模板 1：业务/逻辑流程图
- 模板 2：分层架构/框架图
- 模板 3：信息架构/功能结构图
- 模板 4：时序图
- 模板 5：状态图
- 原型图：低保真线框与可点击 HTML 原型
- 输出要求

## 选对图：三种图与产出方式

| 需求 | 首选产出 | 适用 |
|---|---|---|
| 产品逻辑图、业务流程图、页面跳转 | Mermaid flowchart | 流程、判断、分支、跳转关系 |
| 框架图、技术/产品架构、分层 | Mermaid flowchart + subgraph | 上下层、模块归属 |
| 信息架构、功能结构 | Mermaid mindmap 或 Markdown 树 | 层级拆解、菜单结构 |
| 交互/系统协作时序 | Mermaid sequenceDiagram | 前后端、角色间消息顺序 |
| 状态流转 | Mermaid stateDiagram | 用户/订单/审核状态 |
| 原型图（线框） | ASCII 线框或 HTML 单文件 | 页面布局、组件、可点击跳转 |

默认用 **Mermaid**：纯文本、可版本管理、GitHub/多数文档原生渲染。原型默认用**单文件 HTML**（浏览器直接打开、可点击、可改）。除非用户指定 Figma/绘图工具，否则不依赖特定软件。

## Mermaid 通用规范

- 代码块用 ` ```mermaid ` 包裹；节点用中文命名，ID 用英文（如 `start[开始]`）。
- 方向：流程自上而下 `TD`，架构分层 `TB`，横向流程 `LR`。
- 一张图只讲一件事；节点超过 15 个就拆子图或拆图。
- 先给图，再用文字说明关键节点和异常分支。

## 模板 1：业务/逻辑流程图

```mermaid
flowchart TD
    A[打开 App] --> B{冰箱是否有食材}
    B -- 有 --> C[AI 推荐菜品]
    B -- 无 --> D[引导添加食材]
    C --> E{是否采纳}
    E -- 换一批 --> C
    E -- 采纳 --> F[查看做法]
    F --> G[完成并拍照记录]
    G --> H[消耗对应食材]
```

## 模板 2：分层架构/框架图

```mermaid
flowchart TB
    subgraph L1[表现层]
        A1[首页] --- A2[冰箱页] --- A3[私厨页]
    end
    subgraph L2[框架/结构层]
        B1[导航] --- B2[信息架构] --- B3[交互流程]
    end
    subgraph L3[能力层]
        C1[食材管理] --- C2[AI 推荐] --- C3[作品存储]
    end
    subgraph L4[数据/基础层]
        D1[数据库] --- D2[云存储] --- D3[大模型 API]
    end
    L1 --> L2 --> L3 --> L4
```

## 模板 3：信息架构/功能结构图

```mermaid
mindmap
  root((产品))
    做什么
      今日推荐
      换一批
      做法详情
    冰箱
      食材分类
      添加食材
      消耗删除
    私厨
      作品墙
      拍照记录
      详情查看
```

简单层级也可用 Markdown 树：

```text
产品
├─ 做什么：今日推荐 / 换一批 / 做法详情
├─ 冰箱：分类 / 添加 / 消耗删除
└─ 私厨：作品墙 / 拍照记录 / 详情
```

## 模板 4：时序图

```mermaid
sequenceDiagram
    participant U as 用户
    participant P as 小程序
    participant S as 云函数
    participant AI as 大模型
    U->>P: 打开「做什么」
    P->>S: 提交冰箱食材
    S->>AI: 请求推荐(JSON)
    AI-->>S: 返回 3 道菜
    S-->>P: 结构化结果
    P-->>U: 渲染主推与备选
```

## 模板 5：状态图

```mermaid
stateDiagram-v2
    [*] --> 未开始
    未开始 --> 已采纳: 点击采纳
    已采纳 --> 制作中: 查看做法
    制作中 --> 已完成: 拍照记录
    已完成 --> [*]
    已采纳 --> 未开始: 放弃
```

## 原型图：低保真线框与可点击 HTML 原型

**低保真（快速对齐布局，ASCII）：**

```text
┌─────────────────────────┐
│  今天做什么              │
├─────────────────────────┤
│ ┌─────────────────────┐ │
│ │   主推菜卡片(图+名)  │ │
│ └─────────────────────┘ │
│  [备选1]   [备选2]       │
│        ( 换一批 )        │
├─────────────────────────┤
│  做什么    冰箱    私厨  │
└─────────────────────────┘
```

**可点击原型（单文件 HTML，线框风格，浏览器直接打开）：**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>产品原型-线框</title>
<style>
  * { margin:0; padding:0; box-sizing:border-box; font-family:sans-serif; }
  body { background:#e9ecef; display:flex; justify-content:center; padding:24px; }
  .phone { width:375px; height:720px; background:#fff; border:2px solid #333;
           border-radius:24px; display:flex; flex-direction:column; overflow:hidden; }
  .top { padding:18px; border-bottom:2px dashed #999; font-weight:bold; }
  .content { flex:1; padding:16px; display:flex; flex-direction:column; gap:12px; }
  .card { border:2px solid #888; border-radius:12px; height:140px; display:flex;
          align-items:center; justify-content:center; color:#777; background:#f1f3f5; }
  .row { display:flex; gap:10px; }
  .chip { flex:1; border:2px solid #aaa; border-radius:10px; height:52px;
          display:flex; align-items:center; justify-content:center; color:#777; }
  .btn { border:2px solid #333; border-radius:10px; height:46px; display:flex;
         align-items:center; justify-content:center; cursor:pointer; }
  .tabbar { display:flex; border-top:2px solid #333; }
  .tab { flex:1; padding:14px 0; text-align:center; color:#666; cursor:pointer; }
  .tab.active { font-weight:bold; color:#000; }
</style>
</head>
<body>
  <div class="phone">
    <div class="top">今天做什么</div>
    <div class="content">
      <div class="card">主推菜卡片（图 + 菜名）</div>
      <div class="row">
        <div class="chip">备选 1</div>
        <div class="chip">备选 2</div>
      </div>
      <div class="btn" onclick="alert('换一批')">换一批</div>
    </div>
    <div class="tabbar">
      <div class="tab active">做什么</div>
      <div class="chip" style="display:none"></div>
      <div class="tab" onclick="alert('冰箱')">冰箱</div>
      <div class="tab" onclick="alert('私厨')">私厨</div>
    </div>
  </div>
</body>
</html>
```

需要高保真时，把灰框替换为真实组件、配色和图片，并用 `onclick`/页面锚点实现跳转；多页面用多个 HTML 文件或单页切换。

## 输出要求

- 先确认要"逻辑图/框架图/原型图"中的哪类，再选对应模板，不要一律用流程图。
- 图与文字配套：图给结构，文字讲关键逻辑、异常分支和取舍理由。
- 所有图保持可编辑的纯文本/单文件形式，便于版本管理和二次修改。
