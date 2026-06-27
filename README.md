# greson

A Raku (Perl 6) JSON query tool using JSONPath expressions.

## Description

`greson` is a command-line utility for querying JSON files and streams using JSONPath expressions. It supports querying individual files, directories of JSON files, and piped JSON data from stdin.

## Dependencies

- [JSON::Path](https://github.com/FCO/JSON-Path) — JSONPath implementation for Raku
- [JSON5::Tiny](https://github.com/FCO/JSON5-Tiny) — JSON5 parser (used in `greson.p6`)
- [JSON::Pretty](https://github.com/samcv/JSON-Pretty) — Pretty JSON output (used in `greson-new.p6`)

## Usage

### Query a single file

```bash
./greson.p6 '$.store.book[*].author' data.json
```

### Query all JSON files in a directory

```bash
./greson.p6 '$.name' ./dir/
```

Output includes the filename prefix.

### Query from stdin

```bash
cat data.json | ./greson.p6 '$.store.book[0].title'
```

### No path prefix

```bash
./greson.p6 '$.name' ./dir/ --no-path
```

### New version (channel-based, parallel)

```bash
./greson-new.p6 '$.name' file1.json file2.json
```

## JSONPath Examples

Given the JSON:

```json
{
  "store": {
    "book": [
      { "title": "Book A", "author": "Author 1" },
      { "title": "Book B", "author": "Author 2" }
    ]
  }
}
```

| Expression | Result |
|---|---|
| `$.store.book[*].title` | All book titles |
| `$..author` | All authors |
| `$.store.book[0].title` | First book's title |

## Files

- `greson.p6` — Original version (JSONPath query tool)
- `greson-new.p6` — New version (channel-based concurrent processing)
- `test.json` — Sample JSON for testing
- `dir/` — Directory of sample JSON files

## Author

Fernando Correa de Oliveira

## License

Artistic-2.0
