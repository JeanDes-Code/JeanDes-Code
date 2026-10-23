<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JeanDes-Code/JeanDes-Code/master/assets/banner-dark.svg?v=2" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/JeanDes-Code/JeanDes-Code/master/assets/banner-light.svg?v=2" />
  <img src="https://raw.githubusercontent.com/JeanDes-Code/JeanDes-Code/master/assets/banner-dark.svg?v=2" width="100%" alt="Jean Desauw. Web and mobile apps, freelance." />
</picture>
</p>

**I help small teams ship their app faster with AI, without losing quality or control.**

[![Website](https://img.shields.io/badge/Portfolio-E7DCC3?style=for-the-badge&logo=safari&logoColor=82510F)](https://www.jean-desauw.fr)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-E7DCC3?style=for-the-badge&logo=linkedin&logoColor=82510F)](https://www.linkedin.com/in/jean-desauw/)
[![X](https://img.shields.io/badge/X-E7DCC3?style=for-the-badge&logo=x&logoColor=82510F)](https://x.com/jeandescode)
[![Substack](https://img.shields.io/badge/Substack-E7DCC3?style=for-the-badge&logo=substack&logoColor=82510F)](https://substack.com/@jeandesauw)
[![Email](https://img.shields.io/badge/Email-E7DCC3?style=for-the-badge)](mailto:contact@jean-desauw.fr)

> **Available now** for a long mission, full remote. Direct or through an agency. [See my services](https://www.jean-desauw.fr/services).

<img src="https://raw.githubusercontent.com/JeanDes-Code/JeanDes-Code/master/assets/rule-01.svg" width="100%" alt="" />

## About

I work with founders and CTOs of small teams. One or two developers, often a designer, and an app in production or in the making. They want to go faster with AI without losing quality or control of their codebase.

I bring the app itself: web, iOS and Android from one React Native codebase. And a setup for working with AI, adapted to the project.

I built that setup on [Odisei Play](https://apps.apple.com/app/odisei-play/id6748117099), where I was the lead React Native engineer from 2024 to October 2026. We were two developers and a designer, on an iOS, Android and web app with more than 150 screens. The infrastructure is what held the pace.

Before code, I spent five years as an audiovisual technician. I retrained through an OpenClassrooms bootcamp, spent one month in a Magento agency, then went freelance. That was about six years ago.

Alongside client work, I now build my own products in public: GM Trainer and Arcanum Solo, two tabletop RPG apps, both MVPs in progress. I write about the method on my [blog](https://www.jean-desauw.fr/blog), and about the build on [X](https://x.com/jeandescode) and [Substack](https://substack.com/@jeandesauw).

<img src="https://raw.githubusercontent.com/JeanDes-Code/JeanDes-Code/master/assets/rule-02.svg" width="100%" alt="" />

## Case study: Odisei Play

<table>
<tr>
<td width="50%" valign="top">

**Lead React Native Engineer** (freelance) at [Odisei Music](https://odiseimusic.com/) · 2024 to October 2026

Companion app for the Travel Sax, an electronic saxophone. Video courses, play-along songs and practice tools, connected to the instrument over Bluetooth MIDI. One React Native codebase on iOS, Android and web.

**What I built and owned:**
- Device connectivity: scanning, pairing, MIDI-over-Bluetooth parsing, reconnection, with arbitration across Bluetooth, USB and audio input
- A web Bluetooth implementation, so the browser version connects to the instrument like the native apps do
- The learning experience: interactive video checkpoints that wait for you to actually play, and a post-session state machine sequencing awards, streaks and goals
- The monorepo migration: the app plus ten shared packages, a design-token pipeline, a Storybook design system
- The AI setup: one AGENTS.md that Claude Code, Codex and Cursor all read, rule files, hooks. The whole team, designer included, worked with agents on top of it

</td>
<td width="50%" valign="top">

**Shipped:**
- Live on iOS, Android and web from one React Native codebase
- 5,677 of 14,778 commits in the repo (38%)
- A release every two weeks, from two developers and a designer
- 150+ screens, a design system of 400+ components documented in Storybook
- 10 shared packages, with 66 rule files and 13 hooks for the agents

**Stack:** React Native · Expo · TypeScript · Supabase · BLE

[![Visit live site](https://img.shields.io/badge/Visit_live_site-E7DCC3?style=for-the-badge&logo=appstore&logoColor=82510F)](https://odiseimusic.com/odisei-play/)
[![App Store](https://img.shields.io/badge/App_Store-E7DCC3?style=for-the-badge&logo=apple&logoColor=82510F)](https://apps.apple.com/app/odisei-play/id6748117099)

</td>
</tr>
</table>

<img src="https://raw.githubusercontent.com/JeanDes-Code/JeanDes-Code/master/assets/rule-03.svg" width="100%" alt="" />

## Technical stack

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JeanDes-Code/JeanDes-Code/master/assets/stack-dark.svg?v=2" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/JeanDes-Code/JeanDes-Code/master/assets/stack-light.svg?v=2" />
  <img src="https://raw.githubusercontent.com/JeanDes-Code/JeanDes-Code/master/assets/stack-dark.svg?v=2" width="100%" alt="React Native · Expo · TypeScript · Reanimated · BLE · Supabase · Next.js · Claude Code" />
</picture>

</div>

<img src="https://raw.githubusercontent.com/JeanDes-Code/JeanDes-Code/master/assets/rule-04.svg" width="100%" alt="" />

## What I ship

| Domain | Reality |
|--------|---------|
| **Your app, on every platform** | Web, iOS and Android from one React Native / Expo codebase, in production: complex animations, BLE, video |
| **Faster with AI** | One setup adapted to your project: a repo agents can read, a workflow proven over more than two years in production, a weekly report |
| **Hardware** | MIDI over Bluetooth, device connectivity across native and web |
| **Lead role** | Monorepos, design systems, code reviews, a release every two weeks |

<img src="https://raw.githubusercontent.com/JeanDes-Code/JeanDes-Code/master/assets/rule-05.svg" width="100%" alt="" />

## The AI setup

Two developers and a designer do not ship a release every two weeks unless the codebase does part of the work. That is what I install, as one package, adapted to your project.

- **A repo your agents can read.** One AGENTS.md that Claude Code, Codex and Cursor all read. Rule files that load only when the subject comes up. You change a convention once, every agent follows it.
- **A workflow proven over more than two years in production.** Hooks that hard-deny what an agent must never do: merge, push to a protected branch, run a migration against production. The specs, the reviews and the shipping decisions stay with your team.
- **A weekly report.** It crosses PostHog and your database. Your team sees what moved and what is going on in the codebase, then decides what's next.

At Odisei, the weekly report crossed PostHog, RevenueCat and Supabase. The team saw whether its work had moved retention and which bugs showed up in the logs. [How it works](https://www.jean-desauw.fr/services).

<img src="https://raw.githubusercontent.com/JeanDes-Code/JeanDes-Code/master/assets/rule-06.svg" width="100%" alt="" />

## Open source

- [sneq-narrative-system](https://github.com/JeanDes-Code/sneq-narrative-system): narrative-state engine for AI-narrated games, published on npm as `sneq-engine`. Built to keep the LLM from forgetting or forking what already happened in the story. TypeScript, SQLite, optional sqlite-vec.

  [![npm version](https://img.shields.io/npm/v/sneq-engine?color=82510F&labelColor=31291F)](https://www.npmjs.com/package/sneq-engine) [![npm downloads](https://img.shields.io/npm/d18m/sneq-engine?color=82510F&labelColor=31291F)](https://www.npmjs.com/package/sneq-engine)
- A merged fix in [react-native-ble-manager](https://github.com/innoveit/react-native-ble-manager): [#1437](https://github.com/innoveit/react-native-ble-manager/pull/1437), "fix(android): forward the GATT status on remote disconnect".
- Bug reports filed since 2024, including:
  - [expo/expo](https://github.com/expo/expo/issues/43692): `expo-screen-orientation` `lockAsync` ignored on iOS 16+ during navigation transitions. The same bug is open in [react-native-screens #3831](https://github.com/software-mansion/react-native-screens/issues/3831).
  - [Shopify/react-native-skia #3794](https://github.com/Shopify/react-native-skia/issues/3794): duplicate `WebGPUView` registration with react-native-wgpu. On the WebGPU side, [wcandillon/react-native-webgpu #323](https://github.com/wcandillon/react-native-webgpu/issues/323): the iOS build fails with Skia.
  - Five issues in [uni-stack/uniwind](https://github.com/uni-stack/uniwind/issues?q=author%3AJeanDes-Code) and one in [nativewind/nativewind #846](https://github.com/nativewind/nativewind/issues/846).

<img src="https://raw.githubusercontent.com/JeanDes-Code/JeanDes-Code/master/assets/rule-07.svg" width="100%" alt="" />

### Let's build

Your app, shipped faster with AI, without losing quality or control. Available now for a long mission, full remote.

[![Services](https://img.shields.io/badge/Services-E7DCC3?style=for-the-badge&logo=safari&logoColor=82510F)](https://www.jean-desauw.fr/services)
[![Contact Me](https://img.shields.io/badge/Contact_Me-82510F?style=for-the-badge&logoColor=white)](mailto:contact@jean-desauw.fr)
