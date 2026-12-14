# Contributing to the Open Resin Alliance

This file is the default for every repository in the
[Open-Resin-Alliance](https://github.com/Open-Resin-Alliance) organisation. A
repository with its own `CONTRIBUTING.md` adds to it; that file wins where the
two differ.

## Talk to us first

For anything larger than a typo or a one-line bug, say hello on
[Discord](https://discord.gg/beFeTaPH6v) before you write code. We may already be
working on it, want a different approach, or not want the change at all. A short
conversation up front saves you a wasted pull request.

## Licensing: sign the CLA once

Every contribution is accepted under the
[Contributor License Agreement](CLA.md). It is one document for the whole
organisation, not one per repository, and you sign it once:

1. Open your pull request. A bot comments with a link to the CLA.
2. Click the link, sign in with GitHub if asked, and accept. If a repository
   uses the in-repo check instead, the bot asks you to comment:
   ```
   I have read the CLA Document and I hereby sign the CLA
   ```
3. The check turns green. You never sign again, for any ORA repository.

What you are agreeing to is short: **you keep your copyright**, and you grant
the project a permanent license, including the right to release the code under
another open-source license if the project's license changes. Every license we
use is open source; nothing in the agreement lets us ship your code closed. You
also certify the Developer Certificate of Origin, so signing is the DCO too.

- If your **employer owns** the work you do, sign the same link and choose the
  employer option. That is Your representation that You may accept the CLA on
  their behalf ([`CLA.md`](CLA.md) section 5.5). If their legal team needs a
  document of its own, email us and we will deal with it case by case.
- Adding `Signed-off-by:` to your commits (`git commit -s`) is encouraged but not
  required; the bot's record is what counts.
- The [DCO](DCO) text is here for repositories that choose sign-off instead.

The form also asks whether ORA may file copyright notices on your behalf. Answer
either way and you can still sign; the question is there so the answer is on
record. It covers notices only, never a lawsuit, and you can withdraw it at any
time. Saying yes means the project can act when someone strips your attribution,
without waiting to reach you first.

Questions about the CLA: <github@openresin.org>.

Contributions made **before** you sign are not covered by the CLA. That is fine
for normal contributions: they are already licensed to the public under the
project's license.

## Pull requests

- One change per pull request, with a description of what it does and why.
- Run the project's checks before you push. Each repository's `CONTRIBUTING.md`
  or `README.md` lists them.
- Add tests for behaviour, and update the docs when behaviour changes.
- Keep the diff reviewable. A large mechanical rename and a behaviour change in
  one pull request take twice as long to review.

## Project-specific rules

Rules that only make sense for one project live in that project's own
`CONTRIBUTING.md` — for example DragonFruit's requirements for benchmarks,
real-print evidence, AI-use disclosure, and translation updates. Read the file in
the repository you are sending the change to; where it conflicts with this one,
that file wins.

## Security

Do not open a public issue for a security problem. Email
<security@openresin.org>. We will acknowledge it and agree a disclosure date with
you.

## Conduct

Be straightforward and assume good faith. The Discord rules apply here too, and
maintainers moderate both.
