---
'uniorg-parse': patch
---

Fix a case of quadratic parsing time caused by unnecessary searches during inline markup recognition. Parsing remains synchronous. Run the parser in a worker or separate process when handling untrusted input.
