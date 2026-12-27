# Styleguide für Lehr-Notebooks und Dokumentation (Deutsch)

Dieser Styleguide gilt für alle Notebooks und Dokumente in diesem Repository. `CLAUDE.md` bindet ihn per Import ein.

## Sprache
- Erklärtexte, Markdown-Zellen, Kommentare und Ausgabetexte (`print`) sind auf Deutsch.
  - Code, Bezeichner und Inline-Code in Backticks bleiben unverändert.
  - Etablierte Fachbegriffe bleiben englisch (z. B. Model, Field, Validator, Serializer, Alias, Default-Wert, Annotated Type, Strict Mode, Coercion). Daraus wird in deutschen Texten kein Denglisch-Mix gebaut.

## Ansprache
- Keine direkte Anrede („Sie“, „du“, „Beachten Sie“, „Wie Sie sehen können“, „Lassen Sie uns“, „Vergessen Sie nicht“).
  - Stattdessen sachlich und neutral formulieren: Aussagesätze, Passiv oder „wir“ als gemeinsame Perspektive („Testen wir …“, „Wir prüfen …“).
  - Beispiel: „Wie Sie sehen können, schlägt die Validierung fehl.“ → „Die Validierung schlägt fehl.“
  - Hinweise beginnen mit „Hinweis:“ statt mit einem Imperativ.

## Erklärstil (nach Real Python, auf Deutsch)
Die Texte folgen dem Stil der Tutorials von Real Python: Sie führen Schritt für Schritt durch das Thema, statt Regeln nur aufzuzählen.
- **Motivation zuerst:** Ein Abschnitt beginnt mit der Frage oder dem Problem, das er löst („Wie verhindert Pydantic, dass ein `str` im `int`-Feld landet?“), danach folgt die Antwort.
  - **Warum nur, wo es hilft:** Ein Grund steht dort, wo ein Leser sonst etwas falsch versteht oder sich wundert, und er passt in einen Satz („Der Validator läuft nach der Typkonvertierung, weil er den bereits geparsten Wert prüfen soll“). Bei Selbstverständlichem entfällt er.
  - **Kleine Schritte:** Abläufe stehen als nummerierte Liste, jeweils mit einem Gedanken pro Schritt. Kurze Sätze, kurze Absätze.
  - **Konkret vor abstrakt:** Erst das Beispiel und die Beobachtung, dann der Fachbegriff. Bilder wie „Bauplan“ und „Behälter“ sind erlaubt, wenn sie das Verständnis erleichtern.
  - **Zwischenfazit:** Nach einem Gedankenschritt fasst ein Satz zusammen („Kurz gesagt: Das Model beschreibt die Daten, die Instanz hält sie.“).
  - **Gesprächiger, aber ohne direkte Anrede:** Der Ton ist freundlich und erklärend. Statt „du“ steht „wir“ oder eine sachliche Formulierung (siehe Ansprache).

## Aufbau eines Notebooks
Jedes Notebook ist knapp gerahmt, damit es nicht überladen wirkt.
- **Lernziele am Anfang:** Die einleitende Markdown-Zelle endet mit ein bis drei Stichpunkten „Danach ist klar, …“ und, falls nötig, einem Satz zu den Voraussetzungen („Voraussetzung: Kapitel 02 …“). Mehr nicht.
- **Praxisbeispiel in den Project-Notebooks:** Das realistische Beispiel (etwa eine API-Eingabe, eine Konfiguration oder ein Datensatz aus einer Datei) liegt in den Notebooks `Project` und `Project Solution` am Kapitelende. Einzelne Notebooks brauchen kein eigenes Praxisbeispiel.
  - Ausnahme: `02 - Creating a Pydantic Model` enthält ein kleines Praxisbeispiel am Ende, weil das `Project` erst am Kapitelende folgt.
- **Zusammenfassung am Ende:** Die letzte Markdown-Zelle fasst die wichtigsten Punkte in drei bis fünf Stichpunkten zusammen. Optional folgt ein Verweis auf das nächste Notebook oder auf die Pydantic-Dokumentation.

## Erklärungen zu Code
- Einfache Erklärungen stehen als **Inline-Kommentare** (`#`) direkt in der Code-Zelle, nicht in einer eigenen Markdown-Zelle. Das spart Platz.
  - Ein Kommentar steht über der Zeile oder am Zeilenende und umfasst ein bis zwei Sätze („`type(...)` bestätigt: Das Ergebnis ist ein gewöhnliches `dict`.“).
  - Er klingt wie ein kurzer Satz in einem Tutorial, nicht wie ein Etikett: Er sagt, was die Zeile zeigt oder bestätigt, und bindet das Warum bei Schlüsselstellen (Validierungsreihenfolge, Coercion, Fehlerverhalten, Rückgabewerte) in den Satz ein, etwa „`print` gibt echte Zeilenumbrüche aus, sonst stünde `\n` im Text.“
  - Starre Muster wie „Warum: …“, „Hinweis: …“ oder „Ergebnis: …“ am Kommentaranfang entfallen, ebenso das Präfix „Was der Code macht:“. Ein Kommentar wiederholt auch nicht bloß die Ausgabe.
  - Kommentare verraten keine Antwort auf eine Vorhersagefrage. Die Auflösung steht dann in der `<details>`-Zelle (siehe unten).
- Bei komplexen Abläufen (mehrere Schritte, Tabelle nötig), bei Auflösungen von Vorhersagefragen und bei Zwischenfazits („Kurz gesagt: …“) steht weiterhin eine Markdown-Zelle direkt **über** der Code-Zelle. Sie beginnt mit **„Was der Code macht:“** und steht eingeklappt in einem `<details>`-Block (`<summary>Erklärung anzeigen</summary>`, danach eine Leerzeile, dann der Text), damit zuerst selbst nachgedacht werden kann:

    ```
    <details>
    <summary>Erklärung anzeigen</summary>

    **Was der Code macht:** …
    </details>
    ```
- Bei Schlüsselstellen (z. B. Coercion vs. Strict Mode, Reihenfolge von `before`/`after`-Validatoren, Alias bei Input vs. Output, Mutation vs. Revalidierung, `model_dump` mit `exclude_unset`) steht vor der Code-Zelle eine kurze Vorhersagefrage („Was gibt das aus?“). Sie steht entweder am Ende der einleitenden Markdown-Zelle des Abschnitts (als **„Vorhersage:“**) oder in einer eigenen Markdown-Zelle.
- Der Fließtext in den Markdown-Zellen bleibt gesprächig und in zusammenhängender Prosa (siehe Erklärstil). Durch die Inline-Kommentare wird er nicht knapper: Motivationsfragen, Überleitungen und Zwischenfazits tragen weiter den Erzählfluss.

## Technik
- Nur den Text ändern, nicht die Struktur: Zell-IDs, Metadaten, Outputs und das JSON-Format (Einrückung, Zeilenumbrüche) bleiben erhalten, damit der Git-Diff minimal ist. Neue Zellen (Vorhersagefragen) bekommen eine eigene `id`.
  - Nach Änderungen prüfen, ob keine englischen Reste oder Anredeformen übrig sind (z. B. per `grep`).
  - Nicht committen, ohne zu fragen.
