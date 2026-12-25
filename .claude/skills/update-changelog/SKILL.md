---
name: update-changelog
description: Update the rypt changelog. Looks at what changed in the other rypt repos since the newest entry, works out what users can actually use now, and drafts a new entry in entries/ plus its line in README.md. Use whenever the user asks to update, write, draft or refresh the changelog, add an entry, or asks what has shipped or changed in rypt since the last entry.
---

# Update the changelog

Draft the next entry from what really changed. This repository is public and
published entries are not rewritten, so a wrong or leaked line is costly. A
missing line can go in the next entry. When you can't confirm something, ask.

## 1. Read the rules and the last entry

Read these every time. They are the authority, and this skill doesn't repeat
them:

- `FORMAT.md`: sections, what to leave out, wording and the template
- `README.md`
- The newest file in `entries/`, and any older one you need to check for
  duplicates
- `sources.local.md`, next to this file: the sources that aren't public, and
  how to tell what is live in each

`sources.local.md` is ignored by git. If it is missing, say so, cover only the
public repository, and tell the user which sections you could not check. Never
copy repository names, commit hashes or infrastructure details from it into a
tracked file or a commit message.

## 2. Find the window

The window starts when the newest entry was committed, not at midnight on its
date, because changes can land later the same day:

```sh
last=$(ls entries/*.md | sort | tail -1)
git log --diff-filter=A --format=%cI -- "$last"
```

If that prints nothing, the newest entry isn't committed yet. Ask whether to
revise that draft or leave it.

The window is a guide, not a filter. Something merged before the last entry but
released after it belongs in this one. Anything an earlier entry already lists
as released does not. An item under "Merged, not released" comes back only when
it is released, or if it changed.

## 3. Collect the changes

The other repositories are siblings of this one:

```sh
siblings=$(dirname "$(git rev-parse --show-toplevel)")
```

For each one, `git fetch` if it has a remote, then read the `origin/` refs.
Local branches are often behind. Don't check out, pull, or change anything in
them: the user may have work in progress there.

### Command and Go client

This is the public repository, `x6c-co/rypt`.

```sh
git -C "$siblings/rypt" fetch --tags origin
gh release list -R x6c-co/rypt --json tagName,isPrerelease,isDraft,publishedAt
git -C "$siblings/rypt" log --oneline <previous tag>..<tag>
gh pr view <N> -R x6c-co/rypt --json title,body,mergedAt
```

- A version is released when it has a published release that is not a
  pre-release. A tag alone is not enough.
- Compare each release with the full release before it, so that work first seen
  in a release candidate is counted.
- Work after the latest release, up to `origin/development`, goes in "Merged,
  not released".

### Everything else

Follow `sources.local.md` for the API, the site and the status page.

A merge is not a release. List a change only when it is live, and check that
two ways where you can: the deploy record, and an unauthenticated `GET` to the
public address (`curl -si` shows the headers too). Don't use API keys, send
anything but `GET`, or deploy. If the two disagree, or a change can't be seen
from outside, ask the user.

## 4. Decide what belongs

Read the diff or the pull request, not only the title. Titles often describe
the code, and the entry has to say what changed for the person using rypt.
Apply "Leave out" in `FORMAT.md`. CI, deploy, test, refactoring and
internal-document changes normally go.

Stop and ask before writing if:

- A change fixes a security problem, even if nobody labelled it one. Tell the
  user what you found, but don't write it to a file until they agree.
- An entry for today (UTC, `date -u +%F`) already exists.

If nothing changed for users, write nothing and say so.

## 5. Write the entry

- Create `entries/<today in UTC>.md` from the template in `FORMAT.md`.
- Match the tone and level of detail of earlier entries.
- "Covers" starts on the date of the entry before, because the window opens
  partway through that day, and ends today.
- Convert every date to UTC. GitHub and local git often show another zone.
- Check each claim against the source: command names, paths, limits, defaults.
  Include limits users would trip over.
- Link only to things the public can open. If you link to a document for a
  change, check that the published version contains the change.
- Repeat standing facts, such as whether rypt is open, only after checking that
  they still hold on the live site. If they changed, `README.md` needs it too.
- Add the entry at the top of the list in `README.md`.

## 6. Check and hand over

Check that every link you added returns 200 without signing in, and that the
sections are in order with no empty ones. Then run the leak check at the end of
`sources.local.md`, which should print nothing.

Then show the user the new entry, and list briefly:

- What you left out that they might have expected, and why
- What is merged but not live
- Anything you couldn't confirm, and public documents that are now out of date

Leave the changes uncommitted. Commit or push only if the user asks.
