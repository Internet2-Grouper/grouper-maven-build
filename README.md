# grouper-maven-build

Builds the Grouper jars from a release tag of
[Internet2/grouper](https://github.com/Internet2/grouper), signs them, and
deploys them to Maven Central. One workflow covers every release line
(4.x, 6.x and 7.x).

## How to build a release

1. In Internet2/grouper, push the release branch and then the tag
   `GROUPER_RELEASE_<version>` (for example `GROUPER_RELEASE_7.10.1`).
2. Here, go to **Actions -> Release Grouper jars -> Run workflow** (leave the
   branch on `main`).
3. Enter the **version** (for example `7.10.1`, `6.6.1` or `4.27.1`).
4. Leave **publish** unchecked for a dry run: it builds and GPG-signs the jars
   with the release profile but uploads nothing. Check the run summary for the
   list of signed artifacts.
5. Run it again with **publish** checked. This runs `mvn deploy -Prelease`,
   which stages the release on Sonatype. As before, the staging repository is
   closed but not released automatically: release it in the Sonatype Central
   Portal.

Publishing to Maven Central cannot be undone, so do the dry run first.

The workflow only runs when someone clicks Run workflow. Commits and tags do not
start it.

## What it does

The steps match the old Jenkinsfile:

- check out `Internet2/grouper` at `GROUPER_RELEASE_<version>`
- set up Corretto 17
- `mvn -f grouper-parent versions:set -DnewVersion=<version>`
- `mvn -f grouper-parent clean compile package`
- `mvn -f grouper-parent deploy -Prelease -Dmaven.test.skip=true -Dgpg.keyname=30C7F312`
  (`verify` instead of `deploy` for a dry run)

`-Dmaven.test.skip=true` keeps the `-tests.jar` artifacts out of the release
(Maven Central size limit, GRP-7455).

## Secrets

Set under **Settings -> Secrets and variables -> Actions**:

| Secret | What it is |
|---|---|
| `GPG_PRIVATE_KEY` | ASCII-armored private key for signing key 30C7F312 |
| `GPG_PASSPHRASE` | passphrase for that key (optional; only used when set) |
| `SONATYPE_USER` | Sonatype user token name |
| `SONATYPE_PWD` | Sonatype user token password |

## History

This repo moved from `github.internet2.edu/internet2/grouper` in December 2026,
when GitHub Enterprise Server was retired. It used to have one branch per
release, each with a Jenkinsfile that hard-coded the version. Those branches are
kept for history; new releases do not need a branch here.
