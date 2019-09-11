## Configure

### SQLite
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