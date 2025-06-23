Publish command updates translations on [translation hosting](https://simplelocalize.io/translation-hosting/). It behaves exactly the same as publish buttons in Web UI (Project -> Hosting).


```
simplelocalize publish
  --apiKey PROJECT_API_KEY
  --environment _latest
```

#### Example

Publish translations from the `_latest` environment to `_production` environment.


```
simplelocalize publish 
  --apiKey PROJECT_API_KEY
  --environment _production
```
