## コマンド

```sh
######### C# ###########
# アプリ作成
dotnet new webapi -n HappyWedding
# 起動
dotnet run

######### Next ##########
# アプリ作成
npx create-next-app@latest
# 起動
npm run dev
```

# C# アプリ作成コマンド

```sh
# 各種Webアプリテンプレート
dotnet new webapi -n MyWebApi        # Web API
dotnet new mvc -n MyMvcApp          # MVC アプリ
dotnet new webapp -n MyWebApp       # Razor Pages
dotnet new blazorserver -n MyBlazor # Blazor Server
dotnet new grpc -n MyGrpcService    # gRPC サービス
```

- `dotnet new webapi -n MyWebApi`

  - RESTful API 専用のバックエンドサービス
  - JSON でデータをやり取り
  - UI（HTML）は含まない
  - フロントエンド（React、Vue、Angular 等）と組み合わせて使用

- `dotnet new mvc -n MyMvcApp`

  - Model-View-Controller パターン
  - サーバーサイドレンダリング
  - HTML + CSS + JavaScript で完全な Web サイト
  - 従来的な Web アプリケーション

- `dotnet new webapp -n MyWebApp`

  - ページベースのアプローチ
  - MVC より軽量
  - 1 つのページに 1 つのファイル
  - 小規模～中規模の Web サイト向け

- `dotnet new blazorserver -n MyBlazor`

  - C#でフロントエンドを書ける
  - リアルタイム通信（SignalR 使用）
  - コンポーネントベース
  - サーバーで処理、結果をブラウザに送信

- `dotnet new grpc -n MyGrpcService`
  - 高性能な RPC（Remote Procedure Call）
  - Protocol Buffers を使用
  - マイクロサービス間通信に最適
