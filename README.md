# EduFunds — Grundschule

Eine kleine Web‑App, die Grundschulen hilft, passende Förderprogramme zu finden
und den Antragsprozess mithilfe einfacher KI‑Hilfen zu unterstützen.

**Kernfunktionen**
- **Programmsuche:** Lokale Förderprogramme in JSON‑Dateien durchsuchen.
- **Antragsassistent:** KI‑gestützte Textvorschläge für Anträge.
- **Dashboard & Einstellungen:** Export, Benachrichtigungen und Profilverwaltung.

**Tech Stack**
- **Frontend:** React + Vite + TypeScript (siehe `src/`, `components/`).
- **Backend:** Minimaler Node service im Ordner `backend/` (optional).
- **Serverless / Cloud Functions:** Zusätzliche Logik unter `functions/api/`.
- **Tests:** Vitest für Unit/Integrationstests (see `vitest.setup.ts`).

**Quick Start**
1. Node (16+) und npm/yarn installieren.
2. Abhängigkeiten installieren:

```bash
npm install
```

3. Entwicklung starten (Frontend):

```bash
npm run dev
```

4. Produktion bauen:

```bash
npm run build
```

5. Tests ausführen:

```bash
npm test
```

**Wichtige Dateien & Ordner**
- `funding_programs.json`, `data/foerderprogramme.json`: Förderprogramm‑Daten.
- `components/`: React UI Komponenten.
- `functions/api/`: Serverless-Endpoints (Analyse, Suche, Generierung).
- `backend/server.js`: optionaler Node‑Server für lokale Tests.
- `tests/`, `vitest.setup.ts`: Test‑Konfiguration und Integrations‑Tests.

Contributions, Bugreports oder Fragen gern per Issue. Viel Erfolg beim Finden
passender Förderprogramme!