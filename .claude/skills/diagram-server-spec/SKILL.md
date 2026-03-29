---
name: diagram-server-spec
description: サーバー構成表（Excel・構成情報）を「3日後の自分が30秒で思い出せる」HTMLに変換するスキル。「構成表を図解して」「サーバースペックを整理して」「DELL R260の構成をまとめて」「サーバー構成を図解して」と依頼された際に使用します。6タブメニュー形式で構成を整理し、⚠️赤カードで注意項目を強調表示します。
---

# Diagram Server Spec

サーバー構成表を**3日後の自分が30秒で思い出せる** HTML に変換する。インフラエンジニア向け。専門用語は知っているが細部を忘れた状態での参照用。

---

## ワークフロー

### Phase 0: 構成情報の読み込み

入力形式に応じて取得する:

| 形式 | 方法 |
|------|------|
| ファイル（Excel/CSV/テキスト） | `Read` で取得 |
| テキスト貼り付け | そのまま解析 |
| URL | `WebFetch` で取得 |

**全行を漏れなく読む。** 行数が多くても省略しない。

---

### Phase 1: 6グループへの分類

構成情報を6グループに仕分ける。キーワード対応表 → [references/group-mapping.md](references/group-mapping.md)

---

### Phase 2: 用語解説を作成

各グループの技術用語に「新卒の社会人にも分かる説明」を用意する。

形式: `専門用語 ＝ やさしい言葉（たとえ）`

例:

| 専門用語 | やさしい説明 |
|---------|------------|
| RAID 1 | HDD を 2 台使って同じデータを二重書き。「バックアップ内蔵の仕組み」 |
| シングル電源 | 電源が 1 台だけ。壊れたら即サーバーダウン（コンセントが 1 本しかない状態） |
| iDRAC | DELL 専用のリモート管理ポート。OS が起動していなくてもネット越しに操作できる「非常口」 |
| PERC | DELL 製 RAID コントローラーの名称。RAID 設定は BIOS ではなく専用画面で行う |

---

### Phase 3: ⚠️ 赤カード判定

全項目を3つのフラグで判定する。詳細ルール → [references/warning-rules.md](references/warning-rules.md)

| フラグ | 条件 | 例 |
|-------|------|-----|
| `SINGLE` | 冗長構成がない | シングル電源・単一 NIC・RAID なし |
| `SPECIAL_PROC` | 標準と異なる手順が必要 | CTRL+R で起動 PERC 画面・専用ツール経由 |
| `CRITICAL` | 初回見落としで復旧困難 | iDRAC IP は OS 前に設定・RAID 構築順 |

---

### Phase 4: HTML 生成

> 図解生成時は [references/group-mapping.md](references/group-mapping.md) と [references/output-format.md](references/output-format.md) を参照すること。

1. Tailwind CSS CDN + Lucide icon を使用（絵文字禁止）
2. 6タブ横並びメニューを実装（JavaScript でタブ切り替え）
3. 各タブ内の**一番上**に ⚠️ 赤カードを集約表示
4. 各項目カードに用語解説を付与
5. スマホでも読みやすいレスポンシブ対応

**HTML 詳細** → [references/html-structure.md](references/html-structure.md)

---

### Phase 5: セルフレビュー

生成後に以下を確認する:

- [ ] 全 6 タブに最低 1 項目あるか
- [ ] 赤カード判定の漏れはないか（特に電源・NIC・RAID 冗長性）
- [ ] 用語解説が「新卒でも分かる」レベルか
- [ ] 赤カードに「なぜ問題か」と「何をすべきか」が書いてあるか

---

## 品質チェックリスト

### 必須

- [ ] 6 タブが全て表示・切り替えできる
- [ ] ⚠️ 赤カードが各タブ上部に集約されている（該当なしなら非表示）
- [ ] 全項目に「専門用語 ＝ やさしい説明」がある
- [ ] SINGLE / SPECIAL_PROC / CRITICAL の 3 条件を全て判定した

### デザイン

- [ ] Lucide icon を使用（絵文字禁止）
- [ ] タブ切り替えが動作する
- [ ] スマホでも読みやすい

---

## 模範解答

具体的な HTML 構造と成功パターン → [references/exemplar.md](references/exemplar.md)
