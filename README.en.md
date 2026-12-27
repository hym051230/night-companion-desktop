# Night Companion for Windows

[简体中文](README.md)　·　[Download for Windows x64](https://github.com/hym051230/night-companion-desktop/releases/latest/download/NightCompanion-win-x64.exe)　·　[Release notes](https://github.com/hym051230/night-companion-desktop/releases)　·　[Sample character](sample/character.json)

Night Companion lives on your desktop. It can tell you when and where your next class meets, remind you to stretch, and step aside when a game comes into focus. The public edition starts with a moon icon. Each of its four character slots accepts your own artwork and dialogue.

![Example class reminder, appearance options and calendar entry point](docs/preview.png)

## First launch

1. Save **NightCompanion-win-x64.exe** in a folder you plan to keep and double-click it. The download includes the .NET desktop runtime. It targets 64-bit Windows 10 version 2004 (build 19041) or newer. The interface is in Simplified Chinese.
2. The upper dashboard and speech bubble stay visible by default. Drag an empty area to reposition it. Right-click to open settings. The heart opens character selection. The crossed-out eye hides the companion.
3. Press **Ctrl + Alt + H** to hide or restore it. If another program uses that shortcut, click the moon in the system tray or start the app again. The **桌面** tab controls position lock, always-on-top, click-through and game visibility.

**Independent visibility** — Under **提醒**, toggle **自动收起状态栏** for the dashboard and **自动收起对话框** for the speech bubble. Hover near the portrait to reveal a hidden dashboard. Speech can fade after 4, 8 or 15 seconds. **外观 → 状态栏放在上方** controls the position separately.

## v1.2 · Worldline observation log

Right-click the tray moon and choose **世界线观测日志**, or open **偏好设置 → 时长 → 世界线观测日志**. In **观测报告**, select a day, week (Monday–Sunday) or calendar month. Click the date to browse earlier reports. The active character adds a note in their own voice. The grade reflects the variety of recorded activities.

![Sample worldline report](docs/observation.png)

Choose **导出报告 PNG** to save a 1080 × 728 card. It includes dates, totals and the character's comment. It leaves out personal names, song and game titles, project names, calendars and letters. Check that you're comfortable sharing the figures before posting.

- **Day boundary** — Under **统计设置**, select an hour from 00:00 to 06:00. For example, with a 04:00 start, activity at 02:00 counts toward the previous day. Changes apply to future observations. The **时长** tab still uses calendar days.
- **Activity** — Desktop time excludes foreground games and pauses after five idle minutes. Coding counts the portion of active desktop time spent in a recognized code editor. Late nights count distinct local dates with desktop or game activity between 00:00 and 04:00.
- **Integrations** — The app counts Spotify track changes during playback, local Git commits and new Clip Archive exports while the app and the relevant integration are active. Upgrades carry over existing desktop and game totals. Missing historical details are never estimated.
- **Storage** — The log keeps daily summaries locally for 400 days. Older activity contributes to lifetime totals. Turn off **记录时长** under **偏好设置 → 时长** to pause activity tracking while keeping your history.

Check **成就** for achievements and **收件箱** for surprise letters that preserve your figures at delivery. Days together count distinct calendar dates across all characters, even when activity tracking is paused. Switching characters on the same day adds no extra days.

## Set up a term

Right-click the companion and choose **提醒 → 课程提醒** (Reminders → Classes). Choose one source. You can review the result before replacing a schedule.

| Source | How to connect |
| --- | --- |
| Google Calendar | In [Calendar settings](https://calendar.google.com/calendar/r/settings), select your calendar and open **Integrate calendar**. Copy **Secret address in iCal format** and paste it into the app's masked field. A dedicated class calendar is a good choice. [Google's instructions](https://support.google.com/calendar/answer/37648?hl=en) |
| Local calendar | Choose **导入 .ics 文件**. Use a UTF-8 iCalendar file up to 8 MB. All timed events in the file count as classes. Import again after editing the original file. |

- **Dates** — Set the first and last day under **生效日期**. Both dates are inclusive in the computer's local time zone. Leave either blank for an open end. Change the dates later with **应用日期**.
- **Filter** — For Google, the title or description must contain the keyword. Add the default marker `[NightCompanion:Course]` to each course series, or change **课程关键词** to a label you already use. Set the last day of each series and cancel individual meetings on holidays in Google Calendar.
- **Preview** — Check the number of matches, the next meeting and the final meeting. Confirm to apply. The app looks ahead 400 days and ignores all-day entries. Choose a lead time of 5, 10, 15, 30 or 60 minutes. Pop-ups wait while a game is in the foreground or the companion is hidden. Past classes are skipped.
- **Changes** — When enabled, Google sync runs on startup and about every 30 minutes. Use **立即同步** to refresh manually. Offline, the app keeps the last successful schedule. Pause notifications with **启用** or disconnect using **移除课表**. These actions leave the source calendar and files intact.

## Create a character

Open **外观 → 角色素材与配置** (Appearance → Character manager). Select a slot and import a transparent PNG, a JSON profile or both. Preview the character, try a few lines and select **应用并切换** to save. The slot keeps its affection score, journal and reminder preferences. Use **恢复默认** to clear its customizations.

The [character guide](sample/README.md#english) covers the format and size limits. Choose images you have permission to use. Each character can offer independent break reminders and Spotify reactions. Each day, the first visit and up to three interactions earn one affection point each.

## Other features and privacy

- **时长** shows desktop activity and foreground game time, with a seven-day chart and an option to stop tracking. The dashboard shows CPU, GPU and RAM usage.
- Right-click the tray moon and select **低功耗模式** to reduce background sampling. Power saving activates automatically on battery.
- **联动** controls Spotify now playing, Clip Archive export notifications and GitHub feedback. Git support reads local repository records and never pushes changes. Dialogue runs locally without an AI account or microphone.
- The app stores settings, artwork copies, activity totals and character journals in `%LOCALAPPDATA%\NightCompanionDesktop`. A secret iCal link grants read access to its calendar. Keep it private. The app retrieves the calendar over HTTPS and filters it locally. Windows user data protection covers the link and the cached class fields.
- A new installation has no connected calendars or bundled schedules. Networking consists of optional Google Calendar sync and GitHub update checks. To turn off automatic checks, uncheck **启动时检查更新** in the tray menu.

## Help and feedback

Starting with v1.1, right-click the tray moon and open **GitHub 项目与反馈**. Choose **项目主页** (project home), [报告问题 (report a bug)](https://github.com/hym051230/night-companion-desktop/issues/new?template=bug_report.yml) or [功能建议 (request a feature)](https://github.com/hym051230/night-companion-desktop/issues/new?template=feature_request.yml). Browse [Issues](https://github.com/hym051230/night-companion-desktop/issues) to join a discussion or track progress.

Posts are public. Omit secret calendar links, real schedules and personal details. Use feature requests for changes to the app. This repository accepts pull requests for the guides and sample configurations.

## Updates

**Upgrading from v1.1 to v1.2**. By default, the app checks GitHub for the latest stable release on startup. Choose **一键更新** to download and install it. To check manually, choose **更新** at the bottom of Settings. The app checks the file size, version and GitHub SHA-256 digest, replaces the executable in place, then restarts. Your settings, characters, calendar and shortcuts stay in place. If the new version fails to start, the app attempts to restore the previous executable.

Keep the EXE in a writable local folder. If Windows asks for confirmation, check the source and filename before proceeding.

**One-time upgrade from v1.0.0**. Choose **下载新版**, then **定位文件** in the old app. Exit it from the tray and open the downloaded file. Choose **选择旧版并更新** and select the original public v1.0.0 EXE you normally use. The wizard verifies and replaces that file. You do not need to delete it first.

This repository hosts public downloads and documentation. Get the executable from [Releases](https://github.com/hym051230/night-companion-desktop/releases). GitHub's auto-generated source archives contain the documentation and examples in this repository. See [third-party notices](THIRD-PARTY-NOTICES.txt).
