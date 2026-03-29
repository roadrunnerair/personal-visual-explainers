# HTML 構造ガイド

## 基本テンプレート

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>【サーバー型番】構成図解</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://unpkg.com/lucide@latest"></script>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500;700&display=swap" rel="stylesheet">
  <style>
    body { font-family: 'Noto Sans JP', sans-serif; }

    /* タブ */
    .tab-btn {
      padding: 0.5rem 1rem;
      border-bottom: 3px solid transparent;
      font-weight: 500;
      color: #6b7280;
      cursor: pointer;
      white-space: nowrap;
      transition: all 0.15s;
    }
    .tab-btn.active {
      border-bottom-color: #2563eb;
      color: #1d4ed8;
    }
    .tab-btn:hover:not(.active) {
      color: #374151;
      border-bottom-color: #d1d5db;
    }
    .tab-content { display: none; }
    .tab-content.active { display: block; }

    /* ⚠️ 赤カード */
    .warning-card {
      background: #fff1f2;
      border: 2px solid #ef4444;
      border-radius: 0.75rem;
      padding: 1rem 1.25rem;
      margin-bottom: 1rem;
    }
    .warning-header {
      display: flex;
      align-items: center;
      gap: 0.5rem;
      font-weight: 700;
      color: #dc2626;
      font-size: 1rem;
      margin-bottom: 0.5rem;
    }
    .warning-body {
      color: #374151;
      font-size: 0.9rem;
      margin-bottom: 0.25rem;
    }
    .warning-action {
      color: #7f1d1d;
      font-size: 0.875rem;
      font-weight: 500;
    }

    /* 用語解説 */
    .term-explain {
      background: linear-gradient(135deg, #eff6ff 0%, #dbeafe 100%);
      border-left: 4px solid #3b82f6;
      padding: 0.75rem 1rem;
      border-radius: 0.5rem;
      margin-top: 0.5rem;
    }
    .term-title {
      font-weight: 700;
      color: #1e40af;
      margin-bottom: 0.4rem;
      font-size: 0.875rem;
    }
    .term-list {
      list-style: disc;
      padding-left: 1.25rem;
      margin: 0;
      font-size: 0.875rem;
      color: #1e40af;
    }
    .term-list li {
      margin-bottom: 0.25rem;
    }

    /* スペックカード */
    .spec-card {
      background: white;
      border: 1px solid #e5e7eb;
      border-radius: 0.75rem;
      padding: 1rem 1.25rem;
      overflow-wrap: break-word;
      word-break: break-word;
    }
    .spec-label {
      font-size: 0.75rem;
      font-weight: 600;
      color: #6b7280;
      text-transform: uppercase;
      letter-spacing: 0.05em;
    }
    .spec-value {
      font-size: 0.95rem;
      font-weight: 600;
      color: #111827;
      margin-top: 0.25rem;
      overflow-wrap: break-word;
      word-break: break-word;
      line-height: 1.5;
    }

    /* メモ入力欄 */
    .spec-memo-wrapper {
      margin-top: 0.75rem;
      padding-top: 0.625rem;
      border-top: 1px dashed #e5e7eb;
    }
    .spec-memo {
      width: 100%;
      font-size: 0.75rem;
      color: #374151;
      border: 1px solid #e5e7eb;
      border-radius: 0.375rem;
      padding: 0.375rem 0.5rem;
      outline: none;
      background: #f9fafb;
      font-family: inherit;
      transition: border-color 0.15s, background 0.15s;
      box-sizing: border-box;
    }
    .spec-memo:focus {
      border-color: #93c5fd;
      background: #fff;
      box-shadow: 0 0 0 2px rgba(59,130,246,0.08);
    }
    .spec-memo::placeholder { color: #d1d5db; }
    .spec-memo:not(:placeholder-shown) {
      background: #fffbeb;
      border-color: #fcd34d;
    }
  </style>
</head>
<body class="bg-gray-50">

  <!-- ヘッダー -->
  <header class="bg-gradient-to-r from-slate-800 to-slate-600 text-white py-6">
    <div class="max-w-5xl mx-auto px-4">
      <div class="flex items-center gap-3 mb-1">
        <i data-lucide="server" class="w-7 h-7 text-blue-300"></i>
        <h1 class="text-2xl md:text-3xl font-bold">【サーバー型番】構成図解</h1>
      </div>
      <p class="text-slate-300 ml-10 text-sm">3日後の自分が30秒で思い出すための構成メモ</p>
      <p class="text-slate-400 text-sm ml-10 mt-1">使用用途：【用途】 ／ 【RAID構成】 ／ 【電源構成】</p>
    </div>
  </header>
  <!-- ※ 使用用途は構成表に記載がある場合はその値を使う。記載なし → 「使用用途：未設定」 -->

  <!-- タブナビゲーション -->
  <div class="bg-white border-b sticky top-0 z-10 shadow-sm">
    <div class="max-w-5xl mx-auto px-4">
      <div class="flex overflow-x-auto gap-1" id="tab-nav">
        <button class="tab-btn active" onclick="showTab('tab1', this)">
          <i data-lucide="cpu" class="w-4 h-4 inline mr-1"></i>骨格と頭脳
        </button>
        <button class="tab-btn" onclick="showTab('tab2', this)">
          <i data-lucide="hard-drive" class="w-4 h-4 inline mr-1"></i>作業机と本棚
        </button>
        <button class="tab-btn" onclick="showTab('tab3', this)">
          <i data-lucide="zap" class="w-4 h-4 inline mr-1"></i>心臓・外装
        </button>
        <button class="tab-btn" onclick="showTab('tab4', this)">
          <i data-lucide="settings" class="w-4 h-4 inline mr-1"></i>性格とルール
        </button>
        <button class="tab-btn" onclick="showTab('tab5', this)">
          <i data-lucide="network" class="w-4 h-4 inline mr-1"></i>遠隔リモコン
        </button>
        <button class="tab-btn" onclick="showTab('tab6', this)">
          <i data-lucide="shield-check" class="w-4 h-4 inline mr-1"></i>保険と配送ルート
        </button>
      </div>
    </div>
  </div>

  <!-- メインコンテンツ -->
  <main class="max-w-5xl mx-auto px-4 py-6">

    <!-- タブ1: 骨格と頭脳 -->
    <div id="tab1" class="tab-content active">
      <!-- ⚠️ 赤カード（該当する場合のみ） -->
      <!-- <div class="warning-card"> ... </div> -->
      <!-- スペックカード群 -->
    </div>

    <!-- タブ2〜6: 同じ構造 -->

  </main>

  <script>
    function showTab(tabId, btn) {
      document.querySelectorAll('.tab-content').forEach(el => el.classList.remove('active'));
      document.querySelectorAll('.tab-btn').forEach(el => el.classList.remove('active'));
      document.getElementById(tabId).classList.add('active');
      btn.classList.add('active');
    }
    function initMemos() {
      document.querySelectorAll('.spec-card').forEach(card => {
        const labelEl = card.querySelector('.spec-label');
        if (!labelEl) return;
        if (card.querySelector('.spec-memo-wrapper')) return;
        const key = 'memo-' + labelEl.textContent.trim();
        const wrapper = document.createElement('div');
        wrapper.className = 'spec-memo-wrapper';
        const input = document.createElement('input');
        input.type = 'text';
        input.className = 'spec-memo';
        input.placeholder = '上司コメント・メモを入力...';
        input.value = localStorage.getItem(key) || '';
        input.addEventListener('input', () => {
          if (input.value) {
            localStorage.setItem(key, input.value);
          } else {
            localStorage.removeItem(key);
          }
        });
        wrapper.appendChild(input);
        card.appendChild(wrapper);
      });
    }
    lucide.createIcons();
    initMemos();
  </script>
</body>
</html>
```

---

## ⚠️ 赤カードの使い方

赤カードは各タブコンテンツの**一番上**に配置する。複数ある場合は縦に並べる。

```html
<!-- 作業机と本棚（tab2）の赤カード例 - RAID設定の特殊手順 -->
<div id="tab2" class="tab-content">

  <!-- 赤カード: SPECIAL_PROC -->
  <div class="warning-card">
    <div class="warning-header">
      <i data-lucide="triangle-alert" class="w-5 h-5"></i>
      RAID 設定は専用画面で行う（BIOS では不可）
    </div>
    <p class="warning-body">PERC コントローラーの RAID 構築は、通常の BIOS 設定画面には表示されません。</p>
    <p class="warning-action">→ 起動時に「Ctrl+R」を押して PERC 設定画面を開く。</p>
  </div>

  <!-- 赤カード: CRITICAL -->
  <div class="warning-card">
    <div class="warning-header">
      <i data-lucide="triangle-alert" class="w-5 h-5"></i>
      RAID 構築は OS インストール前に完了すること
    </div>
    <p class="warning-body">OS インストール後に RAID レベルを変更するとディスクが初期化されます。</p>
    <p class="warning-action">→ 電源 ON → PERC 設定 → RAID 構築 → OS インストール の順を守る。</p>
  </div>

  <!-- スペックカード群（赤カードの後に配置） -->
  ...
</div>
```

---

## カード幅のルール

- テキストの長さに関わらず、全スペックカードを `grid grid-cols-1 md:grid-cols-2 gap-3` の中に入れる
- 長いテキストは折り返して表示する（全幅カードにしない）
- 例外は赤カード（`warning-card`）のみ。赤カードは全幅とする
- 各 spec-card の下部にメモ入力欄が自動生成される（initMemos()による）
  入力内容は localStorage に自動保存。同じURLで開き直すと内容が残る。

---

## スペックカードの使い方

全カードを **必ず** `grid grid-cols-1 md:grid-cols-2 gap-3` で囲む（例外なし）。

```html
<div class="grid grid-cols-1 md:grid-cols-2 gap-3">

  <div class="spec-card">
    <div class="spec-label">RAID コントローラー</div>
    <div class="spec-value">DELL PERC H355</div>
    <div class="term-explain">
      <p class="term-title">PERC とは？</p>
      <ul class="term-list">
        <li>DELL サーバー専用の RAID コントローラー。複数ディスクをまとめる「交通整理係」。</li>
        <li>設定は BIOS ではなく起動時「Ctrl+R」で開く専用画面で行う。</li>
      </ul>
    </div>
  </div>

  <div class="spec-card">
    <div class="spec-label">総 RAM</div>
    <div class="spec-value">64 GB ECC</div>
    <div class="term-explain">
      <p class="term-title">ECC とは？</p>
      <ul class="term-list">
        <li>エラー訂正機能付きメモリ。ビット反転エラーを自動修復する。</li>
        <li>サーバーでは必須。一般 PC には通常搭載されていない。</li>
      </ul>
    </div>
  </div>

</div>
```

---

## サーバー向け Lucide icon

| 用途 | アイコン名 |
|------|----------|
| サーバー全体 | `server` |
| CPU | `cpu` |
| ストレージ | `hard-drive` |
| ネットワーク | `network` |
| 電源 | `zap` |
| 冗長・冗長なし | `shield-check` / `shield-x` |
| 警告 | `triangle-alert` |
| 設定・特記 | `settings` |
| 情報 | `info` |
| チェック | `check-circle` |
| 温度・冷却 | `thermometer` |
| ラック | `layers` |

使用例:
```html
<i data-lucide="server" class="w-6 h-6 text-slate-600"></i>
<i data-lucide="triangle-alert" class="w-5 h-5 text-red-500"></i>
<i data-lucide="shield-x" class="w-5 h-5 text-red-400"></i>
```
