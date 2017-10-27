Source: https://developer.mozilla.org/en-US/docs/Mozilla/QA/web-platform-tests

How to run WPT:
```bash
    $ ./mach test
```

How to run a single WPT:

```bash
    $ ./mach wpt testing/web-platform/tests/dom/historical.html
    $ ./mach wpt /dom/historical.html
```

How to create a new test:

```bash
    $ ./mach wpt-create testing/web-platform/tests/spec/new_test.html
    $ ./mach wpt-manifest-update
```