# 作るもの
- TODOアプリ
# 仕様
## フロントエンド
### 言語
- TS, html, css
### UI Lib
- React
### libs
- zod
- openapi
- tanstack query
- YamadaUI
### パッケージマネージャー
- pnpm
### 制約
- kurakkeが思う最低限くらいの綺麗さのコード
- dir構成は事前に決めときます

## バックエンド
### 言語
- Java21
### 開発環境
- IntelliJ
- Docker
### DB
- ポスグレ
### パッケージ管理ツール
- Maven
### フレームワーク
- 大体OK
### ユーザ数
- とりあえず1人
### 制約
- Controller, Handler, Repository, buisiness(service), entityに分けること
    - Controller
        全体実行部
    - Handler
        個別実行部, CLI-Handlerなど
    - Repository
        DBとの接続を行う部分
    - buisiness(service)
        Appのロジックを書く部分
    - entity
        データ
- テストは書くこと（出来たら）
    - JUnit5を使え
    - 単体テストを書くこと
    - 正常系、準正常系のテストを書くこと
- REST API（RESTfulではなくてもいい。俺もよくわからん）or Webhook
    - とりあえずAPIなら何でもいい
- OpenAPIの定義のしたがってもらいます。
    # create
        - create task
    # read
        - read task
        - read task list
        - read deleted task list
    # update
        - title, content update
        - progress_status update
    # delete
        - delete task
- テーブル定義にもしたがってもらいます。
    # todos
        - id                # id
        - title             # task title
        - description       # task discription
        - progress_status   # task progress status
        - created_at
        - updated_at
        - is_deleted        # 消してもいい

# そのほか細かいところ
- localhostでdockerを立てて、AppServer, DBServerを作ること
- バックエンドを作ってからフロントにつなぐ

