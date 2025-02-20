`string-is-uuid` is a [UUID](https://datatracker.ietf.org/doc/html/rfc9562) validator for node.js.

# Installation
```sh
npm install string-is-uuid
```
# Usage
```js
const {isUuid} = require ('string-is-uuid')

try {
  const version = isUuid (presumedUUID)
}
catch (err) {
  // report validation error
}

```
# Rationale
