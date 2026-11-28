# Finger Scout User Guide

**Finger Scout** is a Windows program for the **finger protocol**, one of the oldest services on the Internet.
You ask a server about a person, or about everyone logged in, and it answers with plain text: a real name, when they
last logged in, whether they have mail, and their `.plan` file (a short note they write for anyone to read).

Finger Scout follows **RFC 1288** (December 1991). That is the latest and final version of the finger standard; it
has never been replaced or updated.

![Finger Scout showing a weather forecast](img/02_weather_wharton.png)

---

## Getting started

1. Download **FingerScout.exe** and put it somewhere handy, like your Desktop or `C:\Tools`. There's nothing to install.
2. Double-click it. The first time, Windows may show a blue "Windows protected your PC" box: click **More info**,
   then **Run anyway**.
3. Double-click **Weather - Wharton, NJ** in the Favorites list on the left. A finger server in Norway answers
   with a text-drawn weather chart.

Hover the mouse over any button or box for a detailed explanation of what it does.

---

## Fingering an address

Type into the **Address** box and press **Enter** (or click **Finger**, or press **F5**):

| Type this | It means |
|---|---|
| `bob@example.com` | Tell me about the user **bob** on example.com |
| `@example.com` or `example.com` | Who is logged in on example.com right now? |
| `oslo@graph.no` | Some servers answer with other things: this one gives a weather forecast for any city or ZIP code |
| `bob@example.com:7979` | Use port 7979 instead of the standard finger port, 79 |
| `bob@hostA@hostB` | "Forwarding": ask hostB to finger hostA for you. Most servers refuse this, as RFC 1288 recommends |

You can also paste a whole command such as `finger bob@example.com`, or a `finger://example.com/bob` link.

The arrow at the right of the Address box lists addresses you've used before.

**Verbose (/W):** tick this to send the `/W` switch, which asks the server for *more* detail. Servers may ignore it,
so try it both ways.

**Stop** (or **Esc**) cancels a query that is taking too long.

The **status bar** at the bottom shows what happened, the server's IP address, how much text came back and how long
it took, and which character set was used to read it.

---

## Favorites

The list on the left holds addresses you use often.

- **Click** a favorite to put its address in the Address box. **Double-click** it (or press Enter) to finger it.
- **★ Add** (Ctrl+D) saves the address that's in the box. You'll be asked for a friendly name, like "Bob's .plan".
- **Remove** (or the Delete key) takes the selected one off the list.
- **Right-click** a favorite to rename or edit it (F2) and to move it up or down.

Finger Scout comes with four favorites to try: the weather for Wharton, NJ and for Oslo, a `.plan` file on plan.cat,
and who's logged in on tilde.team.

---

## Watch for changes

Tick **Watch every** and pick how often (1 minute to 24 hours). Finger Scout fingers the address in the box again on
that schedule. When the answer changes, for example because someone updated their `.plan` or logged in:

- the status bar shows **★ CHANGED**, with the time and how many lines are different,
- Windows' notification sound plays, and
- Finger Scout's taskbar button flashes if you're working in another program.

Watch keeps running while Finger Scout is open, including when it's minimized. Please be polite to small hobby
servers: every few minutes is plenty.

---

## Check Server

Type a server in the Address box (for example `@graph.no`) and click **Check Server** (Ctrl+T). Finger Scout sends
four small test queries and reports, in plain English, how the server behaves:

1. **"Who is on?"** (an empty query): does it answer, how fast, and does it close the connection properly?
2. **Verbose (/W):** does it accept the switch?
3. **A user who can't exist:** does it give a helpful "no such user" answer?
4. **Forwarding** (`@localhost`): does it refuse? RFC 1288 says it should. A server that forwards can be used to
   look at computers behind it, so a **[FAIL]** here is worth fixing.

It also notes whether lines end in CR LF as the standard asks, which character set the server uses, and whether it
sends ANSI colors or stray control characters.

![Check Server report](img/05_check_server.png)

---

## Reading the answer

- **ANSI colors** (the codes BBS-style servers use) are shown as real colors. Untick **View > Show ANSI Colors** to
  see the plain text instead.
- **Dark theme** (View menu) is light text on black, like a terminal. Turn it off for dark text on white.
- **Character set** (View menu): if letters look wrong, such as `Ã©` instead of `é`, or blocks instead of box lines,
  pick another choice. The answer redraws immediately.
  - *Automatic*: UTF-8 if the answer is valid UTF-8, otherwise Windows-1252. This is right almost every time.
  - *UTF-8*: modern servers.
  - *Windows-1252*: older Unix and Windows machines.
  - *DOS / BBS (Code Page 437)*: line-drawing boxes and block graphics from DOS PCs and BBSes.
- **Bigger / Smaller text:** Ctrl+Plus and Ctrl+Minus, or hold Ctrl and turn the mouse wheel over the answer.
  Ctrl+0 puts it back to normal.
- **Word wrap** (View menu) folds long lines. Leave it off to keep tables and ASCII art lined up.
- **Web addresses** in an answer are clickable.

**Saving:** File > Save Output As (Ctrl+S) saves the answer as a text file, or as the *raw answer*: the exact bytes
the server sent, colors included, for use in an ANSI viewer.
**Copying:** select text and press Ctrl+C, or use File > Copy All Output (Ctrl+Shift+C).

---

## Settings (Tools > Settings, or Ctrl+,)

Every change takes effect **the moment you make it** and is saved right away. There's no OK or Apply button, just
**Close**.

| Setting | What it does | Default |
|---|---|---|
| Time limit | How long to wait for a server, in seconds | 20 |
| Default port | The port used when an address doesn't name one | 79 |
| Size limit | The most text read from one answer, in KB. Protects against a server that never stops | 1024 |
| Allow forwarding | Untick to block `user@host1@host2` addresses entirely | On |
| Character set | See "Reading the answer" above | Automatic |
| Text size | Size of the answer text, in points | 11 |
| Show ANSI colors / Dark theme / Word wrap | See "Reading the answer" above | On / On / Off |
| Check every | How often Watch fingers the address again | 5 minutes |
| Sound / Flash | What Watch does when an answer changes | On / On |
| Remember this many addresses | Size of the Address drop-down history (0 = none) | 50 |
| Check for updates automatically | Quietly look for a new version, at most twice a day | On |

**Reset to Defaults** puts these back. Your Favorites and history are not touched.

---

## Updates

When a new version is out, **★ Update available!** appears at the right end of the menu bar. Click it to see what's new
and update. Finger Scout downloads the new version, checks its size, SHA-256 checksum and version number, swaps itself
for it, and restarts. You can check any time with **Help > Check for Updates**.

---

## Keyboard shortcuts

| Keys | Does |
|---|---|
| Enter / F5 | Finger |
| Esc | Stop |
| Ctrl+L | Go to the Address box |
| Ctrl+Shift+W | Verbose (/W) on or off |
| Ctrl+R | Watch on or off |
| Ctrl+T | Check Server |
| Ctrl+D | Add to Favorites |
| F2 | Edit the selected favorite |
| Ctrl+S | Save the answer |
| Ctrl+Shift+C | Copy all of the answer |
| Ctrl+Plus / Ctrl+Minus / Ctrl+0 | Bigger / smaller / normal text |
| Ctrl+, | Settings |
| F1 | This guide |

---

## For IT: command line

```
FingerScout.exe bob@example.com          opens and fingers the address
FingerScout.exe @example.com /check      opens and runs Check Server
FingerScout.exe /protocol                opens with the explanation of the finger protocol
```

Settings live under `HKEY_CURRENT_USER\Software\Dialsoft\Finger Scout`.

**A note for security tools:** Windows still ships a command-line `finger.exe`, and because malware has misused it,
EDR products such as SentinelOne and Huntress watch it closely. Finger Scout does **not** use `finger.exe`; it does its
own networking. Its only outbound connections are to the finger servers you ask for (TCP port 79 unless you name
another) and to GitHub for update checks.

---

## A little history

Les Earnest wrote the first FINGER program at Stanford's AI Lab in 1971. Ken Harrenstien described it for the ARPANET
in RFC 742 (1977). David Zimmerman rewrote the rules as RFC 1194 and RFC 1196 (1990) and finally **RFC 1288**
(December 1991), which is still the standard. A 1995 draft to revise it again expired without becoming an RFC.
Most companies switched finger off in the 1990s because it has no passwords or encryption. Today hobby and retro
communities keep it alive. **Help > About the Finger Protocol** in Finger Scout tells more.

© 2026 Dialsoft LLC, Marc Frega, Wharton NJ. Built with Claude by Anthropic.
