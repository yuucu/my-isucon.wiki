

# プリロードサンプル

https://github.com/tatsujin-web-performance/tatsujin-web-performance/blob/main/chapter-5/list-14-15/main.go

```
func preloadUsersIn(ids []int) (map[int]User, error) {
	users := map[int]User{}

	if len(ids) == 0 {
		return users, nil
	}
	// IN句を含むクエリを構築
	// query: プレースホルダ展開されたクエリ
	// params: クエリ実行時に渡すパラメータ
	query, params, err := sqlx.In(
		"SELECT * FROM `users` WHERE `id` IN (?)",
		ids,
	)
	if err != nil {
		return nil, err
	}
	us := []User{}
	err = db.Select(
		&us,
		query,
		params...,
	)
	if err != nil {
		return nil, err
	}
	for _, u := range us {
		users[u.ID] = u
	}
	return users, nil
}
```


# joinを含むやつ
https://github.com/tatsujin-web-performance/tatsujin-web-performance/blob/main/chapter-5/list-16/main.go