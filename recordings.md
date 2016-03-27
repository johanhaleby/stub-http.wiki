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

```clojure
{:request-spec-fn  <function that takes a request (map) that returns true/false whether this spec matches the request>
 :request-spec     <the request specification map>
 :response-spec-fn <function that takes a request (map) and return the response-spec>
 :response-spec    <the response specification map>
 :recordings       <vector of recordings>}}
```

So to get the recordings do something like this: 

```clojure
(->> server :routes :recordings)
```

Each "recording" is a tuple containing the request:

