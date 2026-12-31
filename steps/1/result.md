## `csv-to-json.cjs`

```js
'use strict';

/**
 * Convert CSV text to an array of objects keyed by the first row.
 *
 * Format
 * - The delimiter is a comma. Records end with LF or CRLF (mixing is allowed).
 *   The final record does not need a line ending.
 * - A field is quoted only if its first character is a double quote. Quoted
 *   fields may contain commas, line breaks and doubled quotes ("" means ").
 * - Values and headers are kept as strings exactly as written: no trimming,
 *   no type conversion. Line breaks inside quoted fields are not normalized.
 * - One leading byte order mark (U+FEFF) is ignored.
 *
 * Edge cases
 * - Empty input (or only a BOM) returns []. A header with no data returns [].
 * - Malformed quoting throws SyntaxError: an unclosed quote, a quote inside an
 *   unquoted field, or any text (including spaces) after a closing quote.
 * - A bare CR outside quotes throws SyntaxError.
 * - Duplicate headers throw SyntaxError. Comparison is exact and
 *   case-sensitive. An empty header name is allowed once, as the key "".
 * - A row with too few or too many fields throws SyntaxError.
 * - A completely blank line after the header is skipped if there are several
 *   columns. With one column, it is a record whose value is "".
 *
 * Every SyntaxError has a 1-based `line` property. Quoting and bare-CR errors
 * also have a 1-based `column`, counted in UTF-16 code units.
 *
 * @param {string} csv
 * @returns {Array<Object<string, string>>}
 * @throws {TypeError} If csv is not a string.
 * @throws {SyntaxError} If the CSV is invalid.
 */
function csvToJson(csv) {
  if (typeof csv !== 'string') {
    throw new TypeError('csvToJson expects a string');
  }

  const records = parseRecords(csv);
  if (records.length === 0) return [];

  const { fields: headers, line: headerLine } = records[0];
  const seen = new Set();
  for (const header of headers) {
    if (seen.has(header)) {
      throw csvError(`Duplicate header ${JSON.stringify(header)}`, headerLine);
    }
    seen.add(header);
  }

  const result = [];
  for (let i = 1; i < records.length; i++) {
    const { fields, line, blank } = records[i];
    if (blank && headers.length > 1) continue;
    if (fields.length !== headers.length) {
      throw csvError(
        `Expected ${headers.length} field(s) but found ${fields.length}`,
        line
      );
    }
    // fromEntries creates own properties, even for a "__proto__" header.
    result.push(Object.fromEntries(headers.map((h, j) => [h, fields[j]])));
  }
  return result;
}

function parseRecords(text) {
  const records = [];
  let pos = text.charCodeAt(0) === 0xfeff ? 1 : 0;
  if (pos === text.length) return records;

  let line = 1;
  let lineStart = pos;
  let recordLine = 1;
  let fields = [];

  // Each iteration reads one field and the separator following it.
  while (true) {
    const quoted = text[pos] === '"';
    let value = '';

    if (quoted) {
      const openLine = line;
      const openColumn = pos - lineStart + 1;
      pos++;
      while (true) {
        const quote = text.indexOf('"', pos);
        if (quote === -1) {
          throw csvError('Unclosed quoted field', openLine, openColumn);
        }
        for (let i = pos; i < quote; i++) {
          if (text[i] === '\n') {
            line++;
            lineStart = i + 1;
          }
        }
        value += text.slice(pos, quote);
        pos = quote + 1;
        if (text[pos] !== '"') break; // Closing quote.
        value += '"'; // Doubled quote.
        pos++;
      }
    } else {
      const start = pos;
      while (
        pos < text.length &&
        text[pos] !== ',' &&
        text[pos] !== '\n' &&
        text[pos] !== '\r'
      ) {
        if (text[pos] === '"') {
          throw csvError(
            'Unexpected quote in unquoted field',
            line,
            pos - lineStart + 1
          );
        }
        pos++;
      }
      value = text.slice(start, pos);
    }

    fields.push(value);

    if (text[pos] === ',') {
      pos++;
      continue; // A comma at end of input yields a final empty field.
    }

    if (pos < text.length) {
      if (text[pos] === '\n') {
        pos++;
      } else if (text[pos] === '\r' && text[pos + 1] === '\n') {
        pos += 2;
      } else {
        throw csvError(
          text[pos] === '\r'
            ? 'Bare carriage return outside quotes'
            : 'Unexpected character after closing quote',
          line,
          pos - lineStart + 1
        );
      }
    }

    records.push({
      fields,
      line: recordLine,
      blank: fields.length === 1 && !quoted && value === '',
    });

    if (pos === text.length) return records;

    line++;
    lineStart = pos;
    recordLine = line;
    fields = [];
  }
}

function csvError(message, line, column) {
  const where =
    column === undefined ? `line ${line}` : `line ${line}, column ${column}`;
  const error = new SyntaxError(`${message} (${where})`);
  error.line = line;
  if (column !== undefined) error.column = column;
  return error;
}

module.exports = { csvToJson };
```

## Key reasoning

- **Quoted content is consumed separately.** Commas and line breaks are treated as separators only after a field ends, so embedded ones stay in the value.
- **End of input is unambiguous.** `a,b\n1,` gives an empty final field, while a trailing newline does not create an extra record.
- **Ambiguous data throws.** Overwriting duplicate keys, padding short rows or dropping extra fields could silently lose or misalign data. For row-length errors, `line` is where the record starts, even if it spans several lines.
- **Bare CR throws.** Otherwise, a file using only CR line endings could be read as one long header and return `[]`.

## Expected results for the test step

| Input (JS string) | Result |
|---|---|
| `''` | `[]` |
| `'a,b\n'` | `[]` |
| `'a,b\r\n1,2'` | `[{a:'1', b:'2'}]` |
| `'a,b\n"x,y","say ""hi"""'` | `[{a:'x,y', b:'say "hi"'}]` |
| `'a,b\n"1\r\n2",'` | `[{a:'1\r\n2', b:''}]` |
| `'a,b\n\n1,2\n'` | `[{a:'1', b:'2'}]` |
| `'a\n\n'` | `[{a:''}]` |
| `'a,a\n1,2'` | SyntaxError, line 1 |
| `'a,b\n1'` | SyntaxError, line 2 |
| `'a\n"x'` | SyntaxError, line 2, column 1 |
| `'a\nx"y'` | SyntaxError, line 2, column 2 |
| `'a\n"x"y'` | SyntaxError, line 2, column 4 |

## Limits

- **Not executed:** I had no tools here, so these results come from reasoning through the code. The test step should confirm them.
- **Key order:** JavaScript lists integer-like keys such as `"2024"` before other keys, so object key order can differ from column order. The values are unaffected.
- **Memory:** The whole input and output are held in memory; this is not a streaming parser.
- **Node version:** `Object.fromEntries` requires Node.js 12 or later.
