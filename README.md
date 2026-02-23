# cadweb-github

**cadweb-github** definiert alle GitHub-bezogenen Standards, Vorlagen und Arbeitsweisen für das gesamte **cadweb‑Ökosystem**.  
Dieses Repository dient als zentrale Referenz für Repository-Strukturen, Branching-Modelle, Commit-Konventionen, Versionierung und Templates.

Es stellt sicher, dass alle cadweb‑Projekte konsistent, nachvollziehbar und professionell aufgebaut sind.

---

## 🎯 Zweck

- Einheitliche GitHub-Strukturen für alle Repositories  
- Vorlagen für neue Projekte (README, Ordnerstruktur, Lizenz, Changelog)  
- Branching-Strategien und Workflow-Standards  
- Commit-Konventionen und Versionierungsrichtlinien  
- Empfehlungen für Issues, Pull Requests und Releases  

---

## 🧩 Empfohlene Struktur

/templates
Vorlagen für neue Repositories (README, LICENSE, CHANGELOG, Ordnerstruktur)

/standards
Branching-Modelle, Commit-Konventionen, Versionierung, Repo-Richtlinien

/workflows
GitHub-spezifische Prozesse (PR-Workflows, Review-Regeln, Release-Prozesse)


---

## 🧱 Repository-Standards

### **Ordnerstruktur**
Jedes cadweb‑Repository sollte mindestens enthalten:

README.md
/docs
/src (falls Code)
CHANGELOG.md
LICENSE


### **README-Standards**
Ein README enthält:

- Projektbeschreibung  
- Zweck  
- Installation / Nutzung  
- Struktur  
- Beispiele  
- Lizenz  
- Kontakt  

---

## 🌿 Branching-Strategie

Empfohlenes Modell:

- **main**  
  Stabile, produktionsreife Versionen  
- **dev**  
  Entwicklungszweig  
- **feature/***  
  Für neue Funktionen  
- **fix/***  
  Für Fehlerbehebungen  

---

## 🧾 Commit-Konventionen

Empfohlenes Format (angelehnt an Conventional Commits):

feat: neue Funktion
fix: Fehlerbehebung
docs: Dokumentation
refactor: Code-Umstrukturierung
chore: Wartung, Build, Meta


Beispiele:

feat: add FreeCAD macro loader
docs: update installation guide
fix: correct batch starter path


---

## 🧮 Versionierung

Das cadweb‑Ökosystem verwendet **SemVer**:

MAJOR.MINOR.PATCH


- **MAJOR** – inkompatible Änderungen  
- **MINOR** – neue Funktionen, kompatibel  
- **PATCH** – Fehlerbehebungen  

---

## 🔧 Templates

Im Ordner `/templates` findest du:

- README‑Vorlagen  
- CHANGELOG‑Vorlagen  
- Lizenz‑Vorlagen  
- Standard‑Ordnerstrukturen  
- Issue‑ und PR‑Templates  

Diese Vorlagen dienen als Startpunkt für jedes neue cadweb‑Repository.

---

## 🧑‍💻 Maintainer

**Uwe B. Dönges (WebCAD)**  
Architekt des cadweb‑Ökosystems und Entwickler modularer Automatisierungs‑Workflows.

---

## 📬 Kontakt

Fragen, Ideen oder Feedback:  
**uwe.doenges@webcad.de**
