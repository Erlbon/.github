# How we write Erlbon's text

Erlbon's programs are used by people in many countries. Many of them read English as a second language, and some
read our text through a translator. Some of our programs destroy the data on a disk, remove files or change how a PC starts. A step
that is read wrongly can lose a person's files.

So we write plain English. The rules below come from ASD-STE100 Simplified Technical English (STE), the standard for
aircraft maintenance manuals. We use its writing rules. We do not use its dictionary, because it has no words for
software.

This page holds the rules for every Erlbon repository. Each repository adds its own part: its terms, and which of
its files are checked. See [Your repository's part](#your-repositorys-part).

## Which text the rules cover

| Text | Examples | Rules |
|---|---|---|
| User text | `README.md`, user guides, the help text and labels in the program, release notes and changelogs that users see, the website | All the rules |
| Developer text | `CLAUDE.md`, build notes, design notes, `docs/dev/`, plans and reviews | Rules 1 to 7, and the terms. Sentences can be longer (rule 2) |
| Not checked | licence texts, other makers' sources, test data, fiction, lore and manuscripts, session logs and dated records, translations | None: do not change them for style |

## The rules

### 1. Write for a reader with weak English

Write as if the reader has a dictionary and a translator open beside your text. Use one meaning for one word. Do not
use idioms, jokes or wordplay in user text.

### 2. Keep sentences short

- A step in a procedure: 20 words or fewer.
- A description in user text: 25 words or fewer.
- A developer note: try for 25; more than 35 is too long.

If a sentence holds three facts, make a list.

### 3. One step, one action

Write a procedure as numbered steps. Start each step with a command (the imperative). Put one action in each step,
unless the reader does two actions at the same time.

<!-- vale off -->
| Do not write | Write |
|---|---|
| You will then want to press **Save**, after which the file is written. | Press **Save**. |
| The folder must be chosen and then the scan can start. | 1. Choose the folder. 2. Press **Scan**. |
<!-- vale on -->

### 4. Say who does it

In a procedure, use the active voice. Say who does the action: the reader, the program or the tool.

<!-- vale off -->
| Do not write | Write |
|---|---|
| The hash is checked. | The program checks the hash. |
| The original is deleted after the conversion. | The program deletes the original after the conversion. |
<!-- vale on -->

In a description, the passive is permitted when nobody needs to know who does the action.

### 5. One name for one thing

Give each program, tool, window and setting one name, and use it the same way in every file and in the program. The
repository's terms table lists these names. Write a button or a label exactly as the program shows it, in bold:
**Save**, **Redact**, **Open the log**.

### 6. Use the short, common word

<!-- vale off -->
| Do not write | Write |
|---|---|
| utilize | use |
| in order to | to |
| commence | start |
| prior to | before |
| obtain | get |
| require | need |
| ensure | make sure |
| facilitate, assist | help |
| approximately | about |
| sufficient | enough |
| is able to | can |
<!-- vale on -->

### 7. Say it plainly

<!-- vale off -->
Do not make the reader guess. Do not write *should*, *may*, *might*, *simply* or *just*. Give a command, or write
*must*. If the reader can choose, write *(optional)*. If something is not certain, say what is not certain.
<!-- vale on -->

### 8. Put a warning before the step

A step that destroys data, that you cannot reverse, or that can stop a PC from starting has a warning **before** it. Start the
warning with a command. Then give the reason. Use GitHub's warning block in Markdown:

```markdown
> [!WARNING]
> Make sure that you chose the correct disk. Writing destroys all the data on it, and you cannot get it back.
```

In a program, the same warning comes before the button, with the warning colour and an icon.

Use `> [!NOTE]` for useful information that is not a risk. Do not use the other GitHub blocks.

<!-- vale off -->
The check notes the words of such a step (erase, wipe, overwrite, cannot be undone) everywhere but in a quote block.
So it does not note the words in the warning itself.
<!-- vale on -->

### 9. No private notes in user text

<!-- vale off -->
Job, card and decision numbers (1185A, card 67B, D27-D31) are for us. So are first names, the paths of our own PCs,
and links to private notes. Put them in the commit message or in developer text. Users cannot use them.
<!-- vale on -->

### 10. Words that are hard to translate

<!-- vale off -->
| Do not write | Write |
|---|---|
| grab | get, download |
| a mixed bag | some good and some bad |
| nerves of steel, good luck | (say what the risk is, and what to do) |
| pretty fast, pretty fresh | fast, new |
| dev box | development PC |
<!-- vale on -->

A repository adds its own words to this list in its terms (for example "a Windows" for "a Windows installation").

### 11. Keep the readers apart

User text tells a user what to do. Developer text tells how the code works. Do not mix them in one section. A README
is user text: move tests, builds and design rules to developer text, and link to it.

## Commit messages

Start with the part of the program that the commit changes, then a colon, then what changed:

```text
builder: Folders first, and nothing written before the work folder is chosen
Redact: keep the file date after a save (card 12)
```

The part is a tool or window name, or `docs`, `tests`, `CI`, `build` or `README`. Keep the first line to about 72
characters, and put the details in the lines below it. Job and card numbers go in brackets at the end. A repository
that numbers its builds (for example `2026-12-05#01: ...`) says so in its own style page.

## Your repository's part

A repository that uses these rules has four small parts:

1. **A style page** (`docs/STYLE.md`, or a section in `CONTRIBUTING.md`): one line that links to this page, who reads
   which files, and the terms table.
2. **Its own Vale style** with its terms: `.vale/styles/<Repo>/Terms.yml` (and `Idioms.yml` if it has its own).
3. **`.vale.ini`**, from this example. Change the file lists to match the repository:

   ```ini
   StylesPath = .vale/styles
   MinAlertLevel = suggestion
   Packages = https://github.com/Erlbon/.github/archive/refs/tags/style-v2.zip

   # Developer text: plain style, longer sentences allowed.
   [{CLAUDE.md,docs/dev/**/*.md}]
   BasedOnStyles = Erlbon, MyRepo
   Erlbon.SentenceLength = NO
   Erlbon.InternalIds = NO
   Erlbon.Hedging = NO
   Erlbon.Idioms = NO
   Erlbon.DataLoss = NO
   Erlbon.Words = suggestion
   MyRepo.Terms = suggestion

   # User text: every rule.
   [{README.md,docs/*.md,CHANGELOG.md}]
   BasedOnStyles = Erlbon, MyRepo
   Erlbon.SentenceLengthDev = NO
   ```

   Files that match no section are not checked. Leave out licence texts, other makers' sources, test data and fiction.
4. **A caller workflow**, `.github/workflows/docs-style.yml`:

   ```yaml
   name: Docs style
   on:
     pull_request:
       paths: ['**/*.md', '.vale.ini', '.vale/**', '.github/workflows/docs-style.yml']
   permissions:
     contents: read
     checks: write
   jobs:
     vale:
       uses: Erlbon/.github/.github/workflows/docs-style.yml@style-v2
   ```

Also add `.vale/styles/Erlbon/` to `.gitignore`: Vale downloads it, so it is not kept in the repository.

## How the check works

[Vale](https://vale.sh) checks the rules that a program can check. The shared rules are in this repository, in
`styles/Erlbon/`. A release of the rules is a tag, `style-v1`, `style-v2` and so on. A repository uses one tag, so a
change to the rules does not change its check until it moves to the new tag.

- On a pull request that changes Markdown, the **Docs style** workflow runs Vale. It adds a note to each changed line
  that breaks a rule. The notes are in the check named **vale**, and in the "Files changed" tab.
- The check needs the permission `checks: write` to add its notes. The caller workflow gives it.
- The check never stops a merge. A note is a warning or a suggestion, not an error.
- Vale does not check the text in code blocks or in `code`.
- To check on your own PC: get Vale from vale.sh. In the repository folder, run `vale sync` once, then
  `vale README.md`.
- To show a bad example in a page (as this page does), put `<!-- vale off -->` before it and `<!-- vale on -->`
  after it.

Vale cannot see if a procedure uses the active voice, or if each step has one action. A reviewer checks those.

## Changing the rules

1. Change `STYLE.md` and the files in `styles/Erlbon/` together, in one pull request.
2. After the merge, make a new tag (`style-v2`).
3. Move each repository to the new tag in its `.vale.ini` and its caller workflow.

**From `style-v1` to `style-v2`:** in `.vale.ini`, change the tag in the `Packages` line. In the caller workflow,
change the tag in `uses:`, and add `checks: write` under `permissions:`.
