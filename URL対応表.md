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
| 本登録 | post /api/books/|  |
| 本更新 | patch /api/books/:id |  |
| 本削除 | delete /api/books/:id |  |
| 貸出一覧取得 | get /api/books/:book_id/lendings |  |
| 貸出登録 | post /api/books/:book_id/lendings |  |
| 貸出更新(返却予定日更新) | patch /api/books/:book_id/lendings/:id | |
| 貸出削除(返却日更新) | delete /api/books/:book_id/lendings/:id | |
| メモ取得 | get /api/memos/:id |  |
| メモ登録 | post /api/memos/ |  |
| メモ更新 | patch /api/memos/:id |  |
| メモ削除 | delete /api/memos/:id |  |
| User足す | | |
