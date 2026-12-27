# `uniorg-parse`

[Org-mode](https://orgmode.org/) parser compatible with [unified](https://github.com/unifiedjs/unified) ecosystem.

## Install

```sh
npm install uniorg-parse
```


## Use

```js
var unified = require('unified')
var createStream = require('unified-stream')
var uniorgParse = require('uniorg-parse')
var uniorg2rehype = require('uniorg-rehype')
var html = require('rehype-stringify')

var processor = unified().use(uniorgParse).use(uniorg2rehype).use(html)

process.stdin.pipe(createStream(processor)).pipe(process.stdout)
```


## Security

`uniorg-parse` parses the entire document synchronously and builds a syntax tree in memory.
Even a small document can take a long time to parse. Using `await processor.process(...)`
does not move parsing off the main thread.

When processing untrusted input, including uploads and contributions to automated builds:

- Run the parser in a worker or separate process so it cannot block the server's event loop or freeze the browser UI.
- Enforce a deadline from outside the worker or process and terminate it if it runs too long. A timer on the parsing thread cannot interrupt a synchronous parse.
- Limit input size, memory per job, and the number of concurrent jobs.
- Keep parser options under application control. Some options determine how regular expressions are built.

## API


### `processor().use(uniorgParse, [, options])`

Configure the `processor` to read Org as input and process **[uniorg](https://github.com/rasendubi/uniorg)** syntax trees.


### `parse(string[, options])`

Parse string.

```js
import { parse } from 'uniorg-parse/lib/parser';

console.log(parse('* example document'))
```


## License

[GNU General Public License v3.0 or later](./LICENSE)
