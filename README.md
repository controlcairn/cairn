# cairn

`cairn` takes the evidence a compliance program in [ControlCairn](https://github.com/controlcairn)
finds in a repository's code. The program lives in ControlCairn; the repository is one source of its
evidence. This repository holds cairn's releases, the cairn action for GitHub, Forgejo and Gitea
Actions, and the cairn template for GitLab CI. Nothing here needs a login or a token to download.

This README is cairn 0.17.0's. Your program's **Connect your repository** panel in ControlCairn
writes the `cairn.yaml` and the CI job for your repository, filled in; the examples below are the
same jobs, by hand.

## What cairn sends

`cairn push`, run on your main branch, sends ControlCairn a fingerprint of each piece of code or
document your program's evidence names, and of each piece a mark marks: a SHA-256 of the function,
the Markdown section, the test suite or the file, cut the same way every time. Code itself never
leaves your CI; a document's text is sent, so the person who signs it can read what they sign. When a
fingerprint moves, the signatures on that evidence drop, and ControlCairn shows it unsigned until
someone signs it again.

`cairn check`, run on a pull request, sends the same fingerprints and prints which signatures the
change would drop, with `--comment` as a comment on the pull request. It never fails the job for it.

A mark is one comment line above the code or the heading it marks, naming the control and saying in
a sentence what the code does for it:

```python
# cairn: CTL-ENCRYPT-AT-REST — encrypts each record before it is saved
def encrypt_record(record):
    ...
```

```markdown
<!-- cairn: CTL-BACKUP — the nightly backup and how it is restored -->

## Backups
```

A mark with `-` in place of the dash works the same. Each mark becomes a piece of evidence on that
control, for the people who own it to sign.

## Install

From npm, with Node 24 or later:

```bash
npm install --global @controlcairn/cli@0.17.0
cairn login
cairn check
```

As a container image, with nothing to install:

```bash
docker run --rm --volume "$PWD:/repo" --workdir /repo ghcr.io/controlcairn/cairn:0.17.0 --help
```

As one file, with no Node: download the file for your platform from the
[cairn-v0.17.0 release](https://github.com/controlcairn/cairn/releases/tag/cairn-v0.17.0),
check it against the release's `SHA256SUMS`, and run it.

```bash
curl -fsSLO https://github.com/controlcairn/cairn/releases/download/cairn-v0.17.0/cairn-linux-x64
curl -fsSLO https://github.com/controlcairn/cairn/releases/download/cairn-v0.17.0/SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
chmod +x cairn-linux-x64 && ./cairn-linux-x64 --help
```

The release carries `cairn-linux-x64`, `cairn-linux-arm64`, `cairn-darwin-arm64`,
`cairn-darwin-x64` and `cairn-windows-x64.exe`.

## GitHub Actions

```yaml
# .github/workflows/compliance.yml
name: compliance
on:
  push:
    branches: [main]
  pull_request:
jobs:
  cairn:
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: controlcairn/cairn@cairn-v0.17.0
        with:
          image: ghcr.io/controlcairn/cairn:0.17.0
          command: check
      - if: github.event_name == 'push'
        uses: controlcairn/cairn@cairn-v0.17.0
        with:
          image: ghcr.io/controlcairn/cairn:0.17.0
          command: push
```

The job presents its own identity token to ControlCairn, which a trust rule on your program's CI
page admits. A job with no identity token passes the program's CI token as `token`, from the
repository's secrets.

## Forgejo and Gitea Actions

The same action, named by its address:

```yaml
# .forgejo/workflows/compliance.yml
name: compliance
on:
  push:
    branches: [main]
  pull_request:
jobs:
  cairn:
    runs-on: docker
    enable-openid-connect: true
    steps:
      - uses: https://data.forgejo.org/actions/checkout@v4
      - uses: https://github.com/controlcairn/cairn@cairn-v0.17.0
        with:
          image: ghcr.io/controlcairn/cairn:0.17.0
          command: check
```

## GitLab CI

The template, included from this repository at the release:

```yaml
# .gitlab-ci.yml
include:
  - remote: https://raw.githubusercontent.com/controlcairn/cairn/cairn-v0.17.0/templates/cairn.yml
    inputs:
      image: ghcr.io/controlcairn/cairn:0.17.0
      command: check
cairn-check:
  id_tokens:
    CAIRN_ID_TOKEN:
      aud: https://your-controlcairn-address
```

`aud` is the scheme and host of the `ledger.server` in your `cairn.yaml`.

## Moving to 0.16.0 from an earlier cairn

A program lives in ControlCairn alone, and a repository is a source of its evidence. Make these
changes in one commit:

- **Delete the program files** an earlier cairn wrote or read: the directories `program.root` in
  `cairn.yaml` names, and the ledger bundle.
- **Keep only `ledger` in `cairn.yaml`**, with its `server`, `organization` and `program`, and
  `exclude` if some paths are not to be scanned. cairn refuses any other key.
- **Run `check` on a pull request and `push` on the main branch**, in place of `generate`, `verify`,
  `pull` and `drift`, which cairn no longer has.
- **Name 0.16.0 wherever the repository names cairn**: the action's ref, the image, the GitLab
  template's address and `@controlcairn/cli` in `package.json`.

## Licence

cairn is licensed under the terms in [LICENSE](LICENSE). The third-party software bundled in cairn
keeps its own licence; those notices are at the end of `bundle/cairn.cjs` in the npm package.
