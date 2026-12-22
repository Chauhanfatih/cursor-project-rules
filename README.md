<h1 align="center">Cursor Project Rules - Reusable AI Coding Rule Sets for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-f59e0b?style=flat" alt="Version 2026"></p>

<p align="center"><i>Cursor Project Rules, AI coding rules, project scoping, rule versioning, team sharing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Cursor Project Rules on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Install on Windows 10/11</h2>
​
<p align="center">
  <a href="https://chauhanfatih.github.io/cursor-project-rules/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A staff engineer at a twelve person studio who has run Cursor Project Rules for about eighteen months. They work across a payments service and two internal tools, and every repo carries its own set of rules, some shared with the wider team and some kept local.

## Opening question

> Q: What does a normal day with Cursor Project Rules actually look like for you?

The first thing I do after opening a repo is check the active rule set in the Rules panel. If I am touching the API layer I switch the scope to the backend bundle rather than letting everything apply at once. That one habit keeps the assistant from suggesting React patterns inside Go files.

## On the workflow

> Q: How do you start a new project with it?

I duplicate the closest existing rule set from the shared library, then trim it. The scoping settings matter more than the rule text: I restrict globs to the folders that actually need guidance. New repos get a `.cursor/rules` folder committed on day one so nobody has to guess which conventions apply.

> Q: What happens in the middle of a long session?
​
I version the rule set before I edit it. Rule versioning means I can diff what changed and roll back when a tweak makes suggestions worse instead of better. During a session I keep the Rules panel open and toggle individual rules off to isolate which one is causing noise.

> Q: How do you finish and deliver work?

Before a PR I run the rule set against the diff mentally and prune anything stale. Rules that no longer match the codebase get removed, not commented out. When a rule change is worth keeping I publish it to team sharing so the other workspaces pick it up on their next pull.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Rule scope | Tight globs beat broad rules every time |
| Versioning | Worth learning early |
| Shared libraries | Overrated until your team is past five people |
| Rule length | Short rules, long explanations are a smell |
| Defaults | Best kept at defaults for a first week |

## Closing question

> Q: What would you tell someone starting with Cursor Project Rules today?

Adopt one habit from day one: commit your `.cursor/rules` folder to the repo before you write a single rule. If the rules live only on your machine, versioning and team sharing are meaningless, and you will spend a month rebuilding context that should have been shared.

## Notes

Cursor is a trademark of Anysphere. Cursor Project Rules refers to the rule file workflow within the Cursor editor. Feature behavior and file formats may change between Cursor releases.

<!-- m:b17aac2b90 -->
