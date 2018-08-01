# ServeMux is an HTTP request multiplexer.

- handlers registered
- receive requests for any other paths in the
- // Note that since a pattern ending in a slash names a rooted subtree,
// the pattern "/" matches all paths not matched by other registered
// patterns, not just the URL with Path == "/".
- Host-specific patterns take precedence over
// general patterns so that a handler might register for the two patterns
// "/codesearch" and "codesearch.google.com/" without also taking over
// requests for "http://www.google.com/".(???)

- sanitizing url request path. which containing . / .. elements or repeated slashes (///)
to a equivalent url.


* function and method can be the same name??