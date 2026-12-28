# Privacy

TypeSure is offline by design. Status: **draft for v1** — kept in step with the code; any change
to what is stored, where, or what is sent updates this file in the same pull request.

## The short version

- **Never stored, logged or sent:** what you type, what you select, the web addresses you visit,
  analytics, crash reports.
- **Stored on your computer only:** your settings (including the websites you block and the app
  ids of apps that get fixes typed with keys), and — only if you turn on “Learn new words” —
  the words you use.
- **Leaves your computer only when you allow it:** one word when you click “More »” on the word
  card, shown only after you turn on “Online lookup” (your browser searches for it), and opening
  GitHub pages through your browser when you click them. Wiktionary lookup, update checks,
  dictionary downloads, and saved problem reports are planned.

## What TypeSure reads, and why

TypeSure needs the macOS **Accessibility** permission (Windows: none) to see the text around the
caret and your selection, so it can complete, check and correct words. That text is used in
memory, for that moment, and then dropped. Before a typo fix, TypeSure also reads the
parts of the same field that contain that word: at most 7, each read whole. It checks whether
they can be edited, then drops them. While you type a word, TypeSure keeps that word and up
to 64 bytes of the text just before it in memory, to know it is still the same word. While
“Learn new words” is on, a finished word (with the word before it and those 64 bytes) is held a
little longer, until the next word ends, Return reaches the app, you leave the field or the
computer wakes, to see you kept it; then it is saved or dropped. TypeSure also keeps up to 64 bytes on each
side of the caret from the last read, in memory, to tell typing from moving through old text. When you click an **Import** button in Settings › Dictionary › My words, TypeSure reads
one file, once: macOS's own spelling list (`~/Library/Spelling/LocalDictionary`), or the Gboard
export or word list you pick in the file window (at most the first 4 MB). Only the words go into
My words; TypeSure does not keep, log or send the file or its path (the system file window may
remember the last folder), and no file is read without that click. When you select text in a field, TypeSure keeps that selection (up to
about 50,000 characters; a longer one is not read at all) in memory until the selection or focus
changes, so Return can replace it; it is never logged or saved. Password and other secure fields
are never read.
To open the correction panel only on text **you** selected, TypeSure also listens to the left
mouse button in other apps: when it goes down (with the click count and whether Shift was held),
whether it moved while down, and when it comes up. Never where the pointer was, which window or
app was clicked, or anything else; it is kept in memory for half a second and never saved. It
only listens: it can never delay or block a click.
Website addresses are read only to apply your per-site blocking rules, matched in memory and never
stored, except a website you choose to block, which is saved in your settings. Selecting text never touches your clipboard; only the explicit “Correct selection”
shortcut may copy and then restore it.
When you open Settings › Blocked or › Advanced, TypeSure lists the apps in your Applications
folders (each app's id and name, never its location) so you can pick one, and shows only the
built-in apps you have. The list stays in that window and is gone when you close it; only an app
you pick is saved.
While macOS's own inline predictive text is off, each read of the text around the caret also
reads the font name, size and colour of the one character before the caret, so inline text (the
rest of a word in grey after the caret) can match it. Only those three are kept, in memory, until
the next text field is read; the character itself is not kept.
TypeSure reads whether macOS's own inline predictive text and autocorrect are on (macOS settings,
not your text). It changes them only when you click **macOS Suggestions** in the menu-bar menu or
its switch in Settings › General › Permission, and then only these three settings in your macOS
preferences: `NSAutomaticInlinePredictionEnabled`, `NSAutomaticSpellingCorrectionEnabled` and
`WebAutomaticSpellingCorrectionEnabled`. Turning it back on removes them again, which is the macOS
default. Nothing else in macOS is changed, and TypeSure does not store them.

## What is stored, and where

Folder: macOS `~/Library/Application Support/<app id>/`, Windows `%APPDATA%\<app id>\`.

| File | What | When |
|---|---|---|
| `settings.json` | Your settings, including the apps and websites you block, the kind (code, chat, general) you gave an app, and the app ids (never text) of apps found to ignore a text change or that you added in Settings › Advanced | Always |
| `settings.json.bad` (`.bad.2` …) | A settings file TypeSure could not read, kept as it was instead of being overwritten; an older one is never replaced; at most 9 are kept, after which a change is not saved until you remove one | Only after such a file is found and you change a setting |
| `user.sqlite` | Learned words, how often you use them, how many times you typed each and in how many separate visits to a field, and the kind of app each was typed in (code, chat or general; never the app itself); word pairs, the words you start sentences with (one count per word) and how many times you closed a suggested next word with Esc after a word (separate switch, off by default) | Only while “Learn new words” is on; under it, “Save” picks “Dictionary words” (the default: a word the dictionary and My words lack is not saved) or “Every word”, and “Word ranking” (dictionary words and My words) can be frozen; the file is made when the first word is learned |
| `user.sqlite` | Words you added (My words), typed in or imported from a file | When you add or import words (Settings › Dictionary › My words) |
| `user.sqlite` | Your auto-fix list: pairs of one word each, a word as you type it and the word to change it to | Only when you add a pair (Settings › Typing › Edit auto-fix list); auto-fix never adds one by itself |
| `user.sqlite` | Auto-fixes you took back: the word as you typed it and its fix (both in lower case), the kind of app (code, chat or general; never the app itself), how many times and when last; never the sentence | Only while “Learn new words” and “Fix obvious typos as I type” are on, when you press Backspace right after an auto-fix; even when “Save” is “Dictionary words” |
| `.welcome-shown` | An empty file: the welcome window has been shown, so it does not open by itself again | After the welcome window first appears |
| Dictionary packs | Word lists and meanings for the languages you install | When you install a language |

Learning stores single words, pairs of words and which words start your sentences (a count per
word, nothing around it), never sentences, never from password (secure)
fields, and never from an app or website where both autocomplete and the typo alert are blocked.
A word is saved only once you keep it: after the next word ends, Return, leaving the field, or
waking from sleep; a word you erase or replace before then is never saved. Until then it is held in
memory only.
Where only one of them is blocked, words are still learned. Learned words fade over time
(half-life 30 days) and are capped at 50,000 words and 200,000 pairs. Turning “Learn new
words” off freezes learning: nothing new is saved and nothing is erased. A word the Learning
settings keep out (a frozen switch, or a made-up word under “Save: Dictionary words”) is not
saved as part of a word pair either. Turning “Use what I’ve
learned” off makes TypeSure act as if nothing was learned, again without erasing anything; a word
the dictionary lacks is suggested only after you typed it in two separate visits to a field. Settings › Privacy shows how
many words are stored and has
**Forget**, which lets you choose what to erase (learned words and pairs, learned pairs only, or
My words, which takes your auto-fix list with it), leaving no copy in the file (it works with learning on or off; if it cannot finish,
for example while another program is reading the file, Settings says so and TypeSure keeps trying). **Forget learned pairs**, right under the word-pairs switch, opens the same
sheet with only the pairs ticked: the learned words stay.
Settings › Dictionary › My words lists the words you added and the words learning saved from your
typing, with how many times you typed each word when typed (never-typed added words show no count;
a new word typed in one visit only shows greyed, “seen once”); the list is shown only in that
window and never leaves your computer.
Removing a word from My words (either kind), or forgetting My words, also erases what learning
stored about those words (their counts and every pair and sentence start they are in). Export is not available yet.
Learned word pairs also rank the words suggested after Space (“Suggest the next word after
Space”), and the words you start sentences with rank the words suggested after `.` `!` `?` and a
space; they are read on your computer only, and nothing new is stored for it. Forget (learned
words and pairs, or learned pairs only) erases the sentence starts too. While “Learn word pairs” is on, closing that
list with Esc counts once for the word you closed and the word before it (never the text around
them); after 3 closes the word stops being suggested after that word. Typing the pair yourself
erases its count, and Forget (learned words and pairs, or learned pairs only) or removing
either word from My words erases it too. These counts do not fade with time; at most 50,000 are
kept, and the ones closed longest ago go first.
While “Fix obvious typos as I type” is on, a word you typed that is in your auto-fix list is
changed to its pair, in the capitals you typed; nothing is learned from it. Removing a pair (or
forgetting My words) erases it, leaving no copy in the file. At most 10,000 pairs are kept: a new
one is refused when the list is full, none is dropped.
When you take an auto-fix back with Backspace, TypeSure remembers that typo and its fix for that
kind of app, so next time there it only offers the fix on the chip instead of making it; taking the
fix from the chip there erases what it remembered, and auto-fixing starts again. It keeps only
the typo, its fix and the kind of app (never the app's name or the sentence), and it keeps them
even when “Save” is set to “Dictionary words”, though a typo is never a dictionary word. It is
kept only while “Learn new words” is on, never from a password field or a blocked app. To clear
it, use Privacy › Forget (learned words and pairs): that erases all of it, leaving no
copy in the file; at most 10,000 are kept, and the ones taken back longest ago go first.

## What can leave your computer

This version makes no internet connections itself. Only the rows that say “through your browser” work
today. The Wiktionary lookup, update checks, dictionary downloads and saved problem reports are planned.

| What | When | Sent to |
|---|---|---|
| One word | You look it up online (Settings › Dictionary, off by default) | Wiktionary |
| One word | You turned on “Online lookup” (Settings › Dictionary, off by default) and click “More »” on the word card; your default browser opens a search for it | Google, through your browser |
| Your IP address (as with any web page) | You click Settings › Updates › Newer versions or Help › Report a problem | GitHub, through your browser |
| Your IP address | Downloading a dictionary pack | GitHub Releases |
| A problem report | Only when you save it and attach it yourself | Wherever you send it |

A **saved problem report** (planned; today **Settings › Help › Report a problem** opens GitHub
issues in your browser) holds the most recent events as
kinds and timing only: each piece of text around the caret, in a selection or in a
part of the field checked before a fix becomes its shape
(number of letters, script, casing), never the letters themselves. Key presses keep only named
keys (Tab, Space, arrows…) and modifiers; a letter or digit key is just "a character", and a
press in a password field is not recorded at all. A left-button press keeps its click count and
whether Shift was held; a drag and a release keep nothing else; none keeps a position. It also names the apps involved (bundle id or
program file name, because most bugs are specific to one app), whether a password field had
focus, and where the caret or selection was (on screen and within the field). It never names a
website: only whether one was open, and a settings change appears as "settings changed" without
the values (your block list names websites). You preview it before saving; TypeSure never sends it.

## While the app runs (memory only)

- **Meanings** come from the dictionary pack on your computer; looking one up, or tapping a word in a meaning to see its own, sends nothing and keeps nothing.
  ⌘-clicking a word in a meaning hands that one word to TypeSure's own Dictionary window on your computer; it is not stored, logged or sent anywhere.
- **Meanings already looked up** and your recent lookups (the words only) are kept in memory and
  gone when the window closes; they are not saved.
- **Words an app would not let TypeSure fix** (up to 32) and the text just before each are kept in
  memory until focus moves. They are never saved or logged.
- **Your saved words list (My words),** while Settings is open: the host keeps the sorted list in
  memory to show it 200 words at a time and to search it; the search text is used only for that and
  is never saved or logged. It is dropped the moment you press Forget and when the Settings window
  closes.
- **Your auto-fix list,** in two copies: the pairs TypeSure checks your finished words against
  while it runs, and, while Settings is open, the sorted list it shows 200 pairs at a time and
  searches (the search text is never saved or logged; the list is dropped on Forget and when the
  Settings window closes).
- **Words kept in the current field** (up to 512, words only), while “Learn new words” is on, so
  TypeSure can tell a second visit from the first; cleared when you leave the field, when the
  computer wakes, or when learning is turned off. Some of them may never be saved (“Save”).
- **The problem-report ring** (the redacted events above) lives in memory only; it can reach
  disk only when you save a report.
- **Copy:** in the dictionary, ⌘C copies the word and its first meaning. Nothing else in TypeSure
  writes to the clipboard on its own, and nothing reads it on its own.
- **Right-click menu:** in TypeSure's own windows, Cut and Copy write the selected text to the
  clipboard, and Paste reads the clipboard once to put its text into the box. Each happens only
  when you pick it; the text is not kept, logged or sent anywhere. Password boxes never copy.
- What you type in the playground is sent only to the playground window.
- Where the last suggestion list stood and where the mouse pointer was when it opened are kept in
  memory, so the typo chip can open in the same place. They are never saved.
- The on-screen frame of the text field you type in (its position and size, never its text) is
  kept in memory, so a panel can open next to it when the app reports no caret. It is never saved.
- With "Red line under typos" on (macOS), the on-screen box of each misspelled word near the caret
  is read, so a red line can be drawn under it. The word itself is checked against what was read a
  moment before and kept in memory only while its line shows. Nothing is saved, and the line is a
  picture drawn over the app: the app's text is never changed by it.
- **Your typing rhythm,** while "Fit the pause to how fast I type" is on: the time between your
  last 32 keys (numbers only, never which keys or what they typed), so suggestions can wait about
  as long as your usual pause. Kept in memory only, never saved, and gone when TypeSure quits.
- **The last suggestions shown,** so "Show suggestions now" can bring them back, and **the word
  you typed before accepting a suggestion,** for 1 second, so Backspace can put it back. Both stay
  in memory only, are never saved, and are dropped when you leave the word or the field.
- **Session hot words (per app and website):** while "Use what I’ve learned" and "Word ranking" are
  on, TypeSure counts repeated words in memory per app and browser website (up to 128 words per
  place and 32 places, never in password fields, never in apps or websites where typing is blocked,
  and never sensitive words) so words you keep repeating in one place rank higher for exact
  completions there until TypeSure closes. While "Learn new words" is on, a word is counted once
  kept; while it is off, it is counted as it finishes or is accepted without holding text or saving
  anything to `user.sqlite`. These counts are never written to disk, never logged, cleared by
  **Forget** (learned words), and gone when TypeSure quits.
- While a TypeSure panel is shown, the position, size and kind (menu, list, window) of the app's
  own windows and pop-up menus near the panel are read, so the panel can move aside. Their text,
  titles and names are never read, and what is read is kept in memory only, never saved.
- With the words in the menu bar (macOS), the position and size of the windows over it are read, so words
  under a virtual notch open in a dropdown instead. Their names and contents are never read; nothing is kept.

## Diagnostics

TypeSure's own logs record what kind of event happened (“panel shown”, “correction failed”), never
content. There is no analytics or crash reporting service.

- **Where logs go:** on a Mac, into the system log on this Mac (the Console app shows it, under
  `io.github.mayank-devac.typesure`). macOS keeps it from days to a few weeks, until it rotates
  the log. TypeSure never sends it anywhere; any admin on this Mac can read it, and it is part
  of a diagnostics report if you yourself send one to Apple. On Windows, logs appear only in a
  terminal you start the app from.
- **What they can hold:** an event's kind, counts and codes, the kind of field focused (text, text
  on a website, or not text; never which site), and the name of an app that blocks input (Secure
  Input). Never what you type or select, never a web address.
- **Developer builds only:** a Debug build (made from the source code, never the app you
  download) also writes a word-pair log to `.logs/word-pairs.log` in its source folder. It does
  hold words: the word before the caret, the suggested words and the one inserted. Developers use
  it to check suggestions from word pairs. The released app has no code that writes it, it is
  never part of a bug report, and Settings › Typing in a Debug build can show or delete it.
