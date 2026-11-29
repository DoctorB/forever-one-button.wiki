# Help improve Forever One Button

Forever One Button tries to suggest the right spell at the right moment for
every class, at every level, alone or in a group. That is a lot of
situations, far more than can be tested by hand. The add-on gets better
mostly in two ways: players keep it **up to date**, and some of them kindly
**send a diagnostic log** when something feels off.

This page explains both. Neither is required: the add-on works the same
whether you do them or not. But both help a lot, and they take only a minute.

---

## 1. Keep the add-on up to date

New versions come out often, and almost every one fixes something a player
ran into. If you play with an old version, you may be fighting a problem
that was solved weeks ago.

**Which version do I have?** Type `/fob` to open the options: the version
is written in the window title, for example *Forever One Button 1.2.7*.

**Which is the latest?** You can see it on the
[add-on page](https://lucabottani.dev/addons/forever-one-button), or on
CurseForge by searching for *Forever One Button*. Every release lists what
changed, in plain words.

**How do I update?**

- *With the CurseForge app:* open it, select WoW Forever, and press
  **Update** next to Forever One Button (or turn on automatic updates for it).
- *By hand:* download the latest zip, close the game, delete the old
  `ForeverOneButton` folder in `World of Warcraft\_forever_\Interface\AddOns\`
  and extract the new one in its place.

Your cells, keys and options are saved separately, so updating keeps them.

> **A small request:** if you are about to send a log, please update first.
> A log from the latest version helps with what is still left to fix; one
> from an older version often shows things that are already solved.

---

## 2. Send a diagnostic log

If the add-on ever suggests the wrong spell, or the right one at the wrong
moment, a log from your own play is the quickest way to get it fixed. It
lets the author see exactly what the add-on suggested, what you pressed and
what the game answered, without having to guess.

### How to do it

1. **Turn the log on.** Type `/fob log on` and play as usual. The log is
   off until you do this, and it does not change how the add-on behaves.
2. **Play for a while.** About 30 minutes is plenty; a few fights where the
   problem shows up are the most useful part.
3. **Open the share window.** When you are in an inn or a city, or when you
   come back from being away, a chat line appears with a green
   **[Share the log]** link. Click it. You can also type `/fob share` at any
   time.
4. **Copy the line.** In the window, press **Ctrl+A** and then **Ctrl+C**.
5. **Paste it and send.** Open <https://trace.lucabottani.dev>, paste the
   line and press **Send**.
6. **Back in game, click "I sent it".** This clears what was sent, so the
   next log starts fresh.

When you are done, you can turn the log off with `/fob log off`, or leave it
on for the next time.

### Tell us what happened (optional)

A log says *what* happened, not *what you expected*. If something specific
bothered you, for example "Revenge was suggested when it could not be
used", a short note in a
[GitHub issue](https://github.com/DoctorB/forever-one-button/issues) with
the time and what you saw makes the log much easier to read. It is never
required.

---

## What is in the log, and what is not

The log contains:

- the spells and items the add-on suggested, and the ones you cast;
- the game's own messages, such as "Out of range" or "Not enough rage";
- timings, your class, level, game language and the add-on version.

The log does **not** contain your character name or realm: they are removed
before you even see the line. Nothing leaves your computer unless you paste
it on that page yourself. The page does not store your IP address, logs are
read only to improve the add-on, and they are deleted after 180 days.

If the log is off, the add-on may ask you once in a while, when you come back
from being away, whether you would like to help. Click **[Turn on the log]**
or **[No thanks]**: it asks at most three times, a week apart, and never
again after either answer.

---

## What happens next

Every log that arrives is read. When it shows a problem, the fix goes into
the next release, and the release notes say so. For example, version 1.2.7
taught the add-on a different spell number some characters have for the
Warrior's Charge, and that came straight from a log a player sent.

### Logs received so far

These are the logs sent through the share page up to 29 November 2026:

| | |
|---|---:|
| Logs received | 11 |
| Fights recorded | 907 |
| Spells and items cast | 6,619 |
| Classes | Warrior (6 logs), Rogue (4), Paladin (1) |
| Character levels | 8 to 29 |
| Add-on versions | 1.1.6 to 1.2.14 |

No log has come yet from a Hunter, Shaman, Priest, Mage, Warlock or Druid,
or from a character above level 29. If you play one of them, your log would
be especially welcome.

So if you ever wondered whether sending one makes a difference: it does.
**Thank you** to everyone who already has!
