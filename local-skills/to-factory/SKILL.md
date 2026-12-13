---
name: to-factory
description: Hand an approved feature spec to the Software Factory by creating a GitHub issue with the factory label that points to the spec. Use after /write-spec; commits and pushes the working state first.
argument-hint: "PROJ-X [nach #N …]"
user-invocable: true
disable-model-invocation: true
---

# An die Software Factory übergeben

Übergibt eine fertige, vom Menschen abgenommene Spec an die Software Factory.

## Schritte

1. **Spec finden:** `ls -d features/<PROJ-X>-*/` → darin muss `spec.md` liegen. Gibt es keine, abbrechen: „Für <PROJ-X> gibt es noch keine Spec. Erst `/write-spec`."

2. **Prüfen, dass die Spec auf GitHub liegt.** Die Factory liest sie vom Standard-Branch, nicht von deinem Rechner.
   - Standard-Branch: `gh repo view --json defaultBranchRef --jq .defaultBranchRef.name`
   - `git fetch origin` und prüfen, dass `spec.md` auf `origin/<standard-branch>` identisch ist: `git diff --quiet origin/<standard-branch> -- features/<ordner>/spec.md`
   - Vor der Übergabe immer committen und pushen, ohne Rückfrage: `git status --short`, zugehörige Änderungen (Spec, Doku, Code) committen, `git push` auf den Standard-Branch, danach `git fetch origin && git status -sb` → kein `ahead`. Geheimnisdateien nie committen. Dateien, die nicht zur Übergabe gehören, liegen lassen und in der Rückmeldung nennen.
   - Liegt der lokale Branch nicht auf dem Standard-Branch: abbrechen und sagen, welcher Branch aktiv ist.

3. **Vorgänger bestimmen.** Die Factory startet den Bau erst, wenn alle Vorgänger (GitHub-Beziehung „Blocked by“) als erledigt geschlossen sind; bis dahin steht das Issue auf `factory:blocked` „Wartet auf Vorgänger“. Die Prüfung der Spec läuft sofort.
   - Vorgänger aus den Argumenten: `nach #179`, mehrere mit Komma (`nach #179, #182`).
   - Offene Factory-Aufträge lesen: `gh issue list --label factory --state open --json number,title,labels`. Berührt einer davon dasselbe Feature (gleiche `<PROJ-X>` im Titel) oder dieselben Bereiche laut Spec (z. B. `web/`, dieselben Screens): als Vorgänger vorschlagen, mit Begründung in einem Satz. Ohne Bestätigung keinen Vorgänger setzen, den nicht das Argument nennt.
   - **Doppelte Übergabe:** Gibt es schon ein offenes Issue mit `<PROJ-X>` im Titel und ist es **kein** Vorgänger dieses Auftrags: Link zeigen und abbrechen. Ist es Vorgänger: weiter, der neue Auftrag wartet darauf.

4. **Spur prüfen** (nur wenn das Repo eine Web-Spur hat: Datei `.github/workflows/web-auto-merge.yml` auf dem Standard-Branch). Der Meilenstein entscheidet, ob der PR von selbst mergt (`web-vX.Y`) oder der Betreiber mergt (`vX.Y`). Meilensteine setzt nur der Betreiber.
   - Mit Zeile `**Roadmap-Issue:** #<n>` in `spec.md`: `gh issue view <n> --json milestone --jq '.milestone.title // ""'`
     - leer → abbrechen: „Roadmap-Issue #<n> hat keinen Meilenstein. Er bestimmt die Spur. Setzen: `gh issue edit <n> --milestone "vX.Y"` (App) oder `"web-vX.Y"` (Web), dann erneut `/to-factory <PROJ-X>`."
     - passt nicht auf `^web-v[0-9]+\.[0-9]+$` und nicht auf `^v[0-9]+\.[0-9]+$` → abbrechen, den Titel nennen und dieselbe Anleitung geben.
     - Web-Meilenstein, aber Titel der Spec bzw. des Roadmap-Issues ohne „Web“, oder App-Meilenstein mit „Web:“ im Titel → nicht abbrechen, in der Rückmeldung als Hinweis nennen.
   - Ohne Roadmap-Issue: den Betreiber fragen, welcher Meilenstein (`vX.Y` oder `web-vX.Y`) an das neue Factory-Issue kommt; nach Schritt 5 (Issue anlegen) setzen mit `gh issue edit <neues Issue> --milestone "<titel>"`. Ohne Antwort nicht übergeben.
   - Spur merken für die Rückmeldung: `web-v…` → „Spur: Web (mergt nach grünen Tests von selbst und geht live)“; `v…` → „Spur: App (Betreiber mergt)“.

5. **Issue anlegen:**
   - Titel: `<PROJ-X>: <Feature-Name aus der Spec>`
   - Label: `factory`
   - Text:
     ```
     Spec: features/<ordner>/spec.md
     Roadmap: #<n>   ← nur wenn spec.md eine Zeile `**Roadmap-Issue:** …` hat

     <ein Satz, worum es geht, aus den User Stories>

     **Akzeptanzkriterien (Kurzfassung):**
     - AK-1: …
     - AK-2: …

     _Die Spec ist der Vertrag. Die Factory baut danach und meldet sich hier bei Fragen._
     ```
   - Befehl: `gh issue create --label factory --title "…" --body-file <datei>`
   - Danach den Issue-Typ setzen (`Feature`, bei einem Bug-Fix `Bug`), falls das Repo Typen hat: `updateIssue(input:{id, issueTypeId})` per `gh api graphql`; die Typ-IDs liefert `repository { issueTypes(first:10) { nodes { id name } } }`.
   - Hat `spec.md` eine Zeile `**Roadmap-Issue:** #<n>`: danach am Roadmap-Issue kommentieren `Factory-Auftrag: #<neues Issue>` (`gh issue comment <n> --body …`) und, falls das Repo eine Regel dafür hat (z. B. `docs/governance/roadmap-und-issues.md`), den Projekt-Status setzen. Das Roadmap-Issue bekommt nie das Label `factory`.
   - `features/INDEX.md` hier **nicht** ändern. Den Status pflegt ab jetzt die Factory in ihrem Branch.

6. **Vorgänger setzen** (nur wenn Schritt 3 welche ergab), je Vorgänger `<v>`:
   - Interne ID des Vorgängers: `gh api repos/<owner>/<repo>/issues/<v> --jq .id`
   - Beziehung: `gh api -X POST repos/<owner>/<repo>/issues/<neues Issue>/dependencies/blocked_by -F issue_id=<id>`
   - Prüfen: `gh api repos/<owner>/<repo>/issues/<neues Issue>/dependencies/blocked_by --jq '.[].number'` → listet jeden Vorgänger. (`issue_dependencies_summary` zieht erst nach einigen Sekunden nach und zeigt direkt nach dem Setzen oft noch 0.)

7. **Rückmeldung an den Nutzer:** Issue-Link und der Hinweis, dass die Factory es innerhalb einer Minute übernimmt. Fortschritt über die Labels am Issue bzw. das Board.
   Mit Web-Spur (Schritt 4) zusätzlich die Zeile mit Meilenstein und Spur, z. B. „Meilenstein `web-v0.4` → Spur: Web (mergt nach grünen Tests von selbst und geht live)“, und Hinweise aus Schritt 4.
   Mit Vorgängern zusätzlich: „Wartet auf #<v>. Der Bau startet von selbst, sobald der PR von #<v> gemergt ist.“
