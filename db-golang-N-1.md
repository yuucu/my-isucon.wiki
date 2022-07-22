

# プリロードサンプル

https://github.com/tatsujin-web-performance/tatsujin-web-performance/blob/main/chapter-5/list-14-15/main.go

```
func preloadUsersIn(ids []int) (map[int]User, error) {
	res := map[int]User{}

	if len(ids) == 0 {
		return res, nil
	}
	// IN句を含むクエリを構築
	// query: プレースホルダ展開されたクエリ
	// params: クエリ実行時に渡すパラメータ

	query, params, err := sqlx.In(
		"SELECT * FROM `user` WHERE `id` IN (?)",
		ids,
	)
	if err != nil {
		return nil, err
	}
	list := []User{}
	err = db.Select(
		&list,
		query,
		params...,
	)
	if err != nil {
		return nil, err
	}
	for _, l := range list {
		res[l.ID] = u
	}
	return res, nil
}
```


# joinを含むやつ
https://github.com/tatsujin-web-performance/tatsujin-web-performance/blob/main/chapter-5/list-16/main.go

まずjoinを描く


```
select p.id, u.id from posts as p
  inner join users as u
    on p.user_id = u.id
    where u.del_flg != 1
    order by p.created_at desc
    limit 20
;

```

```
```