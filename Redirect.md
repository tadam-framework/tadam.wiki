[tadam.utils :refer [redirect]]

(redirect (add-session req :user (user :id)) "/private/"))
