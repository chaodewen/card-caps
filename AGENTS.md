# My Finance — Frontend (`card-caps`) Agent Guide

> **Security Redline**: This repository is **PUBLIC** (hosted via GitHub Pages).
> **NEVER** commit personal emails, bank card numbers, transaction data, API keys, OAuth secrets, Google Drive folder/file IDs, or Apps Script Editor URLs here.
>
> **Full Private System Contract (Source of Truth)**:
> Authorized household agents must read `CDW&LD/Finance/protocol/MY_FINANCE_CONTRACT.md` in the shared Google Drive space (or local `~/go/src/my_finance_apps_script/MY_FINANCE_CONTRACT.md`) for complete Script IDs, Drive Folder IDs, card cap rules, and backend deployment procedures.

## Module Split

1. **Frontend PWA (`card-caps`, this repo)**
   - Single-file mobile-first PWA (`index.html`, `manifest.json`, icons).
   - Zero secrets; authenticates via Google Identity Services (`id_token` → 30-day HMAC session stored in `localStorage`).
   - Renders 2-tier spending decision header, priority-ordered card cap progress bars, per-card transaction drawers, manual classification modal, embedded AI chat drawer, and Bark push alert settings modal.
2. **Main Backend (`my_finance_apps_script`, Google Apps Script)**
   - Bound to the shared household ledger Google Sheet.
   - Runs 5-min dual-owner Gmail transaction sync, 3-tier merchant classifier (regex rules → Gemini Flash-Lite → manual override), cap calculator, AI advisor router (`gemini-4-helium` low default; medium/hydrogen on demand), and cap-threshold push notifier.
   - **Critical invariant**: NEVER add `DriveApp` or `MailApp` scopes to the main backend (doing so invalidates existing installable Gmail sync triggers).
3. **Chat History Store (`my_finance_chat_store`, standalone Google Apps Script)**
   - Uses minimal `drive.file` + Drive REST v3 to persist sharded 20 MB JSON chat logs (with Resumable Upload > 4 MB).

## Frontend Conventions & Release Checklist

- **Always bump `APP_VER`** (`const APP_VER = 'YYYYMMDD-vXX'`) on every change so mobile PWAs auto-reload on manual refresh.
- **Keep exhausted buckets visually muted**: Over-cap buckets use `.bucket.is-over` (dashed light-slate muted styling, strikethrough title, `本期停刷` tag); cards with all spend buckets exhausted inherit `.card.card-muted` + `本期已满`.
- **Never drop unsent AI chat messages**: `sendChatMsg()` uses `AbortController` timeouts (22s default / 90s deep mode) and preserves failed user bubbles with inline retry.
- **Instant AI chat startup**: Hydrate from `localStorage` on `init()` and run silent background `loadChatHistory(false, true)`.
- **Pre-push verification**:
  ```bash
  node -e "const fs=require('fs');const s=fs.readFileSync('index.html','utf8').match(/<script>([\s\S]*?)<\/script>/)[1];new Function(s);console.log('JS_OK');"
  ```
- After `git push origin main`, verify the live `APP_VER` at `https://chaodewen.github.io/card-caps/`.
