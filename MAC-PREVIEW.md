# ConqrCraft macOS preview: install and check

A test build for testers. It is not signed by Apple yet, so macOS asks you to confirm the first
time. It runs on Apple silicon and Intel Macs, macOS 11 or later.

## 1. Download and check

From the newest **pre-release** on the [releases page](https://github.com/Hibaoui-Yahya/ConqrCraft-Releases/releases),
download `conqrcraft-…-macos-universal.dmg` and `SHA256SUMS-macos.txt` into the same folder, then in
Terminal, in that folder:

```
shasum -a 256 -c SHA256SUMS-macos.txt --ignore-missing
```

It must say `OK` for the DMG. If it doesn't, don't open it: tell us.

## 2. Install

1. Open the DMG and drag **ConqrCraft** to **Applications**.
2. Open ConqrCraft **from the Finder** (Applications), not from Terminal: that is how it will be used.
3. macOS says it can't check the developer. Open **System Settings ▸ Privacy & Security**, scroll
   down, and choose **Open Anyway** next to ConqrCraft. (Or, in Terminal:
   `xattr -dr com.apple.quarantine /Applications/ConqrCraft.app`, then open it again.)

## 3. Check the Assistant's tools

1. Open **Preferences** (⌘,) ▸ **System**.
2. Take a screenshot of that tab. It shows your Mac, and for Claude Code and Codex: the version,
   how it was installed and whether it is signed in.
3. Press **Copy diagnostic report** and paste it into your message. It leaves out your home folder,
   user name, e-mail addresses and keys.

If Claude Code isn't ready, the tab says why and offers the fix: **Update**, **Install**, or the
official command to run in Terminal. Nothing runs until you press **Run**, and your Claude sign-in
and settings are kept. Claude Code 2.1.326 (the stable channel, and Homebrew's version) or newer
works.

## 4. Try it

Open a new design file, open the **Assistant** tab on the right, and ask: *"Add a blue rectangle
named Test"*. Say whether it worked.

## 5. Send back

- the screenshot of Preferences ▸ System and the diagnostic report;
- what happened in step 4;
- in Terminal: `claude --version` and `which -a claude` (several lines mean several copies);
- anything that looked wrong.
