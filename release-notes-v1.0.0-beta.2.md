## JobTracker v1.0 beta 2

The second public beta of **JobTracker**: keep track of your whole job search in one place, on your
own computer. Your data stays in your own database; nothing is sent to me.

### New in beta 2

- **Rejections:** marking an application as **Rejected** removes its follow-up, records the date,
  and reminds you to delete anything you added to your calendar for it (JobTracker can't change
  your calendar itself). A **Feedback** box lets you note why, and **Ask for feedback** opens a
  ready-made email to the employer. *Withdrawn* and *Ghosted* applications keep their follow-ups.
- **Which port, and choosing it:** **Settings → About** and the bottom of every page show the
  address and port JobTracker is using (for example port 5081 if 5080 was busy), and so do its
  window and, on Windows, the window title. An administrator can choose the port under **Settings
  → About → Port**, and `--port 5081` chooses one for a single start
  ([how](https://github.com/tjsuk/JobTracker-beta/wiki/Installing-and-Starting#choosing-the-port)).

**Updating from beta 1:** stop JobTracker, unpack the new download and start it. Your data is kept,
and your database gains the new fields automatically. Applications rejected before this update
keep their old follow-up date until you next change their status or edit them.

> This is a **beta**: nearly finished, but not the full release yet. Please back up your data now
> and then, and [tell me what you find](https://github.com/tjsuk/JobTracker-beta/issues/new/choose).

### Download

Choose the file for your computer from **Assets** below. You don't need to install anything else.

| Your computer | File |
|---|---|
| Windows 10 or 11 (64-bit) | `JobTracker-1.0.0-beta.2-win-x64.zip` |
| Mac with Apple silicon (M1 or later), macOS 12+ | `JobTracker-1.0.0-beta.2-osx-arm64.tar.gz` |
| Mac with Intel, macOS 12+ | `JobTracker-1.0.0-beta.2-osx-x64.tar.gz` |
| Linux (64-bit, e.g. Ubuntu 22.04+) | `JobTracker-1.0.0-beta.2-linux-x64.tar.gz` |

Ignore the **Source code** links that GitHub adds: they only contain the README and licence.
How to start JobTracker on each system is in the
**[README](https://github.com/tjsuk/JobTracker-beta#starting-jobtracker)**, and step-by-step help is
in the **[user guide](https://github.com/tjsuk/JobTracker-beta/wiki)**
([Installing and starting](https://github.com/tjsuk/JobTracker-beta/wiki/Installing-and-Starting),
[Troubleshooting](https://github.com/tjsuk/JobTracker-beta/wiki/Troubleshooting)).

### Everything in this beta

- **Applications** from Saved to Accepted, with a progress bar, notes, documents, cover letters,
  emails and follow-up reminders for your calendar. Rejected applications are shown in red.
- **Import jobs** from a link, or with the **Send to JobTracker** bookmark from LinkedIn, Indeed and
  other job sites.
- **Chance of an offer** for each application, with its reasons.
- **CVs:** import from Word, PDF or text, an ATS check, ATS-friendly Word export, and a match score
  for each job, with tailoring.
- **Find jobs** across the main job sites (ranked results with a free Adzuna or Reed key).
- **Optional AI assistant:** Claude, ChatGPT, Copilot (GitHub Models), or private Local AI (Ollama)
  on your own computer.
- **Sign-in and several users:** private data for each person, strong passwords, optional two-step
  sign-in, an administrator's Users page, and a security log.
- **Activity and error logs:** sign-in and sign-out times (**Your sign-ins**, and the
  administrator's **Activity log**); errors show a reference to quote, and are kept in an
  **Error log**.
- **Your choice of database:** a SQLite file (the default), SQL Server, PostgreSQL or MySQL, with
  **Move my data** between them. User accounts are kept in a separate database from your job data.
- **Optional email** (SendGrid, Gmail, Microsoft 365 and others) for invitations, password resets
  and alerts.
- **Easy to read:** light and dark mode, dyslexia-friendly and low-vision display options.

### Known limitations

- **Not signed yet.** Windows ("Windows protected your PC") and macOS warn about it once. The README
  shows how to allow it. Signed downloads are planned for the full release.
- **LinkedIn** often shows only part of a job when it's imported from a link. Use the
  **Send to JobTracker** bookmark on the job page instead.
- **Local AI (Ollama)** needs at least 8 GB of free memory, is less capable than the online AIs, and
  is slow without a supported graphics card.
- No Start-menu or Dock shortcuts, and JobTracker doesn't start automatically.

### Check your download (optional)

`SHA256SUMS.txt` holds a fingerprint (SHA-256 checksum) for each file. If your copy's fingerprint
matches, it arrived complete and unchanged. If not, it was damaged or cut short: download it again.

1. Download **`SHA256SUMS.txt`** from **Assets** below, into the same folder as your JobTracker
   download (usually **Downloads**).
2. Follow the steps for your computer. Each one ends with **OK** or **FAILED**.

**Windows**

1. Open the **Start** menu, type **PowerShell** and open **Windows PowerShell**.
2. Paste these two lines and press Enter:

   ```powershell
   cd ~\Downloads
   if ((Get-FileHash JobTracker-1.0.0-beta.2-win-x64.zip).Hash -eq ((Select-String -Path SHA256SUMS.txt -Pattern win-x64).Line -split ' ')[0]) { 'OK: the download is intact' } else { 'FAILED: download it again' }
   ```

**macOS**

1. Open **Terminal** (Applications → Utilities → Terminal).
2. Paste this and press Return. For an Intel Mac, change `osx-arm64` to `osx-x64` in both places.

   ```bash
   cd ~/Downloads && grep osx-arm64 SHA256SUMS.txt | shasum -a 256 -c
   ```

   You should see `JobTracker-1.0.0-beta.2-osx-arm64.tar.gz: OK`.

**Linux**

In a terminal:

```bash
cd ~/Downloads && grep linux-x64 SHA256SUMS.txt | sha256sum -c
```

You should see `JobTracker-1.0.0-beta.2-linux-x64.tar.gz: OK`.

**Checking by eye instead:** show your file's fingerprint with `Get-FileHash` (Windows
PowerShell), `shasum -a 256` (macOS) or `sha256sum` (Linux), followed by a space and the file name.
Compare it with the line for that file in `SHA256SUMS.txt`. Upper or lower case doesn't matter.
Ignore the line for the source zip, which isn't published here.

If the check says **FAILED**, delete the download and get it again. If it still fails, please
[open an issue](https://github.com/tjsuk/JobTracker-beta/issues/new/choose).

The check shows that your file matches the list on this page. It doesn't prove who made the file;
that will come with signed downloads in the full release.

### Feedback

Open an **[Issue → Bug report](https://github.com/tjsuk/JobTracker-beta/issues/new/choose)**, or
message me on [LinkedIn](https://www.linkedin.com/in/trevorsmithuk). Include what you did, what you
expected, your computer, the version (**Settings → About**) and any error reference
(e.g. `E-7K2Q9XDM`). Issues are public, so please don't post your CV or personal details.

Shared under the [beta test licence](https://github.com/tjsuk/JobTracker-beta/blob/HEAD/LICENSE):
free for your own job search and testing, provided as is. Please share a link to this page rather
than the files.
