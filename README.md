# Privacy policy

[Read the Soarcial privacy policy for Firefox](https://lucas-fonzo.github.io/soarcial-privacy/firefox.html)

[Read the Soarcial privacy policy for Microsoft Edge](https://lucas-fonzo.github.io/soarcial-privacy/edge.html)

**Soarcial** · Last updated 17 December 2026 · Version 0.2.2

## How Soarcial uses your data

Soarcial uses your LinkedIn activity to estimate your professional progress, suggest quests and display trends and streaks. The extension processes this information locally in Chrome. It requires no Soarcial account, sends no activity data to external servers and includes no advertising, analytics or telemetry. Soarcial does not sell or share your data or use it for credit or lending decisions.

## What the extension reads

On `https://www.linkedin.com/*`, Soarcial reads page content, URLs and interactions to identify the page you are viewing and measure your activity.

- **Profile and network.** Soarcial may read your displayed name to distinguish it from your headline. It checks your profile URL, visible profile sections and network totals to calculate profile and network metrics.
- **Navigation and searches.** To avoid counting repeated visits and searches, Soarcial temporarily keeps visited profile identifiers and the most recent people search parameters in the tab’s memory. Reloading or closing the tab clears this information.
- **Interactions.** Soarcial detects actions such as posting, commenting, reacting, sending an invitation or sending a message. It can read comment text to count words. It detects clicks, typing, touch gestures and scrolling in a visible, focused LinkedIn tab to count active minutes.

## What Soarcial saves in Chrome

Soarcial uses `chrome.storage.local` in your browser profile to save:

- Individual activity events with a timestamp, action type, numeric value and optional numeric flags, such as whether an invitation included a note.
- Daily counts of posts, comments, reactions, searches, profile visits, messages, invitations and active minutes, plus measurements such as comment word counts and the number of search filters.
- Timestamped profile and network measurements, including photo and banner presence, headline and About section lengths, skills, recommendations, followers, profile views, connections and pending invitations.
- Daily score estimates, any available LinkedIn Social Selling Index readings and percentiles, and manual quest confirmations with timestamps.
- Installation time, settings, data format version and diagnostic information about when page readers succeeded or failed.

Soarcial does not save names, profile URLs, visited profile identifiers, photos, job titles, company names, search terms, post text, comment text, message contents, individual keys pressed or pointer coordinates in its activity history.

## Retention and your controls

- **21 calendar days** for individual activity events, including today.
- **400 calendar days** for daily summaries, profile and network snapshots, estimates and dated quest confirmations, including today.
- One-time quest confirmations, preferences, installation metadata and reader diagnostics remain until cleared, reset or replaced.

Cleanup runs periodically while Chrome is running. It may be delayed while the browser is closed.

In **Settings**, you can export a JSON backup, restore a backup or select **Erase everything** to clear local history. Restoring a backup replaces your current history and settings after confirmation. Uninstalling the extension removes its local storage. Exported files remain wherever you saved them until you delete them. If the extension stays active after you clear its data, it can record new activity.

## Chrome permissions

| Permission | Why Soarcial needs it |
| --- | --- |
| `storage` | Save events, summaries, settings and progress in this browser. |
| `alarms` | Update daily totals, recalculate estimates and remove expired records. |
| `sidePanel` | Display the dashboard beside LinkedIn. |
| `https://www.linkedin.com/*` | Read LinkedIn pages and detect interactions for activity tracking. |

Soarcial does not request access to Chrome’s browsing history or to pages outside www.linkedin.com.

## Contact

For privacy questions, [open a GitHub issue](https://github.com/Lucas-Fonzo/soarcial-privacy/issues). Issues are public. Please keep personal information and backup files private.

Soarcial is independent of LinkedIn Corporation. LinkedIn and Social Selling Index are trademarks of LinkedIn Corporation.
