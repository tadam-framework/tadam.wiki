## Example

``` clojure
:profiles {
             :dev  {
                    :env {
                          ;; DEBUG
                          :debug true
                          :port  4000
                          ;; DATABASE
                          :db    {
                                  :classname   "org.sqlite.JDBC"
                                  :subprotocol "sqlite"
                                  :subname     "db.sqlite"
                                  }
                          }
                    }
             :prod {
                    :env {
                          :debug false
                          :port  80
                          }
                    }
             }
```