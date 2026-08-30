# Rails 0→1 PoC Template

Ruby on Railsで新規プロダクトを0→1開発するためのリポジトリです。開発速度、単純さ、低い運用コスト、Rails Wayとの整合性を優先します。

## 現在の状態

このリポジトリは**ドキュメント基盤のみ**です。Railsアプリケーション、依存関係、データベース、テスト、CI、コンテナ、デプロイ先はまだ作成・設定されていません。

そのため、現時点では有効なsetup、development、test、deployコマンドはありません。アプリケーションを生成したときに、実在するコマンドだけをこのREADMEと[AGENTS.md](AGENTS.md)へ追加してください。

決定済みの初期技術方針は、実装済みの構成ではありません。現在の状態と採用方針の区別は[Architecture documentation](docs/architecture/README.md)を参照してください。

## Documentation

- AI Coding Agent向けの入口: [AGENTS.md](AGENTS.md)
- AI Agentの行動規範: [docs/ai/README.md](docs/ai/README.md)
- 現在の構成と初期採用方針: [docs/architecture/README.md](docs/architecture/README.md)
- 技術判断と再評価条件: [docs/adr/README.md](docs/adr/README.md)
- プロダクト知識: [docs/product/README.md](docs/product/README.md)

## Initial technical direction

初期構成はRuby 4系、Rails 8.1系、PostgreSQLを使うRails monolithを基本とします。UIはERB、Hotwire、Importmap、Propshaft、Tailwind CSSを優先し、非同期処理・キャッシュ・Action CableにはSolid Stackを使います。初期デプロイ方式はKamalです。

詳細と例外条件は[Architecture Decision Records](docs/adr/README.md)にあります。正確なRuby/Railsバージョン、データベース構成、認証・認可要件、ホスティング先などは、アプリケーション作成時またはプロダクト要件確定時に決定します。

## Before application bootstrap

人間が少なくとも次を決定してから、実装と文書を同じ変更で更新します。

- プロダクトの対象ユーザー、解決する問題、主要な用語
- PostgreSQLを使うか、極小PoCとしてSQLiteを例外採用するか
- ローカル開発方法とサポート対象OS
- 本番ホスティング先、環境数、バックアップ要件
- 認証方式、認可モデル、データ分離要件

未決事項の一覧は各architecture文書と[Product documentation](docs/product/README.md)にあります。
