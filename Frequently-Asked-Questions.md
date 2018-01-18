# Frequently Asked Questions
**How do you specify a custom GraphQL backend?**

Specify the URL in `.spinrc.js` -> `options` -> `__BACKEND_URL__`

You will still need to run the backend provided by the kit, it will do server side rendering for you.
If you don't want to use kit's backend at all - turn off server side rendering set `.spinrc.js` -> `options` -> `ssr` to `false`

Reference: [#585](https://github.com/sysgears/apollo-universal-starter-kit/issues/585)