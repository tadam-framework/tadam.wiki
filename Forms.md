## Validations
``` clojure
(def validations (validate (:params req) rules-recovery-password))
```
### Check good
``` clojure
(empty? (:errors validations))
```