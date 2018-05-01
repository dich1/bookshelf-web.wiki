# URL対応表
|API名 | sinatra URL | sinatra body |
----|----|----|
| 本一覧取得 | get /api/books/ ?page= &status= |  |
| 本ステータス毎数取得 | get /api/books/count/ |  |
| 本登録 | post /api/book/ | title image status |
| 本更新 | put /api/book/ | id title image status |
| 本削除 | delete /api/book/ | id |
| 申請中更新 | put /api/book/petition/ | id |
| 貸出中更新 | put /api/book/reading/ | id |
| 保管中更新 | put /api/book/safekeeping/ | id |
| 返却日更新 | put /api/book/return-date/ | id return-date |
| 本詳細取得 | get /api/book/detail/ | id |
| 本詳細更新 | get /api/book/detail/ | id memo |

# URL対応表
|API名 | rails URL | rails body |
----|----|----|
| 本 | get /api/books/ |  |
| 本 | post /api/books/:id |  |
| 本 | patch /api/books/:id |  |
| 本 | put /api/books/:id |  |
| 本 | delete /api/books/:id |  |
| メモ | get /api/memos/ |  |
| メモ | post /api/memos/:id |  |
| メモ | patch /api/memos/:id |  |
| メモ | put /api/memos/:id |  |
| メモ | delete /api/memos/:id |  |
| 履歴 | get /api/histories/:id |  |
| 履歴 | post /api/histories/:id |  |
| 履歴 | patch /api/histories/:id |  |
| 履歴 | put /api/histories/:id |  |
| 履歴 | delete /api/histories/:id |  |
