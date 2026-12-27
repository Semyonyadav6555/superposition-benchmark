<h1 align="center">Superposition Benchmark - GPU Stress Test and Performance Tool on Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-8957e5?style=flat" alt="Version 2026"></p>

<p align="center"><i>Superposition Benchmark, GPU stress test, frame rate scoring, hardware comparison, Windows benchmarking</i></p>

<p align="center"><img src="./assets/cover.png" alt="Superposition Benchmark on Windows, reference page banner" width="100%"></p>

<h2 align="center">💾 Grab the Installer</h2>

<p align="center">
  <a href="https://semyonyadav6555.github.io/superposition-benchmark/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A systems integrator who builds and validates custom workstations for small studios. They have run Superposition Benchmark for six years, mostly as a burn-in and acceptance check on new GPUs before a machine ships.

## Opening question

> Q: What does Superposition Benchmark actually do in your day to day work?

It's the last thing I run before a build leaves the bench. I launch the 1080p Extreme preset, let the scene render through, and watch the score and frame rate land. If the card holds stable through the full run, I sign off. If it throttles or crashes, I know it before the client does.

## On the workflow

> Q: How do you set up a run when a machine first comes in?

I start in the Settings panel and pick the preset deliberately. For a midrange card I use 1080p Medium and compare against my own historical scores, not the online leaderboard. I set the run mode to Benchmark only, check the FPS graphing option, and note the GPU temperature baseline before I hit start.

> Q: What are you watching in the middle of a run?

I keep the on-screen monitoring overlay on and watch two things: frame rate consistency and the temperature curve. The 3D scene's lighting and physics stress the shader pipeline hard, so any sudden frame drop or thermal ramp shows up there. I don't touch settings mid-run, I just observe.

> Q: How do you wrap up and report the result?
​
When the run ends I open the results screen and export the score summary. I paste the frame rate graph and the final score into my build sheet, alongside the GPU model and driver version. If a client wants proof of stability, that exported result is what they get.

## Hot takes

| Topic | Hot take |
| --- | --- |
| 4K Preset | overrated unless you have the panel to justify it |
| Stress Mode | worth learning early |
| Online Leaderboard | good fun, not a validation tool |
| Score Sharing | best kept for internal comparison |
| FPS Graph | always worth turning on |

## Closing question

> Q: What would you tell someone starting with Superposition Benchmark today?
​
Lock one preset and one resolution and stick with them. I use 1080p Extreme exclusively and track my own scores over time. Chasing the leaderboard or switching presets between runs makes every number meaningless. Consistency beats a flashy single result every time.

## Notes

Superposition Benchmark is a product of Unigine Corp. All trademarks and product names referenced belong to their respective owners. Results depend on GPU model, driver version, and system configuration.

<!-- m:88635c33b5 -->
