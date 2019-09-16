## Configure

### SQLite
                 [org.xerial/sqlite-jdbc "3.7.2"]

``` clojure
 :db {
        :classname   "org.sqlite.JDBC"
        :subprotocol "sqlite"
        :subname     "db.sqlite"
        }
```

### MySQL
``` clojure
 :db {
       :dbtype "mysql"
       :dbname "clojure_test"
       :user "clojure_test"
       :password "clojure_test"
       }
```

### PostgreSQL

                [org.postgresql/postgresql "42.2.6"]

``` clojure
 :db {
       :dbtype "postgresql"
       :dbname "example"
       :host "localhost"
       :user "postgres"
       :password "postgres"
       :ssl false
       :sslfactory "org.postgresql.ssl.NonValidatingFactory"
       }
```

### URI: Support PostgreSQL (Heroku, RedHat OpenShift and others) and MySQL

                 [com.carouselapps/to-jdbc-uri "0.5.0"]


``` clojure
 :db {
      :connection-uri (to-jdbc-uri "postgresql://postgres:postgres@localhost:5432/example?ssl=false&sslfactory=org.postgresql.ssl.NonValidatingFactory")
     }
```
## Migrate

``` bash
lein migrate
```
``` bash
lein rollback
```

## Query

``` clojure
[tadam.db :refer [query_one]]

(query_one ["SELECT * FROM users WHERE id = ?" 1])
```
``` clojure
[tadam.db :refer [query_all]]

(query_all ["SELECT * FROM posts"])
```
## Insert

``` clojure
(insert :users [{:first_name "Doctor" :email "who@tardis.time" :password "I hate Daleks" :role_id 1 :is_active true}])
```