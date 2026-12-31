## Files

Put these in one folder:

| File | Purpose |
|---|---|
| `csv-to-json.cjs` | Converter from step 1, unchanged |
| `csv-to-json.test.cjs` | Tests |
| `convert.cjs` | Example command-line script |

### `csv-to-json.test.cjs`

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

### `convert.cjs`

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

## Usage

Use Node.js 18 or later. No packages need installing.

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

Expected output, if the file uses LF line endings:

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

With CRLF line endings, the embedded break appears as `\r\n`.

**Save the result:** `node convert.cjs people.csv > people.json`. Windows PowerShell 5.1 writes redirected output as UTF-16, so use PowerShell 7 or Command Prompt there if you need UTF-8.

**Use it in code:**

```js
const { csvToJson } = require('./csv-to-json.cjs');

const rows = csvToJson('id,name\n1,Ada\n');      // array of objects
const json = JSON.stringify(rows);              // JSON text
```

## Key reasoning

- **Coverage:** The tests include every requested case and all 12 rows of step 1's expected-results table, some with slightly different input. They also cover BOMs, blank lines and a `__proto__` header.
- **Error positions:** Tests check `line` and `column` as well as the error type. The multiline cases would catch a parser that miscounts lines inside quoted fields.
- **`__proto__` check:** This compares JSON text because writing `{ __proto__: 'x' }` in a test would not create an ordinary property.

## Limits

- **Not run:** I had no tools here. I derived the expected values by reading the step 1 code, so run the test command before relying on it.
- **Encoding:** `readFileSync(file, 'utf8')` replaces invalid bytes with `U+FFFD` instead of throwing. Convert files in other encodings to UTF-8 first.
- **Example script:** `convert.cjs` has no automated tests.
