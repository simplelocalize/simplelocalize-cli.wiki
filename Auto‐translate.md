[Auto-translate](https://simplelocalize.io/auto-translation/) command starts auto-translation tasks and waits until they are finished.

### Auto-translate

```properties
simplelocalize auto-translate --apiKey PROJECT_API_KEY
```


### Auto-translate specified languages

Pass one or more language keys in `--languageKeys` parameter, to auto-translate selected texts.

```properties
simplelocalize auto-translate --apiKey PROJECT_API_KEY --languageKeys en,fr,de,pl
```

## Auto-translate with force

Use `--force` parameter to auto-translate all texts, even if they are already translated.

```properties
simplelocalize auto-translate --apiKey PROJECT_API_KEY --languageKeys de,pl --force
```
