# cacheblame SARIF demo

This repository shows what [cacheblame](https://github.com/omerozkilic/cacheblame)
findings look like in GitHub code scanning, and checks it end to end on every
cacheblame release.

**See the alerts:** [Security → Code scanning](https://github.com/omerozkilic/cacheblame-sarif-demo/security/code-scanning)

The Dockerfiles under `fixtures/` are deliberately written to trigger one
cacheblame code each (CB010, CB500–CB503). Do not use them as examples of good
practice; each alert links to the code's documentation and its fix.

## How it works

The [`sarif-smoke`](.github/workflows/sarif-smoke.yml) workflow installs a
cacheblame version, runs `cacheblame lint --format sarif` on each fixture,
uploads the result to code scanning and then fails unless every alert listed in
[`expected-alerts.json`](expected-alerts.json) appears on the expected file and
line. cacheblame's release workflow triggers it for every release; it can also
be run by hand from the Actions tab.

The contents are generated from `hack/sarif-sandbox/` in the cacheblame
repository; change them there, not here.
