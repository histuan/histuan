# Hi, I'm Thiago Uchoa

I'm a Computer Science student at Universidade de Fortaleza (UNIFOR), in Fortaleza, Brazil. I build web and desktop apps with TypeScript, React and Node.js, and games in Godot. I also compete in UNIFOR's competitive programming group, where I'm in the top 3 of the ranking.

I'm looking for a software development internship. You can reach me on [LinkedIn](https://www.linkedin.com/in/thiago-uchoa-gomes/) or at [thiagougbr@gmail.com](mailto:thiagougbr@gmail.com).

<img src="https://skillicons.dev/icons?i=ts,react,nodejs,js,html,css,vite,sqlite,electron,c,py,java,godot,git,githubactions,linux&perline=16" alt="TypeScript, React, Node.js, JavaScript, HTML, CSS, Vite, SQLite, Electron, C, Python, Java, Godot, Git, GitHub Actions and Linux">

## Seal Print Hub

[![CI](https://github.com/histuan/hub-impressora/actions/workflows/ci.yml/badge.svg)](https://github.com/histuan/hub-impressora/actions/workflows/ci.yml)

[Repository](https://github.com/histuan/hub-impressora) · React, TypeScript, Node.js, Fastify, SQLite

<a href="https://github.com/histuan/hub-impressora"><img src="images/print-hub.png" alt="Print hub upload screen: a G-code file with its checks and the button to confirm the bed is empty" width="640"></a>

A web dashboard that puts network and USB 3D printers on one screen, made to run on a Raspberry Pi 4. It checks each file against the printer's size and temperature limits, keeps a print queue, and refuses to start until someone confirms the bed is empty.

USB printing runs in its own process, so updating the website doesn't stop a print. The project has 362 automated tests. So far it runs with simulated printers; the tests on real ones come next.

## Multi-Account Launcher for Claude

[![Latest release](https://img.shields.io/github/v/release/histuan/Claude-Launcher?label=latest%20release&color=d97757)](https://github.com/histuan/Claude-Launcher/releases/latest) [![CI](https://github.com/histuan/Claude-Launcher/actions/workflows/claude-launcher.yml/badge.svg)](https://github.com/histuan/Claude-Launcher/actions/workflows/claude-launcher.yml)

[Repository](https://github.com/histuan/Claude-Launcher) · [Download for Windows](https://github.com/histuan/Claude-Launcher/releases/latest) · TypeScript, Electron

<a href="https://github.com/histuan/Claude-Launcher"><img src="images/launcher.png" alt="The launcher with three account cards: Main, Work and Personal" width="560"></a>

An unofficial Windows app that keeps several Claude accounts signed in at the same time, each in its own window of the official desktop app. It also moves memories from one account to another and updates itself from GitHub Releases.

GitHub Actions builds the installer and publishes each version. There are 301 automated tests, plus interface tests in Playwright with accessibility checks.

## Esquadrão Espuma

Private repository while it's in development · Godot 4.7, GDScript

<img src="images/esquadrao-espuma.gif" alt="A bottle of alcohol falls on a crowd of germs and sets the screen on fire" width="576">

A pixel art survivors game about fighting germs with cleaning products, with 12 weapons and up to 500 enemies on screen. I made the first version for a college event in November 2026 and kept working on it. A bot plays full matches to catch bugs before I do.

Most sprites are from [Ninja Adventure](https://pixel-boy.itch.io/ninja-adventure-asset-pack) (CC0).

## How I use AI

I write code with AI agents, mostly Claude Code. The print hub and the launcher have instructions for the agents in the repository, and the work is split into small phases. In the launcher, a second model reviews each pull request, and I test it on my PC before merging.

One example from the launcher: a review found that pressing "I'm signed in" without signing in could replace a working account with a signed-out one. The fix keeps the old account folder until the new one is confirmed, and there is now a test for each case. The process is described in [DEVELOPMENT.md](https://github.com/histuan/Claude-Launcher/blob/main/docs/DEVELOPMENT.md).

## More projects

- [Lorax: Deforestationders](https://github.com/histuan/lorax-space-invaders): a Space Invaders-style game in Godot where you play an unpaid intern who has to destroy the last trees in the universe.
- [Matrix calculator](https://github.com/histuan/projects/tree/main/Calculadora-De-Matriz): linear algebra in Java, with Gaussian elimination.
- [Web development](https://github.com/histuan/projects/tree/main/web-development): pages and Frontend Mentor challenges in HTML, CSS and JavaScript.
- [Beecrowd solutions](https://github.com/histuan/BeeCrowd): algorithm problems solved in C, JavaScript and Python.
