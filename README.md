# export-kit

`export-kit` is a small TypeScript utility library for writing files and formatting records into common text layouts. It provides:

- Node.js file-stream creation with automatic directory creation.
- Thin file and log writer wrappers around `fs.WriteStream`.
- CSV value escaping and record formatting.
- Fixed-length record formatting.
- Date, time, prefix, padding, and value-to-string helpers.

The library is intentionally independent of databases and query execution. An application or another library supplies records, chooses the output format, and controls the export workflow. For example, it can be composed with a PostgreSQL streaming library such as `pg-exporter`: `pg-exporter` retrieves rows, while `export-kit` can format those rows and write them to a file.

## Design and responsibilities

The library has three main areas:

| Area | Main APIs | Responsibility |
| --- | --- | --- |
| File output | `createWriteStream`, `createFileWriter`, `createLogWriter`, `FileWriter`, `LogWriter` | Create a file stream and expose simple write/end operations. |
| Record formatting | `toCSV`, `escapeCSV`, `CSVFormatter`, `toFixedLength`, `pad`, `FixedLengthFormatter` | Convert one object into a CSV or fixed-length text record. |
| Value/date helpers | `toString`, `pad2`, `dateToString`, `timeToString`, `addDays`, `getPrefix` | Provide small conversion and date-string operations. |

`export-kit` does **not**:

- Connect to PostgreSQL or any other database.
- Build SQL queries, fetch records, or manage an export job.
- Create CSV column headers.
- Choose an output schema or determine which records should be exported.
- Automatically coordinate stream backpressure or install stream error handlers.
- Close database connections or manage application-level resource lifecycles.

## Installation and imports

The source uses Node.js built-in modules (`fs`, `node:fs/promises`, and `path`) and exposes named exports. The examples below use `export-kit` as the package import name:

```ts
import {
  CSVFormatter,
  createFileWriter,
  FixedLengthFormatter,
  getPrefix,
} from "export-kit";
```

The supplied source does not include package metadata, so confirm the actual package name and build entry point in the library's `package.json` before publishing or changing package imports.

## File writers

### `createWriteStream`

```ts
createWriteStream(
  dir: string,
  filename: string,
  opts?: BufferEncoding | StreamOptions,
): WriteStream
```

Creates `dir` recursively using `fs.mkdirSync(dir, { recursive: true })`, then creates a write stream for `path.join(dir, filename)`.

The default exported `options` object is:

```ts
export const options: StreamOptions = {
  flags: "a",
  encoding: "utf-8",
};
```

Consequences of the default:

- `flags: "a"` appends to an existing file and creates it when necessary.
- The stream uses UTF-8 for string writes.
- The directory is created before the stream is returned.

`opts` can be either a `BufferEncoding` string or a `StreamOptions` object. When a truthy `opts` argument is supplied, it is passed to `fs.createWriteStream` as-is; it is **not merged** with the default `options`. For example, `{ flags: "w" }` does not implicitly retain `encoding: "utf-8"` from the default object.

The `StreamOptions` interface in this library declares the subset of Node write-stream options used by this API: `flags`, `encoding`, `fd`, `mode`, `autoClose`, `emitClose`, `start`, and `highWaterMark`.

### `FileWriter` and `createFileWriter`

```ts
createFileWriter(
  dir: string,
  filename: string,
  opts?: BufferEncoding | StreamOptions,
): FileWriter

class FileWriter {
  write(chunk: string | Buffer | Uint8Array): boolean;
  end(cb?: () => void): void;
}
```

`createFileWriter` creates a write stream through `createWriteStream` and wraps it in `FileWriter`.

`FileWriter.write()` forwards the chunk to `WriteStream.write()` and returns its Boolean result. `FileWriter.end()` forwards to `WriteStream.end()` and optionally forwards a completion callback.

`FileWriter` does not append a newline or any other suffix. It writes exactly the supplied chunk.

### `LogWriter` and `createLogWriter`

```ts
createLogWriter(
  dir: string,
  filename: string,
  opts?: BufferEncoding | StreamOptions,
  suffix?: string,
): LogWriter

class LogWriter {
  write(data: string): boolean;
  end(cb?: () => void): void;
}
```

`LogWriter` wraps a `WriteStream` and appends a suffix to every call to `write()`:

- The default suffix is `"\n"`.
- A supplied non-empty suffix is used instead.
- The return value is the underlying stream's `write()` result.

This makes `LogWriter` suitable for line-oriented output. `FileWriter` is the more general wrapper when the caller controls record terminators itself.

Both writer classes bind their `write` and `end` methods in the constructor, allowing those methods to be passed as callbacks without losing the instance context.

## CSV formatting

### Attribute definitions

```ts
export interface Attribute {
  getString?: (v: any) => string;
  length?: number;
}

export interface Attributes {
  [key: string]: Attribute;
}
```

The keys of `Attributes` define the output columns and their order. The formatter reads the matching property from the input object. `Attribute.length` is declared but is not used by CSV formatting; it is used only by neither `toCSV()` nor `CSVFormatter`.

An attribute can provide `getString` to control the textual representation of a value. Otherwise, the built-in conversion rules apply.

### `escapeCSV`

```ts
escapeCSV(value: string, separator: string): string
```

A string is quoted when it contains at least one of the following:

- The configured separator.
- A double quote (`"`).
- A carriage return (`\r`).
- A line feed (`\n`).

Within a quoted value, each double quote is doubled (`"` becomes `""`). Values that do not contain any of those characters are returned without quotes.

This function handles CSV field quoting. It does not protect against spreadsheet formula injection (for example, values beginning with `=`, `+`, `-`, or `@`). Applications that export untrusted values for spreadsheet use must decide separately whether such values need sanitization.

### `toCSV`

```ts
toCSV<T>(
  obj: T,
  separator: string,
  attrs: Attributes,
  end?: string,
): string
```

Formats one object as a delimited record:

1. Iterates through `Object.keys(attrs)` in JavaScript property-enumeration order.
2. Reads the input value using the corresponding attribute key.
3. Converts the value to text.
4. Joins fields with `separator`.
5. Appends `end` only when it is supplied and non-empty.

Value conversion behavior:

| Input value | Output behavior |
| --- | --- |
| `null` or `undefined` | Empty field. |
| Any value with `attr.getString` | Uses the callback result directly. The result is not passed through `escapeCSV`. |
| String | Escapes/quotes with `escapeCSV`. |
| Number | Uses `value.toString()`. |
| `Date` | Uses `value.toISOString()` (UTC representation). |
| Other values | Uses string concatenation (`"" + value`). |

The custom `getString` callback is responsible for returning an appropriately escaped CSV field when necessary. The built-in escaping is applied only to values handled by the default string branch.

`toCSV()` does not add a header row. It also does not add a line terminator unless a non-empty `end` is supplied.

### `CSVFormatter<T>`

```ts
class CSVFormatter<T> {
  constructor(
    attributes: Attributes,
    separator: string,
    end?: string,
  );

  format(value: T): string;
}
```

`CSVFormatter` stores the attribute definition and separator, then delegates each `format()` call to `toCSV()`.

- `end` defaults to `"\n"` when omitted or empty.
- `format()` returns one complete record, including the configured terminator.
- The `format` method is bound in the constructor.

Example:

```ts
interface ExportUser {
  id: string;
  username?: string | null;
  email?: string | null;
  status?: string | null;
  createdDate?: Date | null;
}

const userAttributes: Attributes = {
  id: {},
  username: {},
  email: {},
  status: {},
  createdDate: {},
};

const formatter = new CSVFormatter<ExportUser>(userAttributes, ",");
const csvRecord = formatter.format({
  id: "u-100",
  username: "alex",
  email: "alex@example.com",
  status: "active",
  createdDate: new Date("2026-01-02T03:04:05.000Z"),
});
```

The record fields follow the order in `userAttributes`. The date is rendered as an ISO UTC timestamp. No header is generated.

## Fixed-length formatting

### Attribute definitions

```ts
export interface FixedLengthAttribute {
  getString?: (v: any) => string;
  length: number;
}

export interface FixedLengthAttributes {
  [key: string]: FixedLengthAttribute;
}
```

Each property specifies the output width for that field. The order of the keys determines the field order.

### `pad`

```ts
pad(value: string, length: number, padding: string): string
```

- If `value.length` exceeds `length`, the value is truncated with `substring(0, length)`.
- Otherwise, `padding` is repeated `length - value.length` times and prepended to the value.
- Padding is left-aligned before the value (the value is right-aligned within the field).

The implementation expects `padding` to be a single-character string if the result must have exactly `length` JavaScript string characters. A multi-character padding string can make the result longer than the requested width. Width is measured with JavaScript string length; it is not a byte-width calculation.

### `toFixedLength`

```ts
toFixedLength<T>(
  obj: T,
  attrs: FixedLengthAttributes,
  padding: string,
  end?: string,
): string
```

Formats one object as a fixed-length record:

1. Iterates through `Object.keys(attrs)` in key order.
2. Converts each property to text.
3. Replaces `null` and `undefined` with an empty string.
4. Applies `pad()` using that attribute's required `length`.
5. Appends `end` only when it is supplied and non-empty.

The default value conversion is the same as CSV formatting for nullish values, strings, numbers, dates, and other values, except that strings are **not CSV-escaped**. A custom `getString` callback is applied before padding.

### `FixedLengthFormatter<T>`

```ts
class FixedLengthFormatter<T> {
  constructor(
    attributes: FixedLengthAttributes,
    padding?: string,
    end?: string,
  );

  format(value: T): string;
}
```

- `padding` defaults to a single space (`" "`) when omitted or empty.
- `end` defaults to `"\n"` when omitted or empty.
- `format()` delegates to `toFixedLength()`.
- The `format` method is bound in the constructor.

Example:

```ts
const fixedAttributes: FixedLengthAttributes = {
  id: { length: 10 },
  username: { length: 20 },
  status: { length: 8 },
};

const fixedFormatter = new FixedLengthFormatter<ExportUser>(fixedAttributes);
const record = fixedFormatter.format({
  id: "u-100",
  username: "alex",
  status: "active",
});
```

With the default space padding, values shorter than their fields are left-padded; values longer than their fields are truncated from the right.

## Date and string helpers

### `pad2`

```ts
pad2(value: number): string
```

Prefixes values less than 10 with `"0"`; values of 10 or greater are converted with `toString()`.

### `dateToString`

```ts
dateToString(date: Date, separator?: string): string
```

Returns `YYYYMMDD` using the date's **local** year, month, and day. The optional separator is inserted between year, month, and day. The default separator is an empty string.

Examples of the shape:

- No separator: `20260102`
- `"-"` separator: `2026-01-02`

### `timeToString`

```ts
timeToString(date: Date, separator?: string): string
```

Returns `HHmmss` using the date's **local** hours, minutes, and seconds. The optional separator is inserted between the components. The default separator is an empty string.

### `addDays`

```ts
addDays(date: Date, days: number): Date
```

Creates a copy of the input date and changes its calendar day using `Date.setDate()`. It does not mutate the input object. Because it uses local date operations, daylight-saving transitions and local time-zone rules can affect the elapsed number of milliseconds between the original and resulting dates.

### `getPrefix`

```ts
getPrefix(
  prefix: string,
  date: Date,
  offset?: number,
  separator?: string,
): string
```

Returns `prefix` followed by a date string produced by `dateToString()`. When `offset` is provided (including zero), it first adds that many calendar days with `addDays()`. The optional separator is passed to `dateToString()`.

Example:

```ts
const filenamePrefix = getPrefix("users-", new Date(2026, 0, 2), 1, "-");
// Shape: "users-2026-01-03" (local date)
```

### `toString`

```ts
toString(value: any): string
```

- Returns string inputs unchanged.
- Calls `JSON.stringify()` for all other inputs.

It is a JSON conversion helper, not a general-purpose safe serializer. `JSON.stringify()` can return `undefined` for some values and throws for circular structures and `BigInt` values. The function does not catch or normalize those cases.

## Composition with a PostgreSQL export flow

`export-kit` can be used as the formatter/writer side of a larger export process. In a design using `pg-exporter`:

- A query builder supplies SQL and parameters.
- `pg-exporter` streams database rows.
- `CSVFormatter<T>` converts each row to a CSV record.
- `FileWriter` writes each record to the output stream.

Illustrative composition:

```ts
import { Pool } from "pg";
import {
  CSVFormatter,
  createFileWriter,
  Attributes,
} from "export-kit";
import { ExportService, QueryBuilder } from "pg-exporter";

interface ExportUser {
  id: string;
  username?: string | null;
  email?: string | null;
  phone?: string | null;
  status?: string | null;
  createdDate?: Date | null;
}

const attributes: Attributes = {
  id: {},
  username: {},
  email: {},
  phone: {},
  status: {},
  createdDate: {},
};

const formatter = new CSVFormatter<ExportUser>(attributes, ",");
const writer = createFileWriter("./exports", "users.csv");

// `queryBuilder` is an application-provided QueryBuilder.
const exporter = new ExportService<ExportUser>(
  pool,
  "users.csv",
  queryBuilder,
  formatter,
  writer,
);

const count = await exporter.export();
```

This is a composition example, not a complete runnable application: `pool` and `queryBuilder` must be created by the application. The default file-stream flags append to an existing file, and this example does not create a header row.

## Runtime behavior and limitations

The following details are important when using or extending the library:

1. **Directory creation is synchronous.** `createWriteStream()` calls `mkdirSync()` before creating the stream. Directory-creation errors are thrown synchronously.
2. **File-stream errors are not handled here.** The wrappers do not register `error` listeners. The application must define the desired stream-error handling behavior.
3. **Backpressure is exposed, not managed.** `write()` returns the underlying Boolean result, but these wrappers do not wait for `drain` or queue writes themselves.
4. **Ending a stream is explicit.** Call `end()` when the output is complete. The wrappers do not automatically end the writer after a record is formatted.
5. **Default writes append.** The default `flags: "a"` can cause repeated exports to append to the same file. Supply stream options such as `{ flags: "w" }` when overwrite behavior is intended.
6. **CSV headers are application-owned.** Write a header separately when the receiving format requires one.
7. **Custom CSV conversion bypasses escaping.** A CSV attribute's `getString` callback must return a correctly escaped field when needed.
8. **Date helper time zones differ by purpose.** CSV `Date` conversion uses `toISOString()` (UTC); `dateToString()` and `timeToString()` use local date/time components.
9. **Fixed-length widths are string lengths.** They are not guaranteed to represent byte widths or display-cell widths for multibyte or combining characters.
10. **No schema validation occurs.** Missing object properties become empty fields; the formatters do not verify that input objects satisfy an application model.

## Guidance for AI coding agents

When adding features or modifying this library, follow these rules:

- Keep the library generic. Do not add PostgreSQL, SQL-query, HTTP, or application-specific business logic to it.
- Keep file output, record formatting, and export orchestration as separate responsibilities.
- Prefer small, composable functions and thin classes that delegate to the existing helpers.
- Preserve the attribute-map-driven field order. Do not silently switch to iterating over the input object's keys.
- Preserve the current nullish-value behavior unless a change is intentional and documented: `null` and `undefined` format as empty fields.
- Keep custom `getString` callbacks explicit. Do not assume their output is escaped or normalized.
- Preserve the distinction between CSV formatting and fixed-length formatting. CSV strings are escaped by the built-in path; fixed-length strings are not.
- Do not change default stream flags, encoding, suffixes, or line terminators without documenting the compatibility impact.
- Do not claim that backpressure, stream errors, or writer lifecycle are managed unless that behavior is actually implemented.
- Add focused tests for field ordering, nullish values, quoting, custom converters, truncation/padding, date formatting, and writer option behavior when a test setup is available.
- Avoid adding dependencies for behavior that can be implemented with the existing Node.js APIs and the library's current abstractions.

### Suggested test cases for changes

- CSV values containing the separator, double quotes, `\r`, and `\n`.
- Empty/null/undefined values and custom `getString` callbacks.
- CSV attribute order and the default newline in `CSVFormatter`.
- Fixed-length values shorter than, equal to, and longer than the configured width.
- Multi-character padding values, to make the actual width behavior explicit.
- Local date/time formatting with and without separators.
- `getPrefix()` with an omitted offset, zero offset, positive offset, and negative offset.
- Default append behavior versus explicitly supplied stream options.
- Writer `write()` return values and `end()` callback forwarding.

## Public API reference

| Export | Kind | Purpose |
| --- | --- | --- |
| `resources` | Class | Holds the CSV quote-escape string (`'""'`). |
| `Attribute`, `Attributes` | Interfaces | CSV attribute conversion configuration. |
| `FixedLengthAttribute`, `FixedLengthAttributes` | Interfaces | Fixed-length field configuration. |
| `StreamOptions` | Interface | Supported write-stream option shape. |
| `options` | Constant | Default stream options (`flags: "a"`, `encoding: "utf-8"`). |
| `createWriteStream` | Function | Create a file write stream and parent directory. |
| `createLogWriter` | Function | Create a newline/suffix-appending log writer. |
| `LogWriter` | Class | Write strings with a configured suffix. |
| `createFileWriter` | Function | Create a general file writer. |
| `FileWriter` | Class | Write string/binary chunks and end the stream. |
| `toCSV` | Function | Format an object as a delimited record. |
| `escapeCSV` | Function | Quote and escape a CSV string value. |
| `CSVFormatter` | Class | Reusable CSV formatter. |
| `pad` | Function | Truncate or left-pad a string to a target length. |
| `toFixedLength` | Function | Format an object as a fixed-length record. |
| `FixedLengthFormatter` | Class | Reusable fixed-length formatter. |
| `getPrefix` | Function | Build a prefix followed by a date string. |
| `pad2` | Function | Pad a number below 10 with a leading zero. |
| `dateToString` | Function | Format a local calendar date. |
| `timeToString` | Function | Format a local time. |
| `addDays` | Function | Return a copy of a date shifted by calendar days. |
| `toString` | Function | Return strings unchanged or JSON-stringify other values. |

## License

MIT

# export-kit

**Simple, schema-driven data export library for TypeScript.**

`export-kit` helps you transform JavaScript objects into structured text formats such as **CSV** and **fixed-length records**, then write them efficiently to files. It is designed for batch jobs, scheduled exports, banking files, legacy integrations, reporting, and ETL pipelines.

Unlike full ETL frameworks, `export-kit` focuses on one responsibility:

> **Convert objects into export formats with minimal code.**

```text
                                export-kit
                                     │
                 ┌───────────────────┴───────────────────┐
                 │                                       │
             Formatter<T>                             File I/O
                 │                                       │
       ┌─────────┴─────────┐                   ┌─────────┴─────────┐
       │                   │                   │                   │
CSV Formatter    Fixed Length Formatter     FileWriter          LogWriter
       │                   │
       │                   │
   CSV text         fixed-width text
```

## Features

* Format objects as CSV
  * Properly escape CSV values containing separators, quotes, or line breaks
  * Customize field formatting with `getString`
  * Reusable `CSVFormatter`
* Format objects as fixed-length records
  * Customize field formatting with `getString`
  * Reusable `FixedLengthFormatter`
* Write text to files using Node.js streams
  * Automatically create output directories
  * Append to files by default
  * Keep file-writing and formatting concerns separate
* Generate date and time strings for file names and batch processing
  * Date formatting with optional separators
  * Time formatting with optional separators
  * Date arithmetic with `addDays`
* Minimal dependencies and lightweight implementation

## Installation

```bash
npm install export-kit
```

## Design

```text
Formatting
  ├── CSV
  └── Fixed Length

Writing
  ├── FileWriter
  └── LogWriter

Date utilities
  ├── dateToString
  ├── timeToString
  ├── addDays
  └── getPrefix
```

The library deliberately keeps serialization logic independent from file output.

```text
Object
  │
  ├── CSV schema ──────────────► CSV string
  │                               │
  │                               └──► CSVFormatter
  │
  └── Fixed-length schema ─────► Fixed-width string
                                  │
                                  └──► FixedLengthFormatter

String/data
  │
  ├── FileWriter
  └── LogWriter
          │
          └── Node.js WriteStream
```

This makes the formatting functions useful independently of the file-writing layer.

---

## File Writing

### `createWriteStream`

Creates the destination directory when necessary and returns a Node.js `WriteStream`.

```ts
import { createWriteStream } from "export-kit"

const writer = createWriteStream("./output", "data.txt")

writer.write("hello\n")
writer.end()
```

The default stream options append to the file using UTF-8 encoding:

```ts
{
  flags: "a",
  encoding: "utf-8"
}
```

Custom stream options can be provided:

```ts
const writer = createWriteStream(
  "./output",
  "users.csv",
  {
    flags: "w",
    encoding: "utf-8"
  }
)
```

### `FileWriter`

`FileWriter` is a small wrapper around a `WriteStream`.

```ts
import { createFileWriter } from "export-kit"

const writer = createFileWriter("./output", "data.txt")

writer.write("Hello\n")
writer.end()
```

### `LogWriter`

`LogWriter` writes a string and automatically appends a suffix to every record.

The default suffix is `\n`.

```ts
import { createLogWriter } from "export-kit"

const writer = createLogWriter("./output", "application.log")

writer.write("Application started")
writer.write("Application stopped")
writer.end()
```

The resulting file contains:

```text
Application started
Application stopped
```

---

## Schema

### `Attribute`

```ts
interface Attribute {
  getString?: (v: any) => string
  length?: number
}

interface Attributes {
  [key: string]: Attribute
}
```

### `FixedLengthAttribute`

```ts
interface FixedLengthAttribute {
  getString?: (v: any) => string
  length: number
}

interface FixedLengthAttributes {
  [key: string]: FixedLengthAttribute
}
```


### Architecture

```text
                  Business Object
                         │
         ┌───────────────┴───────────────┐
         │                               │
         ▼                               ▼
    Attributes                 FixedLengthAttribute
         │                               │
         ▼                               ▼
   CSVFormatter                FixedLengthFormatter
         │                               │
CSV Formatted String        Fixed-length Formatted String
         │                               │
         └───────────────┬───────────────┘
                         │
                 Stream File Writer 
                         │
                         ▼
                    Output File
```

The formatter is responsible only for converting objects into text.

The writer is responsible only for writing text.

This separation keeps export logic independent from file I/O.

---

## CSV Formatting

```text
   User
     │
     ▼
CSVFormatter
     │
     ▼
 CSV Text
```

Supports:

- Configurable separators
- Automatic escaping
- ISO date formatting
- Custom field formatting

### `toCSV`
CSV output is controlled by an attribute schema. The schema also determines the column order.

```ts
import { Attributes, toCSV } from "export-kit"

const schema: Attributes = {
  id: {},
  name: {},
  email: {}
}

const user = {
  id: 101,
  name: "John",
  email: "john@example.com"
}

const result = toCSV(user, ",", schema)

console.log(result)
```

Output:

```text
101,John,john@example.com
```

### Custom Value Formatting

Each attribute can define a `getString` function.

```ts
import { Attributes, toCSV } from "export-kit"

const schema: Attributes = {
  id: {},
  name: {},
  birthday: {
    getString: (value: Date) =>
      value.toISOString().substring(0, 10)
  }
}

const user = {
  id: 101,
  name: "John",
  birthday: new Date(2006, 8, 18)
}

const result = toCSV(user, ",", schema)

console.log(result)
```

Output:

```text
101,John,2026-08-18
```

### CSV Escaping

`escapeCSV` automatically quotes values when they contain:

* the separator
* double quotes
* carriage returns
* line breaks

Double quotes are escaped according to CSV rules.

```ts
import { escapeCSV } from "export-kit"

escapeCSV('John "Smith"', ",")
```

Result:

```text
"John ""Smith"""
```

Another example:

```ts
import { Attributes, toCSV } from "export-kit"

const schema: Attributes = {
  id: {},
  name: {},
  birthday: {
    getString: (value: Date) =>
      value.toISOString().substring(0, 10)
  }
}

const user = {
  id: 101,
  name: 'John "Smith"',
  birthday: new Date(2006, 8, 18)
}

const result = toCSV(user, ",", schema)

console.log(result)
```

Output:

```text
101,"John ""Smith""",2026-08-18
```

### `CSVFormatter`

`CSVFormatter` is useful when the same schema is used repeatedly.

```ts
import { Attributes, CSVFormatter } from "export-kit"

const schema: Attributes = {
  id: {},
  name: {}
}

const user01 = { id: 101, name: "John" }
const user02 = { id: 102, name: "Bob" }

const formatter = new CSVFormatter(schema, ",")

console.log(formatter.format(user01))
console.log(formatter.format(user02))
```

By default, each formatted record ends with `\n`.

Output:

```text
101,John
102,Bob
```

### `CSVFormatter` combines with `FileWriter`

```ts
import { Attributes, createFileWriter, CSVFormatter } from "export-kit"

const schema: Attributes = {
  id: {},
  name: {}
}

const user01 = { id: 101, name: "John" }
const user02 = { id: 102, name: "Bob" }

const formatter = new CSVFormatter(schema, ",")

const writer = createFileWriter("./output", "data.txt")

writer.write(formatter.format(user01))
writer.write(formatter.format(user02))

writer.end()
```

Output:

```
101,John
102,Bob
```

## Fixed-Length Formatting

The library can generate fixed-length records using a schema that defines the length of every field.

```text
       User
         │
         ▼
FixedLengthFormatter
         │
         ▼
 Fixed-Length Text
```

Supports:

- Configurable field widths
- Automatic padding
- Custom formatting

## `toFixedLength`

```ts
import { FixedLengthAttributes, toFixedLength } from "export-kit"

const schema: FixedLengthAttributes = {
  id: { length: 5 },
  name: { length: 10 }
}

const user = {
  id: 101,
  name: "John"
}

const result = toFixedLength(user, schema, " ")

console.log(result)
```

Output:
```
  101      John
```
Fields are left-padded using the configured padding character.

### Custom field formatting

As with CSV formatting, attributes can provide `getString`.

```ts
import { FixedLengthAttributes, toFixedLength } from "export-kit"

const schema: FixedLengthAttributes = {
  id: {
    length: 5,
    getString: (value: number) => value.toString()
  },
  name: {
    length: 10
  },
  birthday: {
    length: 10,
    getString: (value: Date) =>
      value.toISOString().substring(0, 10)
  }
}

const user = {
  id: 101,
  name: "John",
  birthday: new Date(2006, 8, 18)
}

const result = toFixedLength(user, schema, " ")

console.log(result)
```

Output:

```
  101      John2006-08-18
```

### `FixedLengthFormatter`

For repeated formatting with the same schema:

```ts
import { FixedLengthAttributes, FixedLengthFormatter } from "export-kit"

const schema: FixedLengthAttributes = {
  id: { length: 5 },
  name: { length: 10 }
}

const user01 = { id: 101, name: "John" }
const user02 = { id: 102, name: "Bob" }

const formatter = new FixedLengthFormatter(schema)

console.log(formatter.format(user01))
console.log(formatter.format(user02))
```

The default padding character is a space and the default record terminator is `\n`.

Output:

```
  101      John
  102       Bob
```

### `FixedLengthFormatter` combines with `FileWriter`

```ts
import { createFileWriter, FixedLengthAttributes, FixedLengthFormatter } from "export-kit"

const schema: FixedLengthAttributes = {
  id: { length: 5 },
  name: { length: 10 }
}

const user01 = { id: 101, name: "John" }
const user02 = { id: 102, name: "Bob" }

const formatter = new FixedLengthFormatter(schema, ",")

const writer = createFileWriter("./output", "data.txt")

writer.write(formatter.format(user01))
writer.write(formatter.format(user02))

writer.end()
```

Output:

```
  101      John
  102       Bob
```

---

## Export Pipeline

The formatting and writing APIs can be combined to build streaming export pipelines.

For example:

```ts
import { Attributes, createFileWriter, CSVFormatter } from "export-kit"

const schema: Attributes = {
  id: {},
  name: {},
  email: {}
}

const formatter = new CSVFormatter(schema, ",")

const writer = createFileWriter("./output", "users.csv")

const users = [
  {
    id: 101,
    name: "John",
    email: "john@example.com"
  },
  {
    id: 102,
    name: "Bob",
    email: "bob@example.com"
  }
]

for (const user of users) {
  writer.write(formatter.format(user))
}

writer.end()
```

Output:

```
101,John,john@example.com
102,Bob,bob@example.com
```

Conceptually:

```text
Domain Objects
      │
      ▼
  Formatter
      │
      ▼
Formatted Records
      │
      ▼
    Writer
      │
      ▼
     File
```

This separation allows formatting logic to remain independent from file I/O.

---

## Date Utilities

### `dateToString`

Formats a `Date` as `YYYYMMDD` or `YYYY-MM-DD` when a separator is supplied.

```ts
import { dateToString } from "export-kit"

const date = new Date(2026, 7, 18)

console.log(dateToString(date))
// 20260818

console.log(dateToString(date, "-"))
// 2026-08-18
```

### `timeToString`

Formats a `Date` as `HHMMSS` or `HH:MM:SS`.

```ts
import { timeToString } from "export-kit"

console.log(timeToString(new Date()))
// 235901

console.log(timeToString(new Date(), ":"))
// 23:59:01
```

### `addDays`

Creates a new `Date` with the specified number of days added.

```ts
import { addDays } from "export-kit"

const tomorrow = addDays(new Date(), 1)
const previousDay = addDays(new Date(), -1)
```

### `getPrefix`

Combines a prefix with a formatted date, optionally applying a day offset.

```ts
import { getPrefix } from "export-kit"

const prefix = getPrefix("orders_", new Date())
// orders_20260818

const previous = getPrefix("orders_", new Date(), -1)
// orders_20260817
```

---

## API Summary

| API                    | Purpose                                    |
| ---------------------- | ------------------------------------------ |
| `LogWriter`            | Write strings with a suffix                |
| `FileWriter`           | Lightweight `WriteStream` wrapper          |
| `toCSV`                | Convert an object to CSV                   |
| `CSVFormatter`         | Reusable CSV formatter                     |
| `toFixedLength`        | Convert an object to a fixed-length record |
| `FixedLengthFormatter` | Reusable fixed-length formatter            |
| `dateToString`         | Format a date                              |
| `timeToString`         | Format a time                              |

---

## Ecosystem Integration

Several [**core-ts**](https://github.com/core-ts) libraries can work together.

I would characterize the ecosystem like this:
```text
                   Application
                        │
       ┌────────────────┼────────────────┐
       │                │                │
       ▼                ▼                ▼
 config-plus       logger-core      pg-exporter
                                         │
                                         ▼
                                    export-kit
                                         │
                                         ▼
                                       Files
```

or

```text
config-plus
     │
     ├── configuration
     │
logger-core
     │
     ├── logging
     │
pg-exporter
     │
     ├── PostgreSQL streaming
     │
export-kit
     │
     ├── CSV formatting
     ├── file writing
     └── logging writers
```

| Library                                                    | Purpose                           |
|------------------------------------------------------------|-----------------------------------|
| [`config-plus`](https://www.npmjs.com/package/config-plus) | Configuration merging             |
| [`logger-core`](https://www.npmjs.com/package/logger-core) | Structured logging                |
| [`pg-exporter`](https://www.npmjs.com/package/pg-exporter) | PostgreSQL Export orchestration   |
| [`export-kit`](https://www.npmjs.com/package/export-kit)   | CSV and fixed-length formatting, file writing |
| [`onecore`](https://www.npmjs.com/package/onecore)         | Shared model/schema definitions|

Each library focuses on a single responsibility.

This is a good example of **small libraries composed into an application rather than one giant framework**.

### Relationship with `pg-exporter`
```text
                pg-exporter
                     │
             PostgreSQL Stream
                     │
                     ▼
                 export-kit
                     │
                 Formatter<T>
                     │
                     ▼
          ┌──────────┴──────────┐
          │                     │
         CSV                Fixed Length
          │                     │
          └──────────┬──────────┘
                     ▼
                 File Writer
                     │
                     ▼
                   File
```
This is a **very good layering**.

`pg-exporter` shouldn't need to know how CSV or fixed-width serialization works, while `export-kit` shouldn't need to know anything about PostgreSQL.

## Examples:
- [postgres-export-sample](https://github.com/typescript-sample/postgres-export-sample): export data from Postgres to CSV.
- [mssql-export-sample](https://github.com/typescript-sample/mssql-export-sample): export data from MS SQL to CSV.
- [oracle-export-sample](https://github.com/typescript-sample/oracle-export-sample): export data from Oracle to CSV.
- [mysql-export-csv-sample](https://github.com/typescript-sample/mysql-export-csv-sample): export data from MySql to CSV.
- [mysql-export-sample](https://github.com/typescript-sample/mysql-export-sample): export data from MySql to fixed-length format file.

## License

MIT
