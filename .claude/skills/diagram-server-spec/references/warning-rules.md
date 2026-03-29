# ⚠️ 赤カード判定ルール

## 3つの判定フラグ

---

### SINGLE：冗長構成なし

構成表に以下のキーワードや状態が含まれる場合に判定する:

| 検出パターン | リスク |
|-----------|--------|
| 電源ユニット × 1 / シングル電源 / 1PSU | 電源故障でサーバーが即停止 |
| NIC × 1 / 単一 NIC / チーミングなし | NIC 故障でネットワーク断 |
| RAID 0 / RAID なし / HDD × 1 | ディスク 1 台故障でデータ消失 |
| RAID バッテリーなし / キャッシュ保護なし | 停電時に RAID キャッシュデータが破損するリスク |
| ファン冗長なし | ファン故障時に熱停止リスク |

**赤カード表示形式:**

```html
<div class="warning-card">
  <div class="warning-header">
    <i data-lucide="triangle-alert"></i>
    <span>シングル電源構成</span>
  </div>
  <p class="warning-body">電源ユニットが 1 台のみです。故障時はサーバーが即停止します。</p>
  <p class="warning-action">→ 交換用 PSU の在庫確認・調達を事前に行ってください。</p>
</div>
```

---

### SPECIAL_PROC：標準と異なる手順が必要

以下の条件に該当する場合に判定する:

| 条件 | 例 |
|------|-----|
| 専用ツールが必要 | DELL OMSA、PERCCLI、iDRAC GUI、SAS-IRCU |
| BIOS ではなく専用設定画面 | CTRL+R（PERC 画面）、Lifecycle Controller |
| ファームウェア更新が前提 | iDRAC アップデート後でないと設定不可 |
| 特定の起動順序が必要 | PXE ブート → iDRAC 設定 → OS 導入の順 |
| OS 上での RAID 操作禁止 | fdisk / diskpart での直接操作不可 |
| ライセンス認証が絡む手順 | iDRAC Enterprise ライセンス有効化 |

**赤カード表示形式:**

```html
<div class="warning-card">
  <div class="warning-header">
    <i data-lucide="triangle-alert"></i>
    <span>RAID設定は「F2」のシステムセットアップ画面から行う（最新サーバーの仕様）</span>
  </div>
  <p class="warning-body">PERC H755など、最新のPowerEdgeサーバーにおけるRAID構築は、
    起動時のシステムセットアップ画面（F2）に統合されています。
    過去のサーバーで使われていた「Ctrl+R」の専用画面は使用しません。</p>
  <p class="warning-action">→ 起動時にDELLロゴが表示されたら「F2」を押す。
    表示されたメニューから「Device Settings（デバイス設定）」をクリックし、
    RAIDコントローラの設定画面へ進む。</p>
</div>
```

---

### CRITICAL：初回作業で見落とすと復旧困難

以下の条件に該当する場合に判定する:

| 条件 | 例 |
|------|-----|
| 設定後の変更が大幅に困難 | iDRAC IP は OS 起動後に変えにくい |
| 順序を間違えるとデータ消失 | RAID 構築前に OS を入れるとディスク初期化 |
| 電源 ON 前に確認必須 | ケーブル接続順・ジャンパ設定 |
| 1 回の設定ミスで再構築が必要 | RAID レベルの誤設定（変更にはデータ消去が伴う） |
| 特定の順序でしか初期化できない | PERC コントローラーの foreign state 解除 |

**赤カード表示形式:**

```html
<div class="warning-card">
  <div class="warning-header">
    <i data-lucide="triangle-alert"></i>
    <span>RAID構築は「OSインストールより先」に必ず完了させること</span>
  </div>
  <p class="warning-body">新しい仮想ディスク（RAID）を作成する際、対象となる物理ディスクは
    完全に初期化（消去）されます。OSインストール後にRAID設定を変更すると、
    インストールしたOSごとデータが消え去り、数時間のやり直し作業が発生します。</p>
  <p class="warning-action">→ 順番：電源ON → 「F2」のDevice SettingsでRAID 1構築
    → OSインストール。この順を絶対厳守すること。</p>
</div>
```

---

## 判定フローチャート

```
構成表の全項目を読む
    │
    ├─ 電源・NIC・RAID の冗長性を確認 ──→ 冗長なし？ → SINGLE フラグ
    │
    ├─ 設定手順を確認 ─────────────────→ 専用ツール/特殊手順？ → SPECIAL_PROC フラグ
    │
    └─ 初回作業リスクを確認 ────────────→ 見落とし復旧困難？ → CRITICAL フラグ
```

## 赤カード表示ルール

1. 各タブの**一番上**に赤カードを集約表示する
2. 赤カードには必ず「なぜ問題か」と「何をすべきか（→ アクション）」を書く
3. 該当なしの場合は赤カードを表示しない（グレーアウトや空欄も不要）
4. 複数フラグが重複しても、1 項目につき 1 枚の赤カードにまとめる
