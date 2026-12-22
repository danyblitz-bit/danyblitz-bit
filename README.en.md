![Odd Studios — Custom software. Even for the hardware you already own.](assets/odd-studios-en.png)

[Italiano](README.md) · [Tell me about your project](mailto:8odd.studios8@gmail.com)

## What would you like a program or device to do?

We believe that many things that seem impossible, too expensive or available only to large companies can be achieved by combining **custom software, artificial intelligence and purpose-built hardware**.

Sometimes the solution already exists, but it costs too much. Sometimes only part of it exists. Other times we have to invent it.

**We start with what you already have.** Show us how you work and what you want to achieve. We identify the biggest technical uncertainty and build a prototype to test it before you invest in the full project.

### Three ideas we could put to the test

**“I want to know when a machine stops, even when I’m off site.”**<br>
On a twenty-year-old machine, we could read an existing signal or add a sensor. The first test is whether we can tell an unexpected stop from a routine pause in the production cycle.

**“My cameras record everything. I just want to know if the gate stays open.”**<br>
We could test computer vision on footage from your existing cameras. You decide how long the gate can stay open before you get an alert. Together we check what happens after dark and when a vehicle blocks the view.

**“I want the lights to follow the music, even when the band improvises.”**<br>
We could analyse live audio and send cues to the lighting controller. In rehearsal, we would measure the delay and check how the lights respond when the band changes tempo.

### A real project · Changing platforms while keeping the equipment

Three Bluetooth sensors worked perfectly. I couldn’t use my phone at the time, and the manufacturer offered no Windows app. I needed the same features on my PC.

I reverse-engineered the communication protocol and built [an independent Windows app](https://github.com/danyblitz-bit/termometri-ble). Alongside live readings, alerts and charts, I recovered **61,081 readings** from the three devices’ memory. I compared the exported values with the data received and repeated the import to check for duplicates.

### Tell me what you would like to build

Start with “I wish I could…”. If you have tried something already, tell me where you got stuck.

**[8odd.studios8@gmail.com](mailto:8odd.studios8@gmail.com)** · Danilo, founder of Odd Studios · Available for remote projects

---

<details>
<summary><strong>Public projects</strong> · Five open-source tools</summary>

| Project | Use |
| --- | --- |
| [Photo MetaClean](https://github.com/danyblitz-bit/photo-metaclean) | Remove selected JPEG and PNG metadata without re-encoding images. |
| [PDF MetaClean](https://github.com/danyblitz-bit/pdf-metaclean) | Inspect document metadata and save a cleaned copy. |
| [SiteAuditor](https://github.com/danyblitz-bit/site-auditor) | Check a page’s response and internal links and export a report. |
| [Issue Gate](https://github.com/danyblitz-bit/issue-gate) | Create GitHub issue forms that ask for steps to reproduce a bug. |
| [DataScraper](https://github.com/danyblitz-bit/data-scraper) | Extract and export data from authorised web pages with a Windows app. |

</details>

<details>
<summary><strong>Technical infrastructure</strong> · Installation and updates</summary>

| Channel | Platform | Packages |
| --- | --- | --- |
| [Homebrew](https://github.com/danyblitz-bit/homebrew-tap) | macOS and Linux | Photo MetaClean, PDF MetaClean, SiteAuditor and Issue Gate |
| [Scoop](https://github.com/danyblitz-bit/scoop-bucket) | Windows x64 | Photo MetaClean, PDF MetaClean and SiteAuditor |
| [WinGet](https://github.com/microsoft/winget-pkgs/tree/master/manifests/d/danyblitz-bit) | Windows x64 | Photo MetaClean, PDF MetaClean and SiteAuditor |

On Windows, run `winget search --id danyblitz-bit --source winget` to see which versions are available in the Microsoft catalogue. We use [our working copy of the catalogue](https://github.com/danyblitz-bit/winget-pkgs) to submit updates. New packages appear in WinGet after Microsoft reviews them.

</details>
