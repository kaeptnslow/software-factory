---
name: to-factory
description: Hand an approved feature spec to the Software Factory by creating a GitHub issue with the factory label that points to the spec. Use after /write-spec; commits and pushes the working state first.
argument-hint: "PROJ-X"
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

3. **Doppelte Übergabe vermeiden:** `gh issue list --label factory --state open --search "<PROJ-X> in:title" --json number,title`. Gibt es schon ein offenes Issue, dessen Link zeigen und abbrechen.

4. **Issue anlegen:**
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

5. **Rückmeldung an den Nutzer:** Issue-Link und der Hinweis, dass die Factory es innerhalb einer Minute übernimmt. Fortschritt über die Labels am Issue bzw. das Board.
