``` clojure
(defn index-with-raw-html
  ;; View only text
  [req]
  (raw-HTML "<html><body><h1>Welcome to Tadam</h1></body></html>" {}))
```
``` clojure
(defn index-with-raw-html-and-params
  ;; View HTML
  [req]
  (raw-HTML "<html><body><h1>I love the {{ name }}</h1></body></html>" {:name "functional programming"}))
```
``` clojure
(defn index-with-html
  ;; View HTML
  [req]
  ;; path: resources/templates/web/home.html
  (render-HTML "web/home.html" {:name "Tadam"}))
```
``` clojure
(defn json-request
  ;; View JSON
  [req]
  (render-JSON {:id 101 :title "Clojure is every day more fantastic" :url "https://clojure.org/"}))
```
``` clojure
(defn all-posts
  ;; View database with multiple results
  [req]
  (let [links (query_all ["SELECT * FROM posts"])]
    (render-HTML "web/all-posts.html" {:links links})))
```
``` clojure
(defn single-post
  ;; View database with one result
  [req]
  (let [post (query_one ["SELECT * FROM posts WHERE id = ?" (Integer/parseInt (-> req :params :id))])]
    (render-HTML "web/single.html" {:post post})))
```

