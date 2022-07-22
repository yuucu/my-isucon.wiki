

# NamedExec sample
```
package main

import (
	"fmt"
	"log"

	_ "github.com/go-sql-driver/mysql"
	"github.com/jmoiron/sqlx"
)

type User struct {
	ID   int32  `db:"id"`
	Name string `db:"name"`
}

var db *sqlx.DB

func main() {
	host := "127.0.0.1"
	port := "3306"
	user := "root"
	password := "root"
	dbname := "gosample"

	dsn := fmt.Sprintf(
		"%s:%s@tcp(%s:%s)/%s?charset=utf8mb4&parseTime=true&loc=Local",
		user,
		password,
		host,
		port,
		dbname,
	)

	db, err := sqlx.Open("mysql", dsn)
	defer db.Close()
	if err != nil {
		log.Fatalf("Failed to connect to DB: %s.", err.Error())
	}
	defer db.Close()

	userNames := []string{"tom", "james", "piyo", "alex", "josh"}
	users := make([]User, len(userNames))
	for i, v := range userNames {
		users[i] = User{
			ID:   int32(i),
			Name: v,
		}
	}
	err = bulkInsertUser(users)
	if err != nil {
		log.Fatalf(err.Error())
	}
}

func bulkInsertUser(users []User) error {
	query := `INSERT INTO user (id, name) VALUES (:id, :name)`
	_, err := db.NamedExec(query, users)
	if err != nil {
		return err
	}
	return nil
}
```


# ?使うやつ

https://github.com/yuucu/isucon11-qualify/compare/e7c39d91fd6de78603de36da0d16e779aa481d77...3f8920ca29a377da893c12c24d6e7ea47917db43