<p>
<img src="https://raw.githubusercontent.com/JeanDes-Code/JeanDes-Code/master/assets/banner.png" width="100%" alt="Jean Desauw. Web and mobile apps, built with AI agents." />
</p>

**AI-native engineer. I help small teams ship their app faster with AI agents, without losing quality or control.**

[![Website](https://img.shields.io/badge/jean--desauw.fr-FFF1D2?style=for-the-badge&logo=safari&logoColor=11194B)](https://www.jean-desauw.fr)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-FFF1D2?style=for-the-badge&logo=linkedin&logoColor=11194B)](https://www.linkedin.com/in/jean-desauw/)
[![X](https://img.shields.io/badge/X-FFF1D2?style=for-the-badge&logo=x&logoColor=11194B)](https://x.com/jeandescode)
[![Substack](https://img.shields.io/badge/Substack-FFF1D2?style=for-the-badge&logo=substack&logoColor=11194B)](https://substack.com/@jeandesauw)
[![Email](https://img.shields.io/badge/Email-FFF1D2?style=for-the-badge)](mailto:contact@jean-desauw.fr)

> **Available for remote freelance work**, directly or through an agency. [See my services](https://www.jean-desauw.fr/services).

<img src="https://raw.githubusercontent.com/JeanDes-Code/JeanDes-Code/master/assets/rule-01.svg?v=2" width="100%" alt="" />

## About

I build web and mobile apps with React Native, and I build them with AI agents. I use Claude Code and Codex in the same repo, with shared rules for both.

I work best with founders and CTOs of small teams: one or two developers, often a designer, and an app in production or in the making.

I spent five years as an audiovisual technician, then retrained in a six-month bootcamp. My first developer job lasted two months, in a Magento agency. I left during my trial period and went freelance. That was in 2021.

From 2024 to October 2026, I was the lead React Native engineer on [Odisei Play](https://apps.apple.com/app/odisei-play/id6748117099), for almost three years. Since February 2026, I’ve used coding agents to write the code. I review the changes and decide what ships.

<img src="https://raw.githubusercontent.com/JeanDes-Code/JeanDes-Code/master/assets/rule-02.svg?v=2" width="100%" alt="" />

## Case study: Odisei Play

<table>
<tr>
<td width="50%" valign="top">

**Lead React Native Engineer** (freelance) at [Odisei Music](https://odiseimusic.com/) · February 2024 to October 2026

Companion app for the Travel Sax, an electronic saxophone. Video courses, play-along songs and practice tools, connected to the instrument over Bluetooth MIDI. One React Native codebase on iOS, Android and web. Two developers and a designer.

**What I built and owned:**
- Device connectivity: scanning, pairing, MIDI-over-Bluetooth parsing, reconnection, across Bluetooth, USB and audio input
- A web Bluetooth layer, so the browser version connects to the instrument like the native apps do
- Features from A to Z: UI, backend, database, PostHog tracking before release, error capture, user feedback
- Five major Expo SDK upgrades, from 51 to 56, plus Reanimated 4 and the React Compiler
- The release process: OTA or native build, separate iOS and Android lines, a CI gate for native changes

</td>
<td width="50%" valign="top">

**What I proposed, and the CTO validated:**
- The AI-agent setup: one AGENTS.md that Claude Code, Codex and Cursor all read, 66 rule files, 13 hooks. The whole team, designer included, worked with agents on top of it
- A Turborepo monorepo, so the designer could code her own components in a shared UI package with Storybook
- The move from REST to tRPC, so end-to-end types catch the mistakes an agent makes
- Linear to GitHub Issues and Projects, Cursor to Claude Code

**Shipped:** live on iOS, Android and web. 150+ screens. A release every two weeks. 57% of commits, Apr 2024 to Jan 2026.

[![Odisei Play](https://img.shields.io/badge/Odisei_Play-FFF1D2?style=for-the-badge&logo=safari&logoColor=11194B)](https://odiseimusic.com/odisei-play/)
[![App Store](https://img.shields.io/badge/App_Store-FFF1D2?style=for-the-badge&logo=apple&logoColor=11194B)](https://apps.apple.com/app/odisei-play/id6748117099)

</td>
</tr>
</table>

<img src="https://raw.githubusercontent.com/JeanDes-Code/JeanDes-Code/master/assets/rule-03.svg?v=2" width="100%" alt="" />

## Stack

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JeanDes-Code/JeanDes-Code/master/assets/stack-dark.svg?v=3" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/JeanDes-Code/JeanDes-Code/master/assets/stack-light.svg?v=3" />
  <img src="https://raw.githubusercontent.com/JeanDes-Code/JeanDes-Code/master/assets/stack-light.svg?v=3" width="100%" alt="React Native · Expo · TypeScript · Reanimated · BLE · Supabase · Next.js · Claude Code" />
</picture>

</div>

<img src="https://raw.githubusercontent.com/JeanDes-Code/JeanDes-Code/master/assets/rule-04.svg?v=2" width="100%" alt="" />

## How we can work together

| Offer | What you get |
|-------|--------------|
| **AI agents that hold up in production** | A paid audit, 2 to 3 days. I test your agents on real cases and map what each one can read, change and send. You get a written plan: what to fix first, and which guards to add |
| **A repo your agents can read** | Rules in one place, with skills and hooks written for your repo. Fixed price, from €2,000 |
| **I take over your app, or join your team** | Maintenance every month, or a senior React Native developer on your team. You get a written summary each month |

Also: Expo SDK upgrade, fixed price from €2,000 excl. VAT, set after a free first read of your code.

Details on [jean-desauw.fr/services](https://www.jean-desauw.fr/services).

<img src="https://raw.githubusercontent.com/JeanDes-Code/JeanDes-Code/master/assets/rule-05.svg?v=2" width="100%" alt="" />

## How I work with AI

- I write the spec and review the diff before each release.
- **The repo carries the rules.** One AGENTS.md, rule files that load only when the subject comes up, hooks that block what an agent must never do: merge, push to a protected branch, run a migration against production.
- **Types and tests catch the agent.** End-to-end types and checks find its mistakes before a human has to.

I also work with the model itself in my own products: provider fallback, structured output, tool use, embeddings, evals with an LLM judge. I write about the method on my [blog](https://www.jean-desauw.fr/blog), and about the build on [X](https://x.com/jeandescode) and [Substack](https://substack.com/@jeandesauw).

<img src="https://raw.githubusercontent.com/JeanDes-Code/JeanDes-Code/master/assets/rule-06.svg?v=2" width="100%" alt="" />

## Open source

- [sneq-narrative-system](https://github.com/JeanDes-Code/sneq-narrative-system): a narrative-state engine for AI-narrated games, published on npm as `sneq-engine`. I built it to track what had already happened in a tabletop campaign. TypeScript, SQLite, optional sqlite-vec.

  [![npm version](https://img.shields.io/npm/v/sneq-engine?color=FFF1D2&labelColor=11194B)](https://www.npmjs.com/package/sneq-engine) [![npm downloads](https://img.shields.io/npm/d18m/sneq-engine?color=FFF1D2&labelColor=11194B)](https://www.npmjs.com/package/sneq-engine)
- A merged fix in [react-native-ble-manager](https://github.com/innoveit/react-native-ble-manager): [#1437](https://github.com/innoveit/react-native-ble-manager/pull/1437), "fix(android): forward the GATT status on remote disconnect". It came out of the Bluetooth MIDI work on Odisei Play.
- Bug reports filed since 2024, including:
  - [expo/expo](https://github.com/expo/expo/issues/43692): `expo-screen-orientation` `lockAsync` ignored on iOS 16+ during navigation transitions. The same bug is open in [react-native-screens #3831](https://github.com/software-mansion/react-native-screens/issues/3831).
  - [Shopify/react-native-skia #3794](https://github.com/Shopify/react-native-skia/issues/3794): duplicate `WebGPUView` registration with react-native-wgpu. On the WebGPU side, [wcandillon/react-native-webgpu #323](https://github.com/wcandillon/react-native-webgpu/issues/323): the iOS build fails with Skia.
  - Five issues in [uni-stack/uniwind](https://github.com/uni-stack/uniwind/issues?q=author%3AJeanDes-Code) and one in [nativewind/nativewind #846](https://github.com/nativewind/nativewind/issues/846).

<img src="https://raw.githubusercontent.com/JeanDes-Code/JeanDes-Code/master/assets/rule-07.svg?v=2" width="100%" alt="" />

## My year on GitHub

[![@JeanDes-Code's GitHub Wrapped 2026](./assets/github-wrapped-2026.png)](https://git-wrapped.com/profiles/JeanDes-Code)

### Let's build

[![Services](https://img.shields.io/badge/Services-FFF1D2?style=for-the-badge&logo=safari&logoColor=11194B)](https://www.jean-desauw.fr/services)
[![Contact me](https://img.shields.io/badge/Contact_me-11194B?style=for-the-badge&logoColor=white)](https://www.jean-desauw.fr/contact)
