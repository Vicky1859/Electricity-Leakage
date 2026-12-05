# VoltGuard — Smart Electricity Leakage Detection & Alert System

A GitHub-ready starter project for **Vercel + Supabase + Sarvam AI**.


## December 2026 workspace refresh

This release refreshes the authenticated dashboard styling and navigation while retaining the existing Supabase authentication, API routes, schema, ESP32 telemetry flow and Sarvam integration. The dashboard workspace includes Overview, Live monitoring, Leakage detection, Alerts & events, Analytics, AI assistant, Settings and My account views. Demo Mode uses browser-side sample values only and does not submit them to the API or Supabase.

The HTML references versioned CSS and JavaScript URLs so browsers are less likely to reuse stale cached assets after deployment. Upload the contents of this ZIP to the repository root (not the ZIP file itself), then deploy once from the connected GitHub branch.

## What this implements

- Dashboard for current, voltage, temperature, power, occupancy and appliance status.
- Recent electrical activity chart and event list.
- Email/password sign-in, account registration, password reset and logout using Supabase Auth.
- Authenticated dashboard APIs for readings, events and chatbot requests.
- Sarvam AI chatbot connected from a server-side Python function.
- Supabase PostgreSQL storage for readings and events.
- ESP32-friendly `POST /api/readings` endpoint.
- Optional device-key check using `X-Device-Key`.

## Source alignment

The supplied abstract describes ESP32 with current, voltage and temperature sensors, alerts through buzzer and IoT dashboard, optional relay, and historical data. The IEEE paper additionally describes PIR occupancy sensing and the rule where a room is unoccupied while an appliance continues drawing current. This dashboard includes both sets of fields so the two documents are represented without treating them as identical.

## 1. Update your existing GitHub repository

Extract this ZIP on your computer. In your existing GitHub repository, open the repository root, choose **Add file → Upload files**, and upload the extracted project contents. The repository root must contain `index.html`, `style.css`, `app.js`, `api/index.py`, `supabase/schema.sql`, `requirements.txt`, `vercel.json` and `README.md`. Do not upload the ZIP itself and do not upload the enclosing folder as a nested directory. Replace the existing files when GitHub asks.

Do not upload `.env` and never commit real API keys. `.env.example` contains empty placeholders only. Keep your existing Vercel environment variables unchanged.

## 2. Supabase database

This UI refresh keeps the existing `supabase/schema.sql` unchanged. If you already have a working VoltGuard Supabase project, do not reset the database or rerun the schema as part of this frontend update. For a brand-new installation only, create a Supabase project and use `supabase/schema.sql` once in the SQL Editor.

For a new installation:
1. Create a Supabase project.
2. Open SQL Editor.
3. Paste and run `supabase/schema.sql` once.
4. In Project Settings → API, copy the Project URL, the `service_role` secret, and the publishable key (or legacy `anon` key).
5. Keep the service-role key private. Only the publishable/anon key is sent to the browser.
6. In Authentication → URL Configuration, set your deployed Vercel domain as the Site URL and add it to the Redirect URLs list.

## 3. Deploy on Vercel

1. Import the GitHub repository in Vercel.
2. Framework preset: Other.
3. Root Directory: `./` (repository root).
4. No build command is required.
5. Add these Environment Variables in Project Settings → Environment Variables:
   - `SUPABASE_URL`
   - `SUPABASE_SERVICE_ROLE_KEY`
   - `SUPABASE_ANON_KEY` (Supabase publishable key or legacy anon key)
   - `SARVAM_API_KEY`
   - `SARVAM_MODEL` = `sarvam-105b`
   - `DEVICE_API_KEY` = a long random secret (optional but recommended for ESP32 writes)
6. Redeploy after adding variables.

The Python API function is `api/index.py`; the frontend files (`index.html`, `style.css`, `app.js`) are served from the repository root. Dashboard readings, events and chatbot API requests require a valid Supabase Auth session. The hardware `POST /api/readings` endpoint remains separate and can be protected with `DEVICE_API_KEY`.

## 4. Test endpoints

- `GET /api/health` — checks whether server-side configuration exists.
- `GET /api/config` — returns only the Supabase URL and public publishable/anon key for browser authentication.
- `GET /api/readings` — latest 30 readings.
- `GET /api/events` — latest 30 events.
- `POST /api/chat` — Sarvam chatbot.
- `POST /api/readings` — store an ESP32 reading.

Example chat body:
```json
{
  "messages": [
    {"role": "user", "content": "Explain how the PIR sensor helps detect electricity wastage."}
  ]
}
```

Example sensor payload:
```json
{
  "device_id": "room-1",
  "room": "Main Room",
  "current_a": 0.42,
  "voltage_v": 230.1,
  "temperature_c": 31.5,
  "power_w": 96.7,
  "occupied": false,
  "appliance_on": true,
  "buzzer_on": true,
  "led_on": true
}
```

Send the reading to `POST /api/readings` with `Content-Type: application/json` and, if configured, `X-Device-Key: YOUR_DEVICE_API_KEY`.

## Important prototype notes

- The 55°C, 190–250V, 10A and 0.08A values in `api/index.py` are illustrative software thresholds, not certified electrical safety limits. Calibrate sensors and validate the logic in a safe, supervised environment.
- Current/voltage sensor calibration, wiring, isolation and hardware protection are not implemented by this website.
- Software anomaly detection cannot prove that an electrical leakage exists.
- Never connect or modify live mains wiring as a student software task. Any mains-side assembly, measurement or switching must be designed and checked by a qualified electrician. A relay is not a substitute for fuse, MCB, RCCB/RCBO or surge protection.
- The dashboard starts with empty readings; it does not fabricate live sensor data. It will show values after your ESP32 or a simulator posts readings.
- The `commands` table is prepared for future relay-command workflow, but this starter does not issue physical relay commands.


## Dashboard enhancements

The dashboard includes a device heartbeat indicator (online when a reading was received within 90 seconds), a device overview, 24-hour/7-day/30-day reading filters, an estimated recorded-energy summary, alert filters, a dashboard-only floating VoltGuard AI launcher, theme and optional browser-notification settings, and a printable report that can be saved as PDF from the browser print dialog.

Analytics and reports use readings and events already stored in Supabase. Energy is an estimate calculated from adjacent power samples, with gaps capped at one hour; it is not a utility-bill meter. The API requests up to 500 recent readings for the dashboard. A device is only shown as online when fresh telemetry is received.

## Updated dashboard experience

The dashboard includes separate workspace views for Overview, Live Monitoring, Leakage Detection, Alerts & Events, Analytics, AI Assistant, Settings, and My Account. Sidebar navigation switches between views and supports browser back/forward navigation.

### Demo Mode

Use **Demo mode** in the dashboard top bar to display locally generated sample readings, a sample event, and a chart. Demo values are held in browser memory only; the demo does not submit telemetry or events to the API or Supabase and does not send commands to the ESP32. Exit Demo Mode to reload the authenticated live data.

### My Account

The account page reads identity and account creation information from the active Supabase Auth session. Profile name and optional phone are saved as Supabase Auth user metadata. An uploaded profile picture is stored in the current browser's local storage (not in Supabase Storage), so it is local to that browser. Password updates use Supabase Auth. Google sign-in status is shown from the user's linked sign-in providers.

### Safety note

VoltGuard is an educational monitoring prototype. Its readings and detection indicators are not a certified electrical protection system and cannot guarantee detection of every fault. Keep appropriate certified protection devices installed; mains-side wiring and testing must be handled by a qualified electrician.

## Latest interface update

The current release includes a consistent dark-first interface across the landing, authentication, and dashboard screens; direct Sign In and Create Account actions on the landing page; dedicated dashboard views; a local-only Demo Mode; account and settings pages; and plain-text formatting for AI assistant replies. Assistant Markdown emphasis and leading bullet markers are cleaned before display. Demo readings are generated in the browser and are not submitted to the database.

## Redesign (December 2026)
New dark/light theme, persistent sidebar, overview status and recent alerts, detection history, analytics statistics, dashboard preferences and plain-text AI replies. The database schema, API routes and authentication code paths are unchanged. `api/index.py` has one added line in the assistant prompt asking for plain text.
Updated December 2026
