# Maintaining jsonpath

This is an unofficial maintenance fork of [dchester/jsonpath](https://github.com/dchester/jsonpath).
Keep changes compatible with the upstream API and preserve its MIT license.
Descendant queries match immediate children in order before visiting each child's subtree.

Run `npm ci --ignore-scripts`, `npm test`, and `npm run build` before tagging a release.
The build regenerates `jsonpath.js` and `jsonpath.min.js`, including the `jsonpath` browser global.
Publish tagged patch releases as `@ellmender/jsonpath`.
