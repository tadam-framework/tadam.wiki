
``` clojure
(email/send "example@user.com" "my subject" (email/render "email/html/welcome.html" {}) (email/render "email/plain/welcome.txt" {}))
```

https://github.com/drewr/postal
