<p align="center">
  <img src="images/logo.png" width="112" alt="TypeSure logo">
</p>

<h1 align="center">TypeSure preview</h1>

TypeSure completes, checks and corrects words in the apps you type in. It works offline.

**[Download the latest version](https://github.com/mayank-devac/typesure-releases/releases)**

You need a Mac with Apple silicon (M1 or later) and macOS 14 or later. This version is English only.

<p align="center">
  <img src="images/demo.gif" width="720" alt="Three short scenes. Tab finishes the word beautiful. Tab changes recieve to receive. Selecting the word topic shows its meaning.">
</p>

<p align="center">
  <img src="images/badges.svg" alt="macOS 14 or later. Apple silicon. Works offline. No telemetry.">
</p>

## Install

1. Open the `.dmg` and drag TypeSure to Applications.
2. Open TypeSure. macOS says it cannot check the app. Click **Done**, not **Move to Trash**.
3. Double-click **Open Settings** in the disk image window, or open **System Settings › Privacy & Security**.
   Scroll down and click **Open Anyway** next to TypeSure.
4. Open TypeSure again and follow the welcome window. It asks for Accessibility, which TypeSure needs
   to see the word you are typing.

macOS shows the warning because this preview is not registered with Apple. To check your download, compare the
output of this command with `SHA256SUMS.txt` on the release page:

```sh
shasum -a 256 ~/Downloads/TypeSure-*.dmg
```

## Update

TypeSure does not update itself yet. **Settings › Updates** opens the download page. Quit TypeSure, then
replace the app in Applications with the new one.

## Your data stays on your Mac

TypeSure has no account, no server and no cloud sync. The app makes no internet connections itself, and
it has no analytics or crash reporting. Your settings and words are saved in one folder on your Mac:
`~/Library/Application Support/io.github.mayank-devac.typesure/`.

### What it reads

TypeSure needs the macOS **Accessibility** permission to work in other apps. It keeps what it reads in
memory for a short time and does not save it, except for the words listed in the next table.

| What TypeSure reads | Why it needs it |
|---|---|
| The text around your caret | To suggest words and find typos |
| The text you select | To show a meaning or fix a mistake |
| The address of the website you are on | To turn TypeSure off on websites you blocked |

It never reads password fields.

### What it saves

| What TypeSure saves | Why it saves it | When |
|---|---|---|
| Your settings, including the apps and websites you block | To remember your choices | Always |
| Words you add, and your own auto-fix pairs | To suggest your words and make your fixes | When you add them |
| Words you type, how often, and in which kind of app (code, chat or general) | To rank the words you use higher | After you turn on **Learn new words** |
| Pairs of words you type, and words you start sentences with | To suggest your likely next word | After you also turn on **Learn word pairs** |
| Auto-fixes you undo | To stop making a fix you did not want | While **Learn new words** and auto-fix are both on |

Both learning switches are off when you install TypeSure. It never saves whole sentences. You can erase
learned words at any time in **Settings › Privacy › Forget**.

TypeSure also writes to the macOS system log, to help find bugs. Those entries say what happened, such
as "panel shown". They never contain your text or a web address.

### The one time a word leaves your Mac

If you turn on **Settings › Dictionary › Online lookup** and click **More »** on a word, your browser
searches Google for that one word. This is off when you install TypeSure.

[`PRIVACY.md`](PRIVACY.md) has the complete list.

## Report a problem

[Open an issue](https://github.com/mayank-devac/typesure-releases/issues). Say which app you were typing
in and what happened. Issues are public, so leave out private text.

## Remove

Quit TypeSure, move it to the Trash, and delete `~/Library/Application Support/io.github.mayank-devac.typesure`.

## Terms

The preview is free and its source code is not published. See [BETA-TERMS.txt](BETA-TERMS.txt).
