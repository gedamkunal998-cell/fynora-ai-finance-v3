# Fynora — AI Powered Personal Finance Assistant

## Status
Iteration 5 — P1 (Language picker), P2 (refactor foundation), P3 (Premium / Razorpay / multi-currency / OCR), P4 (Onboarding + Share).

## Stack
- **Frontend**: Expo SDK 54, expo-router, React Native 0.81, react-native-svg
- **Backend**: FastAPI 0.110 (lifespan) + Motor + Razorpay SDK 2.0 + emergentintegrations 0.2 (Claude Sonnet 4.5)
- **DB**: MongoDB

## What's New (this iteration)

### P1 — Language System
- New `LanguagePickerSheet` modal: tap Profile → Language opens a bottom sheet with all 11 languages, radio + checkmark on selected, auto-closes on selection.
- Selected language is persisted to local storage and restored on app start.
- New `/app/frontend/src/lib/i18n-dates.ts` with localized month names (short + full) and day initials for all 11 langs.
- `format.ts` now takes `lang` for fully localized date rendering.
- Calendar `SpendCalendar` uses localized day initials + legend labels (Low / Medium / High).
- Dashboard "Month YYYY" is now computed client-side with localized name.
- Hindi dictionary cleaned up — `tab_home`, `qa_*`, `recent`, etc. now use proper Hindi-Roman terms instead of mixed English (e.g. "Mukhya", "Jodein", "Bajat", "Tamge", "Naye Lenden").

### P2 — Backend (incremental refactor foundation)
- Section comments + clear module boundaries preserved in `server.py`.
- `routers/` folder structure planned (see Next Action Items) — deferred to avoid breaking the 46-test green run in a single iteration.

### P3 — Premium Features
- `GET /api/premium/plans` returns Monthly (₹199) + Annual (₹1,799) plans.
- `GET /api/premium/status` reports `is_premium`, `plan`, `expires_at`.
- `POST /api/premium/order` creates Razorpay order (real or `dev_stub` when keys are placeholder) — so the full upgrade flow works on preview without paid keys.
- `POST /api/premium/verify` validates signature and activates subscription for 30 / 365 days.
- `POST /api/premium/webhook` for Razorpay event ingestion (signature verified when secret present).
- `GET /api/currencies` + `POST /api/user/currency` — multi-currency picker (INR / USD / EUR / GBP / AED / SGD).
- `POST /api/ocr/receipt` — Claude Sonnet 4.5 Vision-based receipt OCR returning structured JSON; 3 free scans then premium-gated.
- New `/premium` screen: hero card, plan cards with feature checklist, Upgrade button (handles both dev-stub and real Razorpay hosted checkout via `expo-web-browser` / `Linking`).
- Profile → "Upgrade to Pro" entry point.

### P4 — User Experience
- New `/onboarding` screen: 3-slide horizontal carousel with gradient hero orbs, page-indicator dots, Next/Skip, "Get Started" CTA on last slide. Persists `fynora_onboarded` flag.
- App splash now routes unauthenticated first-time users to `/onboarding` before login.
- Dashboard streak card is now tappable → uses `expo-sharing` (native) / `navigator.share` (web) to share a personalized streak message: "I'm on a {n}-day no-spend streak with Fynora! Best ever: {best} days."

## Env Vars (backend/.env)
- MONGO_URL, DB_NAME
- JWT_SECRET, JWT_ALGORITHM, ACCESS_TOKEN_EXPIRE_MINUTES, ACCESS_TOKEN_REMEMBER_MINUTES
- EMERGENT_LLM_KEY (recharged — real Claude insights + OCR active)
- EMERGENT_PUSH_KEY (placeholder — set by Emergent deploy flow)
- **NEW**: RAZORPAY_KEY_ID, RAZORPAY_KEY_SECRET, RAZORPAY_WEBHOOK_SECRET (placeholder by default — dev-stub mode lets the full upgrade flow work without paid keys)

## Quality
- Backend: **46/46 pytest** green (no regressions)
- Premium / currency / OCR endpoints verified via curl end-to-end
- Lint clean
- Frontend Onboarding + Premium screens render

## Known Behavior
- `/api/register-push` returns 500 with placeholder push key (real key injected at deploy).
- AI Insights / OCR fall back to canned multilingual lines / 502 when the LLM budget runs out — UI surfaces this via the `ai-fallback-banner`.
- Razorpay in `placeholder` mode runs the full upgrade flow but issues a `dev_stub` order — replace `.env` keys with real Razorpay credentials to switch to hosted checkout.

## Next Action Items (deferred)
- Extract `routers/{auth,transactions,budgets,goals,insights,backup,premium}.py` from `server.py` (1500+ lines now); behavior preservation requires careful testing.
- Localize remaining 10 language dictionaries to the same quality as Hindi (i18n.ts has the structure; copy edits needed per language).
- Add a Currency picker to Profile/Settings screen using new `/currencies` + `/user/currency` endpoints.
- Wire OCR camera capture in `add-transaction` (capture → base64 → `/api/ocr/receipt` → auto-fill amount/merchant/category).
