# ChainGuard v2 — Actual Project: Canonical Path & Upgrade Record

Scope: **the actual application project**, not the seminar report.

## Canonical path (earlier path — follow this one)
- **Project directory: `E:\Project\My seminar`**
- Do NOT use `C:\Users\Vivek\OneDrive\Desktop\seminar` as the project source.
  That folder is inputs/reference only (template PDF, attached chat extracts).
- Run/build from E:
  ```powershell
  cd "E:\Project\My seminar"
  npm run dev        # http://127.0.0.1:5173
  npm run build      # tsc --noEmit && vite build  (verified passing)
  npm run typecheck
  ```

## Project identity
- Name/version: `chainguard-v2` **2.4.0** (`package.json`)
- Stack: React 18 + Vite 6 + TypeScript (strict) + Tailwind CSS 3 + Zustand 5 (`persist`, localStorage key `chainguard-v2-state`) + Lucide React. No backend/API keys.
- Repo: https://github.com/Vivek16-Py/chainguard-v2
- Live: https://chainguard-v2-ten.vercel.app (Vercel project `vivek-da38/chainguard-v2`; `git push` to `main` auto-deploys)
- App commit: `f135161 ChainGuard v2: last-mile integrity control plane`

## Structure (in E)
```
src/App.tsx, main.tsx, index.css, types.ts
src/store/useChainGuard.ts            # single Zustand store, seeded fleet, lifecycle actions
src/lib/constants.ts                  # routes, roster, UNIT_VALUE_INR = 1200
src/lib/metrics.ts                    # KPIs + driver trust score / scorecard
src/lib/utils.ts                      # seal/token generation, formatting
src/lib/export.ts                     # CSV manifest export
src/components/vendor/VendorTerminal.tsx
src/components/driver/DriverPortal.tsx
src/components/customer/CustomerPortal.tsx
src/components/audit/                 # MetricGrid, FleetTable, ReturnCheckIn, Scorecard, ExceptionFeed
src/components/shell/                 # Chrome, TopBar (4-role switcher), AlertModal
src/components/ui/                    # Button, Field, Card, Badges, Modal, Toasts, Tooltip
src/hooks/useCopy.ts
```

## Upgrades / features to remember (verified in E code)
1. **Four portals, one reactive store:** Vendor Dispatch → Driver Telemetry → Customer Verification (mobile) → Audit/Reconciliation. TopBar role switcher; all counters/badges update live.
2. **Vendor dispatch:** client/address, base qty, buffer qty, driver roster auto-fills vehicle, 4 predefined routes, `MH-12-AB-1234`-style vehicle validation, sample-load preset. "Generate Tamper-Proof Digital Seal & Dispatch" issues `SEAL-DDDD-C` + `DSP-####`, status `EN_ROUTE_SEALED`, animated receipt/copy.
3. **Driver portal:** live route/checkpoints, speed/GPS simulation, route status On Route / Slightly Deviated / Stopped, incident beacons (breakdown, pothole/cargo impact, blockade) with timestamp+GPS to vendor, read-only cargo hold.
4. **Customer portal:** QR-seal handoff, SEAL INTACT check, intact received + damaged swapped from buffer, mandatory note/signature on swap, photo evidence. "Authorize Seal Break" issues single-use `UNLK-XXXX-XXXX`, freezes return math `(buffer − swapped) + damaged = buffer`, status → `AWAITING_RETURN`.
5. **Audit plane:** KPI cards (active/sealed/fraud alerts/₹ loss saved at ₹1,200/unit/compliance), fleet manifest with route/seal/cargo badges, warehouse check-in with discrepancy engine — any variance raises **CRITICAL SHRINKAGE DETECTED … payout locked** modal and `FRAUD_FLAGGED`; clean return → `RECONCILED`. Exception feed + CSV export.
6. **Trust score:** `100 − 22·shortages − 4·incidents − 3·deviations` (clamped 0–100; ratings Elite ≥92 / Trusted ≥78 / Watchlist ≥60 / Flagged below).
7. **State machine:** `EN_ROUTE_SEALED → AWAITING_RETURN → RECONCILED | FRAUD_FLAGGED`; seal `SEALED → BROKEN → RECONCILED | VOIDED`. Guarded transitions in `useChainGuard.ts`.
8. **Seeded fleet:** 6 dispatches covering every state, incl. DSP-1030 `FRAUD_FLAGGED` case (₹2,400 exposure at ₹1,200/unit) and DSP-1042 `SEAL-8921-X`. Reset demo data restores seeds.
9. **Persistence:** Zustand `persist` to `localStorage` (`chainguard-v2-state`); seeded routes R1–R4 (MUM-CENTRAL, THN-AIROLI, PUNE-NORTH, NAVI-MUMBAI) and 5-driver roster in `constants.ts`.

## Not the project
- `report/` + `ChainGuard_v2_Technical_Seminar_Report.*` in E root are the seminar-report deliverables, separate from the app above.
- Deleted earlier CodeForge project (`E:\Project\My tech seminar`) is gone and must not be recreated from the chat extract.
