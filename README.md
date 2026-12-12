<div align="center">

<img src="assets/splash.png" width="520" alt="A.M.S.Y — Always Making Support Yours" />

# AMSY — real-time AI voice assistant

**A Windows voice assistant built for accessibility, with a mobile companion app.**  
AMSY listens, understands and acts on the computer in real time, with a dedicated profile for blind and low-vision users and native NVDA screen-reader integration.

[AMS Market](https://market.amssystems.com.ar/) · [AMS Systems](https://amssystems.com.ar/)

**AMS Market: 20,000+ registered users** (December 2026)

</div>

> [!NOTE]
> AMSY is a commercial product of AMS Systems. This repository is a **product showcase**: it documents what I built and how, but it does not contain the source code.

---

## The problem

Most voice assistants answer questions but don't operate the computer, and very few are designed for people who rely on a screen reader. For a blind user, everyday tasks (an email, a purchase, a file, a setting) still mean many keyboard steps.

## The solution

AMSY keeps a live, two-way audio session with the model and **executes the task as soon as it detects the intent**. It ships with 103 integrated tools for desktop automation, productivity, communication and media, and an accessibility profile that talks to NVDA directly.

## Key features

- **Real-time voice**: bidirectional audio over WebSocket with Gemini 2.5 Flash Native Audio (Live API).
- **103 tools**: desktop and browser automation, email, music, files, smart home, screen analysis and shopping, routed through a single dispatcher.
- **Accessibility first**: profile for visually impaired users and a bridge to NVDA (also JAWS and Narrator).
- **Multi-device**: PyQt6 desktop app with an animated orb, a mobile companion PWA, and remote control from the browser.
- **Local orchestration**: tool execution and memory run on the user's machine; only model inference goes to the cloud.
- **Long-term memory** stored locally.

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│ main.py — live session                                    │
│   AudioPipeline (mic → model → speaker)                   │
│   ToolDispatch (103 tool schemas)                         │
└───────────┬─────────────────────────────┬────────────────┘
            │                             │
   Gemini Live (WebSocket)        actions/ (82 modules)
                                  browser, email, music,
                                  accessibility / NVDA bridge…
            │
 ┌──────────┴──────────┐
 │ ui.py (PyQt6)        │  desktop app
 │ mobile/ (PWA)        │  companion app
 │ mobile_server.py     │  HTTP + WebSocket bridge
 └─────────────────────┘
```

## AMS Market

AMSY is distributed through **AMS Market**, the software store I built for AMS Systems: digital products with licenses, instant downloads, payments in four currencies and three languages. The store includes an AMSY-powered sales assistant.

<div align="center">
<img src="assets/ams-market.jpg" width="760" alt="AMS Market home with the AMSY assistant" />
</div>

## Tech stack

| Area | Technologies |
|---|---|
| Assistant | Python 3.11+, PyQt6 |
| AI | Google Gemini 2.5 Flash Native Audio (Live API) |
| Audio | sounddevice, real-time streaming pipeline |
| Mobile companion | Progressive Web App, HTTP + WebSocket bridge |
| Accessibility | NVDA bridge (also JAWS / Narrator) |
| Store | AMS Market web platform with an AI sales assistant |

## My role

I designed and developed AMSY and AMS Market as the founder of AMS Systems: product, architecture, desktop and mobile apps, tool integrations, accessibility work, packaging and distribution.

## Links

- Store: [market.amssystems.com.ar](https://market.amssystems.com.ar/)
- Author: [Gonzalo Chiaradia](https://github.com/Gonzachara) · [LinkedIn](https://www.linkedin.com/in/gonzalochiaradia/)

<sub>© 2026 AMS Systems. All rights reserved.</sub>
