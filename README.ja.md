# 🚛 Truck Track Dashboard

トラックの位置・速度・バッテリー残量を、地図でリアルタイムに確認できるWebアプリです。
**Python（FastAPI）・PostgreSQL・Docker** を使って、バックエンドを中心に個人で開発しました。

**▶ [デモを見る](https://admiral8.github.io/truck-track-dashboard/)**（インストール不要。デモ用の30台が動きます）

![ダッシュボードの画面](screenshots/dashboard_ja.jpg)

[English README](README.md)

## 作った理由

もともと車や自動運転に興味があり、物流のシステムがどのように動いているのかを、自分で作って理解したいと思いました。

## できること

- 101台のトラック（シミュレーター）のデータを約3秒ごとに受信・保存
- 最新の位置と状態を地図に表示（3秒ごとに自動更新）
- 一覧画面で、トラックIDの検索と状態での絞り込み
- 5分以上データが届かないトラックを「Offline」と表示

## 工夫した点

### 1. 最新位置の取得を高速化（約3.3秒 → 約0.2ミリ秒）

| | 内容 |
|---|---|
| **課題** | 地図に必要なのは最新の位置だけなのに、毎回すべての履歴から探していたため、データが増えるほど遅くなった |
| **対応** | 履歴用の `telemetry_logs` とは別に、1台につき1行だけを持つ `trucks_latest` テーブルを作り、UPSERTで更新するようにした |
| **結果** | SQLの実行時間が約3.3秒から約0.2ミリ秒になった |

### 2. 不正なデータを保存しない

Pydanticで入力をチェックしています。例えば、バッテリーは0〜100、緯度は-90〜90だけを受け付けます。範囲外のデータはエラーになり、データベースには入りません。

### 3. サーバーを再起動してもデータが消えない

最初は最新データをメモリに保存していたため、再起動すると地図から消えていました。データベースから読み込む形に直し、再起動後も表示できるようにしました。

### 4. 地図のトークンをGitHubに残さない

Mapboxのトークンは設定ファイルに分けて `.gitignore` で除外し、公開時はGitHub ActionsのSecretsから読み込んでいます。公開トークンはブラウザから見えるため、Mapbox側で使用できるURLも制限しています。

## システム構成

```mermaid
flowchart LR
    S["シミュレーター<br>Python・101台"] -->|"POST 約3秒ごと"| A["API<br>FastAPI"]
    A -->|"履歴として追加"| L[("telemetry_logs")]
    A -->|"最新だけ更新"| T[("trucks_latest")]
    T --> A
    A -->|"GET 3秒ごと"| F["画面<br>JavaScript・Mapbox"]
```

## 使用技術

| 分類 | 技術 |
|---|---|
| バックエンド | Python、FastAPI、Pydantic |
| データベース | PostgreSQL 16 |
| フロントエンド | HTML、CSS、JavaScript、Mapbox GL JS |
| 環境・公開 | Docker Compose、GitHub Actions、GitHub Pages |

## API

| メソッド | パス | 内容 |
|---|---|---|
| POST | `/api/v1/telemetry` | トラックのデータを受信・保存 |
| GET | `/api/v1/trucks` | 全トラックの最新データを取得 |
| GET | `/health` | サーバーの動作確認 |

## 動かし方

Docker DesktopとPython 3、[Mapbox](https://account.mapbox.com/)の公開トークンが必要です。

```bash
git clone https://github.com/admiral8/truck-track-dashboard.git
cd truck-track-dashboard

# 1. 設定ファイルを作る
cp .env.example .env
cp frontend/config.example.js frontend/config.js   # トークンを書き込む

# 2. API・データベース・シミュレーターを起動
docker compose up --build -d

# 3. 画面を起動
python3 -m http.server 5500 --directory frontend
```

- 画面：http://localhost:5500
- APIドキュメント：http://localhost:8000/docs
- 停止：`docker compose down`

## 今後の予定

- [ ] pytestによるAPIのテストと、GitHub Actionsでの自動実行
- [ ] 走行ルートの履歴を地図に表示
- [ ] ログイン機能（管理者と閲覧者の権限を分ける）
