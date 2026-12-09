# fullstack-lab-auth

学習用のタスク管理アプリ [fullstack-lab](https://github.com/ht-0328/fullstack-lab) の中で、一般利用者のアカウントを管理する API（認証 API）です。Keycloak の realm `customer` の定義も、このリポジトリにあります。

- 機能: アカウントの登録、参照、パスワード変更
- 対象外: ログイン（トークンの発行）と、社員のアカウント。ログインは、Keycloak のログイン画面で行う
- 言語とフレームワーク: Kotlin、Spring Boot
- 呼び出し元: fullstack-lab では、BFF（画面専用のサーバー側 API。[fullstack-lab-web](https://github.com/ht-0328/fullstack-lab-web) にある）が呼ぶ
- DB: なし。アカウントは、Keycloak（ログインを受け付けて、トークンを発行するサービス）に登録する
- 外部 API: Keycloak の Admin API（Keycloak のユーザーを作成、更新する管理用の API）
- 呼び出し元の認証と認可: 行わない。この API は、呼び出し元を確かめない。fullstack-lab では、BFF が行う
- 外部公開: fullstack-lab ではしない。入口の Nginx は、この API へリクエストを転送しない
- サブモジュール: fullstack-lab の `auth/`

```
ブラウザ ─▶ Nginx ─▶ BFF ─▶ 認証 API（このリポジトリ）─▶ Keycloak（realm customer）
```

全体の構成と起動の手順は、[fullstack-lab の README](https://github.com/ht-0328/fullstack-lab#readme) にあります。

## エンドポイント

リクエストとレスポンスの項目は、[openapi/auth.yaml](openapi/auth.yaml) にあります。

| 機能 | メソッドとパス | 説明 |
|---|---|---|
| アカウントの登録 | `POST /auth/v1/customers` | メールアドレス、姓、名、パスワードを受け取り、Keycloak にユーザーを作る。作ったユーザーに、ロール `customer` を付ける。登録したアカウントを返す |
| アカウントの参照 | `GET /auth/v1/customers/{id}` | ID で指定したアカウントの、メールアドレス、姓、名を返す |
| パスワード変更 | `PUT /auth/v1/customers/{id}/password` | 現在のパスワードと、新しいパスワードを受け取る。現在のパスワードが正しければ、新しいパスワードに変える |

- ID は、Keycloak のユーザー ID です。ログイン後のトークンに入る `sub` と同じ値です。

## フォルダ構成

```
auth/
├── openapi/auth.yaml                     # OpenAPI の仕様
├── src/main/kotlin/                      # API の実装（手で書くコード）
├── src/generated/                        # 仕様から生成したコード（手で直さない）
├── src/test/                             # 単体テスト
├── client/                               # この API を呼ぶためのライブラリ auth-client
├── keycloak/import/customer-realm.json   # Keycloak の realm customer の定義
├── karate/                               # API テスト
├── compose.test.yaml                     # API テスト用の Compose の定義
├── Dockerfile                            # API のイメージ。単体テストもここで動かす
└── build.gradle.kts、gradle.properties   # ビルドの設定と、API のバージョン
```

## Keycloak への接続

- この API は、Keycloak の Admin API を呼んで、ユーザーを作成、取得、更新します。
- Admin API は、Keycloak のクライアント `auth-api` のサービスアカウント（人ではなく、プログラムが使うアカウント）で呼びます。
- 接続先は、次の環境変数で決まります（[application.yml](src/main/resources/application.yml)）。

| 環境変数 | 説明 | 既定値 |
|---|---|---|
| `KEYCLOAK_BASE_URL` | Keycloak の URL | なし（必須） |
| `KEYCLOAK_REALM` | realm の名前 | `customer` |
| `AUTH_API_CLIENT_ID` | Admin API を呼ぶクライアントの ID | `auth-api` |
| `AUTH_API_CLIENT_SECRET` | そのクライアントのシークレット | なし（必須） |

## realm `customer` の定義

- realm は、Keycloak の中で、ユーザーと設定を分ける単位です。一般利用者は、realm `customer` に登録します。
- 定義は [keycloak/import/customer-realm.json](keycloak/import/customer-realm.json) にあります。
- 定義の中身は、次の 4 つです。
  - ロール `customer`
  - ログインに使うクライアント `fullstack-lab-customer`
  - この API が Admin API を呼ぶためのクライアント `auth-api`
  - テストユーザー `alice`、`bob`
- Keycloak は、起動時にこのファイルを取り込みます（起動オプション `--import-realm`）。
- ファイルの中の `${...}` は、Keycloak が起動時に環境変数の値で置き換えます。シークレットをファイルに書かないためです。
- fullstack-lab の Compose も、このファイルを Keycloak に渡しています。

## OpenAPI の仕様と生成コード

- [openapi/auth.yaml](openapi/auth.yaml) は、リクエストとレスポンスの形式を書いた OpenAPI の仕様です。
- fullstack-lab では、この仕様を「契約」とも呼びます。
- 仕様から、次の 2 つのコードを生成します。

| 生成物 | 出力先 | 説明 |
|---|---|---|
| サーバー側のコード | `src/generated` | リクエストを受け取るクラスのインターフェースと、リクエストとレスポンスのクラス。[CustomerController](src/main/kotlin/com/example/fullstacklab/auth/customer/CustomerController.kt) が、このインターフェースを実装する |
| `auth-client` | `client/src/generated` | この API を呼ぶためのライブラリ（API クライアント） |

- 生成したコードは git に入れます。手では直しません。
- 生成し忘れと手での修正は、`docker build --target test .` が見つけます（[Dockerfile](Dockerfile) の `check-generated` ステージ）。

## API クライアント `auth-client`

- この API を呼ぶときは、`auth-client` を使います。HTTP のリクエストを自分で組み立てずに、関数の呼び出しで API を呼べます。
- `auth-client` は Kotlin のライブラリで、仕様から生成します。
- 呼び出しに使うクラスは [CustomersApi](client/src/generated/kotlin/com/example/fullstacklab/authclient/apis/CustomersApi.kt) です。
- fullstack-lab では、BFF が使っています。

### 依存の追加

呼ぶ側の `build.gradle.kts` に、次の 1 行を足します。

```kotlin
implementation("com.example.fullstacklab:auth-client:<バージョン>")
```

- バージョンは、この API のバージョンと同じです（[gradle.properties](gradle.properties) の `version`）。
- 取得元は、`auth-client` を publish した Maven リポジトリです。

### publish

- publish は、`auth-client` を Maven リポジトリ（Java と Kotlin のライブラリの置き場）に登録することです。呼ぶ側は、そこから取得します。
- publish 済みのバージョンは上書きしません。API を変えたら、バージョンを上げます。
- main にマージすると、CI が GitHub Packages（GitHub が提供するライブラリの置き場）へ publish します。テストが通ったときだけです。同じバージョンが publish 済みなら、何もしません。

手元で publish するコマンドは、次のとおりです。

```bash
./gradlew :client:publish
```

- ホストに JDK が無いときは、fullstack-lab の `./scripts/publish-clients.sh` を使います。
- publish 先は、次の環境変数で決まります。

| 環境変数 | 説明 | 既定値 |
|---|---|---|
| `MAVEN_REPO_PUBLISH_URL` | publish 先の Maven リポジトリの URL | `http://localhost:8081/releases`（fullstack-lab がローカルで起動する Maven リポジトリ Reposilite） |
| `MAVEN_REPO_USER`、`MAVEN_REPO_PASSWORD` | publish 先の資格情報 | 空 |

## API の変更手順

1. [openapi/auth.yaml](openapi/auth.yaml) を直します。
2. バージョンを上げます。次の 2 か所を同じ値にします。値が違うと publish が失敗します。
   - [openapi/auth.yaml](openapi/auth.yaml) の `info.version`
   - [gradle.properties](gradle.properties) の `version`
3. `./gradlew generate` でコードを生成し直します。ホストに JDK が無いときは、fullstack-lab の `./scripts/generate.sh` を使います。
4. 実装とテストを直します。
5. 生成したコードも同じコミットに含めて、PR を出します。
6. PR を main にマージします。CI が、新しいバージョンの `auth-client` を publish します。
7. この API を呼ぶ側で、`auth-client` のバージョンを上げます。fullstack-lab では、`web` リポジトリの `bff/gradle.properties` にある `authClientVersion` です。

## テスト

テストは 2 種類です。どちらも Docker の中で動きます。ホストに JDK は要りません。

| 種類 | コマンド | 確認内容 |
|---|---|---|
| 単体テスト | `docker build --target test .` | 生成したコードが仕様と一致すること。Keycloak の Admin API の呼び出し（[CustomerAccountServiceTest](src/test/kotlin/com/example/fullstacklab/auth/customer/CustomerAccountServiceTest.kt)） |
| API テスト | `docker compose -f compose.test.yaml build && docker compose -f compose.test.yaml run --rm karate` | 起動した API が、仕様どおりのレスポンスを返すこと（[customers.feature](karate/features/customers.feature)） |

- **API テストのツール**: Karate（HTTP の API をテストするツール）です。
- **API テストの構成**: [compose.test.yaml](compose.test.yaml) が、この API と Keycloak だけを起動します。Keycloak は実物で、realm `customer` の定義を取り込みます。他のリポジトリは要りません。
- **API テストの停止と削除**: `docker compose -f compose.test.yaml down -v`
- **全体構成での実行**: fullstack-lab の `./scripts/api-test.sh` を使います。
- **CI**: PR と main への push で、この 2 種類を実行します（[.github/workflows/ci.yml](.github/workflows/ci.yml)）。

## 設計の文書

- エンドポイントごとの処理内容、Keycloak の呼び出し、realm `customer` の設定、エラーレスポンス: fullstack-lab の [docs/design/auth/](https://github.com/ht-0328/fullstack-lab/blob/main/docs/design/auth/README.md)
