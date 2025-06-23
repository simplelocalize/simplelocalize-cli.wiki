Auto-translate command starts auto-translation tasks for all languages in the project or for languages specified in `--languageKeys` parameter.
Auto-translation configuration is taken from the last auto-translation job in the project for the given language.

```properties
simplelocalize auto-translate --apiKey <PROJECT_API_KEY>
```

**Additional parameters:**
- `--languageKeys` allows you to specify project language keys to auto-translate, e.g.: `--languageKeys en,de,fr`.