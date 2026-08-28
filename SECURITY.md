# Security

The Debug198x crate parses sidecar files that a debugger may load alongside
untrusted binaries. A malformed or hostile `.debug198x` file must not panic,
over-read, or exhaust memory in the tool reading it.

Report a vulnerability privately through GitHub's
[security advisory](https://github.com/debug198x/debug198x/security/advisories/new)
form rather than a public issue.

Include the file that triggers it where you can. A failing test case is the
fastest possible report.
