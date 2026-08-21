# Personal-Workspace
个人工作台（ai视频提示词生成平台）
[分镜AI拍摄脚本工作台.html](https://github.com/user-attachments/files/31288663/AI.html)
<!DOCTYPE html>
<!--
  ============================================================
  分镜 AI 拍摄脚本工作台（单文件版 · 人物/创意内容向 v5）
  ------------------------------------------------------------
  定位：把「拍摄安排」变成可直接丢给 AI 视频工具的分镜提示词，
        重点针对【创意内容 + 人物生成】，而非广告产品展示。

  v5 核心改动（防穿帮强化）：
  - 新增「面部特征」字段（脸型/五官/痣疤/肤色），与「外貌/服装」分开，
    专门防止同一人物跨镜头的【面部穿帮】
  - 生成提示词时【自动标注镜头编号】，并引用前面镜头：如"镜头3"会写
    "人物面部、服装、音色与镜头1、2保持一致"，AI 生成时能对齐前后画面
  - 新增【声音一致性】防护：提示词里写明"音色与前面镜头一致，防止声音变化"
  - 时长：单镜头（主镜头）默认 5 秒，段落/过渡镜头 4 秒
  - 生成逻辑"有值才拼入、不重复"，避免字段为空时出现空话

  使用方式：浏览器直接打开本文件，改完自动存本机。
  - 数据存 localStorage（键名前缀 wb_storyboard_）
  - 支持「导出 JSON 备份 / 导入恢复」
  - 无任何外部依赖（无 CDN / 无框架 / 无字体 / 无图表库）

  代码全程打注释，方便你按需修改 / 发 GitHub Pages。
  ============================================================
-->
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <!-- 移动端视口：保证手机浏览器不缩放 -->
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
  <title>分镜 AI 拍摄脚本工作台 · 人物创意向</title>

  <style>
    /* =========================================================
       CSS 变量：全局配色 / 圆角 / 间距，改这里即可整体换肤
       ========================================================= */
    :root {
      --bg: #F5F6FA;          /* 页面背景 */
      --card: #FFFFFF;        /* 卡片背景 */
      --text: #1F2430;        /* 主文字 */
      --text-2: #6B7280;      /* 次要文字 */
      --line: #E7E9F0;        /* 分隔线 */
      --primary: #7C3AED;     /* 主色（紫罗兰，创意/叙事感） */
      --primary-soft: #F1ECFE;/* 主色浅底 */
      --warn: #F59E0B;        /* 警告（琥珀） */
      --warn-soft: #FEF3E2;   /* 警告浅底 */
      --danger: #E11D48;      /* 危险/问题（红） */
      --danger-soft: #FDE8EE; /* 危险浅底 */
      --ok: #0E9F6E;          /* 成功（绿） */
      --radius: 16px;         /* 卡片圆角 */
      --shadow: 0 1px 3px rgba(30,34,60,.06), 0 4px 16px rgba(30,34,60,.06);
    }

    /* 基础重置 */
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { -webkit-text-size-adjust: 100%; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
                   "PingFang SC", "Microsoft YaHei", sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
      font-size: 15px;
      /* 适配 iPhone 底部安全区 */
      padding-bottom: env(safe-area-inset-bottom);
    }

    /* ============ 顶部导航栏 ============ */
    header {
      position: sticky; top: 0; z-index: 50;
      background: rgba(255,255,255,.92);
      backdrop-filter: blur(8px);
      border-bottom: 1px solid var(--line);
      padding: 12px 16px;
    }
    .header-inner {
      max-width: 1080px; margin: 0 auto;
      display: flex; align-items: center; justify-content: space-between; gap: 12px;
    }
    .brand { display: flex; align-items: center; gap: 10px; min-width: 0; }
    .brand .logo {
      width: 38px; height: 38px; border-radius: 10px; flex: none;
      background: linear-gradient(135deg, #7C3AED, #DB2777);
      display: flex; align-items: center; justify-content: center;
    }
    .brand h1 { font-size: 17px; font-weight: 700; white-space: nowrap; }
    .brand p { font-size: 12px; color: var(--text-2); white-space: nowrap; }
    .header-actions { display: flex; gap: 8px; flex: none; }

    /* ============ 主容器 ============ */
    main { max-width: 1080px; margin: 0 auto; padding: 16px; display: flex; flex-direction: column; gap: 16px; }

    /* ============ 卡片通用 ============ */
    .card {
      background: var(--card); border: 1px solid var(--line);
      border-radius: var(--radius); box-shadow: var(--shadow); padding: 18px;
    }
    .card-head { display: flex; align-items: center; justify-content: space-between; gap: 10px; margin-bottom: 14px; }
    .card-head h2 { font-size: 16px; font-weight: 700; display: flex; align-items: center; gap: 8px; }
    .card-head .hint { font-size: 12px; color: var(--text-2); }
    .card-title-ico { width: 22px; height: 22px; flex: none; }

    /* ============ 按钮 ============ */
    .btn {
      display: inline-flex; align-items: center; justify-content: center; gap: 6px;
      border: 1px solid var(--line); background: #fff; color: var(--text);
      border-radius: 10px; padding: 9px 14px; font-size: 14px; cursor: pointer;
      min-height: 44px; /* 铁律4：按钮最小点击区域 44px */
      transition: .15s; user-select: none; font-family: inherit;
    }
    .btn:hover { background: #F3F4F8; }
    .btn:active { transform: scale(.97); }
    .btn.primary { background: var(--primary); border-color: var(--primary); color: #fff; }
    .btn.primary:hover { background: #6D28D9; }
    .btn.danger { color: var(--danger); border-color: #F5C2D0; }
    .btn.danger:hover { background: var(--danger-soft); }
    .btn svg { width: 18px; height: 18px; flex: none; }

    /* ============ 表单控件 ============ */
    label { font-size: 13px; color: var(--text-2); display: block; margin-bottom: 4px; }
    input, select, textarea {
      width: 100%; font-family: inherit; font-size: 16px; /* 铁律4：输入框字号≥16px，防iOS放大 */
      color: var(--text); background: #fff; border: 1px solid var(--line);
      border-radius: 10px; padding: 9px 12px; outline: none; transition: .15s;
    }
    input:focus, select:focus, textarea:focus { border-color: var(--primary); box-shadow: 0 0 0 3px var(--primary-soft); }
    textarea { resize: vertical; min-height: 44px; line-height: 1.6; }
    input[type=number] { font-variant-numeric: tabular-nums; }
    .field { margin-bottom: 12px; }

    /* 栅格布局：桌面 2~3 列，手机自动单列 */
    .grid { display: grid; gap: 12px; }
    .grid-2 { grid-template-columns: repeat(2, 1fr); }
    .grid-3 { grid-template-columns: repeat(3, 1fr); }
    @media (max-width: 768px) {
      .grid-2, .grid-3 { grid-template-columns: 1fr; } /* 铁律4：窄屏单列 */
      .header-inner { flex-wrap: wrap; }
      .brand p { display: none; }
    }

    /* ============ 「待完善提示」置顶区（铁律5 适配） ============ */
    .todo-bar {
      border-radius: var(--radius); padding: 14px 16px;
      border: 1px solid; display: flex; align-items: flex-start; gap: 10px;
    }
    .todo-bar.warn { background: var(--warn-soft); border-color: #F3D9A8; }
    .todo-bar.ok { background: #E9F9F1; border-color: #B7E9D3; }
    .todo-bar .todo-ico { width: 22px; height: 22px; flex: none; margin-top: 1px; }
    .todo-bar ul { list-style: none; }
    .todo-bar li { font-size: 14px; margin: 2px 0; }
    .todo-bar li b { color: var(--danger); }
    .todo-bar .todo-title { font-weight: 700; margin-bottom: 2px; }

    /* ============ 分镜卡片 ============ */
    .shot-card {
      border: 1px solid var(--line); border-radius: 14px; padding: 14px;
      margin-bottom: 12px; background: #FBFBFE;
    }
    .shot-card .shot-head { display: flex; align-items: center; gap: 8px; margin-bottom: 10px; }
    .shot-num {
      background: var(--primary); color: #fff; font-weight: 700; font-size: 13px;
      border-radius: 8px; padding: 3px 10px; flex: none;
    }
    .shot-card .shot-head input { flex: 1; font-weight: 600; }
    .shot-actions { display: flex; gap: 6px; flex: none; }
    .icon-btn {
      width: 40px; height: 40px; border-radius: 9px; border: 1px solid var(--line);
      background: #fff; cursor: pointer; display: inline-flex; align-items: center; justify-content: center;
      transition: .15s;
    }
    .icon-btn:hover { background: #F3F4F8; }
    .icon-btn.danger:hover { background: var(--danger-soft); border-color: #F5C2D0; }
    .icon-btn svg { width: 18px; height: 18px; }

    /* 分镜卡片内的高亮分组块 */
    .char-zone {
      border: 1px dashed #D8C8F5; background: #FBF8FF; border-radius: 10px;
      padding: 10px 12px; margin-bottom: 12px;
    }
    .char-zone .zone-title {
      font-size: 12px; font-weight: 700; color: var(--primary); margin-bottom: 8px;
      display: flex; align-items: center; gap: 5px;
    }
    /* 导演区用青色区分 */
    .dir-zone {
      border: 1px dashed #B8E0D2; background: #F3FBF7; border-radius: 10px;
      padding: 10px 12px; margin-bottom: 12px;
    }
    .dir-zone .zone-title {
      font-size: 12px; font-weight: 700; color: #0E9F6E; margin-bottom: 8px;
      display: flex; align-items: center; gap: 5px;
    }
    /* 复盘区：暖色系，提示"生成后"回来填写 */
    .review-zone {
      margin-top: 12px; border: 1px dashed #F3D9A8; background: #FFFBF3;
      border-radius: 10px; padding: 10px 12px;
    }
    .review-zone summary {
      cursor: pointer; font-size: 13px; font-weight: 700; color: #B45309;
      list-style: none; display: flex; align-items: center; gap: 6px;
    }
    .review-zone summary::-webkit-details-marker { display: none; }
    .review-zone[open] summary { margin-bottom: 10px; }

    /* 单镜头提示词预览块 */
    .prompt-preview {
      margin-top: 10px; background: #10131C; color: #DCE1F0; border-radius: 10px;
      padding: 12px 14px; font-size: 13px; line-height: 1.7; white-space: pre-wrap;
      word-break: break-word; display: none;
    }
    .prompt-preview.show { display: block; }
    .prompt-preview .tag { color: #C4B5FD; font-weight: 700; }
    /* 防穿帮引用语句高亮 */
    .prompt-preview .ref { color: #FBBF24; }

    /* 说明条 */
    .note {
      background: #F1ECFE; border: 1px solid #D8C8F5; color: #5B21B6;
      border-radius: 10px; padding: 10px 14px; font-size: 13px; line-height: 1.6;
      margin-bottom: 12px;
    }
    .note b { font-weight: 700; }

    /* ============ 总结区 ============ */
    .stat-row { display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 14px; }
    .stat {
      flex: 1; min-width: 120px; background: #F7F8FC; border-radius: 12px; padding: 12px;
      text-align: center; border: 1px solid var(--line);
    }
    .stat .v { font-size: 22px; font-weight: 800; color: var(--primary); }
    .stat .k { font-size: 12px; color: var(--text-2); }
    .summary-text { font-size: 14px; color: var(--text); }
    .summary-text p { margin: 8px 0; }
    .chart-wrap { margin-top: 8px; }

    /* ============ 诊断 / 复盘 列表项 ============ */
    .diag-item {
      display: flex; gap: 10px; padding: 10px 12px; border-radius: 10px; margin-bottom: 8px;
      border: 1px solid var(--line); background: #fff;
    }
    .diag-item .diag-badge {
      font-size: 11px; font-weight: 700; padding: 2px 8px; border-radius: 6px; height: fit-content; flex: none;
      white-space: nowrap;
    }
    .diag-item.problem .diag-badge { background: var(--danger-soft); color: var(--danger); }
    .diag-item.suggest .diag-badge { background: var(--warn-soft); color: #B45309; }
    .diag-item.good .diag-badge { background: #E9F9F1; color: var(--ok); }
    .diag-item .diag-body { font-size: 14px; }
    .diag-item .diag-body b { font-weight: 700; }

    /* 复盘结果徽标颜色 */
    .badge-flop { background: var(--danger-soft); color: var(--danger); }
    .badge-mid { background: var(--warn-soft); color: #B45309; }
    .badge-ok { background: #E9F9F1; color: var(--ok); }
    .badge-none { background: #F3F4F8; color: var(--text-2); }

    /* ============ 提示浮层（toast） ============ */
    #toast {
      position: fixed; left: 50%; bottom: 32px; transform: translateX(-50%) translateY(20px);
      background: #1F2430; color: #fff; padding: 10px 18px; border-radius: 999px;
      font-size: 14px; opacity: 0; pointer-events: none; transition: .25s; z-index: 99;
    }
    #toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }

    /* ============ 隐藏文件输入 ============ */
    #importInput { display: none; }
  </style>
</head>

<body>
  <!-- ================= 顶部导航 ================= -->
  <header>
    <div class="header-inner">
      <div class="brand">
        <div class="logo">
          <!-- 内联 SVG 图标：摄影机（不使用 emoji） -->
          <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="#fff" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M23 7l-7 5 7 5V7z"/>
            <rect x="1" y="5" width="15" height="14" rx="2" ry="2"/>
          </svg>
        </div>
        <div>
          <h1>分镜 AI 拍摄脚本工作台</h1>
          <p>人物创意向 · 逐条生成 · 面部/声音防穿帮</p>
        </div>
      </div>
      <div class="header-actions">
        <!-- 导出 JSON 备份（铁律2：首屏直接提供） -->
        <button class="btn" onclick="exportJSON()" title="导出 JSON 备份">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 01-2 2H5a2 2 0 01-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
          <span class="btn-label">导出</span>
        </button>
        <!-- 导入恢复 -->
        <button class="btn" onclick="document.getElementById('importInput').click()" title="导入 JSON 恢复">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 01-2 2H5a2 2 0 01-2-2v-4"/><polyline points="17 8 12 3 7 8"/><line x1="12" y1="3" x2="12" y2="15"/></svg>
          <span class="btn-label">导入</span>
        </button>
        <!-- 清空数据（二次确认） -->
        <button class="btn danger" onclick="clearData()" title="清空数据">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="3 6 5 6 21 6"/><path d="M19 6v14a2 2 0 01-2 2H7a2 2 0 01-2-2V6m3 0V4a2 2 0 012-2h4a2 2 0 012 2v2"/></svg>
          <span class="btn-label">清空</span>
        </button>
      </div>
    </div>
  </header>

  <main>
    <!-- ================= 「待完善提示」置顶区（铁律5 适配） ================= -->
    <section class="todo-bar ok" id="todoBar">
      <!-- 由 JS 动态填充 -->
    </section>

    <!-- ================= 模块1：项目设定 ================= -->
    <section class="card" id="projectSection">
      <div class="card-head">
        <h2>
          <svg class="card-title-ico" viewBox="0 0 24 24" fill="none" stroke="#7C3AED" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 20h9"/><path d="M16.5 3.5a2.12 2.12 0 013 3L7 19l-4 1 1-4L16.5 3.5z"/></svg>
          项目设定
        </h2>
        <span class="hint">先定故事基调与风格，人物分镜才统一</span>
      </div>
      <div class="grid grid-3">
        <div class="field">
          <label>作品标题</label>
          <input id="p_title" type="text" placeholder="例：画室里的黄昏" oninput="onProjectChange('title', this.value)">
        </div>
        <div class="field">
          <label>内容类型</label>
          <select id="p_type" onchange="onProjectChange('type', this.value)">
            <option>剧情短片</option><option>创意短片</option><option>Vlog</option>
            <option>纪录片</option><option>MV</option><option>口播</option>
          </select>
        </div>
        <div class="field">
          <label>整体风格</label>
          <input id="p_style" type="text" placeholder="电影感写实 / 王家卫风 / 赛博朋克 / 清新日系 / 胶片感" oninput="onProjectChange('style', this.value)">
        </div>
      </div>
      <div class="grid grid-3">
        <div class="field">
          <label>目标总时长（秒）</label>
          <input id="p_total" type="number" min="1" placeholder="例：30" oninput="onProjectChange('totalDuration', +this.value)">
        </div>
        <div class="field">
          <label>投放平台</label>
          <select id="p_platform" onchange="onProjectChange('platform', this.value)">
            <option>竖屏（抖音/快手/视频号）</option><option>横屏（B站/YouTube）</option>
            <option>方形（小红书）</option>
          </select>
        </div>
        <div class="field">
          <label>故事梗概（可选）</label>
          <input id="p_brief" type="text" placeholder="这条片子要讲一个什么故事" oninput="onProjectChange('brief', this.value)">
        </div>
      </div>
    </section>

    <!-- ================= 模块2：分镜列表 + 逐条提示词生成 ================= -->
    <section class="card" id="shotsSection">
      <div class="card-head">
        <h2>
          <svg class="card-title-ico" viewBox="0 0 24 24" fill="none" stroke="#7C3AED" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="3" width="18" height="18" rx="2"/><line x1="3" y1="9" x2="21" y2="9"/><line x1="9" y1="21" x2="9" y2="9"/></svg>
          分镜列表（逐条生成）
        </h2>
        <button class="btn primary" onclick="addShot()">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
          加分镜
        </button>
      </div>

      <!-- 关键说明：必须逐条生成，避免穿帮 -->
      <div class="note">
        <b>防穿帮提醒：</b>请【逐条】点每个镜头卡片的「生成 / 复制」按钮，一条一条喂给 AI 工具单独生成。
        生成时提示词会自动标注镜头编号并引用前面镜头（面部 / 服装 / 音色保持一致），
        不要一次把所有镜头丢给 AI —— 多镜一次性生成极易穿帮。
      </div>

      <div id="shotsContainer"></div>
    </section>

    <!-- ================= 模块3：升级版脚本总结 ================= -->
    <section class="card" id="summarySection">
      <div class="card-head">
        <h2>
          <svg class="card-title-ico" viewBox="0 0 24 24" fill="none" stroke="#7C3AED" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 11.08V12a10 10 0 11-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/></svg>
          升级版脚本总结
        </h2>
        <span class="hint">自动汇总，随分镜实时更新</span>
      </div>
      <div id="summaryBody"></div>
    </section>

    <!-- ================= 模块4：诊断分析 ================= -->
    <section class="card" id="analysisSection">
      <div class="card-head">
        <h2>
          <svg class="card-title-ico" viewBox="0 0 24 24" fill="none" stroke="#7C3AED" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 11l3 3L22 4"/><path d="M21 12v7a2 2 0 01-2 2H5a2 2 0 01-2-2V5a2 2 0 012-2h11"/></svg>
          脚本诊断分析
        </h2>
        <span class="hint">生成前检查：人物/面部/情绪/叙事哪里不明确</span>
      </div>
      <div id="analysisBody"></div>
    </section>

    <!-- ================= 模块5：复盘分析 ================= -->
    <section class="card" id="reviewSection">
      <div class="card-head">
        <h2>
          <svg class="card-title-ico" viewBox="0 0 24 24" fill="none" stroke="#7C3AED" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 12a9 9 0 109-9 9 9 0 00-9 9z"/><path d="M12 7v5l3 3"/></svg>
          复盘分析
        </h2>
        <span class="hint">生成后回来记录翻车点，下次改进</span>
      </div>
      <div id="reviewBody"></div>
    </section>
  </main>

  <div id="toast"></div>
  <input type="file" id="importInput" accept=".json,application/json" onchange="importJSON(this)">

  <script>
  /* =========================================================
     一、数据层：数据结构 + 持久化
     键名统一前缀 wb_storyboard_（铁律1：避免与其他应用冲突）
     ========================================================= */
  const STORE_KEY = 'wb_storyboard_data';
  const DATA_VERSION = 5;   /* 数据结构版本号，升级后旧缓存自动重置为最新示例 */

  /**
   * 默认示例数据（铁律6：首次打开有 5 条示例）
   * 用温情小故事「画室里的黄昏」做示例，突出人物与叙事。
   * shot 字段说明（人物/创意向 v5）：
   *   name            镜头名
   *   sceneSize       景别        cameraMove   运镜
   *   lighting        光线        composition  构图
   *   subject         人物/角色（谁）
   *   face            面部特征（脸型/五官/痣疤/肤色 —— 防面部穿帮）
   *   look            外貌/服装（发型、年龄、穿搭）
   *   action          动作/表演（在做什么）
   *   emotion         表情/情绪（此刻内心）
   *   dialogue        台词（可选）
   *   actionDirector  动作导演/表演指导（自由写，不限字数）
   *   directorNote    导演描述（自由发挥，不限字数）
   *   scene           场景环境    mood 氛围（不限字数）    duration 时长
   *   —— 复盘字段（生成后回来填写）——
   *   reviewResult    生成结果：''未复盘 / 满意 / 一般 / 翻车
   *   reviewIssue     问题记录（哪里穿帮/不好，自由写）
   *   reviewFix       改进方向（下次怎么写）
   *
   * 时长节奏：主镜头（关键表演）5 秒，段落/过渡镜头 4 秒。
   */
  function defaultData() {
    return {
      __v: DATA_VERSION,
      project: {
        title: '画室里的黄昏',
        type: '剧情短片',
        style: '电影感写实',
        totalDuration: 23,
        platform: '竖屏（抖音/快手/视频号）',
        brief: '女画家在画室创作，一位故人到访，两人在黄昏里完成一次温情重逢'
      },
      shots: [
        {
          id: uid(), name: '开场定调', sceneSize: '全景', cameraMove: '推镜头',
          lighting: '柔光', composition: '三分法',
          subject: '年轻女画家',
          face: '圆脸、柳叶眉、双眼皮、鼻梁挺直、嘴角有浅笑纹',
          look: '25岁、黑色长发、白色衬衫、袖口沾着颜料',
          action: '站在画架前提笔作画，笔触轻柔而缓慢',
          emotion: '专注而平静',
          dialogue: '',
          actionDirector: '提笔动作要轻柔，镜头推进速度放慢，营造清晨静谧感',
          directorNote: '开场先留白，让观众感受环境氛围，再自然带入人物',
          scene: '晨光洒进的画室', mood: '宁静、治愈', duration: 5,
          reviewResult: '满意', reviewIssue: '', reviewFix: ''
        },
        {
          id: uid(), name: '抬头凝望', sceneSize: '近景', cameraMove: '固定',
          lighting: '侧光', composition: '中心构图',
          subject: '年轻女画家',
          face: '圆脸、柳叶眉、双眼皮、鼻梁挺直、嘴角有浅笑纹',
          look: '25岁、黑色长发、白色衬衫',
          action: '停笔，缓缓抬头看向窗外',
          emotion: '若有所思、眼神带一丝怅然',
          dialogue: '',
          actionDirector: '抬头要慢，先停笔再转头，眼神要有停顿再落定',
          directorNote: '情绪转折点，侧光打在脸上突出轮廓与情绪',
          scene: '画室窗边', mood: '温柔、淡淡的失落', duration: 5,
          reviewResult: '一般', reviewIssue: '侧光没打出来，脸偏暗', reviewFix: '光线描述改成"侧逆光，脸部有高光"'
        },
        {
          id: uid(), name: '情绪特写', sceneSize: '特写', cameraMove: '跟镜头',
          lighting: '逆光', composition: '留白',
          subject: '女画家',
          face: '圆脸、柳叶眉、双眼皮、眼神怅然',
          look: '25岁、黑色长发、白色衬衫',
          action: '微微侧头，眼神失焦地望向画布',
          emotion: '怅然、怀念',
          dialogue: '',
          actionDirector: '侧头动作要极慢，眼神从画布移向虚空',
          directorNote: '情绪最浓的一镜，用逆光勾出轮廓，留白让观众体会失落',
          scene: '画布局部特写', mood: '淡淡的忧伤', duration: 4,
          reviewResult: '', reviewIssue: '', reviewFix: ''
        },
        {
          id: uid(), name: '故人到访', sceneSize: '中景', cameraMove: '摇镜头',
          lighting: '自然光', composition: '引导线',
          subject: '一位老人',
          face: '国字脸、花白眉、眼窝深、额头皱纹明显',
          look: '70岁、花白短发、深色外套、拄着拐杖',
          action: '推门走进画室，脚步缓慢',
          emotion: '微笑、眼中含泪',
          dialogue: '「我来看看你的画」',
          actionDirector: '推门动作缓慢，微笑带泪，眼神先扫过画室再落定在画上',
          directorNote: '重逢的高潮，用暖色光，情绪要饱满但不煽情',
          scene: '画室门口', mood: '温暖、感动', duration: 5,
          reviewResult: '', reviewIssue: '', reviewFix: ''
        },
        {
          id: uid(), name: '并肩看画', sceneSize: '远景', cameraMove: '拉镜头',
          lighting: '黄昏光', composition: '三分法',
          subject: '女画家与老人',
          face: '女画家圆脸柳叶眉、老人国字脸皱纹',
          look: '女画家白衬衫、老人深色外套',
          action: '并肩静立，一同凝视墙上的画',
          emotion: '释然、默契',
          dialogue: '',
          actionDirector: '两人并肩静立，无对白，靠肢体和呼吸传递默契',
          directorNote: '收尾要余韵，镜头缓缓拉远，让情绪慢慢沉淀',
          scene: '夕阳下的画室', mood: '余韵悠长', duration: 4,
          reviewResult: '', reviewIssue: '', reviewFix: ''
        }
      ]
    };
  }

  /** 全局数据状态 */
  let state = loadData();

  /** 从 localStorage 读取；版本不符或损坏则回退到默认示例 */
  function loadData() {
    try {
      const raw = localStorage.getItem(STORE_KEY);
      if (raw) {
        const d = JSON.parse(raw);
        if (d && d.__v === DATA_VERSION && d.project && Array.isArray(d.shots)) return d;
      }
    } catch (e) { console.warn('读取本地数据失败，使用默认数据', e); }
    return defaultData();
  }

  /** 写入 localStorage（带 try-catch 防隐私模式/配额异常） */
  function saveData() {
    try { localStorage.setItem(STORE_KEY, JSON.stringify(state)); }
    catch (e) { console.warn('保存失败', e); toast('⚠ 保存失败，请导出 JSON 备份'); }
  }

  /** 生成简短唯一 ID */
  function uid() { return 's' + Date.now().toString(36) + Math.random().toString(36).slice(2, 7); }


  /* =========================================================
     二、项目设定：绑定表单输入
     ========================================================= */
  function onProjectChange(key, value) {
    state.project[key] = value;
    saveData();
    renderSummary(); renderAnalysis(); renderTodo();
  }


  /* =========================================================
     三、分镜编辑
     ========================================================= */
  function addShot() {
    state.shots.push({
      id: uid(), name: '新分镜', sceneSize: '中景', cameraMove: '固定',
      lighting: '', composition: '三分法', subject: '', face: '', look: '',
      action: '', emotion: '', dialogue: '', actionDirector: '', directorNote: '',
      scene: '', mood: '', duration: 5,   /* 默认单镜头（主镜头）5 秒 */
      reviewResult: '', reviewIssue: '', reviewFix: ''
    });
    saveData();
    renderShots(); renderSummary(); renderAnalysis(); renderReview(); renderTodo();
  }

  function deleteShot(id) {
    state.shots = state.shots.filter(s => s.id !== id);
    saveData();
    renderShots(); renderSummary(); renderAnalysis(); renderReview(); renderTodo();
  }

  function onShotChange(id, field, value) {
    const shot = state.shots.find(s => s.id === id);
    if (!shot) return;
    shot[field] = value;
    saveData();
    renderSummary(); renderAnalysis(); renderReview(); renderTodo();
  }

  function renderShots() {
    const c = document.getElementById('shotsContainer');
    c.innerHTML = state.shots.map((s, i) => shotCardHTML(s, i)).join('');
  }

  /** 下拉框选项生成（当前值高亮） */
  function opt(list, cur) {
    return list.map(o => `<option ${o === cur ? 'selected' : ''}>${o}</option>`).join('');
  }

  /** 单个分镜卡片 HTML
      分组：镜头语言 → 人物区（含面部特征）→ 导演区 → 环境氛围 → 复盘折叠区 */
  function shotCardHTML(s, i) {
    return `
    <div class="shot-card" id="shot-${s.id}">
      <div class="shot-head">
        <span class="shot-num">#${i + 1}</span>
        <input type="text" value="${esc(s.name)}" oninput="onShotChange('${s.id}','name',this.value)" title="镜头名称">
        <div class="shot-actions">
          <button class="icon-btn" onclick="genOne('${s.id}', ${i})" title="生成此镜头提示词">
            <svg viewBox="0 0 24 24" fill="none" stroke="#7C3AED" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"/></svg>
          </button>
          <button class="icon-btn" onclick="copyOne('${s.id}', ${i})" title="复制此镜头提示词">
            <svg viewBox="0 0 24 24" fill="none" stroke="#7C3AED" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="9" y="9" width="13" height="13" rx="2"/><path d="M5 15H4a2 2 0 01-2-2V4a2 2 0 012-2h9a2 2 0 012 2v1"/></svg>
          </button>
          <button class="icon-btn danger" onclick="deleteShot('${s.id}')" title="删除此分镜">
            <svg viewBox="0 0 24 24" fill="none" stroke="#E11D48" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="3 6 5 6 21 6"/><path d="M19 6v14a2 2 0 01-2 2H7a2 2 0 01-2-2V6m3 0V4a2 2 0 012-2h4a2 2 0 012 2v2"/></svg>
          </button>
        </div>
      </div>

      <!-- 镜头语言：景别/运镜/光线/构图 -->
      <div class="grid grid-2">
        <div class="field"><label>景别</label>
          <select onchange="onShotChange('${s.id}','sceneSize',this.value)">
            ${opt(['远景','全景','中景','近景','特写','大特写'], s.sceneSize)}
          </select></div>
        <div class="field"><label>运镜</label>
          <select onchange="onShotChange('${s.id}','cameraMove',this.value)">
            ${opt(['固定','推镜头','拉镜头','摇镜头','移镜头','跟镜头','升降','环绕','手持'], s.cameraMove)}
          </select></div>
        <div class="field"><label>光线</label>
          <select onchange="onShotChange('${s.id}','lighting',this.value)">
            ${opt(['','自然光','柔光','侧光','逆光','顶光','夜景','霓虹','黄昏光'], s.lighting)}
          </select></div>
        <div class="field"><label>构图</label>
          <select onchange="onShotChange('${s.id}','composition',this.value)">
            ${opt(['三分法','对称','引导线','中心构图','框架式','留白'], s.composition)}
          </select></div>
      </div>

      <!-- 人物区：人物 / 面部特征 / 外貌 / 动作 / 情绪 / 台词，全部进入提示词 -->
      <div class="char-zone">
        <div class="zone-title">
          <svg viewBox="0 0 24 24" width="14" height="14" fill="none" stroke="#7C3AED" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20 21v-2a4 4 0 00-4-4H8a4 4 0 00-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
          人物 · 角色（面部防穿帮）
        </div>
        <div class="grid grid-2">
          <div class="field"><label>人物 / 角色（谁）</label>
            <input type="text" value="${esc(s.subject)}" placeholder="例：年轻女画家" oninput="onShotChange('${s.id}','subject',this.value)"></div>
          <div class="field"><label>面部特征（防面部穿帮）</label>
            <input type="text" value="${esc(s.face)}" placeholder="脸型/五官/痣疤/肤色，如：圆脸、柳叶眉、双眼皮" oninput="onShotChange('${s.id}','face',this.value)"></div>
        </div>
        <div class="field"><label>外貌 / 服装（发型、年龄、穿搭）</label>
          <input type="text" value="${esc(s.look)}" placeholder="发型、年龄、穿搭，如：25岁黑长发白衬衫" oninput="onShotChange('${s.id}','look',this.value)"></div>
        <div class="field"><label>动作 / 表演（做了什么）</label>
          <textarea rows="2" placeholder="人物的动作细节，如：缓缓转身、手指轻轻敲打桌面" oninput="onShotChange('${s.id}','action',this.value)">${esc(s.action)}</textarea></div>
        <div class="grid grid-2">
          <div class="field"><label>表情 / 情绪</label>
            <input type="text" value="${esc(s.emotion)}" placeholder="此刻内心，如：若有所思 / 强忍泪水" oninput="onShotChange('${s.id}','emotion',this.value)"></div>
          <div class="field"><label>台词（可选，涉及声音）</label>
            <input type="text" value="${esc(s.dialogue)}" placeholder="人物说了什么" oninput="onShotChange('${s.id}','dialogue',this.value)"></div>
        </div>
      </div>

      <!-- 导演区：动作导演 + 导演描述，自由写、不限字数 -->
      <div class="dir-zone">
        <div class="zone-title">
          <svg viewBox="0 0 24 24" width="14" height="14" fill="none" stroke="#0E9F6E" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 5h16a1 1 0 011 1v2H3V6a1 1 0 011-1z"/><path d="M3 8h18v11a1 1 0 01-1 1H4a1 1 0 01-1-1V8z"/><line x1="8" y1="4" x2="8" y2="6"/><line x1="16" y1="4" x2="16" y2="6"/></svg>
          动作导演 · 自由发挥（不限字数）
        </div>
        <div class="field"><label>动作导演 / 表演指导</label>
          <textarea rows="2" placeholder="自由写动作怎么演，写多长都行" oninput="onShotChange('${s.id}','actionDirector',this.value)">${esc(s.actionDirector)}</textarea></div>
        <div class="field"><label>导演描述（自由发挥，不限字数）</label>
          <textarea rows="2" placeholder="这个镜头的导演意图、节奏、情绪点，想写多少写多少" oninput="onShotChange('${s.id}','directorNote',this.value)">${esc(s.directorNote)}</textarea></div>
      </div>

      <!-- 环境与氛围（氛围不限字数） -->
      <div class="grid grid-2">
        <div class="field"><label>场景 / 环境</label>
          <input type="text" value="${esc(s.scene)}" placeholder="在什么环境" oninput="onShotChange('${s.id}','scene',this.value)"></div>
        <div class="field"><label>氛围 / 基调（不限字数）</label>
          <textarea rows="2" placeholder="整体情绪基调，如：温暖治愈 / 压抑窒息 / 孤独清冷" oninput="onShotChange('${s.id}','mood',this.value)">${esc(s.mood)}</textarea></div>
      </div>
      <div class="grid grid-2">
        <div class="field"><label>时长（秒）· 主镜头5s / 段落4s</label>
          <input type="number" min="1" step="1" value="${s.duration}" oninput="onShotChange('${s.id}','duration',+this.value)"></div>
      </div>

      <!-- 单镜头提示词预览 -->
      <div class="prompt-preview" id="preview-${s.id}"></div>

      <!-- 复盘折叠区（生成后回来填写） -->
      <details class="review-zone">
        <summary>
          <svg viewBox="0 0 24 24" width="14" height="14" fill="none" stroke="#B45309" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 12a9 9 0 109-9 9 9 0 00-9 9z"/><path d="M12 7v5l3 3"/></svg>
          复盘（生成后填写）
        </summary>
        <div class="grid grid-2">
          <div class="field"><label>生成结果</label>
            <select onchange="onShotChange('${s.id}','reviewResult',this.value)">
              <option value="" ${!s.reviewResult ? 'selected' : ''}>未复盘</option>
              <option ${s.reviewResult === '满意' ? 'selected' : ''}>满意</option>
              <option ${s.reviewResult === '一般' ? 'selected' : ''}>一般</option>
              <option ${s.reviewResult === '翻车' ? 'selected' : ''}>翻车</option>
            </select></div>
        </div>
        <div class="field"><label>问题记录（哪里穿帮/不好）</label>
          <textarea rows="2" placeholder="如：脸崩了、声音变了、场景变了" oninput="onShotChange('${s.id}','reviewIssue',this.value)">${esc(s.reviewIssue)}</textarea></div>
        <div class="field"><label>改进方向（下次怎么写）</label>
          <textarea rows="2" placeholder="如：面部写全、音色注明一致" oninput="onShotChange('${s.id}','reviewFix',this.value)">${esc(s.reviewFix)}</textarea></div>
      </details>
    </div>`;
  }

  /** HTML 转义，防止用户输入 < > 破坏页面 */
  function esc(t) {
    return String(t == null ? '' : t).replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
  }


  /* =========================================================
     四、提示词生成（核心 · 人物/创意向 · 逐条）
     - 有值才拼入、不重复（字段为空自动跳过）
     - 自动标注镜头编号，引用前面镜头，防面部/服装/声音穿帮
     ========================================================= */
  function genPrompt(s, idx) {
    const p = state.project;
    const parts = [];

    /* 1) 镜头语言：风格 + 景别 + 运镜 */
    if (p.style) parts.push(`${p.style}风格`);
    if (s.sceneSize) parts.push(`${s.sceneSize}镜头`);
    if (s.cameraMove && s.cameraMove !== '固定') parts.push(s.cameraMove);

    /* 2) 人物：面部(face) + 外貌(look) + 角色(subject) —— 面部、外貌必须进提示词 */
    if (s.subject || s.look || s.face) {
      const who = s.subject || '一位人物';
      const desc = [s.face, s.look].filter(Boolean).join('，');
      parts.push(desc ? `人物：${desc}的${who}` : `人物：${who}`);
    }

    /* 3) 表演：动作(action) + 情绪(emotion) + 台词 —— 动作、情绪必须进提示词 */
    if (s.action) parts.push(s.action);
    if (s.emotion) parts.push(s.emotion);
    if (s.dialogue) parts.push(`台词「${s.dialogue}」`);

    /* 4) 动作导演：表演指导 */
    if (s.actionDirector) parts.push(`表演指导：${s.actionDirector}`);

    /* 5) 环境：场景 + 光线 + 构图 */
    if (s.scene) parts.push(`场景：${s.scene}`);
    if (s.lighting) parts.push(`${s.lighting}光`);
    if (s.composition) parts.push(`${s.composition}构图`);

    /* 6) 氛围(mood) + 导演描述 + 平台 + 时长 —— 氛围必须进提示词 */
    if (s.mood) parts.push(`氛围：${s.mood}`);
    if (s.directorNote) parts.push(`导演意图：${s.directorNote}`);
    if (p.platform && p.platform.indexOf('竖屏') >= 0) parts.push('9:16竖屏');
    if (s.duration) parts.push(`${s.duration}秒`);

    /* 7) 防穿帮引用：标注镜头编号 + 引用前面镜头（面部/服装/音色一致） */
    if (idx !== undefined && idx >= 0) {
      if (idx === 0) {
        /* 第1镜作为全片基准 */
        parts.push('人物面部、服装、音色作为全片基准');
      } else {
        /* 第2镜起：列出前面所有镜头编号，让 AI 对齐 */
        const prevs = [];
        for (let k = 1; k <= idx; k++) prevs.push(k);
        parts.push(`人物面部、服装、音色与镜头${prevs.join('、')}保持一致，防止面部与声音变化`);
      }
    }

    return parts.join('，');
  }

  /** 生成单镜头提示词并显示预览（含镜头编号标注 + 防穿帮引用高亮） */
  function genOne(id, idx) {
    const s = state.shots.find(x => x.id === id);
    if (!s) return;
    const full = genPrompt(s, idx);
    /* 把防穿帮引用句单独高亮显示，方便确认 */
    const refPart = (idx >= 0)
      ? (idx === 0 ? '人物面部、服装、音色作为全片基准'
                   : `人物面部、服装、音色与前面镜头保持一致，防止面部与声音变化`)
      : '';
    const base = full.replace('，' + refPart, ''); /* 去掉尾部引用句，单独高亮 */
    const box = document.getElementById('preview-' + id);
    box.innerHTML = `<span class="tag">【镜头${idx + 1} · ${esc(s.name || '未命名')}】</span>${esc(base)}<br><span class="ref">▲ ${esc(refPart)}</span>`;
    box.classList.add('show');
    toast('已生成提示词');
  }

  /** 复制单镜头提示词（含镜头编号标注） */
  function copyOne(id, idx) {
    const s = state.shots.find(x => x.id === id);
    if (!s) return;
    copyText(`【镜头${idx + 1}】${genPrompt(s, idx)}`);
  }

  function copyText(text) {
    if (navigator.clipboard && navigator.clipboard.writeText) {
      navigator.clipboard.writeText(text).then(() => toast('已复制，去 AI 工具单独生成')).catch(() => fallbackCopy(text));
    } else { fallbackCopy(text); }
  }
  function fallbackCopy(text) {
    const ta = document.createElement('textarea');
    ta.value = text; document.body.appendChild(ta); ta.select();
    try { document.execCommand('copy'); toast('已复制，去 AI 工具单独生成'); }
    catch (e) { toast('复制失败，请手动选择'); }
    document.body.removeChild(ta);
  }


  /* =========================================================
     五、升级版脚本总结（模块3）
     ========================================================= */
  function renderSummary() {
    const p = state.project;
    const shots = state.shots;
    const body = document.getElementById('summaryBody');
    if (!shots.length) { body.innerHTML = '<p class="summary-text">暂无分镜，先在上方添加。</p>'; return; }

    const totalDur = shots.reduce((a, s) => a + (+s.duration || 0), 0);
    const sizeCount = {};
    shots.forEach(s => { sizeCount[s.sceneSize] = (sizeCount[s.sceneSize] || 0) + 1; });
    const whoSet = new Set(shots.map(s => s.subject.trim()).filter(Boolean));
    const avg = (totalDur / shots.length).toFixed(1);

    const n = shots.length;
    const seg = (a, b) => shots.slice(a, b).map((s, i) => s.name || `镜头${i + 1}`).join(' → ');
    const structure = n === 1 ? seg(0, 1)
      : n === 2 ? seg(0, 1) + ' | ' + seg(1, 2)
      : seg(0, 1) + ' | ' + seg(1, n - 1) + ' | ' + seg(n - 1, n);

    let rhythm = '适中';
    if (avg < 3) rhythm = '偏快（适合高燃/快剪）';
    else if (avg > 8) rhythm = '偏慢（适合氛围/文艺）';

    body.innerHTML = `
      <div class="stat-row">
        <div class="stat"><div class="v">${shots.length}</div><div class="k">分镜总数</div></div>
        <div class="stat"><div class="v">${totalDur}s</div><div class="k">总时长</div></div>
        <div class="stat"><div class="v">${whoSet.size}</div><div class="k">登场角色</div></div>
        <div class="stat"><div class="v">${p.style || '—'}</div><div class="k">整体风格</div></div>
      </div>
      <div class="summary-text">
        <p><b>叙事结构：</b>${esc(structure)}</p>
        <p><b>节奏：</b>${rhythm}（平均单镜 ${avg}s）；目标 ${p.totalDuration || '—'}s，当前 ${totalDur}s ${p.totalDuration && Math.abs(totalDur - p.totalDuration) >= 3 ? '（与目标偏差较大，建议调整单镜时长）' : ''}</p>
        <p><b>拍摄格式：</b>${esc(p.platform || '—')}</p>
        ${p.brief ? `<p><b>故事梗概：</b>${esc(p.brief)}</p>` : ''}
      </div>
      <div class="chart-wrap">${sizeChart(sizeCount)}</div>`;
  }

  /** 内联 SVG 横向柱状图：景别分布（铁律3：手写 SVG，不引图表库） */
  function sizeChart(sizeCount) {
    const entries = Object.entries(sizeCount);
    if (!entries.length) return '';
    const max = Math.max(...entries.map(e => e[1]));
    const barW = 220, rowH = 26, color = '#7C3AED';
    let y = 0, bars = '';
    entries.forEach(([k, v]) => {
      const w = Math.round(barW * v / max);
      bars += `
        <text x="0" y="${y + 16}" font-size="13" fill="#6B7280">${esc(k)}</text>
        <rect x="70" y="${y + 4}" width="${w}" height="16" rx="5" fill="${color}" opacity="0.9"/>
        <text x="${70 + w + 8}" y="${y + 16}" font-size="12" fill="#1F2430" font-weight="700">${v}</text>`;
      y += rowH;
    });
    return `
      <svg viewBox="0 0 360 ${y}" width="100%" style="max-width:360px" role="img" aria-label="景别分布图">
        ${bars}
      </svg>
      <div style="font-size:12px;color:#6B7280;margin-top:4px;">▲ 景别分布（柱状图）</div>`;
  }


  /* =========================================================
     六、脚本诊断分析（模块4 · 人物向 · 生成前）
     ========================================================= */
  function renderAnalysis() {
    const shots = state.shots;
    const body = document.getElementById('analysisBody');
    const items = [];

    shots.forEach((s, i) => {
      const no = `镜头${i + 1}「${s.name || '未命名'}」`;
      if (!s.subject.trim()) items.push({ t: 'problem', h: `${no} 人物不明确`, d: '未填写「人物/角色」，AI 不知道画面里是谁。' });
      if (!s.face.trim()) items.push({ t: 'problem', h: `${no} 面部特征未描述`, d: '没有脸型/五官，同一角色跨镜头极易"面部穿帮"（脸对不上）。建议补面部特征。' });
      if (!s.look.trim()) items.push({ t: 'problem', h: `${no} 外貌服装未描述`, d: '没有发型/穿搭，AI 生成的服装会随机，跨镜头可能"换装"。' });
      if (!s.action.trim()) items.push({ t: 'problem', h: `${no} 动作表演缺失`, d: '没有动作，人物会呆站、画面无内容。' });
      if (!s.emotion.trim()) items.push({ t: 'suggest', h: `${no} 表情情绪缺失`, d: '情绪词决定表演感染力，补上（如"若有所思"）能大幅提升成片。' });
      if (!s.scene.trim()) items.push({ t: 'problem', h: `${no} 场景环境缺失`, d: '未说明环境，AI 会随机生成背景。' });
      if (!s.lighting) items.push({ t: 'suggest', h: `${no} 光线未指定`, d: '光线决定质感，建议补上（柔光/侧光/逆光等）。' });
      if (!s.mood.trim()) items.push({ t: 'suggest', h: `${no} 氛围基调缺失`, d: '补一个情绪基调词（温暖/压抑/孤独）让画面更有叙事感。' });
      if (!s.actionDirector.trim()) items.push({ t: 'suggest', h: `${no} 动作导演未填写`, d: '自由写一句表演指导（怎么演、节奏快慢），AI 对动作的理解会更到位。' });
      if (s.duration <= 1) items.push({ t: 'suggest', h: `${no} 时长过短`, d: '1秒内很难完成一个完整表演，建议主镜头 5s、段落 4s。' });
      if (s.sceneSize === '特写' && ['移镜头','摇镜头','环绕','升降'].includes(s.cameraMove)) {
        items.push({ t: 'problem', h: `${no} 运镜与景别冲突`, d: `特写镜头用「${s.cameraMove}」易跑焦/晃，特写建议用固定或跟镜头。` });
      }
    });

    /* 相邻镜头景别跳变过大 */
    for (let i = 0; i < shots.length - 1; i++) {
      const order = ['远景','全景','中景','近景','特写','大特写'];
      const a = order.indexOf(shots[i].sceneSize), b = order.indexOf(shots[i + 1].sceneSize);
      if (a >= 0 && b >= 0 && Math.abs(a - b) >= 3) {
        items.push({ t: 'suggest', h: `镜头${i + 1} → 镜头${i + 2} 景别跳变过大`,
          d: `从「${shots[i].sceneSize}」直接切到「${shots[i + 1].sceneSize}」可能生硬，建议中间加过渡景别。` });
      }
    }

    /* 角色一致性检查：同一人物多镜头，面部/外貌需统一（防面部穿帮） */
    const byWho = {};
    shots.forEach((s, i) => {
      const w = s.subject.trim();
      if (w) (byWho[w] = byWho[w] || []).push(i);
    });
    Object.entries(byWho).forEach(([who, idxs]) => {
      if (idxs.length <= 1) return;
      const faces = idxs.map(i => shots[i].face.trim());
      const filledFace = faces.filter(Boolean);
      const uniqFace = [...new Set(filledFace)];
      const looks = idxs.map(i => shots[i].look.trim());
      const filledLook = looks.filter(Boolean);
      const uniqLook = [...new Set(filledLook)];
      /* 面部或外貌有空缺/不一致 → 提示穿帮风险 */
      if (filledFace.length < faces.length || uniqFace.length > 1 || filledLook.length < looks.length || uniqLook.length > 1) {
        items.push({ t: 'suggest', h: `角色「${who}」面部/外貌描述不一致`,
          d: `该角色出现在 ${idxs.map(i => '镜头' + (i + 1)).join('、')}，但面部特征或外貌描述缺失/不一致，AI 生成的同一人物可能"换脸/换装"。请统一各镜头描述。` });
      }
    });

    if (!items.length) {
      body.innerHTML = `<div class="diag-item good"><span class="diag-badge">通过</span><div class="diag-body">暂未发现明显问题，人物与叙事信息完整。记得逐条复制去 AI 工具单独生成。</div></div>`;
      return;
    }
    body.innerHTML = items.map(it => `
      <div class="diag-item ${it.t}">
        <span class="diag-badge">${it.t === 'problem' ? '问题' : '建议'}</span>
        <div class="diag-body"><b>${esc(it.h)}</b><br>${esc(it.d)}</div>
      </div>`).join('');
  }


  /* =========================================================
     七、复盘分析（模块5 · 生成后）
     ========================================================= */
  function renderReview() {
    const shots = state.shots;
    const body = document.getElementById('reviewBody');
    if (!shots.length) { body.innerHTML = '<p class="summary-text">暂无分镜。</p>'; return; }

    const reviewed = shots.filter(s => s.reviewResult).length;
    const flop = shots.filter(s => s.reviewResult === '翻车').length;
    const okCount = shots.filter(s => s.reviewResult === '满意').length;

    const badge = r => r === '翻车' ? 'badge-flop' : r === '一般' ? 'badge-mid' : r === '满意' ? 'badge-ok' : 'badge-none';

    const list = shots.map((s, i) => {
      const r = s.reviewResult || '未复盘';
      const extra = [];
      if (s.reviewIssue.trim()) extra.push(`问题：${s.reviewIssue.trim()}`);
      if (s.reviewFix.trim()) extra.push(`改进：${s.reviewFix.trim()}`);
      const extraHtml = extra.length ? `<div style="color:#6B7280;font-size:13px;">${esc(extra.join('；'))}</div>` : '';
      return `
        <div class="diag-item">
          <span class="diag-badge ${badge(r)}">${esc(r)}</span>
          <div class="diag-body"><b>镜头${i + 1} · ${esc(s.name || '未命名')}</b>${extraHtml}</div>
        </div>`;
    }).join('');

    let conclusion = '';
    if (flop > 0) {
      conclusion = `<div class="diag-item problem"><span class="diag-badge">注意</span><div class="diag-body">有 <b>${flop}</b> 个镜头翻车，建议优先查看上方标红的「问题/改进」记录，调整提示词后重新生成。</div></div>`;
    }

    body.innerHTML = `
      <div class="stat-row">
        <div class="stat"><div class="v">${reviewed}/${shots.length}</div><div class="k">已复盘</div></div>
        <div class="stat"><div class="v">${okCount}</div><div class="k">满意</div></div>
        <div class="stat"><div class="v" style="color:${flop ? '#E11D48' : '#0E9F6E'}">${flop}</div><div class="k">翻车</div></div>
        <div class="stat"><div class="v">${shots.length - reviewed}</div><div class="k">待复盘</div></div>
      </div>
      ${conclusion}
      ${list}`;
  }


  /* =========================================================
     八、「待完善提示」置顶区（铁律5 适配）
     ========================================================= */
  function renderTodo() {
    const shots = state.shots;
    const bar = document.getElementById('todoBar');
    const issues = [];
    shots.forEach((s, i) => {
      const missing = [];
      if (!s.subject.trim()) missing.push('人物');
      if (!s.face.trim()) missing.push('面部');
      if (!s.look.trim()) missing.push('外貌');
      if (!s.action.trim()) missing.push('动作');
      if (!s.emotion.trim()) missing.push('情绪');
      if (!s.scene.trim()) missing.push('场景');
      if (!s.lighting) missing.push('光线');
      if (!s.mood.trim()) missing.push('氛围');
      if (missing.length) issues.push(`镜头${i + 1}「${s.name || '未命名'}」缺：<b>${missing.join('、')}</b>`);
    });
    if (issues.length) {
      bar.className = 'todo-bar warn';
      bar.innerHTML = `
        <svg class="todo-ico" viewBox="0 0 24 24" fill="none" stroke="#B45309" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M10.29 3.86L1.82 18a2 2 0 001.71 3h16.94a2 2 0 001.71-3L13.71 3.86a2 2 0 00-3.42 0z"/><line x1="12" y1="9" x2="12" y2="13"/><line x1="12" y1="17" x2="12.01" y2="17"/></svg>
        <div><div class="todo-title">待完善提示</div><ul>${issues.map(x => '<li>' + x + '</li>').join('')}</ul></div>`;
    } else {
      bar.className = 'todo-bar ok';
      bar.innerHTML = `
        <svg class="todo-ico" viewBox="0 0 24 24" fill="none" stroke="#0E9F6E" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 11.08V12a10 10 0 11-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/></svg>
        <div><div class="todo-title">人物信息完整</div><ul><li>所有分镜人物信息已填齐，可逐条生成提示词。</li></ul></div>`;
    }
  }


  /* =========================================================
     九、备份与恢复（铁律2）
     ========================================================= */
  function exportJSON() {
    const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
    const a = document.createElement('a');
    a.href = URL.createObjectURL(blob);
    const d = new Date();
    const dateStr = `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}`;
    a.download = `分镜脚本备份_${dateStr}.json`;
    a.click();
    URL.revokeObjectURL(a.href);
    toast('已导出备份');
  }

  function importJSON(input) {
    const file = input.files && input.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = () => {
      try {
        const d = JSON.parse(reader.result);
        if (!d || !d.project || !Array.isArray(d.shots)) throw new Error('格式不正确');
        state = d;
        state.__v = DATA_VERSION;
        saveData();
        init();
        toast('导入成功');
      } catch (e) { toast('导入失败：文件格式不正确'); }
    };
    reader.readAsText(file);
    input.value = '';
  }

  function clearData() {
    if (!confirm('确定要清空所有分镜数据吗？此操作不可撤销，建议先导出备份。')) return;
    if (!confirm('再次确认：真的要清空全部数据吗？')) return;
    state = { __v: DATA_VERSION, project: { title:'', type:'剧情短片', style:'', totalDuration:0, platform:'竖屏（抖音/快手/视频号）', brief:'' }, shots: [] };
    saveData();
    init();
    toast('已清空');
  }


  /* =========================================================
     十、提示浮层
     ========================================================= */
  let toastTimer;
  function toast(msg) {
    const t = document.getElementById('toast');
    t.textContent = msg;
    t.classList.add('show');
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => t.classList.remove('show'), 1800);
  }


  /* =========================================================
     十一、初始化
     ========================================================= */
  function init() {
    const p = state.project;
    document.getElementById('p_title').value = p.title || '';
    document.getElementById('p_type').value = p.type || '剧情短片';
    document.getElementById('p_style').value = p.style || '';
    document.getElementById('p_total').value = p.totalDuration || '';
    document.getElementById('p_platform').value = p.platform || '竖屏（抖音/快手/视频号）';
    document.getElementById('p_brief').value = p.brief || '';
    renderShots();
    renderSummary();
    renderAnalysis();
    renderReview();
    renderTodo();
    if (state.shots.length >= 30) {
      setTimeout(() => toast('已积累 ' + state.shots.length + ' 条分镜，建议导出备份'), 800);
    }
  }

  init();
  </script>
</body>
</html>
