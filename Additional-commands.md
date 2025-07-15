## Initialize configuration file

Command creates a sample [configuration file](/simplelocalize/simplelocalize-cli/wiki/Configuration-file) in the current directory.

```shell
simplelocalize init
```

## Get project details

Command gets project details and prints them to the console.

```properties
simplelocalize status --apiKey PROJECT_API_KEY
```

## Purge translations

Command removes all translations, translation keys and languages from the project

```bash
simplelocalize purge --apiKey PROJECT_API_KEY

# skip confirmation
simplelocalize purge --apiKey PROJECT_API_KEY --force
```

## Extract translation keys (deprecated)


> Please check [@simplelocalize/i18n-key-scanner](https://github.com/simplelocalize/i18n-key-scanner)

Extract command finds translation keys and translations from project source code at `<SEARCH_DIRECTORY>` and exports them to `extraction.json` file that uses `simplelocalize-json` file format.

```properties
simplelocalize extract 
  --searchDir SEARCH_DIRECTOR
  --projectType PROJECT_TYPE 
```

[Available project types](https://simplelocalize.io/docs/cli/i18n-keys-extraction/).


