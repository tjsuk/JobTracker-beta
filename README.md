# JobTracker v1.0 beta 2.1.1

**Keep track of your whole job search in one place, on your own computer.**

JobTracker records every application, the companies, your CVs, emails and follow-ups. It estimates
your chance of an offer, checks how well your CV matches each job, makes ATS-friendly CVs, and can
use an AI assistant if you choose. It runs on your own computer, and your data stays in your own
database.

> **This is a beta.** It's nearly finished, but it isn't the full release yet. Please try it and
> [tell me](#feedback) what works, what doesn't and what's confusing.

**[⬇ Download JobTracker](https://github.com/tjsuk/JobTracker-beta/releases)** – choose the newest
release, then the file for your computer from its **Assets** list.

**[📖 Read the user guide](https://github.com/tjsuk/JobTracker-beta/wiki)** – step-by-step help with installing, importing jobs, CVs, the AI
assistant, accounts, backups and troubleshooting.

---

## Contents

- [What it does](#what-it-does)
- [Which download?](#which-download)
- [Starting JobTracker](#starting-jobtracker)
- [Your data](#your-data)
- [Updating and removing](#updating-and-removing)
- [Good to know](#good-to-know)
- [User guide (wiki)](#user-guide-wiki)
- [Feedback](#feedback)
- [Licence](#licence)
- [Author](#author)

## What it does

- **Applications:** track each job from **Saved** to **Accepted** (or **Rejected**), with a progress
  bar, notes, documents, cover letters, emails and follow-up reminders you can add to your calendar.
  Marking one as rejected removes its follow-up and lets you record feedback.
- **Interviews:** record each interview, prepare with common questions (or AI-written ones for that
  job), and add it to your calendar.
- **Offers:** record each offer's salary, holiday, benefits and reply-by date, and compare them side
  by side.
- **Reports:** your response rate, how far applications get, which job sites work best, a weekly
  goal, and CSV downloads for Excel.
- **Calendar feed and email inbox (optional):** a private link that keeps your calendar app up to
  date, and employers' replies logged on the right application automatically.
- **Import jobs** from a link, or with the **Send to JobTracker** bookmark straight from LinkedIn,
  Indeed and other job sites.
- **Chance of an offer:** an estimate for each application, with the reasons behind it.
- **CVs:** import your CV (Word, PDF or text), check it against applicant tracking systems (ATS),
  export an ATS-friendly Word version, and see how well it matches each job.
- **Find jobs:** search the main job sites in one go, with ranked results if you add a free Adzuna
  or Reed key.
- **AI assistant (optional):** Claude, ChatGPT, Copilot (GitHub Models), or **Local AI** that runs
  privately on your own computer. Everything else works without it.
- **Several users:** everyone signs in and sees only their own job search. There's optional
  two-step sign-in, an activity log of sign-ins and sign-outs, and an error log for the
  administrator.
- **Your choice of database:** a simple SQLite file (the default), or SQL Server, PostgreSQL or
  MySQL. You can move your data between them, and back it all up as one file that you can import
  again, adding to what's already there without duplicating anything.
- **Easy to read:** light and dark mode, plus dyslexia-friendly and low-vision display options.

## Which download?

Open the **[Releases](https://github.com/tjsuk/JobTracker-beta/releases)** page, then open
**Assets** under the newest release:

| Your computer | Download | What you need |
|---|---|---|
| **Windows** 10 or 11 (64-bit) | `JobTracker-1.0.0-beta.2.1.1-win-x64.zip` | Nothing else |
| **Mac with Apple silicon** (M1 or later) | `JobTracker-1.0.0-beta.2.1.1-osx-arm64.tar.gz` | macOS 12 or later |
| **Mac with Intel** | `JobTracker-1.0.0-beta.2.1.1-osx-x64.tar.gz` | macOS 12 or later |
| **Linux** (64-bit, e.g. Ubuntu 22.04 or later) | `JobTracker-1.0.0-beta.2.1.1-linux-x64.tar.gz` | Nothing else |

Not sure which Mac you have? Apple menu → **About This Mac**. "Chip: Apple M…" means Apple silicon;
"Processor: Intel" means Intel.

`SHA256SUMS.txt` lists a checksum for each download, if you'd like to check that yours arrived
intact. Ignore the **Source code** links that GitHub adds to every release: they only contain this
page and the licence, not JobTracker.

## Starting JobTracker

The downloads include everything JobTracker needs, so there's nothing to install. JobTracker opens
in your web browser at [http://localhost:5080](http://localhost:5080) (or the next free port, if another program is using
5080). The address in use is shown under **Settings → About** and at the bottom of every page, and
an administrator can choose another port there
([Choosing the port](https://github.com/tjsuk/JobTracker-beta/wiki/Installing-and-Starting#choosing-the-port)).

The first time, it asks two things:

1. **Where to keep your data.** If you're not sure, choose the **SQLite** file. It needs no database
   server and is right for most people.
2. **The administrator's account:** your name, email address and a password of at least 12
   characters. Three or four random words work well.

### Windows

1. Right-click the downloaded `.zip` → **Extract All…**, and choose a folder you'll keep, for
   example `Documents\JobTracker`.
2. Open that folder, then the `JobTracker-1.0.0-beta.2.1.1-win-x64` folder inside it, and double-click
   **Start JobTracker**.
3. Windows may say **"Windows protected your PC"**, because this beta isn't signed yet. Click
   **More info** → **Run anyway**. It only asks once.
4. A small JobTracker window opens (minimised) and your browser opens JobTracker. **Closing that
   window stops JobTracker.**

### macOS

1. Double-click the downloaded `.tar.gz`. It unpacks into a folder. Move the folder somewhere you'll
   keep it, for example your Documents folder.
2. macOS blocks programs from developers it doesn't know, and this beta isn't signed yet. To allow
   it, open **Terminal** and type `xattr -dr com.apple.quarantine ` (with a space at the end). Then
   drag the JobTracker folder onto the Terminal window to fill in its location, and press Return.
   It looks like this:

   ```bash
   xattr -dr com.apple.quarantine ~/Documents/JobTracker-1.0.0-beta.2.1.1-osx-arm64
   ```

   Or: double-click **Start JobTracker.command**, click **Done** at the warning, then go to
   **System Settings → Privacy & Security** and click **Open Anyway**. You may need to do this for
   JobTracker itself too.
3. Double-click **Start JobTracker.command**. A Terminal window opens, then your browser.
   **Closing that Terminal window (or pressing Ctrl+C in it) stops JobTracker.**

### Linux

It unpacks into a folder called `JobTracker-1.0.0-beta.2.1.1-linux-x64`. From the folder you downloaded
it to (usually `~/Downloads`):

```bash
tar -xzf JobTracker-1.0.0-beta.2.1.1-linux-x64.tar.gz -C ~
~/JobTracker-1.0.0-beta.2.1.1-linux-x64/start-jobtracker.sh
```

Press Ctrl+C in the terminal to stop it.

## Your data

- Your applications, CVs and documents are kept in the database you choose at the first start. With
  the suggested SQLite file, they're in `%APPDATA%\JobTracker` (Windows) or `~/.config/JobTracker`
  (macOS, Linux), **not** in the JobTracker program folder. So you can delete the program folder, or
  replace it with a newer beta, and your data stays.
- User accounts are kept in a separate file beside it (`jobtracker-accounts.db`), never with your
  job data.
- **It's a beta, so back up now and then.** Stop JobTracker and copy the data folder above somewhere
  safe, or use **Settings → Database → Delete this database… → Download a backup copy first**
  (nothing is deleted unless you then type `DATABASE`). Keep your own copies of your CV files too.
- **Nothing is sent to me.** JobTracker only contacts a job site when you import from it, and an
  online AI only if you set one up.

## Updating and removing

- **Back up:** **Settings → Database → ⬇ Download a backup** saves all your job data as one file;
  **Import a backup** brings it back.
- **New beta:** stop JobTracker, delete (or keep) the old program folder, unpack the new download
  and start it. Your data is picked up automatically.
- **Remove:** stop JobTracker and delete its program folder. To remove your data as well, delete the
  data folder above. If you installed Local AI (Ollama) from Settings, remove it there first
  (**Settings → AI assistant → Local AI (Ollama) → Remove…**).
- **Move to SQL Server, PostgreSQL or MySQL:** set up the server, then use **Settings → Database →
  Move my data to another database…**. Everything is copied and checked, and your SQLite file is
  left as it was, as a backup.

## Good to know

- **Unsigned beta.** Windows and macOS warn about it once (see above). Signed downloads are planned
  for the full release.
- **Several users.** The administrator adds people under **Users** (the menu with your name, top
  right) and gives them a one-time link to set their password. People can't sign themselves up.
  Turn on **two-step sign-in** under **My account**.
- **Forgotten password?** The administrator can make anyone a new one-time link from **Users**. If
  email is set up (**Settings → Email**, e.g. SendGrid or Gmail), there's also a **Forgotten your
  password?** link on the sign-in page.
- **Your sign-ins.** **Your sign-ins** in the menu with your name shows when you signed in and out.
  Sign out any browser you don't recognise, then change your password.
- **Something went wrong?** JobTracker shows a reference such as `E-7K2Q9XDM`. Please include it in
  your bug report.
- **AI is optional.** Claude and ChatGPT need your own account and API key (pay per use). Copilot
  (GitHub Models) has a free allowance. Local AI (Ollama) is free and private, but needs at least
  8 GB of free memory, is much less capable, and is slow without a supported graphics card.
- **LinkedIn** often shows only part of a job to programs. Use the **Send to JobTracker** bookmark
  (on the Import page) to import the job you're looking at. It works on **Indeed** too.
- **Other computers.** JobTracker only answers on the computer it runs on. If you open it up to your
  network, it insists on HTTPS so passwords aren't sent unencrypted.
- **More help:** see the [user guide](https://github.com/tjsuk/JobTracker-beta/wiki), especially
  [Troubleshooting](https://github.com/tjsuk/JobTracker-beta/wiki/Troubleshooting) and the [FAQ](https://github.com/tjsuk/JobTracker-beta/wiki/FAQ).
- The ready-to-run downloads don't add Start-menu or Dock shortcuts, and don't start automatically.

## User guide (wiki)

The **[JobTracker wiki](https://github.com/tjsuk/JobTracker-beta/wiki)** explains everything in more detail:

| Getting started | Using JobTracker | Accounts, data and help |
|---|---|---|
| [Installing and starting](https://github.com/tjsuk/JobTracker-beta/wiki/Installing-and-Starting) | [Applications and follow-ups](https://github.com/tjsuk/JobTracker-beta/wiki/Applications-and-Follow-ups) | [Users and security](https://github.com/tjsuk/JobTracker-beta/wiki/Users-and-Security) |
| [First start](https://github.com/tjsuk/JobTracker-beta/wiki/First-Start) | [Interviews, offers and reports](https://github.com/tjsuk/JobTracker-beta/wiki/Interviews-Offers-and-Reports) | [Email setup](https://github.com/tjsuk/JobTracker-beta/wiki/Email-Setup) |
| [Importing jobs](https://github.com/tjsuk/JobTracker-beta/wiki/Importing-Jobs) | [Calendar feed and email inbox](https://github.com/tjsuk/JobTracker-beta/wiki/Calendar-and-Email) | [Your data and backups](https://github.com/tjsuk/JobTracker-beta/wiki/Your-Data-and-Backups) |
| | [CVs and ATS checks](https://github.com/tjsuk/JobTracker-beta/wiki/CVs-and-ATS-Checks) | [Troubleshooting](https://github.com/tjsuk/JobTracker-beta/wiki/Troubleshooting) |
| | [Finding jobs](https://github.com/tjsuk/JobTracker-beta/wiki/Finding-Jobs) | [FAQ](https://github.com/tjsuk/JobTracker-beta/wiki/FAQ) |
| | [AI assistant](https://github.com/tjsuk/JobTracker-beta/wiki/AI-Assistant) | |
| | [Display and accessibility](https://github.com/tjsuk/JobTracker-beta/wiki/Display-and-Accessibility) | |

If something isn't working, check **[Troubleshooting](https://github.com/tjsuk/JobTracker-beta/wiki/Troubleshooting)** first.

## Feedback

Please report problems and ideas, including small ones:

- **On GitHub:** open an **[Issue](https://github.com/tjsuk/JobTracker-beta/issues/new/choose)** and
  choose **Bug report** (you need a free GitHub account), or
- **On LinkedIn:** message me at [linkedin.com/in/trevorsmithuk](https://www.linkedin.com/in/trevorsmithuk).

It helps to say what you did, what you expected and what happened, your computer (Windows, macOS
or Linux), and the version (**Settings → About**). If you saw an error reference, include it.

**Please don't post your CV, email address or other personal details.** Issues here are public. A
screenshot with your own details blanked out is fine.

## Licence

This beta is shared under the [beta test licence](LICENSE). It's free to use for your own job search
and for testing, it's provided as is, and it's not to be passed on: please share a link to this
page instead of the files.

## Author

**Trevor Smith**: [GitHub](https://github.com/tjsuk) · [LinkedIn](https://www.linkedin.com/in/trevorsmithuk)

© 2026 Trevor Smith. All rights reserved.
