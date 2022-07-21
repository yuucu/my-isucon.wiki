

# プリロードサンプル

https://github.com/tatsujin-web-performance/tatsujin-web-performance/blob/main/chapter-5/list-14-15/main.go

```
// list-15 N+1データベースのプリロード(sqlx.Inを使う方法)
func preloadUsersIn(ids []int) map[int]User {
	// 結果をいれるmap(連想配列)を作成。キーはユーザーID
	users := map[int]User{}
	// ユーザーリストが空の場合
	if len(ids) == 0 {
		return users
	}
	// IN句を含むクエリを構築
	// query: プレースホルダ展開されたクエリ
	// params: クエリ実行時に渡すパラメータ
	query, params, err := sqlx.In(
		"SELECT * FROM `users` WHERE `id` IN (?)",
		ids,
	)
	if err != nil {
		log.Fatal(err)
	}
	us := []User{}
	// データベースからユーザー情報を取得
	err = db.Select(
		&us,
		query,
		params...,
	)
	if err != nil {
		log.Fatal(err)
	}
	for _, u := range us {
		users[u.ID] = u
	}
	return users
}
```