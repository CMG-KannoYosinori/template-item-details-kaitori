# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 概要

モラタメ（moratame.net）の買取商品詳細ページ用 HTML テンプレートと、商品名からそのページの HTML を自動生成する JAPAN AI エージェント用システムプロンプト（`japan-ai-system-prompt.md`）を管理するリポジトリ。ビルド・lint・テストはなく、package.json もない。静的な HTML / CSS / JS / Markdown のみ。

## ファイル間の依存関係（変更時に必ず意識すること）

- **`kaitori-template.html` と `japan-ai-system-prompt.md` 末尾の「ベースHTMLテンプレート」は完全に同一。** 片方を変更したら、もう片方にも同じ変更を入れる。照合コマンド:
  ```sh
  awk '/^```html$/{c++; if(c==2){f=1; next}} f&&/^```$/{f=0} f' japan-ai-system-prompt.md | diff - kaitori-template.html
  ```
  （プロンプト内の 1 つ目の ```html ブロックはアコーディオン 1 項目分の例で、2 つ目がテンプレート全体）
- **テンプレートは CSS・JS を本番サーバーの絶対パスで読み込む**（`https://image.moratame.net/images/detail/kaitori/styles/kaitori.css` と `.../scripts/kaitori.js`）。手元の `kaitori.css` / `kaitori.js` は配信元のソースで、修正してもサーバーに反映されるまでブラウザ表示は変わらない。
- **プロンプトのマークアップ規則、`kaitori.css`、`kaitori.js` は同じクラス名と DOM 構造に依存している。** クラス名や構造を変えるときは 3 つ（とテンプレート）をそろえて変更する。
  - アコーディオン 1 項目は `div.kaitori-accordion_box > dt.kaitori-accordion + dd.kaitori-accordion_menu`。`kaitori.js` は `dt` の `nextElementSibling` で `dd` を取るため、`dt` と `dd` は直接隣り合わせにする。
  - 初期の開閉状態は `dd` の `open` クラスで決まり、JS が読み込み時に `dt` の `is-open` をそれに合わせる。プロンプトの方針は「原則すべて開いた状態」。
  - 独自クラスは `kaitori-` 接頭辞を付ける。`p13249` / `pjt--common` / `attention` などはサイト共通 CSS 側のクラスなので変更しない。
- KV・画像追加エリア・ボタン追加エリアの画像とボタンはダミーで、生成後に手動で差し替える。手で編集する範囲は `<!-- 画像追加エリア N ここから -->`〜`<!-- 画像追加エリア N ここまで -->`、`<!-- ボタン追加エリア N ここから -->`〜`<!-- ボタン追加エリア N ここまで -->` のコメントで囲み、構造用コメントの `<!-- X -->` / `<!-- /X -->` 形式とは書き分けている。これらのコメントはエージェントの出力に必ず残すよう、プロンプトのルールで指定している。テンプレート側でエリアの数や名前を変えたら、プロンプトのルール 2〜4 の記述も合わせて直す。
- `pjt--common` 内の `include_tpl` と送料関係費の注意事項は、プロンプトで「一切変更・削除しない」と指定している共通パーツ。テンプレート修正時もそのまま残す。

## output/

JAPAN AI エージェントで生成した HTML のサンプル。ファイル名は `連番-商品名の英字.html` で、`output/商品リスト.md` にファイル名と商品名の対応を追記する。サンプルは生成した時点のテンプレートに基づくので、テンプレートを変更すると既存サンプルと構造がずれることがある。

## ルール

`.claude/rules/`（デザインカンプ参照、commit 運用）は自動で読み込まれる。同じ内容を Cursor 用に `.cursor/rules/*.mdc` でも管理していて、違いは `.mdc` にある Cursor 用フロントマターだけ。ルールを変更・追加・削除するときは両方に反映する。`.cursor/rules/git-commit.mdc` は改行コードが CRLF なので、編集時に崩さない。
