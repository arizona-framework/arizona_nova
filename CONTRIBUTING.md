# Contributing to arizona_nova

1. [Setup](#setup)
1. [Workflow](#workflow)
1. [License](#license)
1. [Reporting a bug](#reporting-a-bug)
1. [Requesting or implementing a feature](#requesting-or-implementing-a-feature)
1. [Submitting your changes](#submitting-your-changes)
   1. [Code Style](#code-style)
   1. [Committing your changes](#committing-your-changes)
   1. [Pull requests and branching](#pull-requests-and-branching)
   1. [Credits](#credits)

## Setup

See `.tool-versions` for the required Erlang/OTP and rebar3 versions
(install via [mise](https://mise.jdx.dev/) or
[asdf](https://asdf-vm.com/)).

```bash
git clone https://github.com/arizona-framework/arizona_nova.git
cd arizona_nova
rebar3 compile
```

## Workflow

- **`rebar3 ct`** -- runs the Common Test suite.
- **`rebar3 fmt --check`**, **`rebar3 xref`** and **`rebar3 dialyzer`** -- the
  static checks. CI runs them too.
- **`example/`** -- a complete application with a test of its own. To run it
  against this checkout, as CI does:

  ```bash
  cd example
  mkdir -p _checkouts
  ln -s ../.. _checkouts/arizona_nova
  rebar3 ct
  ```

## License

arizona_nova is licensed under the [MIT License](LICENSE), for all code.

## Reporting a bug

arizona_nova is not perfect software and will be buggy.

This repository has no issues of its own: report bugs in
[Arizona's](https://github.com/arizona-framework/arizona/issues).

Some contributors and maintainers may be unpaid developers working on arizona_nova, in their own time,
with limited resources. We ask for respect and understanding, and will provide the same back.

If your contribution is an actual bug fix, we ask you to include tests that not only show the issue
is solved, but also help prevent future regressions related to it.

## Requesting or implementing a feature

Before requesting or implementing a new feature, search Arizona's
[issues](https://github.com/arizona-framework/arizona/issues) (open or closed): it might already
be in the works, or have been rejected. If there is none, open one there.

We may discuss details with you regarding the implementation, and its inclusion within the project.

We try to have as many of arizona_nova's features tested as possible. Everything that a user can do,
and is repeatable in any way, should be tested.

## Submitting your changes

### Code Style

- run `rebar3 fmt` (CI checks it): `erlfmt` enforces no trailing whitespace, 4-space
  indentation, and a 100-character soft line limit
- write small functions whenever possible, and use descriptive names for functions and variables
- comment tricky or non-obvious decisions made to explain their rationale
- prefer modern OTP idioms — sigils for binary literals (`~"..."`),
  triple-quoted multi-line strings (`"""..."""`), `maybe` expressions
  for nested case chains, body recursion (cons on the way out) over
  `lists:reverse(Acc)`, binary keys for wire-derived data (no
  `binary_to_atom` on parsed names)

### Committing your changes

Pull requests are squash-merged into `main`.

Commit messages use a plain imperative subject line — no
`feat:`/`fix:`/`chore:` semantic prefixes. Subject only, no body
unless the change genuinely needs explanation (a one-line subject
beats a paragraph of preamble).

While it's OK (and expected) for your commit messages to relate the
*why* of a given change, be aware that the final commit (the merge
one) will be the PR title — so make it specific.

### Pull requests and branching

Work on a branch of your fork, and open the pull request against `main`.

All fixes to arizona_nova end up requiring a +1 from one or more of the project's maintainers.

During the review process, you may be asked to correct or edit a few things before it is
merged. Do send edits as individual commits to allow for gradual and partial reviews to be
done by reviewers.

### Credits

arizona_nova has been improved by
[many contributors](https://github.com/arizona-framework/arizona_nova/graphs/contributors)!
