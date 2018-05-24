# sinatra
|API名 | sinatra URL | sinatra params |
----|----|----|
| 本一覧取得 | get /api/books/ | ?page= &status= |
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

# rails
|API名 | rails URL | rails params |
----|----|----|
| 本一覧取得 | get /api/books/ |  |
| 本登録 | post /api/books/:id |  |
| 本更新 | patch /api/books/:id |  |
| 本削除 | delete /api/books/:id |  |
| [検討中]貸出中更新 | patch /api/books/histories/lending/ | |
| [検討中]保管中更新 | patch /api/books/histories/safekeeping/ | |
| [検討中]返却予定日更新 | patch /api/books/histories/return-due-date/ | |
| [検討中]返却日更新 | patch /api/books/histories/return-date/ | |
| メモ取得 | get /api/memos/:id |  |
| メモ登録 | post /api/memos/:id |  |
| メモ更新 | patch /api/memos/:id |  |
| メモ削除 | delete /api/memos/:id |  |
| 履歴一覧取得 | get /api/histories/:id |  |
| 履歴登録 | post /api/histories/:id |  |
| 履歴更新 | patch /api/histories/:id |  |
| 履歴削除 | delete /api/histories/:id |  |
| User足す | | |
