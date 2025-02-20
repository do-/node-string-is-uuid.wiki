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
  // console.log (`OK, this really is a UUID, ver. #${version}`)
}
catch (err) {
  // console.log (err)
}

```
# Rationale
There are plenty of UUID validators available. Still, every one 