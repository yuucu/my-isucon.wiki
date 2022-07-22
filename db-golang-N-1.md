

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
		select 
			p.id as id, 
			u.id as user_id,
			p.imgdata as imgdata, 
			p.body as body, 
			p.mime as mime
		from posts as p
		inner join users as u
			on p.user_id = u.id
			where u.del_flg != 1
			order by p.created_at desc
			limit 20
```


explainもしてみる


コード書く

```
func hoge() (map[int]Post, error) {
	res := map[int]Post{}

	/*
		ID           int       `db:"id"`
		UserID       int       `db:"user_id"`
		Imgdata      []byte    `db:"imgdata"`
		Body         string    `db:"body"`
		Mime         string    `db:"mime"`
		CreatedAt    time.Time `db:"created_at"`
	*/
	q := `
		select 
			p.id as id, 
			u.id as user_id,
			p.imgdata as imgdata, 
			p.body as body, 
			p.mime as mime
		from posts as p
		inner join users as u
			on p.user_id = u.id
			where u.del_flg != 1
			order by p.created_at desc
			limit 20
	`
	list := []Post{}
	err := db.Select(
		&list,
		q,
	)
	if err != nil {
		return nil, err
	}
	for _, l := range list {
		res[l.ID] = l
	}
	return res, nil
}
```