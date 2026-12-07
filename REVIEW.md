# Review-Regeln

Diese Datei steuert nur Code-Reviews. Projektwissen gehört in CLAUDE.md oder in die Doku.
Der Teil zwischen den beiden Marken kommt aus einer gemeinsamen Vorlage und wird dort gepflegt. Die Regeln dieses Projekts stehen darunter.

<!-- gemeinsam:anfang -->
## Was Important heißt

Important ist ein Fund nur, wenn die Änderung eines davon tut:

- Sie bricht Verhalten oder liefert falsche Ergebnisse.
- Sie verliert, verfälscht oder legt Daten offen.
- Sie verhindert Start, Deployment oder ein Zurückrollen.
- Sie schwächt Anmeldung, Berechtigung oder Eingabeprüfung.

Für die Prüfungen unter „Immer prüfen“ gilt dasselbe Maß, außer eine Zeile nennt den Schweregrad selbst. Stil, Benennung, Umbauvorschläge und fehlende Kommentare sind höchstens Nit.

## Belege

Jeder Fund nennt Datei und Zeile. Eine Aussage über Verhalten stützt sich auf eine Stelle im Code und nicht auf einen Namen.

## Nits begrenzen

Höchstens fünf Nits je Review. Gibt es mehr, bleiben die fünf mit dem größten Nutzen.

## Nicht melden

Sicherheitsprobleme, Geheimnisse und echte personenbezogene Daten sind davon ausgenommen. Sie werden immer gemeldet, auch in diesen Dateien.

- Formatierung und Stil, die `.editorconfig` oder ein Formatierer regeln
- Generierte und binäre Dateien: Lockfiles, gebaute Bundles, Snapshots, Bilder, Schriften, PDFs
- Fremden Code, der unverändert im Repo liegt, etwa Bibliotheken unter `wwwroot/lib` oder `vendor`
- Aufräumvorschläge für Code, den die Änderung nicht anfasst
- Von EF erzeugte `*.Designer.cs` und `*ModelSnapshot.cs` unter `Migrations`. Der handgeschriebene Teil einer Migration bleibt im Review.
- Minifizierte Dateien und Source-Maps: `*.min.js`, `*.min.css`, `*.map`

## Immer prüfen

- Der Diff enthält kein Kennwort, kein Token, keinen Schlüssel und keinen Connection-String mit Zugangsdaten. Das gilt auch für auskommentierte Zeilen, Beispiele, Tests und Doku.
- Neue Protokollzeilen enthalten keine personenbezogenen Daten und keine Geheimnisse.
- Neue Endpunkte, Seiten und Handler prüfen Anmeldung und Berechtigung. Wer einen Datensatz über eine Id aus der Anfrage lädt, prüft, dass er dem Aufrufer gehört.
- Kein leerer `catch` und keine verschluckte Ausnahme. Wo ein Fehler bewusst nicht weitergereicht wird, steht er mit Kontext im Protokoll.
- Hat das Repo Tests und ändert der Diff Logik, enthält er einen Test, der die geänderte Stelle abdeckt. Gelöschte oder abgeschwächte Tests sind Important, wenn der Diff keinen Grund nennt.
- Ändert der Diff ein Entity oder den `DbContext`, liegt die passende Migration im selben Diff.
- `DropColumn`, `DropTable`, `RenameColumn`, `RenameTable` und ein verengendes `AlterColumn` in einer Migration sind Important. Der Fund nennt Tabelle und Spalte.
- Eine Migration, die schon auf dem Standard-Branch liegt, wird nicht nachträglich geändert.
- SQL entsteht nie durch Verkettung oder Interpolation von Eingaben. Das betrifft `FromSqlRaw`, `ExecuteSqlRaw` und eigenes `SqlCommand`.
- Kein `.Result`, `.Wait()` oder `GetAwaiter().GetResult()` auf Tasks in Anfragen und Hintergrundjobs.
- Text aus Daten oder Eingaben wird nie ungefiltert zu HTML. Das betrifft `innerHTML`, `dangerouslySetInnerHTML`, `{@html}`, `Html.Raw` und Client-Templates ohne Kodierung.
- Ändert der Diff die Form einer API-Antwort, zieht der Code mit, der sie liest.
<!-- gemeinsam:ende -->

## In diesem Projekt

### Important hier

- Falsche Summen, Zeiträume oder Zeitzonen in `ReportService`, `ReportsApi` und den Exporten nach xlsx und pdf. Stunden und Beträge je Kunde und Monat gehen in die Abrechnung.
- Offene Daten: Ein Endpunkt unter `/api` antwortet ohne gültigen `X-Api-Key`, oder die `AutoLoginMiddleware` wird von außen erreichbar. Sie meldet bei genau einem Benutzer jeden Besucher an.
- Datenverlust: `Program.cs` fährt beim Start `MigrateAsync` gegen die echte Datenbank.

### Nicht melden

- `TIROTime/.specify/**`, `TIROTime/.claude/commands/speckit.*.md`, `.idea/**`
- Abweichungen von `TIROTime/.specify/constitution.md`. Die Datei ist eine Vorlage und beschreibt nicht den Stand.
- `PackageReference` mit `Version`. Das Central Package Management bricht dafür den Build.

### Immer prüfen

- Endpunkte unter `src/TiroTime.Web/Api/` mit `.AllowAnonymous()` prüfen den Schlüssel über `ApiHelpers.HasValidApiKey` vor dem ersten Datenbankzugriff. `/api/reports/*` lehnt auch ohne konfigurierten Schlüssel mit 401 ab.
- Jede Abfrage auf `TimeEntries` und `RecurringTimeEntries` in `src/TiroTime.Infrastructure/Services/` filtert auf `UserId == userId`. Seiten nehmen die Id aus `ICurrentUserService`, nie aus Formular oder Query.
- Zeiten aus Eingaben werden mit `DateTime.SpecifyKind(…, DateTimeKind.Local).ToUniversalTime()` gespeichert und mit `ToLocalTime()` angezeigt.
- Summen von `TimeSpan` für Tag, Woche, Monat und Projekt werden nie mit `hh\:mm` formatiert, sondern mit `(int)TotalHours` und `:mm`. Sonst fehlen die Stunden ab 24.
- Änderungen an der `AutoLoginMiddleware` oder am Port-Mapping in `docker-compose*.yml` machen die App nicht über den eigenen Rechner hinaus erreichbar. `/api` und `/health` bleiben in `ShouldSkip`.
- In Berichtsabfragen ist `EndDate` der letzte Tag inklusiv, weil `LoadEntriesAsync` selbst einen Tag draufrechnet. Laufende Timer mit `IsRunning` bleiben draußen.
