# SaaSの代わりになるオープンソース（日本語）

有料のSaaSの代わりに、自分のサーバーで動かせるオープンソースのソフトウェアを、カテゴリ別にまとめた一覧です。[ossalt.jp](https://ossalt.jp/) の掲載データ（391件・29カテゴリ）から、毎日自動で作っています。

- 各カテゴリの中は、GitHubのスターが多い順です。★ はスター数です。
- 「ソース公開型」は、ソースコードは公開されていても、OSIが承認したオープンソースのライセンスではないものです。
- 「詳細」は ossalt.jp のページで、日本語対応・Docker・メンテナンス状況・セキュリティ評価などを確認できます。

最終更新：2026-12-23

## データ

| ファイル | 内容 |
| --- | --- |
| [data/tools.json](data/tools.json) | 全ツール（JSON） |
| [data/tools.csv](data/tools.csv) | 全ツール（CSV・UTF-8。代替対象と quick_start は「\|」区切り） |
| [data/categories.json](data/categories.json) | カテゴリ |

主な項目：`description_ja`（日本語の説明）、`alternative_to`（代わりになるSaaS）、`license` と `license_osi_approved`（OSI承認なら true、ソース公開型なら false）、`ja_ui`（画面の日本語翻訳）、`ja_docs`（日本語のドキュメント）、`ja_evidence`（日本語対応の根拠にした GitHub のファイルか、公式の案内）、`docker`（Dockerでの導入）、`quick_start`（すぐ試せる方法：`compose`・`docker-run`・`helm`。リポジトリと README から自動で判定）、`stars`、`last_commit`、`scorecard`（OpenSSF Scorecard、0〜10）、`maintenance`（メンテナンス状況、0〜100）、`ossalt_url`（ossalt.jp のページ）。

`null`（CSVでは空欄）は「確認できていない」という意味で、「非対応」という意味ではありません。メンテナンス状況は、点数が出ないときに `label` で理由（集計中・アーカイブ済みなど）を示します。

## 目次

- [ノート・ドキュメント](#note-docs)（32）
- [チャット・コミュニケーション](#communication)（13）
- [プロジェクト管理](#project)（13）
- [データベース・表作成](#database)（10）
- [CMS・コンテンツ管理](#cms)（7）
- [アクセス解析・プロダクト分析](#analytics)（13）
- [監視・エラー追跡](#observability)（18）
- [認証・パスワード管理](#security)（28）
- [開発・デプロイ基盤](#devtools)（46）
- [業務自動化](#automation)（12）
- [ファイル管理・写真](#files)（17）
- [デザイン・図解](#design)（12）
- [ローコード・BI](#nocode)（7）
- [マーケティング・フォーム](#marketing)（10）
- [カスタマーサポート](#support)（13）
- [予約・スケジュール](#scheduling)（4）
- [CRM・営業](#crm)（6）
- [PDF・文書処理](#documents)（8）
- [オフィス・グループウェア](#office)（7）
- [メール](#email)（9）
- [人事・勤怠・採用](#hr)（5）
- [会計・請求書・経費](#accounting)（14）
- [電子契約・法務](#legal)（5）
- [バックアップ](#backup)（5）
- [AI・LLM基盤](#ai)（38）
- [ビデオ会議・配信](#video)（18）
- [EC・決済](#ecommerce)（12）
- [翻訳](#translation)（4）
- [SEO・サイト分析](#seo)（5）

<a id="note-docs"></a>

## ノート・ドキュメント

社内Wikiやドキュメント共有を自前で運用するためのツール。

- [AFFiNE](https://github.com/toeverything/AFFiNE) — NotionとMiroを融合した次世代ナレッジベース。ドキュメントとホワイトボードを行き来でき、ローカルファーストでデータが手元に残る。 Notionの代わり／MIT（packages/backend 配下は別ライセンス）／★83,216／日本語の画面あり／[詳細](https://ossalt.jp/tools/affine/)
- [AppFlowy](https://github.com/AppFlowy-IO/AppFlowy) — NotionライクなAIワークスペース。プロジェクト管理・Wiki・ドキュメントを1つにまとめ、セルフホストでデータを自分の管理下に置ける。 Notionの代わり／AGPL-3.0／★80,712／日本語の画面あり／[詳細](https://ossalt.jp/tools/appflowy/)
- [Docusaurus](https://github.com/facebook/docusaurus) — Markdownからドキュメントサイトを作る。バージョン管理ができる。 GitBookの代わり／MIT／★66,988／日本語の画面あり／[詳細](https://ossalt.jp/tools/docusaurus/)
- [Memos](https://github.com/usememos/memos) — 思いつきを素早く残す軽量メモ。Dockerで数分で立ち上がる。 Flomoの代わり／MIT／★65,247／日本語の画面あり／[詳細](https://ossalt.jp/tools/memos/)
- [Joplin](https://github.com/laurent22/joplin) — 端末間で同期できるメモアプリ。同期サーバを自前で置けるため、内容を外部サービスに預けずに使える。 Evernoteの代わり／AGPL-3.0（サーバー版などは別ライセンス）／★57,782／日本語の画面あり／[詳細](https://ossalt.jp/tools/joplin/)
- [SiYuan](https://github.com/siyuan-note/siyuan) — ブロック単位で編集するノート。ローカル動作とDockerでのセルフホストに対応。 Notionの代わり／AGPL-3.0／★47,776／日本語の画面あり／[詳細](https://ossalt.jp/tools/siyuan/)
- [Logseq](https://github.com/logseq/logseq) — 箇条書きで書き、ページをリンクでつなぐノート。Markdownのファイルに残すOG版と、新しいデータベース版がある。 Obsidianの代わり／AGPL-3.0／★46,041／[詳細](https://ossalt.jp/tools/logseq/)
- [Outline](https://github.com/outline/outline) — チーム向けの高速なナレッジベース・社内Wiki。Markdown対応・リアルタイム共同編集で、Confluenceの代替として導入しやすい。 Confluenceの代わり／BUSL 1.1（ソース公開型）／★41,657／日本語の画面あり／[詳細](https://ossalt.jp/tools/outline/)
- [Trilium](https://github.com/TriliumNext/Trilium) — 階層構造で知識を積み上げる個人向けノート。自前の同期サーバを置ける。 Obsidianの代わり／AGPL-3.0／★39,572／日本語の画面あり／[詳細](https://ossalt.jp/tools/trilium/)
- [Karakeep](https://github.com/karakeep-app/karakeep) — リンク・メモ・画像・PDFをまとめて保存するブックマーク管理アプリ。Pocketの代替として、ページ全文の保存、全文検索、リストの共同利用、AIによる自動タグ付け（ローカルモデルにも対応）ができる。Pocketなどからのインポートに対応し、ブラウザ拡張とiOS・Androidアプリもある。 Pocketの代わり／AGPL-3.0／★31,347／日本語の画面あり／[詳細](https://ossalt.jp/tools/karakeep/)
- [Wiki.js](https://github.com/requarks/wiki) — Markdownで書けるWiki。細かい権限設定と多言語対応を備える。 Confluenceの代わり／AGPL-3.0／★29,511／[詳細](https://ossalt.jp/tools/wikijs/)
- [Docmost](https://github.com/docmost/docmost) — Confluence・Notion代替のコラボレーションWiki。リアルタイム共同編集・図表・権限管理を備えた社内文書基盤。 Notionの代わり／AGPL-3.0（ee 配下などは別ライセンス）／★22,698／日本語の画面あり／[詳細](https://ossalt.jp/tools/docmost/)
- [MkDocs](https://github.com/mkdocs/mkdocs) — 設定ファイルとMarkdownから文書サイトを作る。動作が軽い。 GitBookの代わり／BSD-2-Clause／★22,618／日本語の画面あり／[詳細](https://ossalt.jp/tools/mkdocs/)
- [BookStack](https://github.com/BookStackApp/BookStack) — 書籍のような階層でマニュアルを作るWiki。社内手順書の置き場に向く。 Confluenceの代わり／MIT／★19,185／日本語の画面あり／[詳細](https://ossalt.jp/tools/bookstack/)
- [Etherpad](https://github.com/ether/etherpad) — Googleドキュメントの代わりに使える、動作の軽い共同編集エディタ。複数人の入力がリアルタイムに反映され、書いた人ごとに色分けされるので、会議の議事録づくりに向く。 Google Docsの代わり／Apache-2.0／★18,676／日本語の画面あり／[詳細](https://ossalt.jp/tools/etherpad/)
- [VitePress](https://github.com/vuejs/vitepress) — Markdownから高速な文書サイトを作る。検索を内蔵する。 GitBookの代わり／MIT／★18,601／[詳細](https://ossalt.jp/tools/vitepress/)
- [La Suite Docs](https://github.com/suitenumerique/docs) — リアルタイムで共同編集できる文書エディタ。Notionの代替として、サブページでの整理、コメントと共有、権限の細かい設定、オフライン編集ができる。フランス政府の組織が開発し、KubernetesやDocker Composeでセルフホストできる。PDF出力などの一部の機能は、GPLのパッケージに依存する。 Notionの代わり／MIT／★17,050／[詳細](https://ossalt.jp/tools/la-suite-docs/)
- [FreshRSS](https://github.com/FreshRSS/FreshRSS) — 自前で運用できるRSSリーダー。複数端末で既読状態を同期できる。 Feedlyの代わり／AGPL-3.0／★16,829／日本語の画面あり／[詳細](https://ossalt.jp/tools/freshrss/)
- [Notesnook](https://github.com/streetwriters/notesnook) — Evernoteの代わりに使えるノートアプリ。ノートを端末側で暗号化してから同期するため、同期サーバーの管理者からも中身が見えない。同期サーバーは別のリポジトリで公開されていて自前でも動かせるが、開発元は「アルファ・サポートなし・手順書は未整備」としている。 Evernoteの代わり／GPL-3.0／★15,108／[詳細](https://ossalt.jp/tools/notesnook/)
- [wallabag](https://github.com/wallabag/wallabag) — Webページの本文だけを保存して、あとで読むためのアプリ。Pocketの代替として、記事の分類、AndroidとiOSのアプリ、ブラウザ拡張に対応する。PHP製で、セルフホストできる。 Pocketの代わり／MIT／★13,114／日本語の画面あり／[詳細](https://ossalt.jp/tools/wallabag/)
- [Shiori](https://github.com/go-shiori/shiori) — Webページを保存してオフラインでも読めるシンプルなブックマークツール。 Pocketの代わり／MIT／★11,902／日本語の画面あり／[詳細](https://ossalt.jp/tools/shiori/)
- [linkding](https://github.com/sissbruecker/linkding) — タグで整理できる、シンプルで軽いブックマーク管理。Pocketの代替として、ページのアーカイブ、ブラウザ拡張、REST API、Netscape形式のインポート・エクスポートに対応する。Djangoで作られ、Dockerで導入できる。 Pocketの代わり／MIT／★11,549／[詳細](https://ossalt.jp/tools/linkding/)
- [Blinko](https://github.com/blinkospace/blinko) — プライバシーを重視した、セルフホストのAIメモ。Markdownのカード形式でメモを残し、自然言語で検索できる。macOS・Windows・Android・Linuxのアプリがあり、Dockerで導入できる。Notionのような文書・データベースの統合ではなく、メモ中心の代替。 Notionの代わり／GPL-3.0／★11,322／日本語の画面あり／[詳細](https://ossalt.jp/tools/blinko/)
- [Miniflux](https://github.com/miniflux/v2) — Feedlyの代わりに使える、軽いRSSリーダー。機能をあえて絞ったシンプルな画面で、記事を読むことに集中できる。Go製。 Feedlyの代わり／Apache-2.0／★10,060／日本語の画面あり／[詳細](https://ossalt.jp/tools/miniflux/)
- [Anytype](https://github.com/anyproto/anytype-ts) — ローカル優先のノート。データは端末に保存され、端末間で同期される。 Notionの代わり／Any Source Available License（ソース公開型）／★9,241／[詳細](https://ossalt.jp/tools/anytype/)
- [CryptPad](https://github.com/cryptpad/cryptpad) — 文書・表計算・スライドを暗号化したまま共同編集する。サーバ側でも中身を読めない。 Google Docsの代わり／AGPL-3.0／★8,149／日本語の画面あり／[詳細](https://ossalt.jp/tools/cryptpad/)
- [HedgeDoc](https://github.com/hedgedoc/hedgedoc) — Markdownで共同編集できるメモ。URLを共有するだけで同時編集できる。 Google Docsの代わり／AGPL-3.0／★7,633／[詳細](https://ossalt.jp/tools/hedgedoc/)
- [SilverBullet](https://github.com/silverbulletmd/silverbullet) — Markdownをそのままデータベースとして扱うノート。ブラウザから使う。 Obsidianの代わり／MIT／★6,844／[詳細](https://ossalt.jp/tools/silverbullet/)
- [Standard Notes](https://github.com/standardnotes/app) — 長期保存を重視したメモ。内容を平文のテキストとして取り出せる。 Evernoteの代わり／AGPL-3.0／★6,778／日本語の画面あり／[詳細](https://ossalt.jp/tools/standard-notes/)
- [MediaWiki](https://github.com/wikimedia/mediawiki) — Wikipediaと同じエンジン。大規模な文書基盤を自前で運用できる。 Confluenceの代わり／GPL-2.0／★5,265／日本語の画面あり／[詳細](https://ossalt.jp/tools/mediawiki/)
- [XWiki](https://github.com/xwiki/xwiki-platform) — アプリケーション開発もできる高機能な企業向けWikiプラットフォーム。 Confluenceの代わり／LGPL-2.1／★1,356／日本語の画面あり／[詳細](https://ossalt.jp/tools/xwiki/)
- [Tracim](https://github.com/tracim/tracim) — 文書・かんばん・共同編集をまとめたコラボレーションプラットフォーム。 Confluenceの代わり／AGPL-3.0 / LGPL-3.0 / MIT（構成要素により異なる）／★274／日本語の画面あり／[詳細](https://ossalt.jp/tools/tracim/)

<a id="communication"></a>

## チャット・コミュニケーション

SlackやTeamsの代わりに、社内チャットを自社サーバで動かす。

- [Discourse](https://github.com/discourse/discourse) — 話題ごとにスレッドが整理されるフォーラム・コミュニティ基盤。 Circleの代わり／GPL-2.0／★48,217／日本語の画面あり／[詳細](https://ossalt.jp/tools/discourse/)
- [Rocket.Chat](https://github.com/RocketChat/Rocket.Chat) — ミッションクリティカルな用途向けの安全なチャット基盤。オンプレミス運用に対応し、Slack代替として組織内の会話を一元化できる。 Slack・Chatworkの代わり／MIT（ee/ 配下は別ライセンス）／★46,700／日本語の画面あり／[詳細](https://ossalt.jp/tools/rocket-chat/)
- [Mattermost](https://github.com/mattermost/mattermost) — 開発チーム向けのセキュアなコラボレーション基盤。Slackライクなチャットを自前のサーバーで運用でき、監査・コンプライアンス要件にも対応。 Slack・Chatworkの代わり／MIT / AGPL-3.0 / Apache-2.0（構成要素により異なる）／★39,889／日本語の画面あり／[詳細](https://ossalt.jp/tools/mattermost/)
- [Ntfy](https://github.com/binwiederhier/ntfy) — HTTP経由でスマホやPCへ通知を送れるシンプルな通知サービス。 Pushoverの代わり／Apache-2.0／★36,266／日本語の画面あり／[詳細](https://ossalt.jp/tools/ntfy/)
- [Zulip](https://github.com/zulip/zulip) — 話題ごとにスレッドが分かれるチャット。会話が流れず、非同期の議論に向く。 Slack・Chatworkの代わり／Apache-2.0／★26,542／日本語の画面あり／[詳細](https://ossalt.jp/tools/zulip/)
- [Gotify](https://github.com/gotify/server) — Pushoverの代わりに使える、シンプルなプッシュ通知のサーバー。サーバーやスクリプトからAPIでメッセージを送り、スマホのアプリやブラウザで受け取れる。 Pushoverの代わり／MIT／★16,602／[詳細](https://ossalt.jp/tools/gotify/)
- [NodeBB](https://github.com/NodeBB/NodeBB) — Node.js製のモダンなフォーラム・コミュニティプラットフォーム。 Circleの代わり／GPL-3.0／★15,268／日本語の画面あり／[詳細](https://ossalt.jp/tools/nodebb/)
- [Element](https://github.com/element-hq/element-web) — Matrixプロトコルのチャットクライアント。自前サーバ同士を連携できる。 Slack・Chatworkの代わり／AGPL-3.0 / GPL-3.0（商用ライセンスも選べる）／★13,715／日本語の画面あり／[詳細](https://ossalt.jp/tools/element/)
- [Flarum](https://github.com/flarum/framework) — 軽量でモダンなフォーラムソフトウェア。拡張機能で機能を追加できる。 Circleの代わり／MIT／★6,775／[詳細](https://ossalt.jp/tools/flarum/)
- [Synapse](https://github.com/element-hq/synapse) — Slackの代わりに社内チャットを自前で持つときの土台になる、Matrixのサーバー。利用者はElementなどのアプリから使う。ほかのMatrixのサーバーとの接続もできる。 Slackの代わり／AGPL-3.0／★4,895／[詳細](https://ossalt.jp/tools/synapse/)
- [Revolt](https://github.com/stoatchat/stoatchat) — Discordに近い操作感のチャット。サーバを自前で立てられる。 Discordの代わり／AGPL-3.0／★3,526／[詳細](https://ossalt.jp/tools/revolt/)
- [Nextcloud Talk](https://github.com/nextcloud/spreed) — Nextcloud上のビデオ会議とチャット。既存のNextcloudに追加できる。 Microsoft Teamsの代わり／AGPL-3.0／★2,244／日本語の画面あり／[詳細](https://ossalt.jp/tools/nextcloud-talk/)
- [Spacebar](https://github.com/spacebarchat/server) — Discord互換APIを実装したチャットサーバ。既存クライアントが使える。 Discordの代わり／AGPL-3.0／★2,234／日本語の画面あり／[詳細](https://ossalt.jp/tools/spacebar/)

<a id="project"></a>

## プロジェクト管理

タスク管理・課題管理を自前で。日本のチームの運用にも合わせやすい。

- [Plane](https://github.com/makeplane/plane) — Jira・Linearの代替となるモダンなプロジェクト管理ツール。課題管理・サイクル・ロードマップを備え、シンプルなUIで素早く導入できる。 Linearの代わり／AGPL-3.0／★64,615／日本語の画面あり／[詳細](https://ossalt.jp/tools/plane/)
- [Focalboard](https://github.com/mattermost-community/focalboard) — カンバンと表形式でタスクを管理する。Mattermostと統合できる。 Trello・Jootoの代わり／MIT / AGPL-3.0 / Apache-2.0（構成要素により異なる）／★26,586／日本語の画面あり／[詳細](https://ossalt.jp/tools/focalboard/)
- [Super Productivity](https://github.com/super-productivity/super-productivity) — サブタスク・タグ・カンバン・タイムボックス・時間記録を備えた、ToDoアプリ。JiraやGitHub、GitLab、Linearなどの課題と連携できる。データは端末に置く設計で、アカウントは不要。デスクトップ・モバイル・Webで使え、同期はDropbox・WebDAV・暗号化した同期サーバー（セルフホスト可）から選ぶ。TodoistなどのToDoアプリの代わりに使える。 Todoistの代わり／MIT／★24,839／日本語の画面あり／[詳細](https://ossalt.jp/tools/super-productivity/)
- [Wekan](https://github.com/wekan/wekan) — カンバン方式のタスク管理。日本語表示に対応し、Meteor製。 Trello・Jootoの代わり／MIT／★21,196／[詳細](https://ossalt.jp/tools/wekan/)
- [OpenProject](https://github.com/opf/openproject) — ガントチャートと課題管理を備えたプロジェクト管理。進捗の可視化が強い。 Jiraの代わり／GPL-3.0／★18,485／日本語の画面あり／[詳細](https://ossalt.jp/tools/openproject/)
- [Planka](https://github.com/plankanban/planka) — Trelloに近い操作感のカンバン。複数人の操作がリアルタイムで反映される。 Trello・Jootoの代わり／PLANKA Community License（ソース公開型）／★12,759／日本語の画面あり／[詳細](https://ossalt.jp/tools/planka/)
- [Leantime](https://github.com/Leantime/leantime) — 戦略から実行までを1つにするプロジェクト管理。時間記録も含む。 Basecampの代わり／AGPL-3.0／★12,245／日本語の画面あり／[詳細](https://ossalt.jp/tools/leantime/)
- [Kaneo](https://github.com/usekaneo/kaneo) — ボード・リスト・カレンダー・ガントで見られる、シンプルなプロジェクト管理。Linearの代替として、サブタスクや依存関係、コメント、時間記録、共有ワークスペース、GitHub連携、REST APIとMCPを備える。セルフホストできる。 Linearの代わり／MIT／★10,122／日本語の画面あり／[詳細](https://ossalt.jp/tools/kaneo/)
- [Kanboard](https://github.com/kanboard/kanboard) — 軽量なカンバン。PHPだけで動くため、小さなサーバでも扱える。 Trello・Jootoの代わり／MIT／★10,025／日本語の画面あり／[詳細](https://ossalt.jp/tools/kanboard/)
- [Vikunja](https://github.com/go-vikunja/vikunja) — 自分で所有できるタスク管理ツール。カンバン・ガント・リスト表示を備え、Asanaの代替としてチームのToDoを一元管理できる。 Asanaの代わり／AGPL-3.0／★6,457／日本語の画面あり／[詳細](https://ossalt.jp/tools/vikunja/)
- [Redmine](https://github.com/redmine/redmine) — 課題管理とガントチャートを備えた老舗のプロジェクト管理ツール。 Backlogの代わり／GPL-2.0／★6,118／日本語の画面あり／[詳細](https://ossalt.jp/tools/redmine/)
- [Taiga](https://github.com/taigaio/taiga-docker) — アジャイル開発向けプロジェクト管理。スクラム・カンバン・バックログ管理を備え、Jiraの代替として使える（複数リポジトリ構成、Dockerで導入）。 Jiraの代わり／MPL-2.0／★2,182／[詳細](https://ossalt.jp/tools/taiga/)
- [Trac](https://github.com/edgewall/trac) — 課題管理とWikiを組み合わせた老舗。シンプルで長期運用に向く。 Jiraの代わり／BSD-3-Clause／★548／日本語の画面あり／[詳細](https://ossalt.jp/tools/trac/)

<a id="database"></a>

## データベース・表作成

Airtableのような表形式のデータ管理を、社内に置く。

- [NocoDB](https://github.com/nocodb/nocodb) — Airtable代替の、ソース公開型のデータベース（OSI承認のオープンソースライセンスではない）。既存のDBをスプレッドシート風UIで操作でき、APIも自動生成される。 Airtableの代わり／Sustainable Use License（ソース公開型）／★65,769／日本語の画面あり／[詳細](https://ossalt.jp/tools/nocodb/)
- [SurrealDB](https://github.com/surrealdb/surrealdb) — グラフ・ドキュメント・リレーショナルを横断して扱えるデータベース。 Firebaseの代わり／BUSL 1.1（ソース公開型）／★33,479／[詳細](https://ossalt.jp/tools/surrealdb/)
- [Univer](https://github.com/dream-num/univer) — 表計算・文書・スライドを扱うオフィス基盤。Webアプリに埋め込める。 Google スプレッドシートの代わり／Apache-2.0／★32,754／日本語の画面あり／[詳細](https://ossalt.jp/tools/univer/)
- [NocoBase](https://github.com/nocobase/nocobase) — AI搭載のノーコード業務システム基盤。プラグイン型の拡張性で、社内の業務アプリを素早く構築できる。 Airtableの代わり／NocoBase License（ソース公開型）／★25,326／日本語の画面あり／[詳細](https://ossalt.jp/tools/nocobase/)
- [Teable](https://github.com/teableio/teable) — 表形式のデータベースをブラウザで作る。PostgreSQL上に保存される。 Airtableの代わり／AGPL-3.0／★22,114／日本語の画面あり／[詳細](https://ossalt.jp/tools/teable/)
- [APITable](https://github.com/apitable/apitable) — APIを軸にした、共同編集できるローコードのデータベース。Airtableの代替として、複数のビュー（表・ギャラリー・カンバン・ガントなど）、フォーム、行・列の権限、自動化を備える。このリポジトリはオープンソース版で、ホスト版と企業向けのセルフホスト版は別に提供されている。Dockerで導入でき、4CPU・8GBのメモリが推奨される。 Airtableの代わり／AGPL-3.0／★15,694／日本語の画面あり／[詳細](https://ossalt.jp/tools/apitable/)
- [Grist](https://github.com/gristlabs/grist-core) — 表形式のデータを扱いながら、計算式で自動化できる。セルフホストに対応。 Airtableの代わり／Apache-2.0／★12,240／[詳細](https://ossalt.jp/tools/grist/)
- [CouchDB](https://github.com/apache/couchdb) — HTTP APIでアクセスできるドキュメント指向データベース。 Firebaseの代わり／Apache-2.0／★7,028／[詳細](https://ossalt.jp/tools/couchdb/)
- [Baserow](https://github.com/baserow/baserow) — Airtable代替のノーコードデータベース。テーブル・フォーム・自動化を備え、クラウドでもセルフホストでも使える。 Airtableの代わり／MIT（premium/・enterprise/ 配下は別ライセンス）／★6,592／日本語の画面あり／[詳細](https://ossalt.jp/tools/baserow/)
- [Ethercalc](https://github.com/audreyt/ethercalc) — ブラウザで共同編集できる表計算。動作が軽く、同時編集に強い。 Google スプレッドシートの代わり／CPAL-1.0 / Artistic-2.0 / CC0-1.0 ほか（構成要素により異なる）／★3,071／[詳細](https://ossalt.jp/tools/ethercalc/)

<a id="cms"></a>

## CMS・コンテンツ管理

コーポレートサイトやブログの裏側を自前で持つ。

- [Ghost](https://github.com/TryGhost/Ghost) — WordPress代替のモダンなパブリッシング基盤。ブログ・メンバーシップ・ニュースレター配信を一体で運営できる。 WordPressの代わり／MIT／★56,082／[詳細](https://ossalt.jp/tools/ghost/)
- [Payload](https://github.com/payloadcms/payload) — TypeScript製のヘッドレスCMS。管理画面もコードから生成できる。 WordPressの代わり／MIT／★46,362／日本語の画面あり／[詳細](https://ossalt.jp/tools/payload/)
- [Directus](https://github.com/directus/directus) — あらゆるDBをヘッドレスCMS化するバックエンド基盤。Contentfulの代替として、管理画面とAPIをDBの上に自動生成する。 Contentfulの代わり／MSCL 1.0（ソース公開型）／★39,214／日本語の画面あり／[詳細](https://ossalt.jp/tools/directus/)
- [Grav](https://github.com/getgrav/grav) — WordPressの代わりに使える、データベースのいらないCMS。記事をMarkdownのファイルで管理し、動作が軽い。小さなサイトやドキュメントのサイトに向く。 WordPressの代わり／MIT／★15,751／日本語の画面あり／[詳細](https://ossalt.jp/tools/grav/)
- [WriteFreely](https://github.com/writefreely/writefreely) — noteの代わりに使える、シンプルなブログのソフト。Markdownで書くことに集中できる画面で、ActivityPubに対応し、Mastodonなどからフォローできる。 noteの代わり／AGPL-3.0／★5,314／[詳細](https://ossalt.jp/tools/writefreely/)
- [Cockpit](https://github.com/Cockpit-HQ/Cockpit) — APIファーストのヘッドレスCMS。コンテンツをJSON APIとして配信する。 WordPressの代わり／MIT／★763／[詳細](https://ossalt.jp/tools/cockpit-cms/)
- [Bolt](https://github.com/bolt/core) — WordPressの代わりに使える、Symfony製の軽いCMS。分かりやすい管理画面で、コンテンツの種類を自由に定義できる。 WordPressの代わり／MIT／★591／[詳細](https://ossalt.jp/tools/bolt-cms/)

<a id="analytics"></a>

## アクセス解析・プロダクト分析

Cookieに依存せず、計測データを自社に留める。

- [PostHog](https://github.com/PostHog/posthog) — プロダクト分析の定番OSS。イベント分析・ファネル・セッションリプレイ・A/Bテストまで一体で提供し、セルフホストでデータを外部に出さない。 Mixpanelの代わり／MIT（ee/ 配下は別ライセンス）／★41,741／[詳細](https://ossalt.jp/tools/posthog/)
- [Umami](https://github.com/umami-software/umami) — プライバシーファーストのアクセス解析。Cookie不要でGDPR対応、シンプルな管理画面でトラフィック・行動・コンバージョンを把握できる。 Google Analyticsの代わり／MIT／★40,930／日本語の画面あり／[詳細](https://ossalt.jp/tools/umami/)
- [Plausible](https://github.com/plausible/analytics) — Cookie不要の軽量アクセス解析。1ページのシンプルなダッシュボードで要点を押さえられ、プライバシー規制への対応が容易。 Google Analyticsの代わり／AGPL-3.0（extra/ 配下は別ライセンス）／★30,217／[詳細](https://ossalt.jp/tools/plausible/)
- [Matomo](https://github.com/matomo-org/matomo) — Google Analyticsの老舗代替。プライバシー重視でGDPR準拠の計測ができ、データの所有権を完全に手元に置ける。 Google Analyticsの代わり／GPL-3.0／★22,115／日本語の画面あり／[詳細](https://ossalt.jp/tools/matomo/)
- [Rybbit](https://github.com/rybbit-io/rybbit) — Cookieを使わない、プライバシー重視のウェブ・プロダクト分析。Google Analyticsの代替として、セッションやページビュー、ファネル、リテンション、ユーザーの導線、セッションリプレイ、リアルタイム表示ができる。ホスト版とセルフホストの両方がある。 Google Analyticsの代わり／AGPL-3.0／★13,520／日本語の画面あり／[詳細](https://ossalt.jp/tools/rybbit/)
- [OpenReplay](https://github.com/openreplay/openreplay) — 操作を録画して再生できるセッションリプレイ。障害調査に使える。 Hotjarの代わり／AGPL-3.0（ee/ 配下は別ライセンス）／★13,320／日本語の画面あり／[詳細](https://ossalt.jp/tools/openreplay/)
- [Fathom](https://github.com/usefathom/fathom) — プライバシーに配慮した解析ツール。シンプルな指標に絞っている。 Google Analyticsの代わり／MIT／★8,037／[詳細](https://ossalt.jp/tools/fathom/)
- [OpenPanel](https://github.com/openpanel-dev/openpanel) — ウェブとプロダクトの分析ができる、オープンソースの基盤。MixpanelやGoogle Analyticsの代替として、ファネル、コホート、セッションリプレイ、ダッシュボード、A/Bテストを備える。Cookieを使わない計測に対応し、セルフホストできる。 Mixpanelの代わり／AGPL-3.0／★7,408／[詳細](https://ossalt.jp/tools/openpanel/)
- [GoatCounter](https://github.com/arp242/goatcounter) — Cookieを使わない軽量なアクセス解析。個人情報を集めずに計測できる。 Google Analyticsの代わり／EUPL派生（独自条項）（ソース公開型）／★6,271／日本語の画面あり／[詳細](https://ossalt.jp/tools/goatcounter/)
- [Countly](https://github.com/Countly/countly-server) — モバイルとWebの利用状況を分析する。セルフホスト版がある。 Mixpanelの代わり／Countly Lite License（ソース公開型）／★5,925／日本語の画面あり／[詳細](https://ossalt.jp/tools/countly/)
- [Jitsu](https://github.com/jitsucom/jitsu) — 計測データを各ツールへ振り分ける基盤。データを自社に残せる。 Segmentの代わり／MIT／★5,162／[詳細](https://ossalt.jp/tools/jitsu/)
- [Ackee](https://github.com/electerious/Ackee) — Googleアナリティクスの代わりに使える、Node.js製の小さなアクセス解析。訪問者を個人として追跡しない作りで、必要な数字だけをシンプルな画面で見られる。 Google Analyticsの代わり／MIT／★4,736／[詳細](https://ossalt.jp/tools/ackee/)
- [RudderStack](https://github.com/rudderlabs/rudder-server) — Segmentの代わりに使える、顧客データの収集と配信の基盤。Webやアプリの行動データを集めて、データウェアハウスや各種のツールに送り分ける。 Segmentの代わり／Elastic License 2.0（ソース公開型）／★4,524／[詳細](https://ossalt.jp/tools/rudderstack/)

<a id="observability"></a>

## 監視・エラー追跡

障害の検知と原因追跡を、外部サービスに依存せず行う。

- [Uptime Kuma](https://github.com/louislam/uptime-kuma) — URLとポートの死活監視。日本語表示に対応し、通知先も多い。 Pingdomの代わり／MIT／★95,877／日本語の画面あり／[詳細](https://ossalt.jp/tools/uptime-kuma/)
- [Netdata](https://github.com/netdata/netdata) — Datadogの代わりに使える監視ツール。サーバーに入れるだけでCPU・メモリ・ディスクなどを自動で見つけ、秒単位のグラフで表示する。まず状況を把握したいときに向く。 Datadogの代わり／GPL-3.0／★81,977／[詳細](https://ossalt.jp/tools/netdata/)
- [Grafana](https://github.com/grafana/grafana) — 監視・可視化のデファクトスタンダード。メトリクス・ログ・トレースを統合したダッシュボードを構築でき、Datadogの代替となる。 Datadogの代わり／AGPL-3.0／★78,652／日本語の画面あり／[詳細](https://ossalt.jp/tools/grafana/)
- [Prometheus](https://github.com/prometheus/prometheus) — Datadogの代わりに使える、数値（メトリクス）の収集と保存の仕組み。多くのソフトが対応する事実上の標準で、問い合わせ言語PromQLで集計し、アラートを出せる。 Datadogの代わり／Apache-2.0／★68,437／[詳細](https://ossalt.jp/tools/prometheus/)
- [Sentry](https://github.com/getsentry/sentry) — Sentryのクラウド版の代わりに、同じSentryを自分のサーバーで動かすもの。アプリのエラーと性能の問題を記録して通知する。構成が大きく、運用には相応の資源が要る。 Sentryの代わり／FSL 1.1（ソース公開型）／★46,028／日本語の画面あり／[詳細](https://ossalt.jp/tools/sentry/)
- [SigNoz](https://github.com/SigNoz/signoz) — ログ・メトリクス・トレースを1つで扱う。OpenTelemetry準拠。 New Relicの代わり／MIT（ee/ と cmd/enterprise/ 配下は別ライセンス）／★32,876／[詳細](https://ossalt.jp/tools/signoz/)
- [Jaeger](https://github.com/jaegertracing/jaeger) — Datadogの分散トレーシングの代わりに使えるツール。複数のサービスにまたがる1つの処理の流れを記録し、どこで時間がかかっているかを特定できる。 Datadogの代わり／Apache-2.0／★23,581／[詳細](https://ossalt.jp/tools/jaeger/)
- [OpenObserve](https://github.com/openobserve/openobserve) — Rust製で軽いログ・メトリクス基盤。保存コストを抑えやすい。 Datadogの代わり／AGPL-3.0／★23,471／日本語の画面あり／[詳細](https://ossalt.jp/tools/openobserve/)
- [VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics) — Prometheus互換で資源効率の良い時系列データベース。 Datadogの代わり／Apache-2.0／★18,382／[詳細](https://ossalt.jp/tools/victoria-metrics/)
- [Cachet](https://github.com/cachethq/cachet) — Statuspageの代わりに使える、稼働状況のページを作るツール。サービスの障害やメンテナンスの予定を、利用者向けのページで知らせられる。 Statuspageの代わり／Cachet License（ソース公開型）／★15,275／[詳細](https://ossalt.jp/tools/cachet/)
- [Gatus](https://github.com/TwiN/gatus) — 設定ファイルで書く死活監視。ヘルスチェックとアラートを担う。 Pingdomの代わり／Apache-2.0／★13,180／[詳細](https://ossalt.jp/tools/gatus/)
- [HyperDX](https://github.com/hyperdxio/hyperdx) — ログ・トレース・メトリクス・セッションリプレイ・エラーを1つの画面で検索できる、オープンソースの監視基盤。Datadogの代替として、OpenTelemetryに対応し、アラートやダッシュボード、リアルタイム表示を備える。データの保管にClickHouse（セルフホストまたはClickHouse Cloud）が必要。オールインワンのDockerイメージで試せる。 Datadogの代わり／MIT／★10,157／[詳細](https://ossalt.jp/tools/hyperdx/)
- [Highlight](https://github.com/highlight/highlight) — セッションリプレイとエラー監視を兼ねるフルスタック可観測性ツール。 Datadogの代わり／Apache-2.0（一部は別ライセンス）／★9,404／[詳細](https://ossalt.jp/tools/highlight/)
- [Graylog](https://github.com/Graylog2/graylog2-server) — Splunkの代わりに使える、ログの集約と検索の基盤。多くのサーバーやアプリのログを1か所に集め、検索やアラート、ダッシュボードで扱える。 Splunkの代わり／SSPL 1.0（ソース公開型）／★8,196／[詳細](https://ossalt.jp/tools/graylog/)
- [Zabbix](https://github.com/zabbix/zabbix) — Datadogの代わりに使える、歴史の長い統合監視ツール。サーバーだけでなく、ネットワーク機器や仮想マシンなども含めて監視でき、アラートや画面での可視化も備える。 Datadogの代わり／AGPL-3.0／★6,715／日本語の画面あり／[詳細](https://ossalt.jp/tools/zabbix/)
- [Alerta](https://github.com/alerta/alerta) — PagerDutyの代わりに使える、アラートの集約ツール。複数の監視ツールから届くアラートを1つの画面にまとめ、重複をまとめて、対応状況を管理できる。 PagerDutyの代わり／Apache-2.0／★2,539／[詳細](https://ossalt.jp/tools/alerta/)
- [Bugsink](https://github.com/bugsink/bugsink) — Sentryの代わりに使える、軽いエラー追跡ツール。Sentryの仕組み（SDK）をそのまま使えるため、アプリ側をほとんど変えずに、小さな構成で自前に移せる。 Sentryの代わり／PolyForm Shield License 1.0.0（ソース公開型）／★2,265／[詳細](https://ossalt.jp/tools/bugsink/)
- [GlitchTip](https://github.com/burke-software/GlitchTip) — Sentry互換のエラー監視ツール。SentryのSDKがそのまま使え、エラーの収集・通知・アラートを自前で運用できる（本家開発はGitLab）。 Sentryの代わり／MIT／★217／[詳細](https://ossalt.jp/tools/glitchtip/)

<a id="security"></a>

## 認証・パスワード管理

ID基盤とパスワード保管庫。ここは自前運用の効果が大きい領域。

- [Vaultwarden](https://github.com/dani-garcia/vaultwarden) — Bitwarden互換のパスワード管理サーバー（非公式・Rust製）。公式Bitwardenクライアントがそのまま使え、軽量で自宅サーバーでも動く。 Bitwardenの代わり／AGPL-3.0／★73,184／[詳細](https://ossalt.jp/tools/vaultwarden/)
- [Headscale](https://github.com/juanfont/headscale) — Tailscaleの代わりに、接続を管理するサーバー（コントロールサーバー）を自分で動かすもの。各端末には公式のTailscaleのアプリを入れて使う。 Tailscaleの代わり／BSD-3-Clause／★47,159／[詳細](https://ossalt.jp/tools/headscale/)
- [Trivy](https://github.com/aquasecurity/trivy) — コンテナと依存関係の脆弱性を検査する。CIに組み込みやすい。 Snykの代わり／Apache-2.0／★41,265／[詳細](https://ossalt.jp/tools/trivy/)
- [Keycloak](https://github.com/keycloak/keycloak) — 認証・認可の定番OSS。シングルサインオン・多要素認証・ソーシャルログインを備え、Auth0の代替として自前のID基盤を構築できる。 Auth0の代わり／Apache-2.0／★38,472／日本語の画面あり／[詳細](https://ossalt.jp/tools/keycloak/)
- [Infisical](https://github.com/Infisical/infisical) — 環境変数と秘密情報を管理する。開発者向けの画面が使いやすい。 HashiCorp Vaultの代わり／MIT（ee/ 配下は別ライセンス）／★34,447／[詳細](https://ossalt.jp/tools/infisical/)
- [Nuclei](https://github.com/projectdiscovery/nuclei) — Burp Suiteの代わりに使える、テンプレート型の脆弱性スキャナー。検査の項目をYAMLで書き、コミュニティが公開する多くのテンプレートで既知の脆弱性を調べられる。 Burp Suiteの代わり／MIT／★33,943／[詳細](https://ossalt.jp/tools/nuclei/)
- [NetBird](https://github.com/netbirdio/netbird) — WireGuardを使った社内ネットワーク。端末を踏み台にせず接続できる。 Tailscaleの代わり／BSD-3-Clause / AGPL-3.0（構成要素により異なる）／★32,010／日本語の画面あり／[詳細](https://ossalt.jp/tools/netbird/)
- [KeePassXC](https://github.com/keepassxreboot/keepassxc) — ローカルで完結するパスワードマネージャ。クラウド同期に依存しない。 1Passwordの代わり／GPL-2.0 / GPL-3.0／★30,749／日本語の画面あり／[詳細](https://ossalt.jp/tools/keepassxc/)
- [Authelia](https://github.com/authelia/authelia) — リバースプロキシの前に置く認証。2要素認証をまとめて掛けられる。 Oktaの代わり／Apache-2.0／★29,978／日本語の画面あり／[詳細](https://ossalt.jp/tools/authelia/)
- [Authentik](https://github.com/goauthentik/authentik) — SSOとIDプロバイダをまとめる。SAMLやOIDCに対応する。 Oktaの代わり／MIT（authentik/enterprise/ 配下は別ライセンス）／★26,732／日本語の画面あり／[詳細](https://ossalt.jp/tools/authentik/)
- [SOPS](https://github.com/getsops/sops) — 設定ファイルの一部だけを暗号化する。Gitに置ける形で秘密を保つ。 HashiCorp Vaultの代わり／MPL-2.0／★24,097／[詳細](https://ossalt.jp/tools/sops/)
- [Semgrep](https://github.com/semgrep/semgrep) — SonarQubeの代わりに使える、ソースコードの静的解析ツール。危険な書き方やバグのパターンを検出し、検査のルールをコードに近い書き方で自作できる。 SonarQubeの代わり／LGPL-2.1／★18,398／[詳細](https://ossalt.jp/tools/semgrep/)
- [Wazuh](https://github.com/wazuh/wazuh) — Splunkの代わりに使える、セキュリティの監視基盤（SIEM・XDR）。端末に入れたエージェントから、侵入の検知、ログの監視、設定の点検などを行う。 Splunkの代わり／GPL-2.0（エンジンはAGPL-3.0）／★18,323／[詳細](https://ossalt.jp/tools/wazuh/)
- [Cryptomator](https://github.com/cryptomator/cryptomator) — クラウドに置くファイルを、手元で暗号化するデスクトップアプリ。Dropbox・Google Driveなど既存のクラウドと併用し、仮想ドライブとして使う（クラウドの置き換えではない）。Windows・macOS・Linuxに対応。GPL-3.0と、再販業者向けの商用ライセンスの二本立て。サーバーは不要。 Boxcryptorの代わり／GPL-3.0／★16,759／日本語の画面あり／[詳細](https://ossalt.jp/tools/cryptomator/)
- [OWASP ZAP](https://github.com/zaproxy/zaproxy) — Burp Suiteの代わりに使える、Webアプリの脆弱性の検査ツール。自動のスキャンと手動の検査の両方ができ、CIに組み込んで定期的に検査することもできる。 Burp Suiteの代わり／Apache-2.0／★16,553／日本語の画面あり／[詳細](https://ossalt.jp/tools/zap/)
- [CrowdSec](https://github.com/crowdsecurity/crowdsec) — 攻撃元を共有情報で判定して遮断する。コミュニティの知見を使える。 Cloudflareの代わり／MIT／★16,222／[詳細](https://ossalt.jp/tools/crowdsec/)
- [Zitadel](https://github.com/zitadel/zitadel) — Auth0の代わりに使える、IDとログインの管理基盤。パスキーや2要素認証、SSOに対応し、複数の組織（マルチテナント）を扱うサービスに向く。 Auth0の代わり／AGPL-3.0／★15,900／日本語の画面あり／[詳細](https://ossalt.jp/tools/zitadel/)
- [SuperTokens](https://github.com/supertokens/supertokens-core) — Auth0の代わりにアプリへ組み込む認証の基盤。メールとパスワード、ソーシャルログイン、セッション管理などを、自分のサーバーで動かせる。 Auth0の代わり／Apache-2.0（ee/ 配下は別ライセンス）／★15,341／[詳細](https://ossalt.jp/tools/supertokens/)
- [Casdoor](https://github.com/casdoor/casdoor) — Oktaの代わりに使える、シングルサインオンとIDの管理の基盤。OAuth 2.0・OIDC・SAMLなどに対応し、管理画面で利用者やアプリの設定ができる。 Oktaの代わり／Apache-2.0（ee/ 配下は別ライセンス）／★15,158／日本語の画面あり／[詳細](https://ossalt.jp/tools/casdoor/)
- [Logto](https://github.com/logto-io/logto) — OIDC準拠のID基盤。ログイン画面のカスタマイズがしやすい。 Auth0の代わり／MPL-2.0／★15,081／日本語の画面あり／[詳細](https://ossalt.jp/tools/logto/)
- [Ory Kratos](https://github.com/ory/kratos) — Auth0の代わりに使える、ログインと利用者管理の部品。画面を持たず、登録・ログイン・パスワード再設定などの処理をAPIで提供する。画面は自分たちで作る。 Auth0の代わり／Apache-2.0／★14,061／[詳細](https://ossalt.jp/tools/kratos/)
- [Grype](https://github.com/anchore/grype) — コンテナイメージの脆弱性を検査する。SBOMと組み合わせて使う。 Snykの代わり／Apache-2.0／★13,524／[詳細](https://ossalt.jp/tools/grype/)
- [Hanko](https://github.com/teamhanko/hanko) — Auth0の代わりに使える、パスキーを中心にした認証の基盤。パスワードを使わないログインを、既存のアプリに組み込みやすい作り。 Auth0の代わり／AGPL-3.0／★9,101／日本語の画面あり／[詳細](https://ossalt.jp/tools/hanko/)
- [Suricata](https://github.com/OISF/suricata) — ネットワークの侵入検知・防止のエンジン（IDS・IPS）。通信の中身を調べて攻撃の兆候を検出し、ネットワークのセキュリティの監視に使う。 Cloudflareの代わり／GPL-2.0／★7,072／[詳細](https://ossalt.jp/tools/suricata/)
- [Passbolt](https://github.com/passbolt/passbolt_api) — 1Passwordの代わりに使える、チーム向けのパスワード管理。パスワードを人やグループごとに権限を絞って共有でき、暗号化の鍵は利用者ごとに持つ。 1Passwordの代わり／AGPL-3.0／★6,282／日本語の画面あり／[詳細](https://ossalt.jp/tools/passbolt/)
- [DefectDojo](https://github.com/DefectDojo/django-DefectDojo) — Snykの代わりに使える、脆弱性の管理ツール。いろいろな検査ツールの結果を取り込んで1か所で管理し、重複をまとめて、修正の進み具合を追える。 Snykの代わり／BSD-3-Clause／★5,434／日本語の画面あり／[詳細](https://ossalt.jp/tools/defectdojo/)
- [Cerbos](https://github.com/cerbos/cerbos) — アプリの権限管理ロジックを切り出して扱う認可（authorization）エンジン。 Oktaの代わり／Apache-2.0／★4,696／[詳細](https://ossalt.jp/tools/cerbos/)
- [Dependency-Track](https://github.com/DependencyTrack/dependency-track) — Snykの代わりに使える、ソフトウェアの部品表（SBOM）の監視ツール。使っているライブラリを登録しておくと、新しく見つかった脆弱性に気づける。 Snykの代わり／Apache-2.0／★4,655／[詳細](https://ossalt.jp/tools/dependency-track/)

<a id="devtools"></a>

## 開発・デプロイ基盤

Gitホスティング、デプロイ、バックエンド。開発の土台を自前で。

- [Supabase](https://github.com/supabase/supabase) — Postgresベースの開発プラットフォーム。Firebaseの代替として、DB・認証・ストレージ・リアルタイムAPIを一体で提供する。 Firebaseの代わり／Apache-2.0／★116,276／[詳細](https://ossalt.jp/tools/supabase/)
- [Hoppscotch](https://github.com/hoppscotch/hoppscotch) — Postman代替のAPI開発環境。Web・デスクトップ・CLIで動作し、リクエストのテスト・コレクション管理を軽量にこなす。 Postmanの代わり／MIT／★81,204／日本語の画面あり／[詳細](https://ossalt.jp/tools/hoppscotch/)
- [code-server](https://github.com/coder/code-server) — VS Codeをブラウザで使う。サーバ上の資源で開発できる。 GitHub Codespacesの代わり／MIT／★80,139／日本語の画面あり／[詳細](https://ossalt.jp/tools/coder/)
- [Strapi](https://github.com/strapi/strapi) — Contentfulの代わりに使える、ヘッドレスCMS。管理画面でコンテンツの型を決めるとAPIが自動で作られ、Node.jsのコードで自由に拡張できる。 Contentfulの代わり／MIT（ee/ 配下などは別ライセンス）／★73,649／日本語の画面あり／[詳細](https://ossalt.jp/tools/strapi/)
- [Coolify](https://github.com/coollabsio/coolify) — Vercel・Heroku・Netlifyの代替となるセルフホストPaaS。静的サイト・DB・コンテナアプリを自分のVPSに簡単デプロイできる。 Vercelの代わり／Apache-2.0／★68,537／[詳細](https://ossalt.jp/tools/coolify/)
- [Traefik](https://github.com/traefik/traefik) — AWS API Gatewayの代わりにも使える、リバースプロキシ。DockerやKubernetesで動くサービスを自動で見つけて通信を振り分け、Let's EncryptでのHTTPSの設定も自動で行う。 AWS API Gatewayの代わり／MIT／★66,076／[詳細](https://ossalt.jp/tools/traefik/)
- [PocketBase](https://github.com/pocketbase/pocketbase) — Firebaseの代わりに使える、1つのファイルで動くバックエンド。データベース（SQLite）、認証、ファイルの保存、管理画面がそろい、個人開発や小さなアプリに向く。 Firebaseの代わり／MIT／★61,589／[詳細](https://ossalt.jp/tools/pocketbase/)
- [Meilisearch](https://github.com/meilisearch/meilisearch) — Algoliaの代わりに使える、導入の軽い全文検索エンジン。入力の間違いに強く、入力中に結果を出す検索を作りやすい。日本語の文章を単語に区切る仕組みも備える。 Algoliaの代わり／MIT（Enterprise Edition の部分は別ライセンス）／★60,304／[詳細](https://ossalt.jp/tools/meilisearch/)
- [Gitea](https://github.com/go-gitea/gitea) — 軽量な自前Gitホスティング。GitHubのコア機能（コード管理・Issue・PR・Actions相当のCI）を低スペックのサーバーでも動かせる。 GitHubの代わり／MIT／★59,723／日本語の画面あり／[詳細](https://ossalt.jp/tools/gitea/)
- [Appwrite](https://github.com/appwrite/appwrite) — Firebaseの代わりに使える、アプリのバックエンドの基盤。認証、データベース、ファイルの保存、サーバー側の関数などを、まとまったAPIと管理画面で使える。 Firebaseの代わり／BSD-3-Clause／★59,162／日本語の画面あり／[詳細](https://ossalt.jp/tools/appwrite/)
- [DBeaver](https://github.com/dbeaver/dbeaver) — 各種データベースに接続するGUIクライアント。無償版がある。 DataGripの代わり／Apache-2.0／★52,795／日本語の画面あり／[詳細](https://ossalt.jp/tools/dbeaver/)
- [Bruno](https://github.com/usebruno/bruno) — APIのリクエストをファイルで管理する。クラウドに依存しない。 Postmanの代わり／MIT／★48,970／[詳細](https://ossalt.jp/tools/bruno/)
- [Gogs](https://github.com/gogs/gogs) — 軽量なGitホスティング。1つのバイナリで動作し、資源の少ないサーバでも動く。 GitHubの代わり／MIT／★48,053／日本語の画面あり／[詳細](https://ossalt.jp/tools/gogs/)
- [Kong](https://github.com/Kong/kong) — AWS API Gatewayの代わりに使える、APIゲートウェイの定番。認証、利用回数の制限、ログの記録などを、プラグインでAPIの手前に追加できる。 AWS API Gatewayの代わり／Apache-2.0／★44,517／[詳細](https://ossalt.jp/tools/kong/)
- [Insomnia](https://github.com/Kong/insomnia) — Postmanの代わりに使える、APIのテストと設計のアプリ。REST、GraphQL、gRPC、WebSocketなどに対応し、リクエストをGitで管理することもできる。 Postmanの代わり／Apache-2.0／★40,229／[詳細](https://ossalt.jp/tools/insomnia/)
- [Dokploy](https://github.com/Dokploy/dokploy) — Paas風のデプロイ基盤を自前で持つ。DockerとGitから配備できる。 Vercelの代わり／Apache-2.0（/proprietary 部分は別ライセンス）／★39,167／[詳細](https://ossalt.jp/tools/dokploy/)
- [Gitness](https://github.com/harness/gitness) — GitHubの代わりに使える、Gitのホスティングとパイプライン（CI/CD）を備えた開発の基盤（Harness Open Source）。コードの管理、レビュー、ビルドを1つで扱える。 GitHubの代わり／Apache-2.0／★39,139／[詳細](https://ossalt.jp/tools/gitness/)
- [Portainer](https://github.com/portainer/portainer) — DockerとKubernetesを画面で操作する。現場での運用が楽になる。 Docker Desktopの代わり／Zlib／★39,061／[詳細](https://ossalt.jp/tools/portainer/)
- [k3s](https://github.com/k3s-io/k3s) — 軽量なKubernetes。小さなサーバでもクラスタを組める。 Kubernetesの代わり／Apache-2.0／★34,762／[詳細](https://ossalt.jp/tools/k3s/)
- [Podman](https://github.com/podman-container-tools/podman) — Docker Desktopの代わりに使える、コンテナの実行ツール。常駐するサービス（デーモン）なしで動き、管理者の権限なし（rootless）でもコンテナを動かせる。Dockerとほぼ同じコマンドで使える。 Docker Desktopの代わり／Apache-2.0／★33,550／[詳細](https://ossalt.jp/tools/podman/)
- [Dokku](https://github.com/dokku/dokku) — Herokuの代わりに使える、小さな自前のPaaS。git pushでアプリを配備でき、1台の小さなVPSでも動く。操作は主にコマンドで行う。 Herokuの代わり／MIT／★32,282／[詳細](https://ossalt.jp/tools/dokku/)
- [OpenTofu](https://github.com/opentofu/opentofu) — Terraformから分岐したIaC。ライセンス変更を受けずに使える。 Terraformの代わり／MPL-2.0／★31,342／[詳細](https://ossalt.jp/tools/opentofu/)
- [Harbor](https://github.com/goharbor/harbor) — Docker Hubの代わりに使える、コンテナイメージの置き場（レジストリ）。利用者ごとの権限の管理や、イメージの脆弱性のスキャン、署名の確認ができる。 Docker Hubの代わり／Apache-2.0／★30,242／[詳細](https://ossalt.jp/tools/harbor/)
- [Typesense](https://github.com/typesense/typesense) — Algoliaの代わりに使える、高速な全文検索エンジン。入力の間違いに強く、ベクトル検索との組み合わせもできる。検索用のデータをメモリに載せる作り。 Algoliaの代わり／GPL-3.0／★27,271／[詳細](https://ossalt.jp/tools/typesense/)
- [Jenkins](https://github.com/jenkinsci/jenkins) — CircleCIの代わりに使える、歴史の長いCI/CDのサーバー。プラグインがとても多く、ほとんどのビルドやデプロイの流れを自動化できる。設定の自由度が高い分、管理の手間も大きい。 CircleCIの代わり／MIT／★26,866／日本語の画面あり／[詳細](https://ossalt.jp/tools/jenkins/)
- [Pulumi](https://github.com/pulumi/pulumi) — Terraformの代わりに使える、インフラをコードで管理するツール。TypeScript、Python、Goなど、ふだんのプログラミング言語でクラウドの構成を書ける。 Terraformの代わり／Apache-2.0／★26,017／[詳細](https://ossalt.jp/tools/pulumi/)
- [Argo CD](https://github.com/argoproj/argo-cd) — Gitの状態をKubernetesへ反映し続ける。宣言的な配備に向く。 CircleCIの代わり／Apache-2.0／★24,855／[詳細](https://ossalt.jp/tools/argo-cd/)
- [Parse Platform](https://github.com/parse-community/parse-server) — Firebaseの代わりに使える、アプリのバックエンドのサーバー。データの保存、利用者の管理、プッシュ通知などを提供し、多くの言語向けのSDKがそろう。 Firebaseの代わり／Apache-2.0／★21,401／[詳細](https://ossalt.jp/tools/parse/)
- [Coder](https://github.com/coder/coder) — クラウド上に開発環境をセルフホストで立てるためのプラットフォーム。 GitHub Copilotの代わり／AGPL-3.0（enterprise/ 配下は別ライセンス）／★17,698／[詳細](https://ossalt.jp/tools/coder-oss/)
- [Apache APISIX](https://github.com/apache/apisix) — AWS API Gatewayの代わりに使える、APIゲートウェイ。再起動せずに経路やプラグインの設定を変えられ、認証や利用回数の制限などをAPIの手前に追加できる。 AWS API Gatewayの代わり／Apache-2.0／★17,469／[詳細](https://ossalt.jp/tools/apisix/)
- [OneDev](https://github.com/theonedev/onedev) — GitホスティングとCIを1つにした基盤。コード検索が強力。 GitHubの代わり／MIT（有料版（EE）の部品は別ライセンス）／★15,430／[詳細](https://ossalt.jp/tools/onedev/)
- [DevPod](https://github.com/loft-sh/devpod) — 開発環境の定義を持ち運ぶ。どのクラウドでも同じ環境を再現する。 GitHub Codespacesの代わり／MPL-2.0／★15,383／[詳細](https://ossalt.jp/tools/devpod/)
- [CapRover](https://github.com/caprover/caprover) — Herokuの代わりに使える、自前のPaaS。DockerとNginxを使い、管理画面からアプリの配備やドメイン、HTTPSの設定ができる。 Herokuの代わり／Apache-2.0／★15,220／[詳細](https://ossalt.jp/tools/caprover/)
- [Kamal](https://github.com/basecamp/kamal) — コンテナをそのままサーバへ配備する。構成が単純で見通しがよい。 Herokuの代わり／MIT／★14,824／[詳細](https://ossalt.jp/tools/kamal/)
- [Unleash](https://github.com/Unleash/unleash) — 機能の段階的な公開やオン・オフを管理する、フィーチャーフラグの基盤。LaunchDarklyの代替として、15の公式SDK、監査ログ、A/Bテストに対応する。セルフホストできるが、権限管理（RBAC）・SSO・SCIM・3つ以上の環境などは有料プランの機能。 LaunchDarklyの代わり／AGPL-3.0／★14,404／[詳細](https://ossalt.jp/tools/unleash/)
- [OpenSearch](https://github.com/opensearch-project/OpenSearch) — Apacheライセンスの検索基盤。Elasticsearchから分岐した。 Elasticsearchの代わり／Apache-2.0／★14,177／[詳細](https://ossalt.jp/tools/opensearch/)
- [Netmaker](https://github.com/gravitl/netmaker) — WireGuardベースの仮想ネットワークを自前で構築するツール。 Tailscaleの代わり／Apache-2.0（pro/配下は別ライセンス）／★11,915／[詳細](https://ossalt.jp/tools/netmaker/)
- [Nhost](https://github.com/nhost/nhost) — PostgreSQLとGraphQLを軸にしたバックエンド基盤。 Firebaseの代わり／MIT／★9,415／[詳細](https://ossalt.jp/tools/nhost/)
- [Tekton](https://github.com/tektoncd/pipeline) — Kubernetes上でCI/CDを組む。部品を組み合わせて作る。 CircleCIの代わり／Apache-2.0／★9,133／[詳細](https://ossalt.jp/tools/tekton/)
- [Woodpecker CI](https://github.com/woodpecker-ci/woodpecker) — CircleCIの代わりに使える、軽いCI/CDのツール。パイプラインをYAMLで書き、Dockerのコンテナの中で処理を実行する。Giteaなどのコードの置き場と連携できる。 CircleCIの代わり／Apache-2.0／★8,438／日本語の画面あり／[詳細](https://ossalt.jp/tools/woodpecker/)
- [phpMyAdmin](https://github.com/phpmyadmin/phpmyadmin) — Adminerの代わりにも使える、MySQLとMariaDBの管理画面。ブラウザからテーブルの作成や編集、SQLの実行、データの書き出しができる。古くから広く使われている定番。 Adminerの代わり／GPL-2.0／★7,998／日本語の画面あり／[詳細](https://ossalt.jp/tools/phpmyadmin/)
- [Adminer](https://github.com/vrana/adminer) — 1ファイルで動くDB管理画面。MySQLとPostgreSQLに対応。 phpMyAdminの代わり／Apache-2.0 / GPL-2.0／★7,997／[詳細](https://ossalt.jp/tools/adminer/)
- [Headlamp](https://github.com/kubernetes-sigs/headlamp) — Lensの代わりに使える、Kubernetesの管理画面。クラスターの中のリソースを画面で確認・操作でき、プラグインで機能を足せる。ブラウザでもデスクトップのアプリでも使える。 Lensの代わり／Apache-2.0／★7,808／日本語の画面あり／[詳細](https://ossalt.jp/tools/headlamp/)
- [Rancher Desktop](https://github.com/rancher-sandbox/rancher-desktop) — ローカルでKubernetesとコンテナを動かす。商用条件の制約が少ない。 Docker Desktopの代わり／Apache-2.0／★7,451／日本語の画面あり／[詳細](https://ossalt.jp/tools/rancher-desktop/)
- [OpenVSCode Server](https://github.com/gitpod-io/openvscode-server) — GitHub Codespacesの代わりに使える、ブラウザで動くVS Code。自分のサーバーで動かして、どの端末からでも同じ開発環境にアクセスできる。 GitHub Codespacesの代わり／MIT／★6,216／[詳細](https://ossalt.jp/tools/openvscode/)
- [pgAdmin](https://github.com/pgadmin-org/pgadmin4) — DBeaverの代わりに使える、PostgreSQL専用の管理ツール。テーブルの操作、SQLの実行、サーバーの状態の確認を、ブラウザの画面から行える。 DBeaverの代わり／PostgreSQL／★3,981／日本語の画面あり／[詳細](https://ossalt.jp/tools/pgadmin/)

<a id="automation"></a>

## 業務自動化

Zapier的な連携を、実行回数を気にせず使う。

- [n8n](https://github.com/n8n-io/n8n) — ノードを繋いで業務を自動化するワークフロー基盤。Zapierの代替として1,500以上のサービスと連携でき、AI機能も内蔵。ソースは公開されているが、利用条件に制限のあるライセンス。 Zapierの代わり／Sustainable Use License（ソース公開型）／★214,991／[詳細](https://ossalt.jp/tools/n8n/)
- [Huginn](https://github.com/huginn/huginn) — IFTTTの代わりに使える、自動化のエージェントを組むツール。Webサイトの更新やRSS、天気などを監視し、条件に合ったら通知や処理を実行する。 IFTTTの代わり／MIT／★50,882／[詳細](https://ossalt.jp/tools/huginn/)
- [Apache Airflow](https://github.com/apache/airflow) — Zapierの代わりに、データ処理の自動化に使う基盤（Apache Airflow）。処理の流れをPythonで書き、決まった時間の実行や、処理の順番と依存関係を管理できる。 Zapierの代わり／Apache-2.0／★48,043／日本語の画面あり／[詳細](https://ossalt.jp/tools/airflow/)
- [Kestra](https://github.com/kestra-io/kestra) — Zapierの代わりに使える、ワークフローの実行基盤。処理の流れをYAMLで書き、画面からも編集できる。実行の履歴やログを追いやすく、データ処理の自動化に向く。 Zapierの代わり／Apache-2.0／★30,555／日本語の画面あり／[詳細](https://ossalt.jp/tools/kestra/)
- [Activepieces](https://github.com/activepieces/activepieces) — AI連携を重視したZapier代替の自動化ツール。MCPサーバー経由でAIエージェントと接続でき、ノーコードで業務フローを組める。 Zapierの代わり／MIT（packages/ee/ などは別ライセンス）／★26,216／日本語の画面あり／[詳細](https://ossalt.jp/tools/activepieces/)
- [Temporal](https://github.com/temporalio/temporal) — 長い時間かかる処理を、途中で失敗しても確実に最後まで実行するための基盤。処理の状態を記録しておき、障害のあとも続きから再開できる。開発者向け。 Zapierの代わり／MIT／★25,202／[詳細](https://ossalt.jp/tools/temporal/)
- [Prefect](https://github.com/PrefectHQ/prefect) — Pythonの関数に印を付けるだけで、ワークフローとして実行・監視できる基盤。失敗したときの再実行や、スケジュールでの実行を、Pythonのコードの中で扱える。 Zapierの代わり／Apache-2.0／★24,360／[詳細](https://ossalt.jp/tools/prefect/)
- [Node-RED](https://github.com/node-red/node-red) — Zapierの代わりに使える、ノードを線でつないで処理を組むツール。機器やセンサー、Webのサービスとの連携が得意で、IoTの分野で特によく使われる。 Zapierの代わり／Apache-2.0／★24,010／日本語の画面あり／[詳細](https://ossalt.jp/tools/node-red/)
- [Windmill](https://github.com/windmill-labs/windmill) — スクリプトをそのままワークフローにする。開発者向けの自動化基盤。 Zapierの代わり／AGPL-3.0（有料版の機能などは別ライセンス）／★19,191／[詳細](https://ossalt.jp/tools/windmill/)
- [Dagster](https://github.com/dagster-io/dagster) — データの処理の流れを、作られるデータ（資産）を中心に管理する基盤。どのデータがどこから作られたかを追いやすく、テストもしやすい。データエンジニア向け。 Zapierの代わり／Apache-2.0／★16,582／[詳細](https://ossalt.jp/tools/dagster/)
- [Automatisch](https://github.com/automatisch/automatisch) — Zapierの代わりに使える、業務の自動化のツール。画面の操作で、複数のサービスをつなぐワークフローを作れる。自分のサーバーで動かせる。 Zapierの代わり／AGPL-3.0（名前に .ee. を含むファイルは別ライセンス）／★14,054／[詳細](https://ossalt.jp/tools/automatisch/)
- [Robot Framework](https://github.com/robotframework/robotframework) — UiPathの代わりにも使える、自動化のフレームワーク。キーワードを並べる読みやすい書き方で、受け入れテストや定型作業の自動化（RPA）の手順を書ける。 UiPathの代わり／Apache-2.0／★12,029／[詳細](https://ossalt.jp/tools/robotframework/)

<a id="files"></a>

## ファイル管理・写真

クラウドストレージと写真のバックアップを、自分のディスクに。

- [Immich](https://github.com/immich-app/immich) — Google フォト代替のセルフホスト写真・動画管理。スマホからの自動バックアップ・顔認識・アルバム共有に対応する。 Google Photosの代わり／AGPL-3.0／★122,880／日本語の画面あり／[詳細](https://ossalt.jp/tools/immich/)
- [Syncthing](https://github.com/syncthing/syncthing) — 端末間で直接ファイルを同期する。中央のサーバを必要としない。 Dropboxの代わり／MPL-2.0／★91,911／日本語の画面あり／[詳細](https://ossalt.jp/tools/syncthing/)
- [rclone](https://github.com/rclone/rclone) — 多数のクラウド間でファイルを同期する。移行作業の標準的な道具。 GoodSyncの代わり／MIT／★61,837／[詳細](https://ossalt.jp/tools/rclone/)
- [Jellyfin](https://github.com/jellyfin/jellyfin) — Netflixのように、自分の動画や音楽を配信できるメディアサーバー。手持ちのファイルを整理して、テレビやスマホ、ブラウザのアプリから再生できる。完全に無料。 Netflixの代わり／GPL-2.0／★60,808／日本語の画面あり／[詳細](https://ossalt.jp/tools/jellyfin/)
- [PhotoPrism](https://github.com/photoprism/photoprism) — AIで写真を分類するセルフホストの写真管理。地図と人物で探せる。 Google Photosの代わり／AGPL-3.0／★40,566／日本語の画面あり／[詳細](https://ossalt.jp/tools/photoprism/)
- [Nextcloud](https://github.com/nextcloud/server) — Google Driveや Dropbox の代替となる自前のクラウドストレージ。ファイル共有・カレンダー・連絡先を統合し、データを完全に自社管理できる。 Google Driveの代わり／AGPL-3.0／★37,947／日本語の画面あり／[詳細](https://ossalt.jp/tools/nextcloud/)
- [Ente](https://github.com/ente/ente) — Googleフォトの代わりに使える、暗号化を前提にした写真の保存サービス。写真を端末で暗号化してから預けるので、サーバーからは中身が見えない。サーバーは自前でも動かせる。 Google Photosの代わり／AGPL-3.0／★31,205／日本語の画面あり／[詳細](https://ossalt.jp/tools/ente/)
- [Navidrome](https://github.com/navidrome/navidrome) — Spotifyのように、自分の音楽ファイルを配信できる音楽サーバー。軽く動き、Subsonicに対応したスマホのアプリから、外出先でも聴ける。 Spotifyの代わり／GPL-3.0／★25,520／日本語の画面あり／[詳細](https://ossalt.jp/tools/navidrome/)
- [Seafile](https://github.com/haiwen/seafile) — 同期の速さに定評のあるファイル共有。履歴とライブラリ単位の権限を持つ。 Dropboxの代わり／GPL-2.0 / AGPL-3.0 / Apache-2.0 / GPL-3.0（構成要素により異なる）／★15,562／[詳細](https://ossalt.jp/tools/seafile/)
- [Audiobookshelf](https://github.com/advplyr/audiobookshelf) — オーディオブックとポッドキャストの管理。再生位置を端末間で同期する。 Audibleの代わり／GPL-3.0／★15,390／[詳細](https://ossalt.jp/tools/audiobookshelf/)
- [Filestash](https://github.com/mickael-kerjean/filestash) — 各種ストレージを1つの画面から扱う。S3やFTPにも接続できる。 Google Driveの代わり／AGPL-3.0／★14,992／日本語の画面あり／[詳細](https://ossalt.jp/tools/filestash/)
- [ownCloud](https://github.com/owncloud/core) — Googleドライブの代わりに使える、ファイルの共有と同期のサーバー。企業での利用を意識した作りで、既存の認証の仕組みとつなぎやすい。 Google Driveの代わり／AGPL-3.0／★8,859／日本語の画面あり／[詳細](https://ossalt.jp/tools/owncloud/)
- [LibrePhotos](https://github.com/LibrePhotos/librephotos) — Googleフォトの代わりに使える、写真の管理サーバー。顔の認識や写っているものの自動のタグ付け、地図での表示などで、たまった写真を整理できる。 Google Photosの代わり／MIT／★8,251／日本語の画面あり／[詳細](https://ossalt.jp/tools/librephotos/)
- [Send](https://github.com/timvisee/send) — 有効期限つきでファイルを渡す。終了したFirefox Sendの後継。 Firefox Sendの代わり／MPL-2.0／★5,987／日本語の画面あり／[詳細](https://ossalt.jp/tools/send/)
- [Piwigo](https://github.com/Piwigo/piwigo) — アルバム単位で写真を公開する。ギャラリーサイトの作成にも使える。 Flickrの代わり／GPL-2.0／★3,900／日本語の画面あり／[詳細](https://ossalt.jp/tools/piwigo/)
- [Pydio Cells](https://github.com/pydio/cells) — 大規模向けのファイル共有基盤。共有リンクと権限を細かく設定できる。 Dropboxの代わり／AGPL-3.0／★2,259／[詳細](https://ossalt.jp/tools/pydio/)
- [PsiTransfer](https://github.com/psi-4ward/psitransfer) — パスワード付きで大容量ファイルを渡す。アップロード先も自前で持てる。 WeTransferの代わり／BSD-2-Clause／★1,994／日本語の画面あり／[詳細](https://ossalt.jp/tools/psitransfer/)

<a id="design"></a>

## デザイン・図解

ホワイトボードとデザインツール。共同編集を自前で。

- [Excalidraw](https://github.com/excalidraw/excalidraw) — 手書き風の図を素早く描けるバーチャルホワイトボード。Miroの代替として図解・ワイヤーフレーム作成に最適で、データはローカル保存可能。 Miroの代わり／MIT／★137,947／日本語の画面あり／[詳細](https://ossalt.jp/tools/excalidraw/)
- [Penpot](https://github.com/penpot/penpot) — Figma代替のオープンソース設計プラットフォーム。デザイナーとエンジニアの協働を前提に設計され、SVGネイティブでベンダーロックインがない。 Figmaの代わり／MPL-2.0／★63,693／日本語の画面あり／[詳細](https://ossalt.jp/tools/penpot/)
- [tldraw](https://github.com/tldraw/tldraw) — 軽快に動くホワイトボード。Webアプリに組み込める部品としても使える。 Miroの代わり／tldraw License（ソース公開型）／★51,909／日本語の画面あり／[詳細](https://ossalt.jp/tools/tldraw/)
- [ShareX](https://github.com/ShareX/ShareX) — Snagitの代わりに使える、Windows向けの画面撮影ソフト。範囲を選んだ撮影や録画、注釈の書き込み、撮ったあとのアップロードまでを自動化できる。 Snagitの代わり／GPL-3.0／★42,469／日本語の画面あり／[詳細](https://ossalt.jp/tools/sharex/)
- [Flameshot](https://github.com/flameshot-org/flameshot) — 範囲を選んで注釈を付けるスクリーンショット。Linuxで使いやすい。 Snagitの代わり／GPL-3.0／★31,981／日本語の画面あり／[詳細](https://ossalt.jp/tools/flameshot/)
- [Blender](https://github.com/blender/blender) — Mayaの代わりに使える、3DCGの統合ソフト。モデリング、アニメーション、レンダリング、映像の編集までを1つでこなせる。無料で業務にも使える。 Mayaの代わり／GPL-3.0／★24,144／日本語の画面あり／[詳細](https://ossalt.jp/tools/blender/)
- [Krita](https://github.com/KDE/krita) — 絵を描くことに特化した画像編集。筆圧とブラシを細かく設定できる。 Photoshopの代わり／GPL-3.0／★11,023／日本語の画面あり／[詳細](https://ossalt.jp/tools/krita/)
- [draw.io](https://github.com/jgraph/drawio) — 作図の定番。ファイルは端末に保存され、ブラウザだけで完結する。 Visioの代わり／Apache-2.0（アイコン・図形の素材は別ライセンス）／★9,995／[詳細](https://ossalt.jp/tools/drawio/)
- [Plasmic](https://github.com/plasmicapp/plasmic) — Figmaのように画面を見た目で組み立て、そのままReactのコードとして使えるツール。Webサイトやアプリの画面を、デザイナーと開発者で一緒に作れる。 Figmaの代わり／MIT / AGPL-3.0（構成要素により異なる）／★7,209／[詳細](https://ossalt.jp/tools/plasmic/)
- [GIMP](https://github.com/GNOME/gimp) — Photoshopの代わりに使える、無料の画像編集ソフト。レイヤー、マスク、豊富なフィルターを備え、写真の補正からWeb用の画像づくりまでこなせる。 Photoshopの代わり／GPL-3.0／★6,677／日本語の画面あり／[詳細](https://ossalt.jp/tools/gimp/)
- [Greenshot](https://github.com/greenshot/greenshot) — Snagitの代わりに使える、Windows向けの軽い画面撮影ソフト。撮影してすぐに矢印や文字、ぼかしを入れられ、手順書づくりに向く。 Snagitの代わり／GPL-3.0／★5,339／日本語の画面あり／[詳細](https://ossalt.jp/tools/greenshot/)
- [WBO](https://github.com/lovasoa/whitebophir) — Miroの代わりに使える、シンプルな共同編集のホワイトボード。サーバーを立ててURLを共有するだけで、複数人で同時に書き込める。アカウント登録は不要。 Miroの代わり／AGPL-3.0／★2,705／[詳細](https://ossalt.jp/tools/wbo/)

<a id="nocode"></a>

## ローコード・BI

社内ツールとダッシュボードを、少ない工数で内製する。

- [Superset](https://github.com/apache/superset) — BIダッシュボードをブラウザで作る。多数のデータソースに接続できる。 Tableauの代わり／Apache-2.0／★76,089／日本語の画面あり／[詳細](https://ossalt.jp/tools/superset/)
- [Metabase](https://github.com/metabase/metabase) — 誰でも使えるBIツール。SQLを書かずにデータを可視化・共有でき、Tableauの代替として社内のデータ分析基盤を低コストで構築できる。 Tableauの代わり／AGPL-3.0 / Metabase Commercial／★51,102／[詳細](https://ossalt.jp/tools/metabase/)
- [Appsmith](https://github.com/appsmithorg/appsmith) — 社内向け管理画面やダッシュボードをドラッグ&ドロップで作る。 kintoneの代わり／Apache-2.0／★41,401／[詳細](https://ossalt.jp/tools/appsmith/)
- [ToolJet](https://github.com/ToolJet/ToolJet) — kintoneの代わりに検討できる、社内の業務ツールを作るローコードの基盤。データベースやAPIにつなぎ、表・フォーム・ボタンを並べて管理画面を作れる。 kintoneの代わり／AGPL-3.0／★41,400／[詳細](https://ossalt.jp/tools/tooljet/)
- [Redash](https://github.com/getredash/redash) — Tableauの代わりに使える、SQLを中心にした分析ツール。データベースに問い合わせを書き、結果をグラフやダッシュボードにしてチームで共有できる。SQLを書ける人向け。 Tableauの代わり／BSD-2-Clause／★28,929／[詳細](https://ossalt.jp/tools/redash/)
- [Budibase](https://github.com/Budibase/budibase) — Retool代替のローコード社内ツールビルダー。管理画面・業務アプリ・自動化をノーコードで素早く構築できる。 Retoolの代わり／GPL-3.0（packages/pro は別ライセンス）／★28,488／[詳細](https://ossalt.jp/tools/budibase/)
- [Lightdash](https://github.com/lightdash/lightdash) — dbtの定義をそのまま指標として使うBI。定義の二重管理を防げる。 Lookerの代わり／MIT（packages/backend/src/ee 配下は別ライセンス）／★6,303／[詳細](https://ossalt.jp/tools/lightdash/)

<a id="marketing"></a>

## マーケティング・フォーム

アンケート、メール配信、流入計測まわり。

- [Postiz](https://github.com/gitroomhq/postiz-app) — Bufferの代わりに使える、SNSの投稿の予約と管理のツール。複数のSNSのアカウントへの投稿を、カレンダーの画面で予約してまとめて管理できる。 Bufferの代わり／AGPL-3.0／★44,346／日本語の画面あり／[詳細](https://ossalt.jp/tools/postiz/)
- [Dub](https://github.com/dubinc/dub) — 独自ドメインで短縮URLを発行し、クリック数や流入元を計測できるリンク管理ツール。 Bitlyの代わり／AGPL-3.0（ee/ 配下は別ライセンス）／★25,348／[詳細](https://ossalt.jp/tools/dub/)
- [Listmonk](https://github.com/knadh/listmonk) — 高性能なセルフホスト型ニュースレター・メーリングリスト管理ツール。単一バイナリで動き、SendGridの代替として大量配信に対応。 SendGridの代わり／AGPL-3.0／★24,809／日本語の画面あり／[詳細](https://ossalt.jp/tools/listmonk/)
- [Formbricks](https://github.com/formbricks/formbricks) — Qualtrics・Typeform代替のフォーム・サーベイツール。プロダクト内アンケートや顧客調査をセルフホストで運用できる。 Typeform・formrunの代わり／AGPL-3.0（apps/web/modules/ee 配下は別ライセンス）／★13,427／日本語の画面あり／[詳細](https://ossalt.jp/tools/formbricks/)
- [Mautic](https://github.com/mautic/mautic) — HubSpotのマーケティングの機能の代わりに使える、マーケティングの自動化のツール。メールの配信、見込み客の行動の記録、条件に応じた自動の対応を1つで行える。 HubSpotの代わり／GPL-3.0／★11,267／[詳細](https://ossalt.jp/tools/mautic/)
- [Typebot](https://github.com/baptisteArno/typebot.io) — Typeformの代わりに使える、チャット形式のフォームのツール。会話のように質問を進めるフォームやアンケートを、画面で部品を並べて作れる。 Typeformの代わり／FSL 1.1（ソース公開型）／★10,783／[詳細](https://ossalt.jp/tools/typebot/)
- [HeyForm](https://github.com/heyform/heyform) — Typeformの代わりに使える、会話形式のフォームのツール。1問ずつ表示する回答しやすいフォームやアンケート、クイズを、画面の操作で作れる。 Typeform・formrunの代わり／AGPL-3.0／★9,118／日本語の画面あり／[詳細](https://ossalt.jp/tools/heyform/)
- [SurveyJS](https://github.com/surveyjs/survey-library) — Typeformの代わりに、アプリにフォームやアンケートを組み込むためのJavaScriptの部品。フォームの定義をJSONで持ち、React・Angular・Vueで使える。 Typeformの代わり／MIT／★4,954／[詳細](https://ossalt.jp/tools/surveyjs/)
- [LimeSurvey](https://github.com/LimeSurvey/LimeSurvey) — Typeformの代わりに使える、本格的なアンケートのツール。質問の分岐、多くの質問の形式、回答の集計と書き出しなど、調査に必要な機能がそろう。 Typeform・formrunの代わり／GPL-2.0／★3,822／日本語の画面あり／[詳細](https://ossalt.jp/tools/limesurvey/)
- [Keila](https://github.com/pentacent/keila) — Mailchimpの代わりに使える、ニュースレターの配信ツール。購読者の管理、メールの作成と配信、開封の計測ができ、動作が軽い。 Mailchimpの代わり／AGPL-3.0／★2,280／[詳細](https://ossalt.jp/tools/keila/)

<a id="support"></a>

## カスタマーサポート

問い合わせ対応を、外部SaaSに預けず運用する。

- [RustDesk](https://github.com/rustdesk/rustdesk) — TeamViewerの代わりに使える、リモートデスクトップのソフト。接続を中継するサーバーを自分で立てられるので、外部のサービスに頼らずに遠隔操作ができる。 TeamViewerの代わり／AGPL-3.0／★136,769／[詳細](https://ossalt.jp/tools/rustdesk/)
- [Chatwoot](https://github.com/chatwoot/chatwoot) — Intercom・Zendesk代替のオムニチャネルサポート基盤。ライブチャット・メール・SNSの問い合わせを1つの受信箱で対応できる。 Intercomの代わり／MIT（enterprise/ 配下は別ライセンス）／★41,858／日本語の画面あり／[詳細](https://ossalt.jp/tools/chatwoot/)
- [UVdesk](https://github.com/uvdesk/community-skeleton) — Zendeskの代わりに使える、問い合わせ管理のシステム。チケットの管理と、よくある質問を載せるナレッジベースを1つで提供する。 Zendeskの代わり／OSL-3.0／★19,779／[詳細](https://ossalt.jp/tools/uvdesk/)
- [MeshCentral](https://github.com/Ylianst/MeshCentral) — TeamViewerの代わりに、多くの端末をまとめて遠隔管理するツール。ブラウザから画面の操作、ファイルの転送、端末の状態の確認ができる。 TeamViewerの代わり／Apache-2.0／★7,947／[詳細](https://ossalt.jp/tools/meshcentral/)
- [TigerVNC](https://github.com/TigerVNC/tigervnc) — TeamViewerの代わりにも使える、VNCのサーバーとクライアント。画面を共有して遠隔操作でき、多くのOSで動く。 TeamViewerの代わり／GPL-2.0／★7,863／[詳細](https://ossalt.jp/tools/tigervnc/)
- [Zammad](https://github.com/zammad/zammad) — 問い合わせをメール・チャット・電話から一元管理する。権限設定が細かい。 Zendesk・メールディーラーの代わり／AGPL-3.0／★6,222／日本語の画面あり／[詳細](https://ossalt.jp/tools/zammad/)
- [Libredesk](https://github.com/abhinavxd/libredesk) — Intercomの代わりに使える、軽い顧客対応の受信箱。1つの実行ファイルで動き、メールやWebサイトのチャットからの問い合わせを、チームでまとめて対応できる。 Intercomの代わり／AGPL-3.0／★5,700／日本語の画面あり／[詳細](https://ossalt.jp/tools/libredesk/)
- [FreeScout](https://github.com/freescout-help-desk/freescout) — メールを共有受信箱にまとめる。Help Scoutの代替として設計された。 Zendesk・メールディーラーの代わり／AGPL-3.0／★4,735／日本語の画面あり／[詳細](https://ossalt.jp/tools/freescout/)
- [Apache Guacamole](https://github.com/apache/guacamole-server) — TeamViewerの代わりに、ブラウザからRDP・VNC・SSHで社内の端末に接続するための仕組み（Apache Guacamole）。専用のソフトを入れずに遠隔操作ができる。 TeamViewerの代わり／Apache-2.0／★4,090／[詳細](https://ossalt.jp/tools/guacamole/)
- [osTicket](https://github.com/osTicket/osTicket) — Zendeskの代わりに使える、問い合わせ管理のシステム。メールやフォームからの問い合わせをチケットとして管理し、担当者の割り当てや対応の期限を設定できる。 Zendeskの代わり／GPL-2.0／★4,036／[詳細](https://ossalt.jp/tools/osticket/)
- [Chaskiq](https://github.com/chaskiq/chaskiq) — チャット・ヘルプデスク・マーケティング自動化を兼ねるサポートツール。 Intercomの代わり／AGPL-3.0 + Commons Clause（ソース公開型）／★3,587／日本語の画面あり／[詳細](https://ossalt.jp/tools/chaskiq/)
- [Trudesk](https://github.com/polonel/Trudesk) — Zendeskの代わりに使える、シンプルなヘルプデスク。問い合わせのチケットの管理に絞った作りで、担当の割り当てや状況の確認がしやすい。 Zendeskの代わり／Apache-2.0／★1,498／[詳細](https://ossalt.jp/tools/trudesk/)
- [Faveo](https://github.com/faveosuite/faveo-helpdesk) — Zendeskの代わりに使える、Laravel製の問い合わせ管理のシステム。チケットの管理に加えて、対応の期限（SLA）の管理ができる。 Zendeskの代わり／OSL-3.0／★1,259／[詳細](https://ossalt.jp/tools/faveo/)

<a id="scheduling"></a>

## 予約・スケジュール

面談予約の受付を自前で。ドメインも自分のものにできる。

- [Cal.com](https://github.com/calcom/cal.diy) — Calendly代替の日程調整インフラ。予約ページやカレンダー連携を備え、セルフホストで予約データを手元に置ける。 Calendly・TimeRexの代わり／MIT／★50,975／日本語の画面あり／[詳細](https://ossalt.jp/tools/cal-com/)
- [Rallly](https://github.com/lukevella/rallly) — Calendlyや調整さんの代わりに使える、日程調整のツール。候補の日時を出して、参加者に都合を答えてもらい、会議の日を決められる。アカウント登録なしで回答できる。 Calendly・調整さんの代わり／AGPL-3.0／★5,413／[詳細](https://ossalt.jp/tools/rallly/)
- [Easy!Appointments](https://github.com/alextselegidis/easyappointments) — Calendlyの代わりに使える、予約の受付システム。空いている時間を公開して予約を受け付け、確認のメールを送れる。Googleカレンダーとの同期にも対応する。 Calendly・TimeRexの代わり／GPL-3.0／★4,564／[詳細](https://ossalt.jp/tools/easy-appointments/)
- [Pretix](https://github.com/pretix/pretix) — イベントや講演会のチケット販売・参加受付を自前で運用できるシステム。 Peatixの代わり／AGPL-3.0（追加条項あり）／★2,601／日本語の画面あり／[詳細](https://ossalt.jp/tools/pretix/)

<a id="crm"></a>

## CRM・営業

顧客情報は最も外に出したくないデータ。自前運用の価値が大きい。

- [Twenty](https://github.com/twentyhq/twenty) — Salesforce・HubSpot代替のモダンなCRM。AI時代を意識した設計で、顧客データを自社の管理下に置ける。 HubSpotの代わり／AGPL-3.0（Enterprise と書かれたファイルは別ライセンス）／★62,521／日本語の画面あり／[詳細](https://ossalt.jp/tools/twenty/)
- [Monica](https://github.com/monicahq/monica) — 人との関係を記録する個人向け顧客管理。名刺の代わりに使える。 Dexの代わり／AGPL-3.0／★26,119／日本語の画面あり／[詳細](https://ossalt.jp/tools/monica/)
- [Krayin](https://github.com/krayin/laravel-crm) — HubSpotの代わりに使える、Laravel製の顧客管理（CRM）。見込み客や商談、顧客の情報を管理でき、導入の手順が少ない。 HubSpotの代わり／MIT／★24,414／日本語の画面あり／[詳細](https://ossalt.jp/tools/krayin/)
- [SuiteCRM](https://github.com/SuiteCRM/SuiteCRM) — SugarCRMから分岐した顧客管理。商談と履歴をまとめて扱う。 Salesforceの代わり／AGPL-3.0／★5,929／[詳細](https://ossalt.jp/tools/suitecrm/)
- [Frappe CRM](https://github.com/frappe/crm) — 商談・顧客・問い合わせを一元管理できる、シンプルな営業管理ツール。 Salesforceの代わり／AGPL-3.0／★4,167／[詳細](https://ossalt.jp/tools/frappe-crm/)
- [EspoCRM](https://github.com/espocrm/espocrm) — 顧客管理と営業支援。項目を自分で追加でき、日本語表示に対応する。 Salesforceの代わり／AGPL-3.0／★3,744／日本語の画面あり／[詳細](https://ossalt.jp/tools/espocrm/)

<a id="documents"></a>

## PDF・文書処理

PDFの結合・変換・編集を、外部サービスに送らずに処理する。

- [Stirling PDF](https://github.com/Stirling-Tools/Stirling-PDF) — GitHubで人気No.1のPDFツール。結合・分割・変換・編集をブラウザ上で行え、機密文書を外部サービスにアップロードせずに済む。 Adobe Acrobatの代わり／MIT（app/proprietary/ などは別ライセンス）／★99,526／日本語の画面あり／[詳細](https://ossalt.jp/tools/stirling-pdf/)
- [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) — Adobe AcrobatのOCRの代わりに使える、深層学習による文字認識。多くの言語に対応し、文書のレイアウトや表の構造の解析もできる。 Adobe Acrobat OCRの代わり／Apache-2.0／★94,795／[詳細](https://ossalt.jp/tools/paddleocr/)
- [Tesseract](https://github.com/tesseract-ocr/tesseract) — 画像から文字を取り出す。日本語の学習データも配布されている。 Adobe Acrobat OCRの代わり／Apache-2.0／★78,006／[詳細](https://ossalt.jp/tools/tesseract/)
- [Paperless-ngx](https://github.com/paperless-ngx/paperless-ngx) — 紙の書類を読み取って全文検索できる形で保管する。OCRを内蔵する。 Adobe Acrobatの代わり／GPL-3.0／★49,491／日本語の画面あり／[詳細](https://ossalt.jp/tools/paperless-ngx/)
- [OCRmyPDF](https://github.com/ocrmypdf/OCRmyPDF) — PDFに文字情報を後から載せる。スキャン資料を検索可能にする。 Adobe Acrobatの代わり／MPL-2.0／★35,603／[詳細](https://ossalt.jp/tools/ocrmypdf/)
- [PDFsam](https://github.com/torakiki/pdfsam) — PDFの結合・分割・並べ替えを行う。Java製のデスクトップ版。 Adobe Acrobatの代わり／AGPL-3.0／★4,721／日本語の画面あり／[詳細](https://ossalt.jp/tools/pdfsam/)
- [Docspell](https://github.com/eikek/docspell) — スキャンした書類やメールの添付ファイルを、自動で分類して保管するツール。文字の認識と、タグや取引先の候補の提案で、書類の整理を手伝う。 Adobe Acrobatの代わり／AGPL-3.0／★2,366／[詳細](https://ossalt.jp/tools/docspell/)
- [Papermerge](https://github.com/papermerge/papermerge-core) — スキャンした書類を階層で整理する。OCRで本文を検索できる。 Adobe Acrobatの代わり／Apache-2.0／★561／[詳細](https://ossalt.jp/tools/papermerge/)

<a id="office"></a>

## オフィス・グループウェア

文書作成や統合業務の基盤を自前で持つ。既存のSaaSと併用もしやすい。

- [Odoo](https://github.com/odoo/odoo) — CRM・会計・在庫・製造・人事を1つにまとめた業務基盤。使う機能だけ導入できる。 Salesforceの代わり／LGPL-3.0／★56,647／日本語の画面あり／[詳細](https://ossalt.jp/tools/odoo/)
- [ERPNext](https://github.com/frappe/erpnext) — 会計・在庫・製造・販売などを統合したERP。日本の税制や帳票への対応は、導入前に確認が必要。 Salesforceの代わり／GPL-3.0／★42,312／[詳細](https://ossalt.jp/tools/erpnext/)
- [ONLYOFFICE](https://github.com/ONLYOFFICE/DocumentServer) — Word・Excel・PowerPoint互換の編集をブラウザで提供。Nextcloudと連携できる。 Microsoft 365の代わり／AGPL-3.0／★7,228／[詳細](https://ossalt.jp/tools/onlyoffice/)
- [Radicale](https://github.com/Kozea/Radicale) — CalDAV/CardDAVの軽量サーバ。スマホ標準のカレンダー・連絡先から接続できる。 Google Calendarの代わり／GPL-3.0／★5,326／[詳細](https://ossalt.jp/tools/radicale/)
- [LibreOffice](https://github.com/LibreOffice/core) — 文書・表計算・プレゼンをまとめて扱う定番のオフィススイート。 Microsoft 365の代わり／MPL-2.0／★4,832／日本語の画面あり／[詳細](https://ossalt.jp/tools/libreoffice/)
- [Collabora Online](https://github.com/CollaboraOnline/online) — LibreOfficeをサーバ側で動かし、ブラウザ上で共同編集する。 Microsoft 365の代わり／MPL-2.0／★3,422／[詳細](https://ossalt.jp/tools/collabora-online/)
- [Baikal](https://github.com/sabre-io/Baikal) — カレンダーと連絡先の同期サーバ。既存のメールサーバに足せる。 Google Calendarの代わり／GPL-3.0／★3,413／[詳細](https://ossalt.jp/tools/baikal/)

<a id="email"></a>

## メール

メールサーバと配信を自前で運用する。ドメインと送信履歴を自分で管理できる。

- [Docker Mailserver](https://github.com/docker-mailserver/docker-mailserver) — PostfixとDovecotをまとめたメールサーバ。設定ファイルとコマンドで管理する。 Gmailの代わり／MIT／★19,811／[詳細](https://ossalt.jp/tools/docker-mailserver/)
- [Mailspring](https://github.com/Foundry376/Mailspring) — デスクトップのメールクライアント。複数アカウントを1つにまとめられる。 Gmailの代わり／GPL-3.0／★18,141／日本語の画面あり／[詳細](https://ossalt.jp/tools/mailspring/)
- [Stalwart](https://github.com/stalwartlabs/stalwart) — Rust製のメールサーバ。IMAP・JMAP・SMTPを1つのバイナリで提供する。 Gmailの代わり／AGPL-3.0（有料版の機能のファイルは別ライセンス）／★17,066／[詳細](https://ossalt.jp/tools/stalwart/)
- [Postal](https://github.com/postalserver/postal) — 自前で運用するメール配信基盤。送信数の課金を気にせず配信できる。 SendGridの代わり／MIT／★17,046／[詳細](https://ossalt.jp/tools/postal/)
- [mailcow](https://github.com/mailcow/mailcow-dockerized) — メールサーバ一式をDockerで構築する。管理画面とスパム対策が付属する。 Gmailの代わり／GPL-3.0／★13,969／日本語の画面あり／[詳細](https://ossalt.jp/tools/mailcow/)
- [Mailpit](https://github.com/axllent/mailpit) — 開発中のメールを捕まえて確認するツール。送信内容をブラウザで見られる。 Mailtrapの代わり／MIT／★11,241／[詳細](https://ossalt.jp/tools/mailpit/)
- [Mailu](https://github.com/Mailu/Mailu) — メールサーバ一式をコンテナで提供。比較的少ない手順で運用に入れる。 Gmailの代わり／MIT／★7,698／日本語の画面あり／[詳細](https://ossalt.jp/tools/mailu/)
- [Roundcube](https://github.com/roundcube/roundcubemail) — ブラウザで使うメールクライアント。既存のメールサーバに後付けできる。 Gmailの代わり／GPL-3.0／★7,345／日本語の画面あり／[詳細](https://ossalt.jp/tools/roundcube/)
- [Mailtrain](https://github.com/Mailtrain-org/mailtrain) — セルフホストの一斉配信ツール。購読者リストとテンプレートを管理する。 Mailchimpの代わり／GPL-3.0／★5,742／[詳細](https://ossalt.jp/tools/mailtrain/)

<a id="hr"></a>

## 人事・勤怠・採用

従業員情報、勤怠、採用の管理を社内に置く。

- [Frappe HR](https://github.com/frappe/hrms) — SmartHRの代わりに検討できる、人事管理のシステム。採用、勤怠、休暇、経費、給与の計算までを一体で扱える。ERPNextと同じFrappeの上で動く。 SmartHRの代わり／GPL-3.0／★9,317／[詳細](https://ossalt.jp/tools/frappe-hr/)
- [solidtime](https://github.com/solidtime-io/solidtime) — フリーランスや制作会社向けの、時間記録（タイムトラッキング）。Clockifyの代替として、プロジェクト・クライアント・請求単価、複数の組織と権限を備え、TogglやClockifyのデータを取り込める。セルフホストでき、ホスト版もある。 Clockifyの代わり／AGPL-3.0／★9,188／[詳細](https://ossalt.jp/tools/solidtime/)
- [Kimai](https://github.com/kimai/kimai) — 勤怠管理のSaaSの代わりに使える、作業時間の記録ツール。顧客・案件・作業ごとに時間を記録して集計し、請求書の作成にもつなげられる。 King of Timeの代わり／AGPL-3.0／★5,229／日本語の画面あり／[詳細](https://ossalt.jp/tools/kimai/)
- [Horilla](https://github.com/horilla/horilla-hr) — SmartHRの代わりに検討できる、人事管理のシステム。従業員の情報、勤怠、休暇、採用、給与などを1つで管理できる。Django製。 SmartHRの代わり／LGPL-2.1／★1,575／[詳細](https://ossalt.jp/tools/horilla/)
- [OrangeHRM](https://github.com/orangehrm/orangehrm) — SmartHRの代わりに検討できる、人事管理のシステム。従業員の情報、休暇、勤怠、採用、評価などを管理できる。日本の労務の手続きには対応していない点に注意。 SmartHRの代わり／GPL-3.0／★1,169／日本語の画面あり／[詳細](https://ossalt.jp/tools/orangehrm/)

<a id="accounting"></a>

## 会計・請求書・経費

請求書の発行や入出金の管理を、外部サービスに預けずに行う。

- [Hyperswitch](https://github.com/juspay/hyperswitch) — Stripeの代わりに使える、決済の基盤。複数の決済サービスを1つのAPIで扱え、決済の振り分けや再試行を自分で制御できる。 Stripeの代わり／Apache-2.0／★47,084／[詳細](https://ossalt.jp/tools/hyperswitch/)
- [Actual Budget](https://github.com/actualbudget/actual) — マネーフォワードの代わりに使える、家計の予算管理のアプリ。手元で動く作り（ローカルファースト）で、複数の端末で同期するためのサーバーを自前で置ける。 マネーフォワードの代わり／MIT／★30,976／[詳細](https://ossalt.jp/tools/actual/)
- [Firefly III](https://github.com/firefly-iii/firefly-iii) — マネーフォワードの代わりに使える、家計の管理ツール。口座ごとの入出金を記録し、予算や、決まったルールでの自動の分類で、お金の流れを把握できる。 マネーフォワードの代わり／AGPL-3.0／★25,534／日本語の画面あり／[詳細](https://ossalt.jp/tools/firefly-iii/)
- [Invoice Ninja](https://github.com/invoiceninja/invoiceninja) — 請求書の作成と送付、入金管理までを行う。日本語の請求書にも対応。 freee・Misocaの代わり／Elastic License 2.0（ソース公開型）／★10,760／日本語の画面あり／[詳細](https://ossalt.jp/tools/invoice-ninja/)
- [Akaunting](https://github.com/akaunting/akaunting) — freeeの代わりに検討できる、小さな事業者向けの会計ソフト。請求書、経費、入出金をブラウザで管理できる。日本の税制や帳票には対応していない点に注意。 freeeの代わり／BUSL 1.1（ソース公開型）／★10,404／日本語の画面あり／[詳細](https://ossalt.jp/tools/akaunting/)
- [Ghostfolio](https://github.com/ghostfolio/ghostfolio) — 株式・投資信託などの資産ポートフォリオを一元管理するツール。 マネーフォワードの代わり／AGPL-3.0／★9,895／日本語の画面あり／[詳細](https://ossalt.jp/tools/ghostfolio/)
- [Wallos](https://github.com/ellite/Wallos) — マネーフォワードの代わりに、サブスクリプションの支払いを一覧で管理するツール。サービスごとの料金と支払日を登録し、毎月の合計や更新日の通知を確認できる。 マネーフォワードの代わり／GPL-3.0／★9,025／日本語の画面あり／[詳細](https://ossalt.jp/tools/wallos/)
- [Beancount](https://github.com/beancount/beancount) — マネーフォワードの代わりに使える、テキストで書く複式簿記のツール。帳簿の誤りを自動で検証でき、Fava という画面と組み合わせて集計やグラフを見られる。 マネーフォワードの代わり／GPL-2.0／★6,324／[詳細](https://ossalt.jp/tools/beancount/)
- [Kill Bill](https://github.com/killbill/killbill) — Stripe Billingの代わりに使える、サブスクリプションの課金の基盤。料金プラン、請求、支払いの管理を行い、決済サービスとプラグインでつなげる。 Stripe Billingの代わり／Apache-2.0／★5,911／[詳細](https://ossalt.jp/tools/kill-bill/)
- [hledger](https://github.com/hledgerorg/hledger) — マネーフォワードの代わりに使える、テキストファイルで帳簿を付けるツール。複式簿記の考え方で記録し、コマンドや画面で集計できる。Gitで履歴を管理しやすい。 マネーフォワードの代わり／GPL-3.0／★4,873／日本語の画面あり／[詳細](https://ossalt.jp/tools/hledger/)
- [GnuCash](https://github.com/Gnucash/gnucash) — マネーフォワードの代わりに使える、複式簿記の会計ソフト。個人や小さな事業者の帳簿を付けられ、口座や資産の管理、レポートの作成ができる。パソコンで動く。 マネーフォワードの代わり／GPL-2.0／★4,465／日本語の画面あり／[詳細](https://ossalt.jp/tools/gnucash/)
- [InvoicePlane](https://github.com/InvoicePlane/InvoicePlane) — 見積書・請求書の作成と顧客管理を行うシンプルな請求管理ツール。 freee・Misocaの代わり／MIT／★3,325／[詳細](https://ossalt.jp/tools/invoiceplane/)
- [SolidInvoice](https://github.com/SolidInvoice/SolidInvoice) — freeeの請求書の機能の代わりに使える、見積書と請求書の作成ツール。顧客の管理から、見積、請求、入金の記録までを行える。Symfony製。 freee・Misocaの代わり／MIT／★1,007／[詳細](https://ossalt.jp/tools/solidinvoice/)
- [Tryton](https://github.com/tryton/tryton) — freeeの代わりに検討できる、会計・在庫・販売などを統合して扱うERPの基盤。必要な機能を組み合わせて使う。日本の税制や帳票には対応していない点に注意。 freeeの代わり／GPL-3.0／★252／日本語の画面あり／[詳細](https://ossalt.jp/tools/tryton/)

<a id="legal"></a>

## 電子契約・法務

契約の締結と書類の保管を自前で運用する。

- [DocuSeal](https://github.com/docusealco/docuseal) — クラウドサインの代わりに検討できる、電子署名のツール。PDFに署名の欄を置いて署名を依頼でき、誰がいつ署名したかの記録も残る。自分のサーバーで動かせる。 CloudSignの代わり／AGPL-3.0／★19,398／[詳細](https://ossalt.jp/tools/docuseal/)
- [Documenso](https://github.com/documenso/documenso) — DocuSignの代わりに使える、電子署名のツール。署名の依頼から進み具合の確認までを行え、自分のサーバーでも動かせる。 DocuSignの代わり／AGPL-3.0（packages/ee 配下は別ライセンス）／★16,176／日本語の画面あり／[詳細](https://ossalt.jp/tools/documenso/)
- [OpenSign](https://github.com/OpenSignLabs/OpenSign) — クラウドサインの代わりに検討できる、電子署名と文書の管理のツール。複数の署名者の順番を決めて依頼でき、署名の記録を残せる。 CloudSignの代わり／AGPL-3.0／★7,457／[詳細](https://ossalt.jp/tools/opensign/)
- [Docassemble](https://github.com/jhpyle/docassemble) — 質問に答えていくと、契約書などの書類ができあがる仕組みを作るツール。質問の流れと書類のひな形を、YAMLとMarkdownで作る。 CloudSignの代わり／MIT／★1,027／[詳細](https://ossalt.jp/tools/docassemble/)
- [LibreSign](https://github.com/LibreSign/libresign) — Nextcloud上で電子署名する。既存のファイル管理と統合できる。 CloudSignの代わり／AGPL-3.0／★850／日本語の画面あり／[詳細](https://ossalt.jp/tools/libresign/)

<a id="backup"></a>

## バックアップ

世代管理と復元を自分でコントロールする。

- [Restic](https://github.com/restic/restic) — 重複排除と暗号化に対応したバックアップ。各種クラウドへ直接書ける。 Backblazeの代わり／BSD-2-Clause／★38,131／[詳細](https://ossalt.jp/tools/restic/)
- [Duplicati](https://github.com/duplicati/duplicati) — 暗号化したバックアップをクラウドへ送る。ブラウザから設定する。 Backblazeの代わり／MIT（proprietary/ 配下は別ライセンス）／★15,364／日本語の画面あり／[詳細](https://ossalt.jp/tools/duplicati/)
- [Kopia](https://github.com/kopia/kopia) — 暗号化されたスナップショットを取る。GUIとCLIの両方がある。 Backblazeの代わり／Apache-2.0／★15,146／[詳細](https://ossalt.jp/tools/kopia/)
- [BorgBackup](https://github.com/borgbackup/borg) — Backblazeの代わりに使える、バックアップのツール。重複したデータを除いて保存するので容量が少なく済み、圧縮と暗号化にも対応する。過去の世代も残せる。 Backblazeの代わり／BSD-3-Clause／★14,049／[詳細](https://ossalt.jp/tools/borg/)
- [Velero](https://github.com/velero-io/velero) — Acronisの代わりに、Kubernetesのバックアップに使うツール。Kubernetes上のアプリの設定とデータを丸ごとバックアップし、別のクラスターへの移行にも使える。 Acronisの代わり／Apache-2.0／★10,416／[詳細](https://ossalt.jp/tools/velero/)

<a id="ai"></a>

## AI・LLM基盤

生成AIを自前のサーバで動かす。入力内容を外部に送らずに使える。

- [OpenClaw](https://github.com/openclaw/openclaw) — 自分のPCやサーバーで動かす、オープンソースのAIアシスタント。Discord・Slack・Telegram・WhatsApp・Signalなど20以上のチャットから使え、モデルはClaudeやローカルモデルなどから選べる（入力は、設定したモデルの提供元とチャットサービスに送られる）。Dockerでも導入できる。有料プランやホスト版はないと明記されている。【注意】ツールは、サンドボックスを設定しない限り、メインのセッションではホスト上で実行され、権限が広い。受信メッセージは信用できない入力として扱い、外部に公開する前にREADMEのセキュリティの手引きを読むこと。READMEは競合の製品名を挙げておらず、ChatGPTの代替は編集上の分類。 ChatGPTの代わり／MIT／★396,625／日本語の画面あり／[詳細](https://ossalt.jp/tools/openclaw/)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent) — Nous Researchが開発する、使うほど記憶とスキルが育つAIエージェント。CLIと、Telegram・Discord・Slack・WhatsApp・Signal・メールのゲートウェイで使い、実行環境はローカル・Docker・SSHなどから選べる。MCPサーバーに対応し、OpenClaw・Claude Code・Codex CLI・Cursorからの移行も用意されている。本体はMIT。有料のNous Portal（モデル利用などの契約）も案内されているが必須ではない。【注意】コマンドを実行でき、自分でスキルを作り変えるため、権限が広い。モデルやツールのAPIキーが必要。READMEは競合の製品名を挙げておらず、ChatGPTの代替は編集上の分類。 ChatGPTの代わり／MIT／★275,731／日本語の画面あり／[詳細](https://ossalt.jp/tools/hermes-agent/)
- [Ollama](https://github.com/ollama/ollama) — ローカルでモデルを動かす最も簡単な方法。コマンド1つで開始できる。 ChatGPTの代わり／MIT／★190,863／[詳細](https://ossalt.jp/tools/ollama/)
- [Stable Diffusion WebUI](https://github.com/AUTOMATIC1111/stable-diffusion-webui) — Adobe Fireflyの代わりに、画像生成AIを自分のPCで動かす定番の画面（AUTOMATIC1111）。入力欄にプロンプトを書いて生成する分かりやすい操作で、拡張機能も多い。 Adobe Fireflyの代わり／AGPL-3.0／★165,481／[詳細](https://ossalt.jp/tools/stable-diffusion-webui/)
- [Dify](https://github.com/langgenius/dify) — エージェントとRAGを画面で組む。運用に必要な管理機能が揃う。 ChatGPT Plusの代わり／Apache-2.0（改変条項あり）（ソース公開型）／★163,477／日本語の画面あり／[詳細](https://ossalt.jp/tools/dify/)
- [Open WebUI](https://github.com/open-webui/open-webui) — 自前のLLMに接続するチャット画面。権限管理と文書の取り込みを備える。 ChatGPTの代わり／Open WebUI License（ソース公開型）／★161,859／日本語の画面あり／[詳細](https://ossalt.jp/tools/open-webui/)
- [Langflow](https://github.com/langflow-ai/langflow) — ChatGPT Plusの代わりに、AIを使ったアプリやエージェントを画面上で組み立てるツール。部品を線でつないで処理を作り、Pythonで部品を自作して拡張できる。 ChatGPT Plusの代わり／MIT／★157,458／日本語の画面あり／[詳細](https://ossalt.jp/tools/langflow/)
- [ComfyUI](https://github.com/Comfy-Org/ComfyUI) — Adobe Fireflyの代わりに、画像生成AIを自分のPCで動かすツール。処理の部品（ノード）を線でつないで生成の流れを組み立てるので、細かい制御や同じ手順の繰り返しに向く。 Adobe Fireflyの代わり／GPL-3.0／★152,711／日本語の画面あり／[詳細](https://ossalt.jp/tools/comfyui/)
- [llama.cpp](https://github.com/ggml-org/llama.cpp) — 量子化してCPUでもモデルを動かす。多くのツールの土台になる。 ChatGPT APIの代わり／MIT／★140,123／[詳細](https://ossalt.jp/tools/llama-cpp/)
- [Whisper](https://github.com/openai/whisper) — Nottaの代わりに使える、OpenAIが公開した文字起こしのモデル。日本語を含む多くの言語の音声を文字にでき、翻訳もできる。Pythonから使い、GPUがあると速い。 Nottaの代わり／MIT／★115,209／[詳細](https://ossalt.jp/tools/whisper/)
- [vLLM](https://github.com/vllm-project/vllm) — OpenAI APIの代わりに、大規模言語モデルを自分のGPUで提供する推論サーバー。メモリを効率よく使い、多くのリクエストを同時に速くさばける。OpenAI互換のAPIを持つ。 OpenAI APIの代わり／Apache-2.0／★99,406／[詳細](https://ossalt.jp/tools/vllm/)
- [RAGFlow](https://github.com/infiniflow/ragflow) — ChatGPT Plusの代わりに、社内の文書を読み込ませて質問に答えさせる（RAG）ための基盤。表や図を含む文書を解析する機能を備え、回答の根拠の箇所を示せる。 ChatGPT Plusの代わり／Apache-2.0／★95,729／日本語の画面あり／[詳細](https://ossalt.jp/tools/ragflow/)
- [LobeChat](https://github.com/lobehub/lobehub) — モデルを切り替えて使えるチャット。プラグインで機能を足せる。 ChatGPTの代わり／LobeHub Community License（ソース公開型）／★86,813／日本語の画面あり／[詳細](https://ossalt.jp/tools/lobechat/)
- [GPT4All](https://github.com/nomic-ai/gpt4all) — ChatGPTの代わりに、パソコンの中だけで動くAIチャットのアプリ。インターネットにつながずに使え、手元の文書を読ませて質問することもできる。 ChatGPTの代わり／MIT／★77,334／[詳細](https://ossalt.jp/tools/gpt4all/)
- [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) — 手元の文書を読み込ませて質問する。データを外に出さずに使える。 ChatGPT with filesの代わり／MIT／★69,519／日本語の画面あり／[詳細](https://ossalt.jp/tools/anythingllm/)
- [PrivateGPT](https://github.com/zylon-ai/private-gpt) — ChatGPT Plusの代わりに、手元の文書について質問できるAIを、自分の環境で動かすための基盤。ローカルのモデルを使えば、文書を外部に送らずに使う構成にできる。 ChatGPT Plusの代わり／Apache-2.0／★57,692／[詳細](https://ossalt.jp/tools/private-gpt/)
- [whisper.cpp](https://github.com/ggml-org/whisper.cpp) — Nottaの代わりに使える、Whisperを C/C++ で動くようにした文字起こしツール。GPUがなくても動き、Apple製のチップを積んだMacでも速く動く。 Nottaの代わり／MIT／★56,409／[詳細](https://ossalt.jp/tools/whisper-cpp/)
- [LocalAI](https://github.com/mudler/LocalAI) — OpenAI APIの代わりに、OpenAIと同じ形のAPIを自分の環境で提供するツール。文章、画像、音声などのモデルを動かせ、GPUがなくても動く構成を選べる。 OpenAI APIの代わり／MIT／★51,089／[詳細](https://ossalt.jp/tools/localai/)
- [LibreChat](https://github.com/LibreChat-AI/LibreChat) — 複数のモデルを1つの画面で使う。会話の保存先を自分で選べる。 ChatGPTの代わり／MIT／★48,408／日本語の画面あり／[詳細](https://ossalt.jp/tools/librechat/)
- [Text Generation WebUI](https://github.com/oobabooga/text-generation-webui) — 各種ローカルLLMをブラウザUIから動かせる汎用インターフェース。 ChatGPT Plusの代わり／AGPL-3.0／★47,765／[詳細](https://ossalt.jp/tools/text-generation-webui/)
- [Milvus](https://github.com/milvus-io/milvus) — Pineconeの代わりに使える、大規模向けのベクトルデータベース。役割ごとに部品を分けた分散構成を取れ、大量のベクトルの検索に向く。 Pineconeの代わり／Apache-2.0／★46,917／[詳細](https://ossalt.jp/tools/milvus/)
- [Jan](https://github.com/janhq/jan) — 端末内でモデルを動かすデスクトップアプリ。通信なしで使える。 ChatGPTの代わり／Apache-2.0／★46,844／日本語の画面あり／[詳細](https://ossalt.jp/tools/jan/)
- [Quivr](https://github.com/The-Vibe-Company/quivr) — 文書や画像を取り込み、検索と、条件に合う新しい内容の知らせに変える、オープンソースのエンジン（Quivr 2.0）。開発者が自社のサービスに組み込むためのもので、完成したチャットのサービスではない。 ChatGPT Plusの代わり／MIT／★39,714／[詳細](https://ossalt.jp/tools/quivr/)
- [Langfuse](https://github.com/langfuse/langfuse) — LangSmithの代わりに使える、LLMアプリの記録と評価のツール。AIの呼び出しの流れ、かかった時間と費用を記録し、回答の質を評価して改善に役立てられる。 LangSmithの代わり／MIT（ee/ 配下は別ライセンス）／★38,940／[詳細](https://ossalt.jp/tools/langfuse/)
- [Khoj](https://github.com/khoj-ai/khoj) — ChatGPT Plusの代わりに使える、自分専用のAIアシスタント。手元のメモや文書とWebを横断して調べ、質問に答える。公式のクラウド版は終了し、自分のサーバーで動かす。 ChatGPT Plusの代わり／AGPL-3.0／★38,514／[詳細](https://ossalt.jp/tools/khoj/)
- [Continue](https://github.com/continuedev/continue) — エディタに組み込むAIコーディングアシスタント。モデルを自分で選べる。開発は終了し、公式のリポジトリは読み取り専用。 GitHub Copilotの代わり／Apache-2.0／★36,719／[詳細](https://ossalt.jp/tools/continue/)
- [Qdrant](https://github.com/qdrant/qdrant) — Pineconeの代わりに使える、ベクトルデータベース。Rust製で、単体のサーバーとして手軽に動かせる。属性での絞り込みと組み合わせた検索がしやすい。 Pineconeの代わり／Apache-2.0／★36,130／[詳細](https://ossalt.jp/tools/qdrant/)
- [Chroma](https://github.com/chroma-core/chroma) — Pineconeの代わりに使える、手軽なベクトルデータベース。Pythonから数行で使い始められ、AIアプリの試作や、小さめの規模のRAGに向く。 Pineconeの代わり／Apache-2.0／★29,939／[詳細](https://ossalt.jp/tools/chroma/)
- [InvokeAI](https://github.com/invoke-ai/InvokeAI) — Adobe Fireflyの代わりに使える、画像生成AIの作業環境。キャンバスの上で描き足しや部分の描き直しをしながら制作でき、プロの制作の流れを意識した作り。 Adobe Fireflyの代わり／Apache-2.0／★29,401／日本語の画面あり／[詳細](https://ossalt.jp/tools/invokeai/)
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) — Whisperを高速化した実装。実用的な速度で文字起こしする。 Nottaの代わり／MIT／★27,684／[詳細](https://ossalt.jp/tools/faster-whisper/)
- [WhisperX](https://github.com/m-bain/whisperX) — Whisperをもとに、単語ごとの時刻と、話している人の区別（話者分離）を付けて文字起こしするツール。会議の議事録づくりに向く。 Nottaの代わり／BSD-2-Clause／★27,063／[詳細](https://ossalt.jp/tools/whisperx/)
- [pgvector](https://github.com/pgvector/pgvector) — PostgreSQLでベクトル検索を行う拡張。既存のDBに足せる。 Pineconeの代わり／PostgreSQL／★24,085／[詳細](https://ossalt.jp/tools/pgvector/)
- [Weaviate](https://github.com/weaviate/weaviate) — Pineconeの代わりに使える、ベクトルデータベース。ベクトル検索とキーワードの検索を組み合わせた検索ができ、データとベクトルを一緒に保存する。 Pineconeの代わり／BSD-3-Clause（wl/ 配下は別ライセンス）／★17,010／[詳細](https://ossalt.jp/tools/weaviate/)
- [Phoenix](https://github.com/Arize-ai/phoenix) — LangSmithの代わりに使える、AIアプリの観測と評価のツール。LLMの呼び出しの流れを記録し、回答の評価や、RAGの検索の結果の確認に使える。 LangSmithの代わり／Elastic License 2.0（ソース公開型）／★12,776／[詳細](https://ossalt.jp/tools/arize-phoenix/)
- [Kokoro](https://github.com/hexgrad/kokoro) — Voicepeakの代わりに使える、軽い音声合成のモデル。小さなモデルながら自然な読み上げができ、少ない資源で動かせる。 Voicepeakの代わり／Apache-2.0／★10,934／[詳細](https://ossalt.jp/tools/kokoro/)
- [Piper](https://github.com/OHF-Voice/piper1-gpl) — ローカルで動く音声合成。日本語の音声も生成できる。 Voicepeakの代わり／GPL-3.0／★6,727／[詳細](https://ossalt.jp/tools/piper/)
- [Helicone](https://github.com/Helicone/helicone) — LLMの利用状況を記録する。プロキシとして挟むだけで使える。 LangSmithの代わり／Apache-2.0／★6,320／[詳細](https://ossalt.jp/tools/helicone/)
- [Whisper ASR Webservice](https://github.com/ahmetoner/whisper-asr-webservice) — 音声認識WhisperをHTTP APIとして提供するサーバ。 Otter.aiの代わり／MIT／★3,375／[詳細](https://ossalt.jp/tools/whisper-asr-webservice/)

<a id="video"></a>

## ビデオ会議・配信

会議と配信の基盤を自前で持つ。参加者数の課金から離れられる。

- [OBS Studio](https://github.com/obsproject/obs-studio) — Camtasiaの代わりに使える、画面の録画とライブ配信のソフト。複数の画面やカメラを組み合わせた録画ができ、ライブ配信の定番として広く使われている。 Camtasiaの代わり／GPL-2.0／★81,338／日本語の画面あり／[詳細](https://ossalt.jp/tools/obs/)
- [FFmpeg](https://github.com/FFmpeg/FFmpeg) — Adobe Media Encoderの代わりに使える、動画と音声の変換のコマンド。ほぼすべての形式を扱え、多くの動画のソフトが内部で使っている基盤。 Adobe Media Encoderの代わり／LGPL-2.1／★70,181／[詳細](https://ossalt.jp/tools/ffmpeg/)
- [LosslessCut](https://github.com/mifi/lossless-cut) — 動画や音声を、再エンコードせずに切り出したり、つないだりするツール。画質を落とさず、短い時間で処理できる。録画の不要な部分を削るのに向く。 Adobe Premiereの代わり／GPL-2.0／★47,345／日本語の画面あり／[詳細](https://ossalt.jp/tools/lossless-cut/)
- [Jitsi Meet](https://github.com/jitsi/jitsi-meet) — Zoomの代わりに使える、ブラウザだけで参加できるビデオ会議。アカウントなしで会議を始められ、サーバーを自分で立てることもできる。 Zoomの代わり／Apache-2.0／★30,457／日本語の画面あり／[詳細](https://ossalt.jp/tools/jitsi/)
- [Cap](https://github.com/CapSoftware/Cap) — Loomの代わりに使える、画面録画の共有ツール。録画した動画をリンクで共有でき、動画の保存先を自分で選べる。 Loomの代わり／AGPL-3.0（一部のクレートはMIT）／★27,029／日本語の画面あり／[詳細](https://ossalt.jp/tools/cap/)
- [HandBrake](https://github.com/HandBrake/HandBrake) — Adobe Media Encoderの代わりに使える、動画の変換ソフト。用途別のプリセットが多く、スマホ向けやWeb向けの形式に手軽に変換できる。 Adobe Media Encoderの代わり／GPL-2.0／★25,476／日本語の画面あり／[詳細](https://ossalt.jp/tools/handbrake/)
- [LiveKit](https://github.com/livekit/livekit) — Zoomのような音声と映像の通話を、自分のアプリに組み込むための基盤。リアルタイムの通信を扱うサーバーとSDKを提供し、AIとの音声の会話にも使われる。 Zoomの代わり／Apache-2.0／★22,835／[詳細](https://ossalt.jp/tools/livekit/)
- [MediaMTX](https://github.com/bluenviron/mediamtx) — RTSP/RTMP/HLSなど各種プロトコルに対応する配信サーバ。 Twitchの代わり／MIT／★20,971／[詳細](https://ossalt.jp/tools/mediamtx/)
- [Audacity](https://github.com/audacity/audacity) — Adobe Auditionの代わりに使える、音声の録音と編集のソフト。切り貼り、ノイズの除去、音量の調整などができ、ポッドキャストの編集にも使われる。 Adobe Auditionの代わり／GPL-3.0／★19,432／日本語の画面あり／[詳細](https://ossalt.jp/tools/audacity/)
- [Shotcut](https://github.com/mltframework/shotcut) — Adobe Premiereの代わりに使える、無料の動画編集ソフト。多くの動画の形式をそのまま読み込めて、基本的な編集に向く。Windows・Mac・Linuxで動く。 Adobe Premiereの代わり／GPL-3.0／★16,019／日本語の画面あり／[詳細](https://ossalt.jp/tools/shotcut/)
- [PeerTube](https://github.com/Chocobozzz/PeerTube) — YouTubeの代わりに、自分の動画共有サイトを立てるソフト。ほかのPeerTubeのサイトとつながり、視聴が集中したときは視聴者どうしで配信の負荷を分け合える。 YouTubeの代わり／AGPL-3.0／★15,479／日本語の画面あり／[詳細](https://ossalt.jp/tools/peertube/)
- [Owncast](https://github.com/owncast/owncast) — Twitchの代わりに使える、自分のライブ配信のサーバー。配信とチャットを1つで提供し、OBSなどの配信ソフトからそのまま配信できる。 Twitchの代わり／MIT／★11,779／日本語の画面あり／[詳細](https://ossalt.jp/tools/owncast/)
- [BigBlueButton](https://github.com/bigbluebutton/bigbluebutton) — Zoomの代わりに使える、オンライン授業向けのビデオ会議。ホワイトボード、資料の共有、録画、小部屋に分かれる機能など、授業に必要な機能を備える。 Zoomの代わり／LGPL-3.0／★9,308／日本語の画面あり／[詳細](https://ossalt.jp/tools/bigbluebutton/)
- [OpenShot](https://github.com/OpenShot/openshot-qt) — Adobe Premiereの代わりに使える、操作の分かりやすい動画編集ソフト。動画の切り貼りや、文字やトランジションの追加など、基本の編集を手軽にできる。 Adobe Premiereの代わり／GPL-3.0／★6,976／[詳細](https://ossalt.jp/tools/openshot/)
- [Kdenlive](https://github.com/KDE/kdenlive) — Adobe Premiereの代わりに使える、多機能な動画編集ソフト。複数のトラックを使った編集、エフェクト、字幕などに対応し、本格的な編集もできる。 Adobe Premiereの代わり／GPL-3.0／★6,373／日本語の画面あり／[詳細](https://ossalt.jp/tools/kdenlive/)
- [MediaCMS](https://github.com/mediacms-io/mediacms) — Vimeoの代わりに、社内向けなどの動画のポータルを作るソフト。動画の投稿、変換、公開範囲の設定、再生リストなどに対応する。 Vimeoの代わり／AGPL-3.0／★5,214／[詳細](https://ossalt.jp/tools/mediacms/)
- [OpenVidu](https://github.com/OpenVidu/openvidu) — ビデオ会議や映像の配信の機能を、自分のアプリに組み込むための基盤。自分のサーバーで動かせ、オンラインの授業や相談の窓口などのサービスづくりに使える。 Zoomの代わり／Apache-2.0／★2,154／日本語の画面あり／[詳細](https://ossalt.jp/tools/openvidu/)
- [Galène](https://github.com/jech/galene) — Zoomの代わりに使える、軽いビデオ会議のサーバー。必要な資源が少なく、小さなサーバーでも動く。少人数の打ち合わせや授業に向く。 Zoomの代わり／MIT／★1,474／[詳細](https://ossalt.jp/tools/galene/)

<a id="ecommerce"></a>

## EC・決済

自社サイトでの販売と決済を、手数料に縛られずに構築する。

- [Medusa](https://github.com/medusajs/medusa) — Shopifyの代わりに使える、ヘッドレス型のECの基盤。商品、注文、決済などの機能をAPIで提供し、お店の画面は自由に作れる。Node.js製。 Shopifyの代わり／MIT（Enterprise Edition の部分は別ライセンス）／★37,859／日本語の画面あり／[詳細](https://ossalt.jp/tools/medusa/)
- [Bagisto](https://github.com/bagisto/bagisto) — Shopifyの代わりに使える、Laravel製のECの基盤。1つのお店のほか、複数の出店者が集まるマーケットプレイスも作れる。 Shopify・BASEの代わり／MIT／★28,592／日本語の画面あり／[詳細](https://ossalt.jp/tools/bagisto/)
- [Saleor](https://github.com/saleor/saleor) — GraphQL APIを持つEC基盤。大規模な商品数に対応する。 Shopifyの代わり／BSD-3-Clause／★23,676／[詳細](https://ossalt.jp/tools/saleor/)
- [Spree](https://github.com/spree/spree) — Shopifyの代わりに使える、長く開発が続くECの基盤。消費者向け、企業間、マーケットプレイスの販売をAPIで扱える。Ruby on Rails製。 Shopifyの代わり／BSD-3-Clause／★15,900／日本語の画面あり／[詳細](https://ossalt.jp/tools/spree/)
- [Magento](https://github.com/magento/magento2) — Shopifyの代わりに使える、大規模なEC向けの基盤（Magento Open Source）。商品数や店舗数が多い場合や、細かく作り込みたい場合に選ばれる。 Shopifyの代わり／OSL-3.0／★12,250／[詳細](https://ossalt.jp/tools/magento/)
- [WooCommerce](https://github.com/woocommerce/woocommerce) — WordPress上にECを構築する。導入実績が非常に多い。 Shopify・BASEの代わり／GPL-2.0／★10,641／[詳細](https://ossalt.jp/tools/woocommerce/)
- [PrestaShop](https://github.com/PrestaShop/PrestaShop) — Shopifyの代わりに使える、ヨーロッパで広く使われるECのソフト。テーマとモジュールで見た目や機能を足せる。PHP製。 Shopifyの代わり／OSL-3.0（コアのみ）／★9,283／日本語の画面あり／[詳細](https://ossalt.jp/tools/prestashop/)
- [Vendure](https://github.com/vendurehq/vendure) — TypeScript製のヘッドレスEC。プラグインで拡張する。 Shopifyの代わり／GPL-3.0／★8,664／日本語の画面あり／[詳細](https://ossalt.jp/tools/vendure/)
- [Sylius](https://github.com/Sylius/Sylius) — Shopifyの代わりに使える、Symfony製のECの基盤。APIを中心にした作りで、事業に合わせて大きく作り替えられる。開発者向け。 Shopifyの代わり／MIT／★8,585／日本語の画面あり／[詳細](https://ossalt.jp/tools/sylius/)
- [OpenCart](https://github.com/opencart/opencart) — Shopifyの代わりに使える、PHP製のECのソフト。動作が軽く、拡張機能が多い。小さめのお店を自分のサーバーで始めるのに向く。 Shopifyの代わり／GPL-3.0／★8,252／[詳細](https://ossalt.jp/tools/opencart/)
- [Shopware](https://github.com/shopware/shopware) — Shopifyの代わりに使える、ドイツ発のECの基盤。企業間の取引（B2B）向けの機能も用意されている。Symfony製。 Shopifyの代わり／MIT／★3,491／[詳細](https://ossalt.jp/tools/shopware/)
- [EC-CUBE](https://github.com/EC-CUBE/ec-cube) — Shopifyの代わりに使える、日本で開発されたECの基盤。日本の商習慣に合わせた機能を持ち、プラグインで機能を足せる。PHP製。 Shopify・BASEの代わり／GPL-2.0／★794／日本語の画面あり／[詳細](https://ossalt.jp/tools/ec-cube/)

<a id="translation"></a>

## 翻訳

機密文書を外部APIへ送らずに翻訳する。

- [LibreTranslate](https://github.com/LibreTranslate/LibreTranslate) — 自前で動かす機械翻訳。外部APIに文章を送らずに翻訳できる。 DeepLの代わり／AGPL-3.0／★18,108／日本語の画面あり／[詳細](https://ossalt.jp/tools/libretranslate/)
- [Argos Translate](https://github.com/argosopentech/argos-translate) — DeepLの代わりに使える、オフラインで動く翻訳のツール。インターネットにつながずに翻訳でき、言語のモデルを追加して対応する言語を増やせる。 DeepLの代わり／MIT／★6,748／[詳細](https://ossalt.jp/tools/argos-translate/)
- [Weblate](https://github.com/WeblateOrg/weblate) — ソフトウェアの多言語対応を進めるための翻訳管理プラットフォーム。 Crowdinの代わり／GPL-3.0／★6,217／日本語の画面あり／[詳細](https://ossalt.jp/tools/weblate/)
- [Tolgee](https://github.com/tolgee/tolgee-platform) — アプリやWebサイトの翻訳文言を、画面上で編集しながら管理できる多言語化基盤。 Crowdinの代わり／Apache-2.0（ee/ 配下は別ライセンス）／★4,177／日本語の画面あり／[詳細](https://ossalt.jp/tools/tolgee/)

<a id="seo"></a>

## SEO・サイト分析

検索順位の記録やサイトの監査を、自前の環境で回数を気にせず行う。

- [OpenSEO](https://github.com/every-app/open-seo) — キーワード調査、順位追跡、競合分析、被リンク、サイト監査ができるSEOツール。SemrushやAhrefsの代替。セルフホストできるが、SEOデータの取得にDataForSEOのAPIキー（外部サービス・従量課金）が別途必要。AIエージェント向けのMCPも備える。 Semrushの代わり／MIT／★31,180／[詳細](https://ossalt.jp/tools/openseo/)
- [Unlighthouse](https://github.com/harlan-zw/unlighthouse) — Google Lighthouseでサイトの全ページをまとめて計測し、表示速度やSEOの点数を一覧で比べられる。 PageSpeed Insightsの代わり／MIT／★5,012／[詳細](https://ossalt.jp/tools/unlighthouse/)
- [SerpBear](https://github.com/towfiqi/serpbear) — Googleの検索順位をキーワードごとに記録し、変動をメールで知らせる順位チェックツール。Search Consoleと連携できる。検索結果の取得には外部のスクレイピングAPIかプロキシが必要。 Ahrefsの代わり／MIT／★2,231／[詳細](https://ossalt.jp/tools/serpbear/)
- [SiteOne Crawler](https://github.com/janreges/siteone-crawler) — サイト全体を巡回して、リンク切れ・SEO・表示速度・セキュリティを分析し、HTMLのレポートにまとめるクローラー。 Screaming Frogの代わり／MIT／★1,060／[詳細](https://ossalt.jp/tools/siteone-crawler/)
- [SEOnaut](https://github.com/StJudeWasHere/seonaut) — サイト全体を巡回し、リンク切れ・リダイレクト・重複タイトルなどSEOの問題を重要度別に一覧にする監査ツール。 Semrushの代わり／MIT／★891／[詳細](https://ossalt.jp/tools/seonaut/)

## ライセンス

この一覧（README.md）と data/ のファイルは、[クリエイティブ・コモンズ 表示 4.0 国際（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/deed.ja) で公開しています（[LICENSE](LICENSE)）。出典を示せば、商用を含めて自由に使えます。出典は「出典: ossalt.jp（https://ossalt.jp/）」のように示してください。

- 更新用のスクリプト（.github/ 以下）は MIT ライセンスです（[LICENSE-CODE](LICENSE-CODE)）。
- 各ソフトウェアの名前・ロゴは、それぞれのプロジェクトのものです。各ソフトウェアのライセンスは、このデータのライセンスとは別で、一覧の表示のとおりです。
- GitHubの公開データとリポジトリの自動調査に基づく参考情報で、正確さは保証しません。導入前に、各プロジェクトの公式情報を確認してください。

## 誤りの報告・掲載の提案

このリポジトリのファイルは ossalt.jp から毎日自動で作り直すため、直接の変更（Pull Request）は次の更新で上書きされます。誤りの報告や掲載の提案は、このリポジトリの Issue か、ossalt.jp の[お問い合わせ](https://ossalt.jp/contact/)・[掲載依頼](https://ossalt.jp/submit/)からお願いします。
