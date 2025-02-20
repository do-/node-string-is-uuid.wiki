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
There are [plenty](https://www.npmjs.com/search?q=uuid%20validator) of UUID validators available on npm. Still, every one of them the author checked out to date is implemented via [regular expressions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions), that impose a slight performance overhead.