---

## 📦 Outputs-Ordner:

**12 Dateien** (Nummern sind nur zur Sortierung):

1. **FILE-MAPPING.txt** ← **START HIER** (Übersicht: wohin jede Datei geht)
2. **REPO-STRUCTURE.txt** (Visuelle Struktur)
3. **FINAL-SETUP-ANLEITUNG.md** (Schritt-für-Schritt mit Copy-Paste)

**Core-Dateien für Repo:**
- `00-README.md` → wird zu `README.md`
- `SOURCES.md` (ins Root)
- `CRITERIA.md`, `GLOSSARY-CRITERIA.md` (agent-source/)
- `01-agent-source-SETUP.md` → `SETUP.md`
- `02/03/04-agent-source-routines-*.md` → (`weekly-post.md`, `glossary-migration.md`, `glossary-update.md`)
- `glossary-terms.yaml` (glossary/)

---

## ✅ Dein Workflow:

### 1. Dateien ins Repo (5 Min)
→ **Siehe `FILE-MAPPING.txt`**: Wer wohin

### 2. Committen & Pushen
```bash
git add -A
git commit -m "Init: Complete ghostwriter.ai structure with agent-source"
git push origin main
```

### 3. Cloud Routines aufsetzen (10 Min je Routine)
→ **Siehe `FINAL-SETUP-ANLEITUNG.md`**: Schritt 2, 3, 4

Du kopierst nur die Routine-Prompts (02, 03, 04) rein, sonst nichts.

### 4. Testen
Run Now → PR → Review → Merge

---


