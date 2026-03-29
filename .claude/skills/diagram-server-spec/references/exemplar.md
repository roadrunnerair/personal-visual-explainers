# 模範解答パターン

DELL PowerEdge R260 を例に、成功する図解の構造を示す。

---

## ページ全体の構成

```
ヘッダー（サーバー型番・用途・日付）
    │
タブナビゲーション（6タブ横並び・スクロール対応）
    │
タブコンテンツ（各タブ独立）
    ├─ ⚠️ 赤カード（判定ありの場合のみ・タブ上部に集約）
    └─ スペックカード群（2カラム or 1カラム）
```

---

## ヘッダー例

```html
<header class="bg-gradient-to-r from-slate-800 to-slate-600 text-white py-6">
  <div class="max-w-5xl mx-auto px-4">
    <div class="flex items-center gap-3 mb-1">
      <i data-lucide="server" class="w-7 h-7 text-blue-300"></i>
      <h1 class="text-2xl md:text-3xl font-bold">DELL PowerEdge R260 構成図解</h1>
    </div>
    <p class="text-slate-300 ml-10">3日後の自分が30秒で思い出すための構成メモ</p>
    <p class="text-slate-400 text-sm ml-10 mt-1">構成表取り込み日: 2026-03-27 ／ ホスト名: web-prod-01</p>
  </div>
</header>
```

---

## タブ3（ストレージ / RAID）の完全例

最も赤カードが多く出やすいタブ。

```html
<div id="tab3" class="tab-content">

  <!-- ⚠️ 赤カード: SPECIAL_PROC -->
  <div class="warning-card">
    <div class="warning-header">
      <i data-lucide="triangle-alert" class="w-5 h-5"></i>
      RAID設定は「F2」のシステムセットアップ画面から行う（最新サーバーの仕様）
    </div>
    <p class="warning-body">
      PERC H755など、最新のPowerEdgeサーバーにおけるRAID構築は、
      起動時のシステムセットアップ画面（F2）に統合されています。
      過去のサーバーで使われていた「Ctrl+R」の専用画面は使用しません。
    </p>
    <p class="warning-action">
      → 起動時にDELLロゴが表示されたら「F2」を押す。
      「Device Settings（デバイス設定）」をクリックし、RAIDコントローラの設定画面へ進む。
    </p>
  </div>

  <!-- ⚠️ 赤カード: CRITICAL -->
  <div class="warning-card">
    <div class="warning-header">
      <i data-lucide="triangle-alert" class="w-5 h-5"></i>
      RAID構築は「OSインストールより先」に必ず完了させること
    </div>
    <p class="warning-body">
      新しい仮想ディスク（RAID）を作成する際、対象となる物理ディスクは
      完全に初期化（消去）されます。OSインストール後にRAID設定を変更すると、
      インストールしたOSごとデータが消え去り、数時間のやり直し作業が発生します。
    </p>
    <p class="warning-action">
      → 順番：電源ON → 「F2」のDevice SettingsでRAID 1構築 → OSインストール。この順を絶対厳守すること。
    </p>
  </div>

  <!-- スペックカード群 -->
  <div class="grid grid-cols-1 md:grid-cols-2 gap-3">

    <div class="spec-card">
      <div class="spec-label">RAID コントローラー</div>
      <div class="spec-value">DELL PERC H355</div>
      <div class="term-explain">
        <p class="term-title">PERC とは？</p>
        <ul class="term-list">
          <li>DELL製RAIDコントローラーの名称。複数の物理ディスクをまとめて「1台の仮想ディスク」に見せる司令塔チップ。</li>
          <li>設定は起動時「F2」のシステムセットアップ画面 → Device Settings から行う。</li>
        </ul>
      </div>
    </div>

    <div class="spec-card">
      <div class="spec-label">構成</div>
      <div class="spec-value">RAID 1（ミラーリング）</div>
      <div class="term-explain">
        <p class="term-title">RAID 1 とは？</p>
        <ul class="term-list">
          <li>2 台の HDD に同じデータを書き込む「二重書き」。片方が壊れても生き残る。</li>
          <li>容量は 2 台分あっても使えるのは 1 台分。</li>
        </ul>
      </div>
    </div>

    <div class="spec-card">
      <div class="spec-label">ディスク</div>
      <div class="spec-value">2.4 TB SAS × 2 本</div>
      <div class="term-explain">
        <p class="term-title">SAS とは？</p>
        <ul class="term-list">
          <li>サーバー向けの高速・高耐久なストレージ接続規格。</li>
          <li>家庭用 PC の SATA より信頼性が高い。</li>
        </ul>
      </div>
    </div>

    <div class="spec-card">
      <div class="spec-label">キャッシュバッテリー</div>
      <div class="spec-value">あり（標準搭載）</div>
      <div class="term-explain">
        <p class="term-title">キャッシュバッテリーとは？</p>
        <ul class="term-list">
          <li>停電時に RAID コントローラーの書きかけデータを守る小型バッテリー。</li>
          <li>これがないと停電でデータが壊れるリスクがある。</li>
        </ul>
      </div>
    </div>

  </div>
</div>
```

---

## タブ5（電源 / 筐体）の完全例

シングル電源の場合の赤カード表示。

```html
<div id="tab5" class="tab-content">

  <!-- ⚠️ 赤カード: SINGLE -->
  <div class="warning-card">
    <div class="warning-header">
      <i data-lucide="triangle-alert" class="w-5 h-5"></i>
      シングル電源構成（冗長なし）
    </div>
    <p class="warning-body">
      電源ユニット（PSU）が 1 台のみです。PSU が故障するとサーバーが即停止します。
      R260 はシングル PSU が標準構成です。
    </p>
    <p class="warning-action">
      → 交換用 PSU の在庫確認・調達を構築開始前に行ってください。
    </p>
  </div>

  <div class="grid grid-cols-1 md:grid-cols-2 gap-3">

    <div class="spec-card">
      <div class="spec-label">電源ユニット</div>
      <div class="spec-value">600 W シングル</div>
      <div class="term-explain">
        <p class="term-title">シングル電源とは？</p>
        <ul class="term-list">
          <li>電源が 1 台だけの構成。コンセントが 1 本しかない状態。壊れたら即停止する。</li>
          <li>冗長構成（デュアル電源）は PSU が 2 台あり、1 台壊れても動き続ける。</li>
        </ul>
      </div>
    </div>

    <div class="spec-card">
      <div class="spec-label">フォームファクタ</div>
      <div class="spec-value">1U ラックマウント</div>
      <div class="term-explain">
        <p class="term-title">1U とは？</p>
        <ul class="term-list">
          <li>ラックに占める高さの単位。1U = 約 4.4 cm。</li>
          <li>ラック 42U なら 42 台入るのが目安。</li>
        </ul>
      </div>
    </div>

  </div>
</div>
```

---

## 赤カードがないタブの例（タブ2: CPU / メモリ）

問題なし = 赤カードなし、スペックカードのみ。

```html
<div id="tab2" class="tab-content">

  <!-- 赤カードなし（冗長・手順・リスクのいずれも該当しない） -->

  <div class="grid grid-cols-1 md:grid-cols-2 gap-3">

    <div class="spec-card">
      <div class="spec-label">CPU</div>
      <div class="spec-value">Intel Xeon E-2434 × 1</div>
      <div class="term-explain">
        <p class="term-title">Xeon とは？</p>
        <ul class="term-list">
          <li>サーバー向けの Intel CPU。一般向けの Core i シリーズより長時間稼働・信頼性重視の設計。</li>
        </ul>
      </div>
    </div>

    <div class="spec-card">
      <div class="spec-label">コア / スレッド</div>
      <div class="spec-value">4 コア / 8 スレッド</div>
      <div class="term-explain">
        <ul class="term-list">
          <li>コア = 実際の処理ユニット数。</li>
          <li>スレッド = 同時に処理できる作業の数（ハイパースレッドで倍になる）。</li>
        </ul>
      </div>
    </div>

    <div class="spec-card">
      <div class="spec-label">RAM</div>
      <div class="spec-value">32 GB ECC（16 GB × 2）</div>
      <div class="term-explain">
        <p class="term-title">ECC とは？</p>
        <ul class="term-list">
          <li>エラー訂正機能付きメモリ。ビット反転エラーを自動修復する。</li>
          <li>サーバーでは必須と言っていい機能。一般 PC には通常搭載されていない。</li>
        </ul>
      </div>
    </div>

    <div class="spec-card">
      <div class="spec-label">空きスロット</div>
      <div class="spec-value">2 スロット（4 スロット中）</div>
      <div class="term-explain">
        <ul class="term-list">
          <li>将来 RAM を増設できる空き。最大 128 GB まで拡張可能（32 GB × 4）。</li>
        </ul>
      </div>
    </div>

  </div>
</div>
```

---

## 成功パターンまとめ

| 要素 | 推奨パターン |
|------|------------|
| 赤カード | タブ上部に集約、「なぜ」と「→ アクション」を必ず書く |
| 用語解説 | `term-title` + `term-list` 形式で統一。見出しなし項目は `term-list` のみでも可 |
| カード配置 | **全カード必ず** `grid-cols-1 md:grid-cols-2 gap-3` で囲む（例外なし） |
| 赤カードなしのタブ | 何も追加しない（「問題なし」の表示も不要） |
| アイコン | サーバー系は `server` / `hard-drive` / `cpu` / `network` / `zap` |
