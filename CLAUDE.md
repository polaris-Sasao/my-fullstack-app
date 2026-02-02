# プロジェクト規約

## 概要
このプロジェクトはフルスタックWebアプリケーションです。

## 技術スタック
- Frontend: Next.js 14+ / TypeScript / Tailwind CSS
- Backend: Node.js / Express or Next.js API Routes
- Database: DynamoDB or Aurora PostgreSQL
- Infrastructure: AWS (Terraform管理)
- CI/CD: GitHub Actions

## コーディング規約
- ES Modules (import/export) 使用
- TypeScript strict mode 有効
- 関数型アプローチ推奨
- コンポーネントは機能単位で分割

## AWSアーキテクチャパターン
### 開発環境
- Amplify Hosting + Lightsail (低コスト構成)

### 本番環境
- ECS Fargate + ALB + Aurora Serverless v2
- WAF + CloudFront
- Secrets Manager / SSM Parameter Store

## Terraform構成
```
infra/
├── modules/
│   ├── network/
│   ├── compute/
│   ├── database/
│   └── security/
├── environments/
│   ├── dev/
│   └── prod/
└── backend.tf
```

## Git運用
- ブランチ命名: `feature/ISSUE-番号-概要`
- コミット: Conventional Commits形式
  - feat: 新機能
  - fix: バグ修正
  - docs: ドキュメント
  - refactor: リファクタリング
- PR作成前にテスト実行必須

## ディレクトリ構成
```
src/
├── app/          # Next.js App Router
├── components/   # UIコンポーネント
├── lib/          # ユーティリティ
├── types/        # 型定義
└── api/          # API関連
tests/
├── unit/
└── e2e/
infra/            # Terraform
docs/             # ドキュメント
```

## 重要な注意事項
- 機密情報は絶対にコミットしない
- terraform apply は必ず plan 確認後に実行
- 本番環境への変更はPR経由必須
