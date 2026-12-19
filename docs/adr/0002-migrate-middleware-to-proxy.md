# 0002. 認証ガードを Next.js 16 の proxy に移行する

- 状態: 承認済み
- 日付: 2026-12-19
- 関連: PR #35

## 背景

全ルートの認証ガード（JWT の検証、未ログイン時の `/login` へのリダイレクト、`x-user-*` ヘッダーの付与）は `src/middleware.ts` に書いていた。Next.js 16 で `middleware` は非推奨になり、`proxy` に改名された。ビルドのたびに非推奨の警告が出ており、いずれ使えなくなる。

proxy は Node.js ランタイム固定で、edge ランタイムは選べない。edge で動かす必要がある場合は middleware を使い続けるよう、公式ドキュメントで案内されている。

## 決定

`src/middleware.ts` を `src/proxy.ts` に改名し、export 名を `middleware` から `proxy` に変える。処理の中身は変えない。CVE-2025-29927 の対策（外から付けられた `x-middleware-subrequest` ヘッダーを 403 で拒否する処理）もそのまま残す。

## 検討した選択肢

| 選択肢 | 良い点 | 悪い点 |
|---|---|---|
| proxy に移行する（採用） | 非推奨の警告が消え、今後の Next.js でも使える | ランタイムが Node.js 固定になる |
| middleware のまま使う | 変更がいらない | 警告が出続ける。将来の Next.js で削除されたときに急いで直すことになる |
| codemod（`middleware-to-proxy`）で自動変換する | 手作業が減る | 変更は改名だけなので、手作業でも十分。中身を確認しながら直したかった |

## 影響

- 認証ガードは Node.js ランタイムで動く。今の実装は `runtime` を指定しておらず、JWT の検証に使う `jose` も Node.js で動くので問題ない
- デプロイ先の Vercel は Node.js ランタイムに対応している。edge ランタイムが必須の環境に移すときは、この決定を見直す必要がある
- `x-middleware-subrequest` の拒否は、proxy でも害がない多重防御として残している
