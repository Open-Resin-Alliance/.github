# Open Resin Alliance — organisation files

This repository supplies the files GitHub uses as organisation-wide defaults:
`CONTRIBUTING.md`, and the CLA every repository here accepts contributions under.

## Signing

One agreement, every repository, signed once. The CLA assistant comments a link
on your first pull request; sign in, answer the form, done. Employers use the same
link — section 5.5 of the agreement is the representation that makes it bind them.

The rights are held by the people named in [`REPRESENTATIVES.md`](REPRESENTATIVES.md),
because the Open Resin Alliance is not yet a legal entity.

## Maintaining

**Current instrument.** Version 1.2 is published at
<https://gist.github.com/PaulGD03/4fc1421a8b455a71ec62c2b243c47dc8>, revision
`c101781e`. It lives on a maintainer's account, so deleting it breaks the check
for every repository at once.

**Publishing a version.** Edit `CLA.md`, bump the version line, then write the
Gist the assistant signs against:

```sh
gh gist create --public CLA.md gist/metadata
```

Keep the Gist id and its revision. Do not automate this: a new Gist revision is a
new agreement as far as the assistant is concerned, so every existing signer is
asked to sign again. That is right for a new version and wrong for a typo.

**The record.** The assistant's dashboard holds it: account, numeric id, time,
Gist revision, form answers. Export the signee CSV yearly, and before a dispute, a
handover or a version change, into `compliance/cla-signatures/<YYYY-MM-DD>.csv`.

**When the check misbehaves.**

| Symptom | Cause |
|---|---|
| Cannot sign | A commit in the pull request is not linked to a GitHub account |
| Stays red after signing | Stale status: open `https://cla-assistant.io/check/<org>/<repo>?pullRequest=<n>` |
| Co-author never asked | `Co-authored-by:` is not parsed |
| Large pull request passes | Only the first 100 commits and the first page of comments are read |

## Past contributions

A CLA binds future work only. Code merged before is unaffected, and relicensing it
needs each author's consent: list them with
`git log --format='%aN' --no-merges | sort -u`.

> I, `<name>`, consent to the Open Resin Alliance licensing my past contributions
> to `<repository>` under the project's current license or any other license. I
> keep my copyright; anyone who already received the code keeps the rights they
> received.
