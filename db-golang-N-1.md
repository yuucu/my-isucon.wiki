

# プリロードサンプル

https://github.com/tatsujin-web-performance/tatsujin-web-performance/blob/main/chapter-5/list-14-15/main.go

```
func preloadPostsIn(ids []int) (map[int]Post, error) {
	res := map[int]Post{}

	if len(ids) == 0 {
		return res, nil
	}
	// IN句を含むクエリを構築
	// query: プレースホルダ展開されたクエリ
	// params: クエリ実行時に渡すパラメータ

	// query := "SELECT * FROM `comments` WHERE `post_id` = ?"
	query, params, err := sqlx.In(
		"SELECT * FROM `comments` WHERE `post_id` IN (?)",
		ids,
	)
	if err != nil {
		return nil, err
	}
	list := []Post{}
	err = db.Select(
		&list,
		query,
		params...,
	)
	if err != nil {
		return nil, err
	}
	for _, u := range list {
		res[u.ID] = u
	}
	return res, nil
}

```


# joinを含むやつ
https://github.com/tatsujin-web-performance/tatsujin-web-performance/blob/main/chapter-5/list-16/main.go