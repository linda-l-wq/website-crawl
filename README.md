# website-crawl
SEO-Audit
# Multi-Page SEO Crawler (Google Colab)

Ein Python-Skript für **Google Colab**, das Webseiten bzw. Unterseiten innerhalb eines Zielpfads crawlt, zentrale OnPage- und Struktur-Signale prüft und die Ergebnisse als farblich formatierte **SEO-Matrix (`.xlsx`)** direkt in **Google Drive** speichert.

## Features

- **Interaktives Setup in Colab:** Abfrage von Kunden-/Projektname, Ziel-URL (inkl. Normalisierung ohne Hash/Trailing Slash) und maximaler Seitenzahl (Standard: `10`).
- **Pfad- & Domain-gefiltertes Crawling:** Folgt internen Links derselben Domain, die auf dem angegebenen Zielpfad liegen, und ignoriert Anker-/Spezial-Links sowie gängige Dateiendungen (z. B. `.pdf`, `.jpg`, `.png`, `.zip`, `.webp`).
- **Geprüfte SEO- & Struktur-Kriterien je URL:**
  - HTTP-Statuscode (inkl. spezieller Kennzeichnung bei `404`)
  - Antwort-/Ladezeit (`<= 2,0 Sek.` vs. Warnung)
  - Meta-Title (Vorhandensein & Zeichenlänge im Zielbereich `40–60` Zeichen)
  - Meta-Description (Vorhandensein & Zeichenlänge im Zielbereich `140–160` Zeichen)
  - H1-Prüfung (genau eine H1 vs. fehlend/mehrfach) & Überschriften-Hierarchie (`H1` -> `H2` -> `H3` ohne Level-Sprünge)
  - Wortanzahl (inkl. Warnung bei unter `300` Wörtern)
  - Bilder & `alt`-Attribute (Anzahl, fehlende `alt`-Texte, Dateinamen-Beispiele)
  - Strukturierte Daten (`application/ld+json` auf Valides JSON & `@type` geprüft, inkl. Fehlererkennung bei defekten Blöcken)
- **Formatierter Excel-Export in Google Drive:** Erstellt `SEO_Berichte/SEO_Report_<Kundenname>.xlsx` mit Header-Styling, angepassten Spaltenbreiten, Zeilenumbruch, AutoFilter und Ampel-Farbcodierung (`✅`, `⚠️`, `❌`).

## Voraussetzungen

- Ein **Google-Konto** mit Zugriff auf **Google Colab** und **Google Drive**.
- Folgende Python-Pakete (in Colab meist bereits vorinstalliert):
  - `beautifulsoup4`
  - `requests`
  - `pandas`
  - `openpyxl`

## Schnellstart in Google Colab

1. Skript in ein **Google Colab Notebook** kopieren.
2. Falls nötig, Abhängigkeiten installieren:
   ```bash
   !pip install beautifulsoup4 requests pandas openpyxl
