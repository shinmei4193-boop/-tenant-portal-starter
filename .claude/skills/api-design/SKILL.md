---
name: api-design
description: 「API を決めて」「API の一覧を作って」「リクエストとレスポンスの形を決めて」と頼まれたとき。docs/backlog.md と docs/db.md から、API の一覧と、それぞれの入力、処理、出力、エラーを docs/api.md にまとめる（Section 4.2）。API design, endpoints, request/response, error codes.
---

# api-design：API の約束を書く（Section 4.2）

## 最初に呼ぶスキル
- Skill ツールで `api-and-interface-design` を呼ぶ。約束を先に決める進め方と、エラーの形のそろえ方は、このスキルに従う。名前やエラーの code は、CLAUDE.md の「決めた名前」に書いてあればそれを、なければ下の「おすすめの名前」を案として出す。

## 読むもの
- CLAUDE.md の「用意してある部品」（apiError）と「決めた名前」（API、エラーの code、AI の回答の形が、もう書いてあれば）
- docs/backlog.md（受け入れ条件）、docs/db.md（表と列）

## 作るもの：docs/api.md
最初に API の一覧の表（メソッド、パス、送るもの、返すもの）。書くのは MVP の API だけ。2回目のイテレーションの API は、2回目で作る機能を人が決めてから足す（いまは書かない）。そのあと、API ごとに次の形で書く。
```markdown
## POST /api/ask
- だれが：ログインしたテナント（Cookie の sid）
- 入力：{ "question": "…" }（前後の空白を除いて1〜500文字。src/schemas/ask.ts の AskSchema）
- 処理：1. 入力を確かめる 2. セッションから building_id を知る 3. 個人情報を伏せる 4. そのビルのマニュアルから近いページを3つまで探す 5. LLM で回答を作る（1回だけ）6. inquiries に記録する
- 出力：200 { "answer", "urgency", "category", "source_page" }（この4つだけ）
- エラー：400 INVALID_QUESTION、401 NOT_LOGGED_IN、429 TOO_MANY_REQUESTS（取り決めだけ。MVP では作らない）、503 LLM_UNAVAILABLE
```

## このプロジェクトの決まり
- CLAUDE.md の「決めた名前」に、API とエラーの code がもう書いてあれば、そのとおりにする。まだ書いていなければ、次の「おすすめの名前」を案として出し、人に選んでもらう
- エラーの形は、すべての API で `{ "error": { "code": "…", "message": "…" } }`（src/lib/errors.ts の apiError で返す）。message は画面にそのまま出せる日本語
- ビルの id は、入力から受け取らず、いつも Cookie のセッションから知る
- 返す形は、項目を足したり、別の形で包んだりしない（テストが、この形を確かめる）

## おすすめの名前（案。人が別の名前にしてもよい）
- **MVP の API は3つ**（ストーリー1〜4）
  - POST /api/session：{code} → 200 と Set-Cookie（sid。HttpOnly、SameSite=Lax、期限 SESSION_DAYS 日）。コードが違えば 401 と INVALID_CODE
  - DELETE /api/session：204（中身なし）
  - POST /api/ask：{question}（1〜500文字）→ 200 と `{ "answer", "urgency", "category", "source_page" }` の4つだけ
- エラーの code：INVALID_CODE（401。コードが違う）、NOT_LOGGED_IN（401）、INVALID_QUESTION（400）、LLM_UNAVAILABLE（503。LLM が使えない、または回答の形が読み取れない）、TOO_MANY_REQUESTS（429。回数の上限。取り決めだけ書き、MVP のあとで作る）
- AI の回答の項目は answer、urgency（high、medium、low）、category、source_page（Section 5.2 の ai-design のスキルで、形を決める）

## 決めた名前を CLAUDE.md に書き足す
- 人が「この案でよい」「CLAUDE.md に書き足して」と言ったら、CLAUDE.md の「決めた名前」の「API と返す形、エラーの code：」の行を、決めた API（メソッド、パス、送るもの、返す形）とエラーの code（状態の番号と意味）に置き換える。2回目のイテレーションで API を足したときも、同じ行に書き足す
- 人が頼まない限り、CLAUDE.md は変えない。ほかの行や節は変えない
- 書き足したら、人に「エディタで CLAUDE.md を開いて、書き足されたことを確かめてください」と伝える

## 確かめること
- MVP のどの受け入れ条件も、MVP の API のどれかで満たせる
- ログインの API を除き、すべての API に 401 の場合が書いてある
- 出力の形が、docs/mock/ に出す項目と合っている

## やらないこと
- コードは書かない（Chapter 6・7 で、tdd のスキルを使って作る）
