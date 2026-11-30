<div align="center">

<img src="https://quranweb3.org/assets/media/icon.png" alt="QuranWeb3 symbol" width="64" height="64" />

# QuranWeb3

<p align="center">
  <img src="https://raw.githubusercontent.com/quran-web3/quran-web3/main/assets/media/bismillah.png" alt="Bismillahirrahmanirrahim" width="520" />
</p>

### The Quran on the Decentralized Web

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

QuranWeb3 started in 2023 as a personal experiment in web publishing and decentralized technology. Somewhere along the way, it became a Quran website I genuinely wanted to use myself.

Today, it brings together reading, recitation, translation, introductory learning, personal reading routines, and a little room for creativity — without making an account a prerequisite for the experience.

The aim is simple: to help people access, explore, and return to the Quran whenever they need it. Technology is there to support that purpose, not to become the center of it.

> **Release status:** The official multilingual website and blog launched on November 30, 2026. The Quran web application (v1.0) is still being prepared for its first official production release. The application features described below reflect development and local testing; earlier public demos may not include them.

<div align="center">

| **6,236** | **114** | **604** | **12** |
| :---: | :---: | :---: | :---: |
| Ayahs | Surahs | Mushaf pages | Interface languages |

</div>

## The Experience

### 📖 Read & understand

| Feature | What you can do |
| --- | --- |
| **Quran Reader** | Read by mushaf page or surah, with direct navigation to a particular verse. |
| **Arabic display** | Choose standard Uthmani text, color-coded Tajweed, or word-by-word exploration. |
| **Translations & tafsir** | Choose a translation edition, explore available footnotes, and read Al-Mukhtasar tafsir. |
| **Recitation** | Listen to Quran recitations and choose a preferred reciter. |
| **Reading preferences** | Adjust text sizes, choose Light, Dark, or Sepia, and hide translations when you prefer to read Arabic alone. |

### 🗓️ Make reading a habit

**365-Day Khatm** — A personal reading journey divided into 365 portions. Follow your progress through a calendar, pick up where you left off, and continue at your own pace when life does not quite follow the plan.

**Verse of the Day** — A small invitation to open the Quran, with a direct link to read the selected verse in context.

### 🌿 Find Your Solace

Explore selected Quranic verses through eight themes: Anxiety, Sadness, Patience, Gratitude, Anger, Hope, Peace, and Loneliness.

Solace also includes a local image editor for creating and sharing verse images:

- 20 built-in backgrounds, with an option to use your own.
- Adjustable Arabic text, translation, and verse reference; optional QuranWeb3 watermark.
- Square, portrait, and landscape PNG export, including transparent backgrounds for use in other creative applications.

The editor works in the browser. Personal background images are processed locally, and the verse reference remains visible in the exported image.

### 🔤 Learn to Read Arabic

An original beginner-oriented module with six levels and 36 lessons, starting with letters and vowel marks and gradually introducing words and sentences. Practice at your own pace, with locally saved lesson progress.

The audio examples are being prepared using synthesized speech, with each recording manually reviewed for clarity and pronunciation. This module focuses on basic reading of vocalized Arabic script and selected mushaf signs, not a complete Quran recitation or Tajweed course. Qualified teachers remain essential for learning accurate recitation.

### 🔖 Make it yours

Bookmarks, personal notes, reading history, Continue Reading, and saved preferences make returning to the Quran a little easier.

| Your reading experience | Your personal data |
| --- | --- |
| No account required | Stored in your browser |
| Reading and learning progress | Export and restore with a JSON backup |
| Three visual themes | No centralized account database for personal reading data |

Browser storage is specific to the browser and site address. Back up your progress before clearing site data or moving to another browser or domain. Restore only backups you trust.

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

QuranWeb3 favors ordinary web technologies: HTML, CSS, vanilla JavaScript, and static data. Python scripts prepare the reading assets separately from the frontend.

Earlier versions relied on Quran.com APIs. The current data pipeline prepares core reading resources using QUL, QuranEnc, and EveryAyah resources, reducing the need for live external API requests during reading. These resources remain attributable to their respective contributors and rights holders.

| Layer | Approach |
| --- | --- |
| **Frontend** | Static HTML, CSS, vanilla JavaScript |
| **Content preparation** | Offline Python data pipeline |
| **Reading resources** | Structured JSON and static assets |
| **Data loading** | Selected translation editions and relevant Hizb or Rub portions, as required by the reader |
| **Personal data** | Browser storage with JSON backup and restore |
| **Landing & blog** | Jekyll, GitHub, Cloudflare Pages · [quranweb3.org](https://quranweb3.org/) |
| **Application delivery** | Planned 4EVERLAND deployment and content-addressed IPFS distribution |

A large library does not have to mean a large download on every visit. The reader is designed to request relevant portions of its data rather than the entire collection at once.

### Two websites, one project

```text
                         QuranWeb3
                             │
             ┌───────────────┴───────────────┐
             │                               │
       Project website                  Quran web app
       quranweb3.org                 app.quranweb3.org
       Cloudflare Pages               4EVERLAND / IPFS
             │                               │
      Discover the project           Read • Reflect • Learn
      Development journal            Personal reading progress
                                             │
                                      Browser storage
                                      JSON backup & restore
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

It began with experiments in web publishing, IPFS, Web3 domains, and even some early NFT-related ideas. Over time, the Quran itself became the focus, and the project grew into the reader, Khatm, Learn, and Solace experiences.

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

More of the story lives in **Behind QuranWeb3** on the [project website](https://quranweb3.org/) and in the [Development Journal](https://quranweb3.org/blog/category/development-journal/).

### The road to v1.0

- [x] Core reader and personal reading features implemented.
- [x] Annual Khatm program, Learn lesson content, and Solace image editor implemented.
- [x] Independent core-data pipeline and multilingual project website prepared.
- [x] Launch the official multilingual website and blog.
- [ ] Complete and review the Learn audio recordings.
- [ ] Consolidate the final source and verify a full production rebuild.
- [ ] Complete release QA, test deployment exclusions, and verify IPFS delivery.
- [ ] Activate the application production domain and publish v1.0.

The checked items describe implementation milestones, not a claim that all production testing has been completed.

## Acknowledgements

QuranWeb3 benefits from the work of scholars, Quran publishers, translators, reciters, data contributors, and developers who make Quran resources accessible.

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

### QuranWeb3

**Read · Reflect · Learn · Continue**

*An independent project, built with care since 2023.*

No grand ambitions about visitor numbers. Just a Quran website I enjoyed building and hope others may find useful, too.

**Alhamdulillah.**

</div>
