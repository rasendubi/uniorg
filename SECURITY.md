# Security policy

## Supported versions

Only the latest release of each package in this repository receives security fixes.
We do not backport fixes to older release lines. Upgrade to the latest version of
an affected package to receive security fixes, even if that requires a major version upgrade.

## Reporting a vulnerability

Please [report suspected vulnerabilities privately on GitHub](https://github.com/rasendubi/uniorg/security/advisories/new).
Include the affected package and version, runtime, steps to reproduce, and observed impact.
If you're unsure whether a bug has security implications, report it privately first.

For ordinary performance or correctness bugs, use [GitHub Issues](https://github.com/rasendubi/uniorg/issues).

## Parsing untrusted documents

`uniorg-parse` treats document contents as data. If parsing a document executes
embedded code, follows links, or loads referenced files, report it privately.
Plugins and renderers may behave differently.

Uniorg is designed primarily for trusted documents. Applications and automated
builds that process untrusted input must [isolate parsing and limit time and memory](./packages/uniorg-parse/README.md#security).
Input size limits alone are not enough.

## Availability and performance

Performance is an important project goal, but Uniorg does not guarantee predictable
resource use for adversarial input. We generally classify excessive CPU or memory
use, including superlinear parsing time on specially crafted input, as a performance
bug rather than a security vulnerability.

We welcome performance reports and prioritize them by severity and practical impact.
Where possible, include local measurements of input size, parsing time, and memory use.

Please report issues privately if you suspect the parser fails to terminate,
violates a documented security guarantee, or bypasses isolation or resource limits
enforced by the application. We assess these reports individually.
