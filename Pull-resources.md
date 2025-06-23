Pull command downloads files from [translation hosting](https://simplelocalize.io/translation-hosting/).

```
simplelocalize pull
  --apiKey PROJECT_API_KEY
  --pullPath PULL_PATH
  --environment _latest
```

#### Example

Pulls translations from the `_latest` environment.

```
simplelocalize pull 
  --apiKey PROJECT_API_KEY 
  --pullPath ./hosting/ 
  --environment _latest
```

## Configuration

### Choose environment 

You can change the environment from which you want to pull translation using `--environment` parameter, for example:

```
--environment _production
```

`_latest` and `_production` are default environments, but you can also configure [additional hosting environments](https://simplelocalize.io/docs/translation-hosting/environments/#custom-environments) 

### Filter resources

You can filter which resources you would like to fetch using `--filterRegex` parameter, for example:

```
--filterRegex '__index.json'
```

