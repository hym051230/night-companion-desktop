# Night Companion for Windows · v1.5.0

[简体中文](README.md) · [Download for Windows x64](https://github.com/hym051230/night-companion-desktop/releases/latest/download/NightCompanion-win-x64.exe) · [Release notes](https://github.com/hym051230/night-companion-desktop/releases) · [Sample character](sample/character.json)

Night Companion lives on your desktop. It can tell you when and where your next class meets, remind you to stretch and step aside when you start a game. The app starts with Kurisu. Click the heart to switch between Kurisu, Nazuna, Ichigo and Vesna. All four portraits work offline, and each character has its own dialogue, bond and preferences.

**Switch to English** by right-clicking the companion and choosing **EN** at the top of Settings. Confirm the restart. You can switch back with **中文**, or use **Language / 语言** in the tray menu.

![A sample class reminder beside the Look and Alerts tabs in English](docs/preview-en.png)

## First launch

1. Save **NightCompanion-win-x64.exe** in a writable local folder you plan to keep. Double-click the file to start. The app includes the .NET desktop runtime and runs on 64-bit Windows 10 version 2004 (build 19041) or later.
2. Drag an empty area to move the companion. Click the heart to choose a character or the crossed-out eye to hide the companion. Right-click to open **Settings**.
3. Press **Ctrl + Alt + H** to hide or restore the companion. If another app uses the shortcut, click the moon in the system tray or launch Night Companion again. Under **Desk**, you can lock the position, keep the window on top, let clicks pass through or hide the companion while gaming.

New installations use Simplified Chinese on Chinese-language Windows and English elsewhere. Existing installations keep Chinese until you switch. The app remembers your choice. The interface, built-in dialogue, reminders, reports and new letters follow that choice. Your own character text, calendar entries and letters already in your Inbox keep their original wording.

The status bar and speech bubble stay visible by default. Under **Alerts**, set **Auto-hide status bar** and **Auto-hide speech bubble** independently. Hover near the portrait to reveal the bar. Speech bubbles can fade after 4, 8 or 15 seconds. Use **Look → Show status bar above character** to move the bar.

## Mood & dates in v1.5

**Click the face in the speech bubble** to ask how your companion feels. Hover to see why. A running focus timer takes priority, followed by a game in the foreground, music playback, late hours (11 pm to 5 am) and taps that earned bond points today. Otherwise, your companion feels calm.

Right-click the tray moon and choose **Mood & dates**, or click the heart and open **Bonds → Mood & dates**. Select **One more** for another reply, or check your next milestone and anniversary countdown.

![A companion’s current mood and upcoming dates](docs/mood-en.png)

- **Birthdays and anniversaries.** Under **My birthday**, you can enter a month and day for all four characters. Each companion remembers the day you first met. Anniversaries and birthdays on February 29 move to February 28 in non-leap years. Your companion waits for a quiet moment that day to greet you. Turn off **Check-ins** for that character to silence automatic greetings.
- **Privacy.** Windows encrypts your birthday setting and greeting history locally for your account. ZIP backups and character packs exclude both. When you remove your birthday, the app keeps past greeting records to prevent repeats.
- **Character packs.** Under **Look → Character packs**, preview **Daily**, **Moods** and **Dates**. Existing profiles still work. The [sample JSON](sample/character.json) adds optional `moods`, `birthdayWish` and `anniversaryWish` fields. **Export profile** saves just the custom JSON in the preview.

## Reading Steiner and D-Mail in v1.4

Right-click the tray moon and choose **Worldline archive · D-Mail**, or select **History ↗** at the top of the **Worldline Log**.

**Reading Steiner.** Click the clock on the status bar three times in two seconds to record a shift. The archive keeps your last 500 shifts plus earlier milestone readings. Filter the timeline by **Shifts**, **Milestones** or **Letters** to revisit first meetings, achievements and focus milestones. Click an orange reading to replay it on the tubes, then select **Show latest reading** to return. Replays leave your shift count unchanged.

Looking for a hidden milestone? Come back another day and watch for a familiar number.

![Sample timeline and worldline replay](docs/worldlines-en.png)

**Write to your future self.** Choose **D-Mail → Write**, type your message, pick a delivery condition and select **Seal letter**. The mailbox holds 100 letters, each limited to 2,000 characters.

- **Date & time** lets you pick a local date and time. For a shortcut, choose **In 100 days** or **New Year** (midnight on January 1). If the app is closed when a letter is due, it arrives at the next launch.
- **Goal** accepts 1–9,999 focus minutes, focus sessions or Git commits. Try **Sessions** with a goal of 5 to open your letter after five more saved sessions. Only sessions completed and local commits observed after sealing count. For Git goals, keep **Track time** and the **GitHub** integration on.
- **Sealed** shows progress and lets you cancel delivery. The tray menu shows the unread count. Your companion announces arrivals without revealing the contents. Click **Open** to read a letter. Canceling or deleting a letter is permanent.

![D-Mail example](docs/dmail-en.png)

**Letters to yourself stay on this PC.** Windows encrypts the mailbox (`dmail.dat`) for your current account. D-Mail works offline. Clearing or restoring records leaves your mailbox intact. Delete individual letters in D-Mail.

## Study With Me in v1.3

Right-click the tray moon and choose **Study With Me**, or go to **Settings → Time**. Pick 15, 25 or 50 minutes, enter 1–180 minutes, or use the stopwatch. Add up to five tasks for today. Choose **Focus** beside a task to use it as your goal, then check it off when you finish.

![A running focus timer with sample tasks](docs/focus-en.png)

- The **timer** keeps running when you close the window. Click the timer in the status bar to reopen it. Extend a countdown in five-minute steps up to 240 minutes. **Finish & save** keeps the time you spent. **Discard** removes this session.
- The **timer pauses** when you lock your PC, put it to sleep or hide the whole companion. You can turn off automatic pauses during games. Resume manually after a restart or a manual pause. While you focus, casual comments and automatic updates wait. Class and bedtime reminders stay available.
- Finish at least ten minutes of focus to earn **one bond point** with your current companion, up to two points per day across all four. The Worldline Log shows time, sessions and task counts separately from desktop activity. Focus uses local calendar days and splits time at midnight. Exported report cards omit tasks and goals.

## Backups and recovery

Open **About and data** from the tray moon to repair your desktop shortcut, review updates or verify and restore the previous app when available. Rolling back turns off startup checks. Enable them again from the tray when ready.

Daily local backups are on by default. The app keeps seven daily copies and three safety copies made before restoring or clearing records. Restoring replaces current records and restarts the app. Deleting local backups requires separate confirmation.

**Keep unencrypted ZIPs private.** They include appearance and care settings, bonds, companion letters, worldline history, activity, focus and tasks, which can contain personal text. For D-Mail, history records only delivery times and counts. ZIPs exclude the mailbox, calendars, credentials, integration paths and character artwork. You cannot use a ZIP to move or recover your D-Mail letters. Restore only trusted archives from the same edition.

## Worldline Log

Right-click the tray moon and choose **Worldline Log**, or go to **Settings → Time → Worldline Log**. Under **Reports**, select **Day**, **Week** (Monday through Sunday) or **Month**. Click the date to browse past reports. Your current character adds a comment. The grade reflects the variety of activities recorded.

![A daily report with sample activity totals and a character comment](docs/observation-en.png)

Choose **Export PNG** to save a 1080 × 728 card. It includes dates, totals and the character’s comment. It leaves out personal names, song and game titles, project names, calendars and letters. Review the figures before sharing.

- Under **Tracking settings**, choose a day boundary from 00:00 to 06:00. With a 04:00 start, activity at 02:00 counts toward the previous day. Changes apply to future observations. The **Time** tab still uses calendar days.
- Desktop time excludes foreground games and pauses after five idle minutes. Coding time is the part of desktop time spent in a recognized editor. Late nights count distinct local dates with desktop or game activity between 00:00 and 04:00.
- The log counts Spotify track changes during playback, local Git commits and new Clip Archive exports while the app and the relevant integration are active. Upgrades carry over existing desktop and game totals. The app leaves gaps in older records unfilled.
- Daily summaries stay on this PC for 400 days. Older activity contributes to lifetime totals. Turn off **Settings → Time → Track time** to pause tracking and keep your history.

Open **Achievements** to see your progress. Check **Inbox** for letters that capture your statistics at the time of delivery. Each calendar date counts once toward days together, even if you switch characters or pause activity tracking.

## Set up class reminders

Open **Settings → Alerts → Class reminders**. Choose one source. You can preview the results before replacing your schedule.

| Source | How to connect |
| --- | --- |
| Google Calendar | In [Calendar settings](https://calendar.google.com/calendar/r/settings), select your calendar and open **Integrate calendar**. Copy **Secret address in iCal format** and paste it into the masked field. Consider using a dedicated class calendar. [Google’s instructions](https://support.google.com/calendar/answer/37648?hl=en) |
| Local calendar | Choose **Import .ics**. Use a UTF-8 iCalendar file up to 8 MB. All timed events in the file count as classes. Import the file again after editing it. |

1. Under **Date range**, set the first and last teaching dates. Both dates are inclusive in your computer’s local time zone. Leave either field blank for an open end. To change these dates later, choose **Apply dates**.
2. For Google Calendar, the event title or description must contain the **Keyword**. Add the default marker `[NightCompanion:Course]` to each class series, or change the keyword to a label you already use. Specify the end of each series and cancel holiday meetings in Google Calendar.
3. Review the match count, next meeting and final meeting before you confirm. Night Companion looks ahead 400 days and ignores all-day events. Under **Remind me**, choose 5, 10, 15, 30 or 60 minutes. Reminders wait while a game is in the foreground or the companion is hidden. Classes that have already started are skipped.
4. Google sync runs on startup and about every 30 minutes when enabled. Choose **Sync now** to refresh manually. Offline, the app keeps the last successful schedule. Turn off **Alerts** to pause reminders or choose **Remove schedule** to disconnect. The source calendar and files stay intact.

## Customize your companion

Open **Settings → Look → Character packs**. Select a slot, then use **Import PNG** for a transparent portrait, **Import JSON** for a profile, or both. Preview the character, try a few lines and choose **Apply and switch**. That slot keeps its bond, journal and reminder preferences. Your imported portraits and dialogue take priority and survive updates. To restore a character, choose **Reset to defaults**, check the preview and select **Apply and switch**.

The [character guide](sample/README.md#english) covers the format and size limits. Choose images you have permission to use. In **Bonds**, set check-ins, song reactions and break reminders for each character. Each day, the first visit and up to three interactions earn one bond point each.

## Activity and privacy

- **Time** shows desktop activity, foreground gaming time and a seven-day chart. The status bar shows CPU, GPU and RAM usage.
- Right-click the tray moon and select **Power saver** to reduce background sampling. Power saving activates automatically on battery.
- **Links** controls Spotify playback details, Clip Archive notifications and GitHub feedback. Git support reads local repository records and never pushes changes. Dialogue runs locally without an AI account or microphone.
- Settings, portraits, activity totals and journals stay in `%LOCALAPPDATA%\NightCompanionDesktop`. No calendar or timetable comes preconfigured.
- A secret iCal link grants read access to the calendar. Keep it private. The app downloads the calendar over HTTPS and filters it locally. Windows user data protection covers the link and cached class fields.
- Optional Google Calendar sync and GitHub update checks use the network. To check only when you choose, clear **Check for updates at startup** in the tray menu.

## Updates

**From v1.1 through v1.2.1**, choose **Check for updates** (检查更新) in the tray, then **Update** (一键更新). The app restarts in place and keeps your character selection and imported files.

**From v1.2.2**, the public edition checks for stable releases at startup by default. To automate installation, enable both **Check for updates at startup** and **Download and install updates automatically** in the tray. The app downloads the release, verifies its size, version and GitHub SHA-256 digest, replaces the executable and restarts. It waits while you play a game or use Settings. Close the progress window to cancel before installation. If startup fails, the app attempts to restore the previous file.

Manual checks still ask for confirmation. Windows may also ask you to confirm that you want to run the new version.

**To update manually**, download the [latest Windows x64 executable](https://github.com/hym051230/night-companion-desktop/releases/latest/download/NightCompanion-win-x64.exe). Exit the app from the tray. Replace the old public executable, keeping its original folder and filename so your shortcuts still work. Launch it as usual. Settings, characters and calendars live in a separate data folder.

**From v1.0.0**, choose **下载新版**, then **定位文件** in the old app. Exit it from the tray and open the downloaded file. Choose **选择旧版并更新** (Select old app and update) and select the original public v1.0.0 executable. The wizard verifies and replaces that file.

## Help and feedback

Right-click the tray moon and open **GitHub and feedback**. Choose **Project home**, [Report a bug](https://github.com/hym051230/night-companion-desktop/issues/new?template=bug_report.yml) or [Request a feature](https://github.com/hym051230/night-companion-desktop/issues/new?template=feature_request.yml). Browse [Issues](https://github.com/hym051230/night-companion-desktop/issues) to follow progress or join a discussion.

Posts are public. Leave out secret calendar links, real schedules and personal details. This repository accepts pull requests for the guides and sample configurations.

Get the executable from [Releases](https://github.com/hym051230/night-companion-desktop/releases). GitHub’s auto-generated source archives contain the documentation and examples in this repository. See [third-party notices](THIRD-PARTY-NOTICES.txt).

## Contributors

[hym051230](https://github.com/hym051230) designs and maintains Night Companion. [ChatGPT](https://chatgpt.com/) ([Codex](https://github.com/codex)) helped write the code, tests, and documentation in English and Chinese.
