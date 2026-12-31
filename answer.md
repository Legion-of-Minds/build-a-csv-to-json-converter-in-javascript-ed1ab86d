This is a dependency-free converter for Node.js 18 or later, with tests and a small command-line script. **I haven't run any of this code.** The expected test results come from reading through the code, so run the test command below before relying on it.

Put the three files in one folder.

## `csv-to-json.cjs`

```js
'use strict';

/**
 * Convert CSV text to an array of objects keyed by the header row.
 * All values stay strings, exactly as written.
 *
 * @param {string} csv
 * @returns {Array<Object<string, string>>}
 * @throws {TypeError} If csv is not a string.
 * @throws {SyntaxError} If the CSV is invalid. Has a 1-based `line`, and a
 *   1-based `column` for quoting and bare-CR errors.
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
  let pos = text.charCodeAt(0) === 0xfeff ? 1 : 0; // Skip a BOM.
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

## `convert.cjs`

```js
'use strict';

const { readFileSync } = require('node:fs');
const { csvToJson } = require('./csv-to-json.cjs');

const file = process.argv[2];

if (!file) {
  console.error('Usage: node convert.cjs <file.csv>');
  process.exitCode = 1;
} else {
  try {
    const rows = csvToJson(readFileSync(file, 'utf8'));
    console.log(JSON.stringify(rows, null, 2));
  } catch (error) {
    console.error(`Could not convert ${file}: ${error.message}`);
    process.exitCode = 1;
  }
}
```

## `csv-to-json.test.cjs`

```js
'use strict';

const test = require('node:test');
const assert = require('node:assert/strict');
const { csvToJson } = require('./csv-to-json.cjs');

const validCases = [
  ['ordinary rows', 'name,city\nAda,London\nAlan,Wilmslow\n', [
    { name: 'Ada', city: 'London' },
    { name: 'Alan', city: 'Wilmslow' },
  ]],
  ['commas in quoted fields', 'a,b\n"x,y",z\n', [{ a: 'x,y', b: 'z' }]],
  ['doubled quotes', 'a,b\n"say ""hi""",""""\n', [{ a: 'say "hi"', b: '"' }]],
  ['LF inside quotes', 'a,b\n"1\n2",3\n', [{ a: '1\n2', b: '3' }]],
  ['CRLF inside quotes', 'a,b\r\n"1\r\n2",3\r\n', [{ a: '1\r\n2', b: '3' }]],
  ['CRLF records', 'a,b\r\n1,2\r\n3,4\r\n', [
    { a: '1', b: '2' },
    { a: '3', b: '4' },
  ]],
  ['mixed LF and CRLF', 'a\r\n1\n2\r\n', [{ a: '1' }, { a: '2' }]],
  ['empty fields', 'a,b,c\n,,\n1,"",3\n', [
    { a: '', b: '', c: '' },
    { a: '1', b: '', c: '3' },
  ]],
  ['final record without a newline', 'a,b\n1,2', [{ a: '1', b: '2' }]],
  ['final empty field without a newline', 'a,b\n1,', [{ a: '1', b: '' }]],
  ['final quoted field without a newline', 'a\n"x"', [{ a: 'x' }]],
  ['quoted headers', '"a,b","c""d"\n1,2\n', [{ 'a,b': '1', 'c"d': '2' }]],
  ['whitespace and strings preserved', 'a,b\n 007 ,true\n', [
    { a: ' 007 ', b: 'true' },
  ]],
  ['one empty header', 'a,\n1,2\n', [{ a: '1', '': '2' }]],
  ['case-sensitive headers', 'a,A\n1,2\n', [{ a: '1', A: '2' }]],
  ['leading BOM', '\uFEFFa\n1\n', [{ a: '1' }]],
  ['empty input', '', []],
  ['BOM only', '\uFEFF', []],
  ['header only', 'a,b\n', []],
  ['blank line skipped with several columns', 'a,b\n\n1,2\n', [
    { a: '1', b: '2' },
  ]],
  ['blank line kept with one column', 'a\n\n', [{ a: '' }]],
];

for (const [name, csv, expected] of validCases) {
  test(name, () => {
    assert.deepEqual(csvToJson(csv), expected);
  });
}

test('a "__proto__" header is ordinary data', () => {
  assert.equal(
    JSON.stringify(csvToJson('__proto__\nx\n')),
    '[{"__proto__":"x"}]'
  );
});

// Columns are undefined for errors that report only a line.
const errorCases = [
  ['unclosed quote', 'a\n"x', /Unclosed quoted field/, 2, 1],
  ['quote in unquoted field', 'a\nx"y', /Unexpected quote/, 2, 2],
  ['space before opening quote', 'a\n "x"', /Unexpected quote/, 2, 2],
  ['text after closing quote', 'a\n"x"y', /after closing quote/, 2, 4],
  ['space after closing quote', 'a\n"x" ', /after closing quote/, 2, 4],
  ['bare CR outside quotes', 'a\r1', /Bare carriage return/, 1, 2],
  ['position after embedded newline', 'a,b\n"1\n2",x"y',
    /Unexpected quote/, 3, 5],
  ['duplicate headers', 'a,a\n1,2', /Duplicate header/, 1, undefined],
  ['too few fields', 'a,b\n1', /Expected 2 .* found 1/, 2, undefined],
  ['too many fields', 'a,b\n1,2,3', /Expected 2 .* found 3/, 2, undefined],
  ['quoted empty line is not blank', 'a,b\n""\n',
    /Expected 2 .* found 1/, 2, undefined],
  ['multiline record reports its first line', 'a,b\n"1\n2"',
    /Expected 2 .* found 1/, 2, undefined],
  ['line number after a multiline record', 'a,b\n"1\n2",3\n4',
    /Expected 2 .* found 1/, 4, undefined],
];

for (const [name, csv, message, line, column] of errorCases) {
  test(`SyntaxError: ${name}`, () => {
    assert.throws(() => csvToJson(csv), (error) => {
      assert.ok(error instanceof SyntaxError);
      assert.match(error.message, message);
      assert.equal(error.line, line);
      assert.equal(error.column, column);
      return true;
    });
  });
}

test('TypeError for non-string input', () => {
  for (const value of [undefined, null, 42, Buffer.from('a\n1')]) {
    assert.throws(() => csvToJson(value), TypeError);
  }
});
```

## Usage

**Run the tests:**

```sh
node --test csv-to-json.test.cjs
```

**Convert a file.** Save this as `people.csv` in UTF-8:

```csv
name,note
Ada,"Likes math, engines"
Alan,"Said ""hello""
on two lines"
```

Then run:

```sh
node convert.cjs people.csv
```

Expected output with LF line endings (with CRLF, the embedded break appears as `\r\n`):

```json
[
  {
    "name": "Ada",
    "note": "Likes math, engines"
  },
  {
    "name": "Alan",
    "note": "Said \"hello\"\non two lines"
  }
]
```

To save the result, run `node convert.cjs people.csv > people.json`. Windows PowerShell 5.1 writes redirected output as UTF-16, so use PowerShell 7 or Command Prompt there.

**Use it in code:**

```js
const { csvToJson } = require('./csv-to-json.cjs');

const rows = csvToJson('id,name\n1,Ada\n'); // array of objects
const json = JSON.stringify(rows);          // JSON text
```

## Behavior to know about

- **Values stay strings.** `007` and `true` are not converted, and whitespace is not trimmed.
- **Invalid CSV throws an error.** This covers malformed quotes, duplicate headers, rows with the wrong number of fields, and bare carriage returns outside quotes. Guessing in these cases could silently lose or misalign data.
- **Blank lines are skipped** when there are several columns. With one column, a blank line is a record with an empty value.
- **Empty or header-only input** returns `[]`.

## Limits

- The delimiter is always a comma.
- The whole file is held in memory, so this is not suited to very large files.
- JavaScript puts integer-like keys such as `"2024"` first, so key order can differ from column order.
- The command-line script assumes UTF-8 input and has no automated tests.
