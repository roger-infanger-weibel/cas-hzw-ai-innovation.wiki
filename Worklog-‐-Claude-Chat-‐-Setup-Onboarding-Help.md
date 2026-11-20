<html>
<body>
<!--StartFragment--><html><head></head><body><p>Ich schaue kurz in die aktuelle Dokumentation, damit ich dir keine veralteten Feature-Namen nenne.Gute Frage – die Steuerung ist auf mehrere Ebenen verteilt, und die meisten Leute nutzen nur eine davon. Hier die Landkarte, danach ein konkreter Einrichtungsvorschlag.</p>
<h2>Die Ebenen (Chat, also claude.ai / App)</h2>

Ebene | Wo | Wofür
-- | -- | --
Profil-Präferenzen | Einstellungen → Profil | Deine Dauer-Standing-Order: wer du bist, wie du Antworten willst. Lädt in jedes Gespräch.
Memory | Einstellungen → Capabilities | Was ich mir automatisch aus Gesprächen merke; du kannst Einträge ansehen, ergänzen, löschen
Projekte | Sidebar → Projekte | Instruktionen + Dateien pro Vorhaben (z.B. PLS-Forecasting). Überschreibt/ergänzt das Profil im jeweiligen Kontext.
Styles | "Search and tools" → Use style | Nur die Ausgabeform (Tonalität, Länge), umschaltbar pro Chat
Skills | Einstellungen → Capabilities → Skills | Wiederverwendbare Arbeitsanweisungen für wiederkehrende Aufgaben
Connectors / MCP | Einstellungen → Connectors | Zugriff auf externe Systeme (bei dir aktuell Google Calendar)


<p>Zu Skills: Sie sind auf allen Plänen verfügbar, brauchen aber "Code execution and file creation" aktiviert, dann schaltest du unter Customize → Skills die Beispiel-Skills ein oder lädst eigene hoch. Der <code>description</code>-Block im SKILL.md ist dabei das Entscheidende – daran erkenne ich, wann ein Skill geladen wird. Und: Skills funktionieren über claude.ai, Claude Code und die API hinweg – das ist dein zentraler Ablageort, wenn du dieselbe Regel überall willst.</p>
<h2>Die Ebenen (Claude Code / Terminal, IDE)</h2>
<p>Hier ist alles Dateien im Repo bzw. in <code>~/.claude</code>:</p>
<ul>
<li><strong><code>CLAUDE.md</code></strong> – Projektkontext und Konventionen, wird bei jeder Session geladen. Ziel: unter 200 Zeilen; längere Dateien laden zwar vollständig, aber die Befolgung sinkt.</li>
<li><strong><code>~/.claude/CLAUDE.md</code></strong> – deine persönlichen Präferenzen über alle Projekte</li>
<li><strong><code>.claude/rules/*.md</code></strong> – themenspezifische Regeln, optional per <code>paths:</code>-Glob nur geladen, wenn passende Dateien im Kontext sind. Wenn CLAUDE.md gegen 200 Zeilen geht, splittest du in Rules.</li>
<li><strong><code>.claude/settings.json</code></strong> – Permissions und Hooks. Wichtiger Unterschied: CLAUDE.md ist Guidance, die ich lese; Permissions und Hooks werden erzwungen, unabhängig davon, ob ich mich daran halte.</li>
<li><strong><code>.claude/skills/</code>, <code>agents/</code></strong> – eigene <code>/befehle</code> und spezialisierte Subagenten</li>
</ul>
<h2>Vorschlag fürs Vorgehen</h2>
<p>Ich würde nicht alles auf einmal aufsetzen, sondern in drei Schritten:</p>
<ol>
<li><strong>Profil-Präferenzen schreiben</strong> (30 Min., grösster Hebel). Deutsch, direkte Prosa, keine Verwaltungssprache, Zurich-Kontext, technisches Niveau – das gilt dann überall.</li>
<li><strong>Ein Projekt "PLS-Prognose"</strong> anlegen mit Instruktionen: Datenquelle, 15-Minuten-Polling-Eigenheit, Europe/Zurich inkl. DST-Regeln, Stack, Definition of Done.</li>
<li><strong><code>CLAUDE.md</code> + eine <code>rules/timeseries.md</code></strong> im Repo, sobald du in Claude Code arbeitest.</li>
</ol>
<p>Was mir dabei hilft: Der Skill-Creator kann Skills für dich bauen, statt dass du YAML von Hand schreibst – du beschreibst die Aufgabe, ich strukturiere sie.</p>
<p>Womit willst du anfangen – soll ich dir zuerst einen Entwurf für die Profil-Präferenzen schreiben, oder direkt die <code>CLAUDE.md</code> fürs PLS-Projekt?</p></body></html><!--EndFragment-->
</body>
</html>


## Was direkt aus GitHub läuft

**Claude Code:** Ein Repo mit einer `.claude-plugin/marketplace.json` im Root ist ein Plugin-Marketplace. Registrieren mit:

```
/plugin marketplace add roger/meine-regeln
/plugin install pls-forecasting@meine-regeln
```

Als Quelle gehen GitHub-Repos im `owner/repo`-Format, beliebige Git-URLs (auch GitLab, Bitbucket, self-hosted), lokale Pfade und direkte URLs auf eine gehostete `marketplace.json`. Ein Plugin bündelt Skills, MCP-Connectors, Subagenten, Slash-Commands und Hooks in einem Paket.

Dazu kommt: `CLAUDE.md`, `.claude/rules/*.md` und `.claude/settings.json` liegen ohnehin im Repo und sind damit automatisch versioniert.

**Cowork (Desktop-App):** Unter Customize → Plugins kannst du per **Add marketplace** eine Repo-URL eintragen und mit **Update** die neuste Version ziehen.

## Was *nicht* aus GitHub läuft

- **Chat auf claude.ai** nutzt keine Plugins – Plugins sind für Cowork und Code.
- **Profil-Präferenzen** und **Projekt-Instruktionen** haben keine Git-Anbindung. Die pflegst du im UI.
- **Skills im Chat** kannst du zwar als .zip hochladen, aber ohne Auto-Sync. GitHub-Sync gibt es auf Organisations-Ebene (Admin-Settings), nicht für Einzelaccounts.

## Praktikables Setup für dich

Ein privates Repo, z.B. `roger-claude-config`, als Single Source of Truth:

```
.claude-plugin/marketplace.json
plugins/
  pls-forecasting/
    .claude-plugin/plugin.json
    skills/
      timeseries-hygiene/SKILL.md    # Zeitzonen, Lücken, Row-Loss-Checks
      pls-datamodel/SKILL.md
docs/
  profil-praeferenzen.md             # Klartext, den du ins UI kopierst
```

Code und Cowork ziehen direkt aus dem Repo. Für den Chat kopierst du die Präferenzen einmalig ins UI und lädst bei Bedarf ein Skill-Zip hoch – die Textquelle bleibt aber im Repo, damit du nur eine Stelle pflegst.

Ein Hinweis noch: bei mehreren Marketplace-Einträgen, die sich einen `skills/`-Ordner teilen, musst du in der `marketplace.json` die Unterverzeichnisse explizit auflisten, sonst lädt jeder Eintrag alle Skills.

Soll ich dir das Repo-Gerüst aufsetzen – `marketplace.json`, `plugin.json` und ein erster Skill für die Zeitreihen-Hygiene deines PLS-Projekts?