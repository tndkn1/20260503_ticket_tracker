<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

# ADR（Architecture Decision Record）

技術・設計上の判断を伴う変更をするときは、`docs/adr/` に ADR を書き、その変更と同じ PR に含めること。

- 対象と書き方は `docs/adr/README.md`、書式は `docs/adr/template.md` に従う。日本語で書く。
- ファイル名は `NNNN-<kebab-case の英語タイトル>.md`。番号は `docs/adr/README.md` の一覧の続きにし、一覧にも1行追加する。
- 承認済みの ADR の本文は書き換えない。判断を変えるときは新しい ADR を書き、古い ADR の状態を「置き換え済み（NNNN）」にする。
- 単純なバグ修正、lint や文言の修正、判断を伴わない依存の patch / minor 更新には不要。迷ったら書く。
