# Contributing to arizona_nova

How to report a bug, request a feature and submit your changes is in the
[contributing guide of arizona-framework](https://github.com/arizona-framework/.github/blob/main/CONTRIBUTING.md).
This page has what is special here.

## Setup

See `.tool-versions` for the required Erlang/OTP and rebar3 versions
(install via [mise](https://mise.jdx.dev/) or
[asdf](https://asdf-vm.com/)).

```bash
git clone https://github.com/arizona-framework/arizona_nova.git
cd arizona_nova
make compile
```

## Workflow

Two commands cover day-to-day development:

- **`make precommit`** -- run before every commit. Formats the code,
  compiles, and runs the Common Test suite.
- **`make ci`** -- run before pushing, with your work committed: it fails on
  uncommitted changes. Checks the formatting, runs elvis, hank, xref and
  dialyzer, the test suite (at least 80 % of the lines covered), the example
  application, and builds the docs.

`example/` is a complete application with a test of its own.
`make test-example` runs it against this checkout.

See the `Makefile` for the other targets.
