[Auto-translate](https://simplelocalize.io/auto-translation/) command starts auto-translation tasks and waits until they are finished.

### Auto-translate

```properties
simplelocalize auto-translate --apiKey PROJECT_API_KEY
```


### Auto-translate with force

Use `--force` parameter to auto-translate all texts, even if they are already translated.

```properties
simplelocalize auto-translate \
  --apiKey PROJECT_API_KEY \
  --languageKeys fr,pl \
  --force
```

> **Note**: This will overwrite existing translations, so use it with caution. This options is a shortcut for `--autoTranslateOptions FORCE_REPLACE`.


### Auto-translate with custom options

Use `--autoTranslateOptions` parameter to pass custom options to the auto-translate command, for example: `USE_TRANSLATION_KEYS`.

```properties
simplelocalize auto-translate \
  --apiKey PROJECT_API_KEY \
  --languageKeys fr,pl \
  --autoTranslateOptions USE_TRANSLATION_KEYS
```