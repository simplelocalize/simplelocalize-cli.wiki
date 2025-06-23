Download works similarly to the upload command, but this time it exports translation files from the Translation Editor to your local files.

```shell
simplelocalize download 
  --apiKey <PROJECT_API_KEY>
  --downloadPath <DOWNLOAD_PATH_PATTERN>
  --downloadFormat <DOWNLOAD_FORMAT>
```

Download format is a format of the file(s) with translations. [See available download formats](https://simplelocalize.io/docs/general/file-formats/)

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

Learn more about [download translations command](https://simplelocalize.io/docs/cli/download-translations/).


# Examples

## One file with multiple languages

Command:
```
simplelocalize download 
  --apiKey <PROJECT_API_KEY>
  --downloadPath ./locales/messages.json
  --downloadFormat multi-language-json
```

Expected output:
```bash
.
└── locales
    └── messages.json
```

## One file per language

Command:
```
simplelocalize download 
  --apiKey <PROJECT_API_KEY>
  --downloadPath ./{lang}/messages.json
  --downloadFormat single-language-json
```

```bash
.
├── ca
│   └── messages.json
├── en
│   └── messages.json
└── es
    └── messages.json
```

## One file per language and namespace

Command:
```
simplelocalize download 
  --apiKey <PROJECT_API_KEY>
  --downloadPath /{lang}/{ns}.json
  --downloadFormat single-language-json
```

Expected output:

```bash
.
├── it
│   ├── common.json
│   └── home.json
├── en
│   ├── common.json
│   └── home.json
└── es
    ├── common.json
    └── home.json
```
