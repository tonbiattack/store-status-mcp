# store-status-mcp 仕様書

## 目的

Google Play / Microsoft Store / Chrome Web Store に公開している自作アプリ・拡張について、
審査状況・新着レビュー・ダウンロード数・収益を一括取得できる読み取り専用MCPサーバー。

動機: 各ストアコンソールを見に行かないと状態が分からない。
Museの朝ブリーフィングに「審査で止まっているもの・新着レビュー・異常」だけ載せたい。

## 非目的

- 公開・提出・ロールアウト・レビュー返信などの書き込み操作は一切持たない
  （任せない操作はツール自体を作らない）
- 記録・集計の台帳化はしない（必要ならスプレッドシート側でやる）
- 他人のアプリのデータ取得は対象外（自分のアプリのみ）

## 対象アプリ

| ストア | アプリ | ID | 区分 |
|---|---|---|---|
| Google Play | Pictobi | com.tonbiattack.fastestpictureviewer | 核 |
| Microsoft Store | DriveFlow | 9MTXT2DWFQSS | 核 |
| Microsoft Store | ZipSweep | 9P1CF06QFZG6 | 核 |
| Microsoft Store | Device Warden | 9P1HSTHZX5KH | 核 |
| Microsoft Store | Game Audio Manager | 9MSZ7691JXVM | 核 |
| Microsoft Store | ZipScope | 9PKL9QQXB65R | 凍結（例外検知のみ） |
| Chrome Web Store | GitHub Bulk Cloner | gnahjocpcgihifhdgoabhednldpcdpgg | 凍結（例外検知のみ） |
| Chrome Web Store | GitHub Repo Sorter | kdfckoloaojcpjpabbcjlbiekiafdmom | 凍結（例外検知のみ） |
| Chrome Web Store | GitHub Fork & Issue | ehpghgcbhmjfjhgdebndajepkahmfagj | 下書き |

対象リストは設定ファイルで差し替え可能にする（ハードコードしない）。

## ストア別 取得手段と取れるもの・取れないもの

### Google Play

- 手段: Google Play Developer API（Android Publisher API v3）+ Play Developer Reporting API
  + Cloud Storageの月次レポートCSV。サービスアカウント認証。
- 取れるもの:
  - レビュー一覧（reviews.list、星・本文・日時・バージョン・端末）
  - Android vitals（クラッシュ率・ANR率。Reporting API）
  - インストール数・評価分布・収益（Cloud Storageの月次CSVレポート経由。APIに収益エンドポイントはない）
- 取れないもの / 注意:
  - 審査状況（審査中・却下理由）はAPIで取れない。Play Console確認が必要
  - インストール・収益は月次CSVで鮮度が低い（リアルタイムではない）
  - リリースのトラック状態は edits API 経由で部分的に取れるが、書き込み権限とセットになるため
    権限設計に注意。読み取り専用権限でどこまで取れるか実装時に確認する

### Microsoft Store

- 手段: Microsoft Store Analytics API + Submission API。
  Microsoft EntraアプリをPartner Centerアカウントに紐付け、Managerロール付与、
  テナントID・クライアントID・キーでアクセストークン取得（有効60分）。
- 取れるもの:
  - 取得数（ダウンロード）、評価・レビュー、エラー（Analytics API）
  - 提出物の状態（Submission API の status 取得。審査の進行状況が取れる）
- 取れないもの / 注意:
  - 支払額（payout）はAPIで返らない。収益は価格×件数からの推定になるか、Partner Center確認が必要
  - アプリは無料中心のため、収益の優先度は低い

### Chrome Web Store

- 手段: Chrome Web Store API v2（chromewebstore.googleapis.com）。OAuth認証。
  publisher ID と item ID の両方が必要（アイテム一覧取得メソッドはない）。
- 取れるもの（v2で追加された読み取り系）:
  - 審査状態（fetchStatus: PENDING_REVIEW / STAGED / PUBLISHED / REJECTED 等、warned・takenDownフラグ）
  - 評価サマリー（getRatingSummary: 平均・星別件数）
  - レビュー（fetchReviews）
  - メトリクス（queryMetrics: インストール・ユーザー数・インプレッション等）
- 取れないもの / 注意:
  - 収益（無料拡張のため不要）
  - レビュー返信・掲載情報編集はAPI不可（本仕様では非目的）

## MCPツール案（すべて読み取り専用）

1. `get_store_status`
   - 全ストア横断サマリー。アプリごとに: 公開状態・審査状態・公開中バージョン・
     平均評価・レビュー件数・直近ダウンロード数・異常フラグ（却下、警告、取り下げ、低評価急増）
   - 引数: `store`（任意、絞り込み）、`only_anomalies`（任意、異常のみ）
2. `get_reviews`
   - 新着レビュー一覧。引数: `app`（任意）、`since`（日時）、`max_rating`（任意、低評価のみ抽出）
3. `get_metrics`
   - 期間集計。引数: `app`、`from`、`to`。ダウンロード数・ユーザー数・収益（取れる範囲、推定は明記）

各ツールの返却には取得日時とデータ鮮度（例: Playの月次CSVは何月分か）を必ず含める。
取得に失敗したストアはエラーで全体を落とさず、そのストアだけ失敗として返す。

## 認証情報の扱い

- サービスアカウントキー・Entraキー・OAuthトークンはローカル保管。リポジトリに含めない
- 設定は環境変数またはローカル設定ファイル（.gitignore対象）
- 実行形態はDSH判断: ローカル常駐 / Cloudflare Worker / tailnet経由など。
  Muse側はカスタムコネクター経由で読む想定（garmin-mcp型）
- 権限は最小化する。書き込み権限が必須のAPIは使わないか、使う場合は理由をREADMEに明記

## 受け入れ条件

- 実データで全3ストアのサマリー（get_store_status）が1回取得できる
- 審査状態が取れるストア（Microsoft Store / Chrome Web Store）では状態が表示される
- 取れない項目（Play審査状況、MS収益実額）は「取得不可」と明示され、推定値と実測値が混ざらない
- 認証情報がリポジトリに含まれていない
- Museから実際に呼んで朝ブリーフィング形式の要約が作れる

## 参考

- Google Play: Android Publisher API / Play Developer Reporting API / Cloud Storageレポート
- Microsoft Store: Store Analytics API / Submission API（Microsoft Learn）
- Chrome Web Store API v2: fetchStatus / getRatingSummary / fetchReviews / queryMetrics
  （https://developer.chrome.com/docs/webstore/api/reference/rest）
