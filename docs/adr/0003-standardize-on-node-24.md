# 0003. Node.js を 24（LTS）に揃え、npm 12 を使う

- 状態: 承認済み
- 日付: 2026-12-19
- 関連: PR #37、PR #38

## 背景

Node.js のバージョンが環境ごとにばらばらだった。

| 環境 | 変更前 |
|---|---|
| ローカル開発 | Node 25.9.0 / npm 11 |
| Vercel（本番・プレビュー） | Node 24.x |
| GitHub Actions（SBOM ワークフロー） | Node 20 |

Node 25 は奇数番号のリリースで、長期サポート（LTS）にはならない。Node 20 はサポートの終わりが近い。npm 12 は Node 22・24・26 以上にしか対応しておらず、Node 25 では使えなかった。

## 決定

すべての環境で Node.js 24（LTS）を使う。

- ローカル開発: Homebrew の `node@24` を使う。`node`（25）はアンインストールした
- GitHub Actions: `actions/setup-node` の `node-version` を 24 にする
- Vercel: 今の 24.x のまま
- npm は、ローカル開発では 12 を使う。npm 12 に必要な設定は [0004](0004-pin-allowed-install-scripts.md) を参照

## 検討した選択肢

| 選択肢 | 良い点 | 悪い点 |
|---|---|---|
| すべて Node 24（LTS）に揃える（採用） | 本番と同じ環境で開発・CI ができる。長期サポートがある。npm 12 が使える | Node 25 の新機能は使えない |
| ローカルは Node 25 のままにする | 最新の機能が使える | 本番と違う環境になる。LTS にならない。npm 12 が使えない |
| Node 26 以上に揃える | より新しい | Vercel の本番が 24.x のため揃えられない |

## 影響

- ネイティブモジュール（`better-sqlite3`）は Node のバージョンごとにビルドが必要なので、Node を変えたら作り直す
- `brew upgrade node@24` をすると、npm が Node 付属の版に戻ることがある。そのときは `npm install -g npm@12` で入れ直す
- Vercel CLI は Homebrew の版が古いまま更新されなかったため、`npm install -g vercel` で入れている。更新は `npm update -g vercel` で行う
- Node 26 以上が LTS になり、Vercel が対応したら、この決定を見直す
