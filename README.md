# cairn

`cairn` checks, generates, verifies, pushes and pulls a compliance program kept in its repository,
against [ControlCairn](https://github.com/controlcairn). This repository holds cairn's releases, the
cairn action for GitHub, Forgejo and Gitea Actions, and the cairn template for GitLab CI. Nothing
here needs a login or a token to download.

This README is cairn 0.15.1's. Your program's **Connect your repository** panel in ControlCairn
writes the `cairn.yaml` and the CI job for your repository, filled in; the examples below are the
same jobs, by hand.

## Install

From npm, with Node 24 or later:

```bash
npm install --global @controlcairn/cli@0.15.1
cairn login
cairn check
```

As a container image, with nothing to install:

```bash
docker run --rm --volume "$PWD:/repo" --workdir /repo ghcr.io/controlcairn/cairn:0.15.1 verify
```

As one file, with no Node: download the file for your platform from the
[cairn-v0.15.1 release](https://github.com/controlcairn/cairn/releases/tag/cairn-v0.15.1),
check it against the release's `SHA256SUMS`, and run it.

```bash
curl -fsSLO https://github.com/controlcairn/cairn/releases/download/cairn-v0.15.1/cairn-linux-x64
curl -fsSLO https://github.com/controlcairn/cairn/releases/download/cairn-v0.15.1/SHA256SUMS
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
      - uses: controlcairn/cairn@cairn-v0.15.1
        with:
          image: ghcr.io/controlcairn/cairn:0.15.1
          command: check
      - if: github.event_name == 'push'
        uses: controlcairn/cairn@cairn-v0.15.1
        with:
          image: ghcr.io/controlcairn/cairn:0.15.1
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
      - uses: https://github.com/controlcairn/cairn@cairn-v0.15.1
        with:
          image: ghcr.io/controlcairn/cairn:0.15.1
          command: check
```

## GitLab CI

The template, included from this repository at the release:

```yaml
# .gitlab-ci.yml
include:
  - remote: https://raw.githubusercontent.com/controlcairn/cairn/cairn-v0.15.1/templates/cairn.yml
    inputs:
      image: ghcr.io/controlcairn/cairn:0.15.1
      command: check
cairn-check:
  id_tokens:
    CAIRN_ID_TOKEN:
      aud: https://your-controlcairn-address
```

`aud` is the scheme and host of the `ledger.server` in your `cairn.yaml`.

## Moving to 0.15.0 from an earlier cairn

A questionnaire you confirm in ControlCairn becomes a pack your program pins, so its questions and the
controls written for them come from that pack. `cairn pull` writes nothing for a questionnaire. Make
these changes in one commit:

- **Delete what an earlier `cairn pull` wrote for a questionnaire**, once the program pins the
  questionnaire's pack: each `SRC-RQS-n`, `CIT-RQS-n-Q-m` and control in `requirements/RQS-n/`, with
  its line in the manifest. A claim that cites one of those questions no longer does.
- **Remove `program.requirements` from `cairn.yaml`** if it names one.
- **Name 0.15.0 wherever the repository names cairn**: the action's ref, the image, the GitLab
  template's address and `@controlcairn/cli` in `package.json`.
- **Run `cairn generate`** and commit what it writes.

## Moving to 0.14.0 from an earlier cairn

One person signs a control's work, and a different person, who did none of it, reviews all of it. The
steps a claim or a waiver goes through are `drafted`, `signed` and `reviewed`. Make these changes in
one commit:

- **In `cairn.yaml`, rename `ledger.workspace` to `ledger.program`** if it is still there, and keep
  its value. cairn refuses the old key, naming the new one.
- **Write each `state` in the new words.** A claim or a waiver is `drafted`, `signed` or `reviewed`,
  and a control approval is `drafted` or `signed`. A term's `requires_effective_state` uses the same
  words. `human-reviewed`, `source-verified` and `approved` are refused.
- **Name both people on a claim and a waiver.** `signed_by` and `signed_at` name who signed it,
  `reviewed_by` and `reviewed_at` the different person who reviewed it. Whoever signed or wrote it,
  wrote or approved the control, or wrote its evidence cannot be its reviewer.
- **Name who wrote a control** in its own file's `by`, as every other file does. A signature does not
  cover the name, so adding it drops none.
- **Where nobody else can review**, the Owner signs the small-team exception in ControlCairn, and the
  file names it: `small_team_exception: STE-1`. It then needs no `reviewed_by`. `cairn verify` refuses
  a name the ledger does not hold, or one the signature was not made under.
- **Put evidence back to `drafted`.** Nobody signs evidence on its own: the signature on the claim
  that cites it covers it, and so does that claim's review. `cairn check` refuses each evidence file
  marked `signed` or `reviewed`, naming it.
- **Name 0.14.0 wherever the repository names cairn**: the action's ref, the image, the GitLab
  template's address and `@controlcairn/cli` in `package.json`.
- **Run `cairn generate`** and commit what it writes.

Every signature is made again: a signature covers the control and its evidence as well as the claim,
and signatures made before it are cleared. `cairn verify` fails a review with no signature by someone
else before it.

## Licence

cairn is licensed under the terms in [LICENSE](LICENSE). The third-party software bundled in cairn
keeps its own licence; those notices are at the end of `bundle/cairn.cjs` in the npm package.
