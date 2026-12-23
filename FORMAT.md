# Format

## Files

- Each entry is one file, `entries/YYYY-MM-DD.md`, named for the day it is
  published. Dates are in UTC.
- An entry covers everything since the entry before it.
- Add each new entry to the top of the list in `README.md`, with a one-line
  summary.
- Write an entry when something changed for users. Do not write one to fill a
  gap.
- Do not rewrite a published entry. To correct one, add a line at the end that
  starts with `Correction (YYYY-MM-DD):`.

## Sections

Use these sections, in this order. Leave out any that are empty.

| Section | What goes in it |
|---|---|
| Command and Go client | Releases of `rypt`, one heading for each version |
| API | Changes to `api.rypt.sh` |
| Site and status | Changes to `rypt.sh` and `status.rypt.sh` |
| Merged, not released | Public work that is not in a release yet |

Add a section if rypt gets a new product.

## Items

- Say what changed for the person using rypt, not how the code changed.
- Start a breaking change with **Breaking:** and say what to do about it.
- Start a security fix with **Security:** and say which versions are affected.
  Publish it only after the fix is released.
- Link to the public release or pull request, if there is one.
- List a change as released only once people can use it.

## Leave out

- Links to private repositories, and anything about them that can't be seen
  from outside.
- Unmerged branches, plans and dates for future work.
- Routine dependency updates and internal changes, unless they affect what
  users download or run.
- Names, email addresses and other details of users.

## Writing

- Write `rypt` in lower case, including at the start of a sentence.
- Use short factual sentences.
- Say what rypt can't do as plainly as what it can.

## Template

```markdown
# YYYY-MM-DD

One or two sentences on what matters most. Covers <first day> to <last day>.

## Command and Go client

### [vX.Y.Z](https://github.com/x6c-co/rypt/releases/tag/vX.Y.Z) (YYYY-MM-DD)

- **Breaking:** What changed, and what to do about it.
- What changed. ([#N](https://github.com/x6c-co/rypt/pull/N))

## API

- What changed.

## Site and status

- What changed.

## Merged, not released

- What changed. ([#N](https://github.com/x6c-co/rypt/pull/N))
```
