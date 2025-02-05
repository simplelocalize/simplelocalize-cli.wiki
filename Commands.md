
## Upload translations

Upload command takes your local files and uploads them to SimpleLocalize. You can specify a path to the file or use placeholders to upload many files at once. 
A good practise is to **upload only source translations** instead of uploading all translations on each run. You can use `{lang}` placeholder to specify language or locale and `{ns}` placeholder to specify namespace,
e.g.: `./src/translations/{lang}/{ns}.json`.

```shell
simplelocalize upload 
  --apiKey <PROJECT_API_KEY>
  --uploadPath <UPLOAD_PATH_PATTERN>
  --uploadFormat <UPLOAD_FORMAT>
```

Upload format is a format of the file(s) with translations. [See available upload formats](https://simplelocalize.io/docs/general/file-formats/)

**Additional parameters:**
- `--replace` allows you to **replace** existing translations with new ones,
- `--dryRun` allows you to **check** what translation files will be uploaded without actually uploading them,
- `--namespace` download translations for a specific namespace, e.g.: `--namespace home`,
- `--customerId` download translations for a specific customer, e.g.: `--customerId ikea`,
- `--uploadOptions` allows you to pass [additional options](https://simplelocalize.io/docs/general/options/) to the upload command, E.g.: `--options TRIM_LEADING_TRAILING_SPACES`. To pass multiple options, use comma as a separator.

> Since version 2.7 you can skip 'upload' part in the parameters names, e.g.: `--path` instead of `--uploadPath`.

Learn more about [upload translations command](https://simplelocalize.io/docs/cli/upload-translations/).

### Example: One file with multiple languages

```bash
.
└── locales
    └── messages.json
```

Command:
```
simplelocalize upload 
  --apiKey <PROJECT_API_KEY>
  --uploadPath ./locales/messages.json
  --uploadFormat multi-language-json
```

### Example: One file per language

In this example we upload only source translations from `./en/messages.json` and uses `--uploadLanguageKey en-GB` to specify language key for the uploaded file for the Translation Editor.
It's a recommended way to upload source translations.

```bash
.
├── ca
│   └── messages.json
├── en
│   └── messages.json
└── es
    └── messages.json
```

Command:
```
simplelocalize upload 
  --apiKey <PROJECT_API_KEY>
  --uploadPath ./en/index.json
  --uploadLanguageKey en-GB
  --uploadFormat single-language-json
```

### Example: One file per language using placeholders

In this example we use `{lang}` placeholder to upload **many files** at once and specify language key for each file. 
It's not a recommended way to upload source translations, as it uploads more files than necessary.

```bash
.
├── ca
│   └── index.json
├── en
│   └── index.json
└── es
    └── index.json
```

Command:
```
simplelocalize upload 
  --apiKey <PROJECT_API_KEY>
  --uploadPath /{lang}/index.json
  --uploadFormat single-language-json
```

### Example: One file per language and namespace

In this example we use `{ns}` placeholder to upload **many files** at once for the English language. We used `--uploadLanguageKey en-GB` to specify language key for the uploaded file for the Translation Editor.  

```bash
.
├── italian
│   ├── common.json
│   └── home.json
├── english
│   ├── common.json
│   └── home.json
└── spanish
    ├── common.json
    └── home.json
```

Command:
```
simplelocalize upload 
  --apiKey <PROJECT_API_KEY>
  --uploadPath /english/{ns}.json
  --uploadLanguageKey en-GB
  --uploadFormat single-language-json
```


## Download translations

Download works similarly to the upload command, but this time it exports translation files from the Translation Editor to your local files.

```shell
simplelocalize download 
  --apiKey <PROJECT_API_KEY>
  --downloadPath <DOWNLOAD_PATH_PATTERN>
  --downloadFormat <DOWNLOAD_FORMAT>
```

Download format is a format of the file(s) with translations. [See available upload formats](https://simplelocalize.io/docs/general/file-formats/)

### Example

Same as before you can use `{lang}` and `{ns}` placeholders to download many files at once and specify language keys that should be downloaded, eg.:

```shell
simplelocalize download 
  --apiKey <PROJECT_API_KEY>
  --downloadPath ./src/{ns}/messages_{lang}.json
  --downloadFormat single-language-json
  --downloadLanguageKey en,de,fr
```

**Additional parameters:**
- `--downloadLanguageKey` allows you to download translation for specified languages. E.g.: `--languageKey en,de,fr`.
- `--downloadCustomerId` allows you to download translations for a specific customer. E.g.: `--customerId ikea`.
- `--downloadNamespace` allows you to download translations for a specific namespace. E.g.: `--namespace home`.
- `--downloadOptions` allows you to pass [additional options](https://simplelocalize.io/docs/general/options/) to the download command. E.g.: `--options WRITE_NESTED`.
- `--downloadSort` allows you to sort translations in the downloaded file. E.g.: `--sort NEWEST_KEYS_FIRST`. Available options: `NEWEST_KEYS_FIRST`, `NEWEST_KEYS_LAST`, `NAMESPACES`, `IMPORT_ORDER`.

> Since version 2.7 you can skip 'download' part in the parameters names, e.g.: `--path` instead of `--downloadPath`.

Learn more about [download translations command](https://simplelocalize.io/docs/cli/download-translations/).

## Auto-translate strings

Auto-translate command starts auto-translation tasks for all languages in the project or for languages specified in `--languageKeys` parameter.
Auto-translation configuration is taken from the last auto-translation job in the project for the given language.

```properties
simplelocalize auto-translate --apiKey <PROJECT_API_KEY>
```

**Additional parameters:**
- `--languageKeys` allows you to specify project language keys to auto-translate, e.g.: `--languageKeys en,de,fr`.

## Translation Hosting: Publish translations

It publishes translation to [Translation Hosting](https://simplelocalize.io/translation-hosting). It behaves exactly the same as publish buttons in the SimpleLocalize (Hosting tab).

Publishes translations from Translation Editor to the `_latest` environment.
```properties
simplelocalize publish --apiKey <PROJECT_API_KEY> --environment _latest
```

Publishes translations from the `_latest` environment to `_production` environment.
```properties
simplelocalize publish --apiKey <PROJECT_API_KEY> --environment _production
```

## Translation Hosting: Pull resources

Downloads all translation hosting files to given directory in `--pullPath` parameter. It overwrites existing files and creates subdirectories if necessary.

Pulls translations from the `_latest` environment.
```properties
simplelocalize pull --apiKey <PROJECT_API_KEY> --pullPath ./hosting/ --environment _latest
```

Pulls translations from the `_production` environment.
```properties
simplelocalize pull --apiKey <PROJECT_API_KEY> --pullPath ./hosting/ --environment _production
```

If you would like to filter files which should be downloaded you can use `--filterRegex` param,
e.g.: `--filterRegex '__index.json'` will download only `__index.json` file.

## Get project details

Command gets project details and prints them to the console.

```properties
simplelocalize status --apiKey <PROJECT_API_KEY>
```

## Purge translations

Command removes all translations, translation keys and languages from [Translation Editor](https://simplelocalize.io/translation-editor).

```properties
simplelocalize purge --apiKey <PROJECT_API_KEY>
```

**Additional parameters:**
- `--force` allows you to skip confirmation prompt.

## Extract translation keys

Extract command finds translation keys and translations from project source code at `<SEARCH_DIRECTORY>` and exports them to `extraction.json` file that uses `simplelocalize-json` file format.

```properties
simplelocalize extract 
  --searchDir <SEARCH_DIRECTOR>
  --projectType <PROJECT_TYPE> 
```

See [available project types](https://simplelocalize.io/docs/cli/i18n-keys-extraction/).
