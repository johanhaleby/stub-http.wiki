Stub HTTP records all requests matching a specific response specification in an atom. You can get this atom from the `server` instance using `:routes`. For example:

```clojure
(ns stub-http.manual-close-test
  (:require [stub-http.core :refer :all]
            [clj-http.lite.client :as client]))

(with-open [server (start! { "/something" {:status 200 :content-type "text/plain" :body "body"}})]
    (client/get ...)
	(:routes server))
```

`routes` has the following schema:

