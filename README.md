<div align="center">

<p align="center">
  <img src="https://github.com/quran-web3/quran-web3/blob/main/logo.png" alt="Quran Web3" width="320" />
</p>

<p align="center">
  <img src="https://github.com/quran-web3/quran-web3/blob/main/bismillah.png" alt="Bismillahirrahmanirrahim" width="520" />
</p>

### Personal, without a profile.<br />Private, without an account.

**Private • Personal • Built to Endure**

An independent Quran reading and learning project.<br />
Built through curiosity, one iteration at a time.

<p>
  <img alt="Project status: preparing v1.0" src="https://img.shields.io/badge/Status-Preparing%20v1.0-1f7a4a?style=flat-square" />
  <img alt="Since 2023" src="https://img.shields.io/badge/Since-2023-304057?style=flat-square" />
  <img alt="Independent project" src="https://img.shields.io/badge/Project-Independent-304057?style=flat-square" />
  <br />
  <img alt="12 interface languages" src="https://img.shields.io/badge/Languages-12-535fd7?style=flat-square" />
  <img alt="Vanilla JavaScript" src="https://img.shields.io/badge/Frontend-Vanilla%20JS-535fd7?style=flat-square" />
  <img alt="IPFS delivery planned" src="https://img.shields.io/badge/Delivery-IPFS%20planned-8c522d?style=flat-square" />
</p>

**[Official Website](https://quranweb3.org/)** · **[Blog](https://quranweb3.org/blog/)** · **[Development Journal](https://quranweb3.org/blog/category/development-journal/)** · **[LinkedIn](https://www.linkedin.com/in/quran-web3/)**

[The Project](#the-project) · [The Experience](#the-experience) · [Languages](#languages) · [Architecture](#how-it-is-built) · [The Journey](#the-journey)

</div>

---

## The Project

Quran Web3 started in 2023 as a personal experiment in web publishing and decentralized technology. Somewhere along the way, it became a Quran website I genuinely wanted to use myself.

Today, it brings together reading, recitation, translation, reflection, introductory learning, personal reading routines, and a little room for creativity — without making an account or a personal profile a prerequisite for the experience.

The aim is simple: to help people access, explore, and return to the Quran whenever they need it. Technology is there to support that purpose, not to become the center of it.

> **Release status:** The official multilingual website and blog launched on November 30, 2026. The Quran web application has reached its v1.0 feature and design freeze and is being prepared for its first official production release. Audio integration, validation, independent audit, production build checks, and IPFS verification remain ahead. The application features described below reflect the intended v1.0 scope and local development; earlier public demos may not include them.

<div align="center">

| **6,236** | **114** | **604** | **12** |
| :---: | :---: | :---: | :---: |
| Ayahs | Surahs | Mushaf pages | Interface languages |

</div>

## The Experience

### 📖 Read & understand

| Feature | What you can do |
| --- | --- |
| **Quran Reader** | Read by mushaf page or surah, navigate by page, surah, juz, or verse, and search for a reading location. |
| **Arabic display** | Choose standard Uthmani text, color-coded Tajweed, or word-by-word exploration. |
| **Translations & tafsir** | Choose a translation edition, explore available footnotes, and read Al-Mukhtasar tafsir. |
| **Recitation** | Listen to Quran recitations, choose a preferred reciter, and use verse repetition for focused practice. |
| **Reading preferences** | Adjust text sizes, choose Light, Dark, or Sepia, and hide translations when you prefer to read Arabic alone. |

### 🗓️ Make reading a habit

**Quran in a Year** — A personal reading journey divided into 365 portions. Your digital bookmark advances only when you mark the portion at your bookmark as completed. Browse or reread any portion without moving your bookmark. The calendar is a guide, not a restriction.

**Start Reading / Continue Reading** — Begin reading or return to your last saved reading location.

**Verse of the Day** — A small invitation to open the Quran, with a direct link to read the selected verse in context.

### 🌿 Find Your Solace

Explore selected Quranic verses through eight curated themes: Anxiety & Worry, Sadness & Grief, Patience & Hardship, Gratitude & Joy, Anger & Forgiveness, Hope & Trust, Peace & Tranquility, and Loneliness & Seeking Help. Read each selected verse in its surrounding passage for a fuller understanding of its context.

### 🎨 Verse Image Studio

Create images with Quranic verses for personal reflection, education, and sharing. Start with a curated verse in Find Your Solace or choose a verse directly from the Quran Reader’s mushaf-page mode.

- 40 built-in backgrounds: 20 Modern and 20 Classic, with an option to use your own.
- Adjustable Arabic text, translation, and verse reference; optional Quran Web3 watermark.
- Square, portrait, landscape, and custom image sizes, with PNG export and an option for a transparent background.

The editor works in the browser. Personal background images are processed on your device rather than uploaded to a Quran Web3 server. Choose suitable backgrounds and use the Quranic text and its reference respectfully.

### 🔤 Learn to Read Arabic

An original beginner-oriented module with six levels and 36 lessons, starting with letters and vowel marks and gradually introducing words and sentences. Practice at your own pace, with locally saved lesson progress.

Audio examples are being prepared using synthesized speech and are subject to manual review for clarity and pronunciation before integration into the first release. This module focuses on basic reading of vocalized Arabic script and selected mushaf signs, not a complete Quran recitation or Tajweed course. Qualified teachers remain essential for learning accurate recitation.

### 🔖 Make it yours

**My Data** brings together your bookmarks, personal notes, reading history, saved reading and learning progress, and preferences. **Backup & Restore** lets you export and restore supported personal data without creating an account.

| Your reading experience | Your personal data |
| --- | --- |
| No account required | Stored in your browser |
| Reading and learning progress | Export and restore supported data with a JSON backup |
| Three visual themes | No centralized account database for personal reading data |

Browser storage is specific to the browser and site address. Back up your progress before clearing site data or moving to another browser or domain. Keep your backup files private, and restore only backups you trust.

The application does not maintain a central account database for personal reading data. However, hosting providers, IPFS gateways, and other infrastructure services may process ordinary technical request information independently.

## Languages

The interface is available in twelve languages, with English as the master language for localization.

| | | |
| --- | --- | --- |
| English (`en`) | Bahasa Indonesia (`id`) | Français (`fr`) |
| Español (`es`) | Русский (`ru`) | Português (`pt`) |
| Deutsch (`de`) | 简体中文 (`zh`) | 日本語 (`ja`) |
| 한국어 (`ko`) | हिन्दी (`hi`) | বাংলা (`bn`) |

Interface localization is separate from the availability of Quran translation editions, word-by-word resources, reciters, and learning content.

## How It Is Built

### A static application with independently prepared data

Quran Web3 is built using ordinary web technologies: HTML, CSS, vanilla JavaScript, and independently prepared static data. Python scripts prepare the reading assets separately from the frontend.

Earlier versions relied on Quran.com APIs. The current data pipeline prepares core reading resources using QUL, QuranEnc, and EveryAyah resources. These resources remain attributable to their respective contributors and rights holders.

Quran resources, fonts, and application libraries are packaged with the application. Its core functionality is designed to work without live external APIs, external CDNs, or centralized account services.

The application is designed for content-addressed distribution through IPFS, so each published release can be identified by its own content identifier (CID).

| Layer | Approach |
| --- | --- |
| **Frontend** | Static HTML, CSS, vanilla JavaScript |
| **Content preparation** | Offline Python data pipeline |
| **Reading resources** | Locally packaged JSON and static assets |
| **Fonts & libraries** | Self-contained application assets |
| **Data loading** | Selected translation editions and relevant Hizb or Rub portions, as required by the reader |
| **Personal data** | Browser storage with JSON Backup & Restore |
| **Landing & blog** | Jekyll, GitHub, Cloudflare Pages · [quranweb3.org](https://quranweb3.org/) |
| **Application distribution** | Planned content-addressed IPFS releases |

A large library does not have to mean a large download on every visit. The reader is designed to request relevant portions of its data rather than the entire collection at once.

### Two websites, one project

```text
                           Quran Web3
                                │
               ┌────────────────┴────────────────┐
               │                                 │
        Project website                    Quran web app
        quranweb3.org                   app.quranweb3.org
        Cloudflare Pages                   IPFS (planned)
               │                                 │
     Discover the project            Read · Reflect · Create · Learn
     Development journal                 Personal reading progress
                                                 │
                                          Browser storage
                                          JSON Backup & Restore
```

| Destination | Role | Current status |
| --- | --- | --- |
| [quranweb3.org](https://quranweb3.org/) | Official multilingual project website and blog | Live since November 30, 2026 |
| `quranweb3.pages.dev` | Former preview address | Redirects to the official website |
| `app.quranweb3.org` | Official Quran web application | Planned production domain |
| `quranweb3.unstoppable` | Optional Web3 entry point | Gateway/browser support and setup required |

IPFS is part of the intended distribution approach, not a promise that the application will remain accessible without maintained copies, pinning, or working gateways. A static architecture also does not, by itself, make a first visit possible without a network connection.

## The Journey

**Started in 2023. Still curious.**

It began with experiments in web publishing, IPFS, Web3 domains, and even some early NFT-related ideas. Over time, the Quran itself became the focus, and the project grew into a Quran Reader, a yearly reading plan, reflection tools, a verse image studio, and Arabic reading lessons.

A few moments from the development diary:

| Milestone | A little story behind it |
| --- | --- |
| **It started with curiosity.** | A small experiment in decentralized publishing turned into a Quran website. |
| **One Python script became many.** | Moving away from live API dependency turned out to involve rather a lot of data preparation. |
| **Time to grab a microphone.** | Early synthesized voices did not quite work for the Arabic lessons. The audio now goes through a more careful production and manual review process. |
| **The final patch. Again.** | Apparently, a final patch can have several final patches of its own. |
| **One Friday afternoon...** | After Friday prayers, I looked at Solace and thought, “It feels a little empty.” Somehow, it ended up with an entire image editor. |
| **Maybe it's time to stop adding things.** | The next step is to finish the remaining work and get v1.0 ready. |
| **A home of its own.** | On November 30, 2026, the multilingual project website went live at quranweb3.org. |
| **Twenty became forty.** | The verse image editor grew into a small creative studio, with forty Modern and Classic backgrounds and room for your own ideas. |
| **A bookmark, not a deadline.** | The yearly reading plan needed to follow the reader, not the calendar. A digital bookmark made that possible. |
| **Personal, without a profile.** | After countless small decisions, the idea behind Quran Web3 became easier to put into words: personal, without a profile; private, without an account. |
| **Maybe this time, the feature freeze is real.** | One more round of responsive layouts, typography, icons, and small details. The first release is getting closer. |

More of the story lives in **Behind Quran Web3** on the [project website](https://quranweb3.org/) and in the [Development Journal](https://quranweb3.org/blog/category/development-journal/).

### The road to v1.0

- [x] Launch the official multilingual website and blog.
- [x] Implement the self-contained Quran data pipeline.
- [x] Complete v1.0 feature development and design freeze.
- [x] Align the public website with the final v1.0 feature scope.
- [ ] Complete Learn audio production, review, and integration.
- [ ] Validate Quran recitation audio.
- [ ] Complete the independent application audit.
- [ ] Verify the production rebuild, deployment exclusions, and IPFS distribution.
- [ ] Complete MASTER Integrity Lock.
- [ ] Activate the application production domain and publish the first official release.

The checked items describe implementation milestones, not a claim that all production testing has been completed.

## Acknowledgements

Quran Web3 benefits from the work of scholars, Quran publishers, translators, reciters, data contributors, and developers who make Quran resources accessible.

Special appreciation goes to the teams and contributors behind Quran.com and Quran Foundation, QUL (Quranic Universal Library), QuranEnc, and EveryAyah, whose resources and work have supported the project's development at different stages.

Third-party Quran texts, translations, tafsir, recordings, and other resources remain associated with their respective sources and rights holders. Edition-specific credits and further acknowledgements are provided in the application documentation. No endorsement or formal affiliation with these organizations is implied.

## Project Presence

| | |
| --- | --- |
| **GitHub** | [github.com/quran-web3](https://github.com/quran-web3) — development presence and project history |
| **LinkedIn** | [linkedin.com/in/quran-web3](https://www.linkedin.com/in/quran-web3/) — project updates |
| **Website** | [quranweb3.org](https://quranweb3.org/) — official multilingual project website |
| **Blog** | [quranweb3.org/blog/](https://quranweb3.org/blog/) — articles and development journal |
| **Earlier website** | [quran-web3.github.io](https://quran-web3.github.io/) — historical project address |

---

<div align="center">

### Quran Web3

**Read · Reflect · Create · Learn · Continue**

*An independent project, built with care since 2023.*

No grand ambitions about visitor numbers. Just a Quran website I enjoyed building and hope others may find useful, too.

May Allah keep my intentions sincere, my efforts beneficial, and my heart humble throughout this journey.

**Alhamdulillah.**

</div>
