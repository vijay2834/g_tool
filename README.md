# 🎯 Goal Setting Tool: v1 prototype

The original **single-file prototype** of a rule-based, multi-tier goal-setting calculator. You upload Excel data, build IF/ELSE rules, and compute G1, G2 and G3 targets. Everything runs in the browser.

> **➡️ The maintained version is [Test_tool_5](https://github.com/vijay2834/Test_tool_5).** It is a modular rewrite with nested AND/OR rules, a rule library with JSON import and export, multi-file upload, offline libraries and Excel export.

## What's here

| File | Description |
|---|---|
| `index.html` | Working prototype (Bootstrap + SheetJS from CDN) |
| `templates/new_index.html` | Later iteration exploring a richer rule editor |
| `templates/goal_setting.txt` | Early draft of the rule-evaluation logic |

## Run

Open `index.html` in a browser. You need an internet connection because the libraries load from a CDN.

## Tech

HTML · JavaScript · Bootstrap 5 · SheetJS
