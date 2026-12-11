# template-item-details-kaitori

モラタメ（moratame.net）の買取商品詳細ページ用 HTML テンプレートと、そのテンプレートに商品情報を流し込んで HTML を自動生成する JAPAN AI エージェント用システムプロンプトを管理するリポジトリです。

## ファイル構成

| パス | 内容 |
| --- | --- |
| `kaitori-template.html` | 買取商品詳細ページのベース HTML テンプレート |
| `kaitori.css` | テンプレート独自のスタイル（クラス名は `kaitori-` 接頭辞） |
| `kaitori.js` | アコーディオン開閉処理（Vanilla JS、jQuery 非依存） |
| `japan-ai-system-prompt.md` | JAPAN AI エージェント用のシステムプロンプト。末尾にベース HTML テンプレートを含む |
| `output/` | エージェントで生成した HTML の出力サンプル |
| `output/商品リスト.md` | `output/` 内のファイル名と商品名の対応表 |
| `.claude/rules/` | Claude Code 用のルール（このリポジトリの運用ルール） |
| `.cursor/rules/` | Cursor 形式（`.mdc`）のルール。`.claude/rules/` と同じ内容 |

## HTML 生成の流れ

1. JAPAN AI のエージェント「モラタメ買取商品詳細HTML自動生成」に、`japan-ai-system-prompt.md` をシステムプロンプトとして設定する
2. 商品名を入力する（KV 画像の URL・枚数を指定することも可能）
3. エージェントがメーカー公式サイトや EC サイトから商品情報を調べ、テンプレートに当てはめた HTML 全体と参照 URL 一覧を出力する
4. 出力サンプルとして残す場合は `output/` に `連番-商品名の英字.html` で保存し、`output/商品リスト.md` に追記する

情報源の優先順位、アコーディオン項目の選び方、変更してはいけない共通パーツなどのルールは `japan-ai-system-prompt.md` に記載しています。

## テンプレートを修正するとき

- **`kaitori-template.html` と `japan-ai-system-prompt.md` 内のテンプレートは同じ内容です。** どちらかを変更したら、もう一方にも反映してください。
- テンプレートは CSS・JS を本番サーバーの絶対パスで読み込んでいます。
  - `https://image.moratame.net/images/detail/kaitori/styles/kaitori.css`
  - `https://image.moratame.net/images/detail/kaitori/scripts/kaitori.js`

  そのため、手元の `kaitori.css` / `kaitori.js` を修正しても、サーバー上のファイルを差し替えるまでテンプレートや生成 HTML の表示には反映されません。
- スタイリングやマークアップを修正するときは、リポジトリ直下の `design/` にあるデザインカンプを参照します（現在リポジトリに `design/` はないため、作業時に配置してください）。

## 開発の運用（Claude Code）

このリポジトリは基本的に [Claude Code](https://docs.claude.com/ja/docs/claude-code/overview) で運用します。

`.claude/rules/` のルールは Claude Code が自動で読み込みます。

| ルール | 内容 |
| --- | --- |
| `design-comp.md` | スタイリング・マークアップ・レイアウトの指示があったら `design/` のデザインカンプを参照する |
| `git-commit.md` | `commit` と入力すると、確認なしで関心ごとに分割し、gitmoji + 日本語件名でコミットする |

コミットメッセージの例:

```
✨ おふろBOXをPC2列レイアウトにする
💄 カード背景に合わせて余白を調整
🔥 未使用の画像ファイルを削除
```

### ルールを変更するとき

ルールは `.claude/rules/*.md`（Claude Code 用）と `.cursor/rules/*.mdc`（Cursor 用）の 2 か所で同じ内容を管理しています。どちらかを変更したら、もう一方にも同じ変更を反映してください。ルールの追加・削除・リネームも同様です。

`.mdc` には Cursor 用のフロントマター（`description` / `alwaysApply`）があり、`.md` にはありません。違いはそこだけです。

Claude Code にルールを変更させる場合は、各ルールに同期の指示が書いてあるため、両方とも自動で更新されます。手で編集するときは、片方だけ変更しないように注意してください。
