# Software Factory auf dem Mac mini (idefix)

Die Factory zieht vom Hostinger-VPS auf den Mac mini `idefix`. Sie läuft dort in einer Ubuntu-VM (Lima). `setup.sh` und der Runner bleiben unverändert, die VM verhält sich wie der VPS.

| | Wert |
|---|---|
| Mac | `idefix`, 15 Kerne, 24 GB RAM, macOS 27.2.1 |
| VM | Lima 2.3.1, Ubuntu 24.04 (arm64), Name `factory`, 12 Kerne, 14 GB RAM, 120 GB Platte. Bleiben 10 GB für macOS und den Mac-Runner (Xcode, Gradle, Simulator, Emulator) |
| Abschottung | keine Ordner des Macs in der VM (`--mount-none`). Code aus PRs läuft in Containern in der VM |
| Start | die VM startet mit dem Mac (`limactl autostart --condition=boot`), der Runner mit der VM (`systemd`) |
| Übernommen vom VPS | `config.json` (Repos, Board 2, Einstellungen), Testszenarien, Zustand der Issues, Messwerte |
| Neu erzeugt | Claude-Token, GitHub-Anmeldung |
| Später in derselben VM | GitHub-Runner `ci-pr` und `ci-trusted` von Bordcrew (`bordcrew/docs/setup/CI-VM.md`, Entscheidung 2026-12-13). Teilen sich die 14 GB mit den Aufträgen |

Es darf immer nur **eine** Factory laufen. Sonst bearbeiten beide dieselben Issues.

Wo welcher Befehl läuft:

| Kürzel | Ort | So hinkommen |
|---|---|---|
| **Laptop** | dein Laptop | Terminal |
| **idefix** | Mac mini, Konto `kaeptnslow` | `ssh idefix` |
| **VM** | Ubuntu-VM, als root | `ssh idefix`, dann `limactl shell factory`, dann `sudo -i` |
| **VPS** | Hostinger-VPS | `ssh root@72.61.92.137` |

---

## 1. VM anlegen (idefix)

```sh
brew install lima
limactl create --name=factory --cpus=12 --memory=14 --disk=120 --mount-none --containerd=none \
  --set '.portForwards += [{"guestPortRange": [4001, 4005], "hostIP": "0.0.0.0"}]' \
  template:ubuntu-24.04
limactl start factory
limactl autostart enable --condition=boot factory
```

`autostart` fragt einmal nach dem Passwort (`sudo`).

Prüfen:

```sh
limactl list
limactl shell factory -- uname -m
limactl shell factory -- ls /Users
```

Soll:

- `limactl list` zeigt `factory` mit Status `Running`.
- `uname -m` gibt `aarch64` aus.
- `ls /Users` meldet „No such file or directory“. Dann sieht die VM keine Dateien des Macs.

## 2. Factory in der VM installieren (VM)

```sh
limactl shell factory
sudo -i
git clone https://github.com/kaeptnslow/software-factory /opt/software-factory
cd /opt/software-factory
./setup.sh
```

Das dauert beim ersten Mal einige Minuten (Docker, Bun, Job-Image).

Am Ende meldet `setup.sh`, was noch fehlt: Claude-Login, GitHub-Login, Repo. Die Factory startet noch nicht, das ist richtig so.

## 3. Zugänge eintragen

**Claude (Laptop, dann VM)**

1. Am Laptop: `claude setup-token`, im Browser bestätigen. Das Token bleibt im Laptop-Terminal stehen.
2. In der VM (als root):
   ```sh
   stty -echo; printf "Token einfügen, dann Enter und Strg+D: "; T=$(cat | tr -d '[:space:]'); stty echo; echo; printf 'CLAUDE_CODE_OAUTH_TOKEN=%s\n' "$T" > /etc/software-factory/secrets.env && chmod 600 /etc/software-factory/secrets.env && unset T && awk -F= '{print length($2) " Zeichen"}' /etc/software-factory/secrets.env
   ```
   Soll: eine Zeichenzahl über 50.

**GitHub (VM)**

```sh
gh auth login -s project
```

Antworten: `GitHub.com` → `HTTPS` → `Login with a web browser`. Den angezeigten Code am Laptop unter https://github.com/login/device eingeben.

Prüfen: `gh auth status` zeigt `kaeptnslow`, und unter den Scopes steht `project`.

## 4. Umschalten

Nur, wenn gerade kein Auftrag läuft.

**4.1 Prüfen (Laptop)**

```sh
for l in factory:checking factory:working factory:accepting; do gh issue list -R kaeptnslow/bordcrew --label "$l" --json number --jq ".[].number"; done
ssh root@72.61.92.137 'docker ps --format "{{.Names}}" | grep "^sf-" || echo "keine Factory-Container"'
```

Soll: keine Issue-Nummern und `keine Factory-Container`. Sonst warten, bis der Auftrag fertig ist.

**4.2 Factory auf dem VPS anhalten (Laptop)**

```sh
ssh root@72.61.92.137 'systemctl disable --now software-factory && systemctl is-active software-factory'
```

Soll: `inactive`.

**4.3 Einstellungen und Daten direkt in die VM übertragen (Laptop)**

Vom VPS über `idefix` in die VM, ohne Zwischendatei. Ohne `jobs/`: das sind 6,4 GB Arbeitskopien abgeschlossener Aufträge, die entstehen neu. (`limactl copy` nach `/tmp` der VM kam am 2026-12-13 nicht an, obwohl es keinen Fehler meldete.)

```sh
ssh root@72.61.92.137 'tar czf - -C /var/lib/software-factory metrics.jsonl runs scenarios state images' | ssh idefix '/opt/homebrew/bin/limactl shell factory sudo tar xzf - -C /var/lib/software-factory'
ssh root@72.61.92.137 'cat /etc/software-factory/config.json' | ssh idefix "/opt/homebrew/bin/limactl shell factory sudo sh -c 'cat > /etc/software-factory/config.json && chmod 600 /etc/software-factory/config.json'"
```

`limactl` mit vollem Pfad, weil `ssh idefix '…'` den Homebrew-Pfad nicht kennt.

**4.4 Prüfen (VM)**

```sh
jq '{repos, project, maxParallel, containerMemory, model}' /etc/software-factory/config.json
ls /var/lib/software-factory/state
```

Soll:

- `jq` zeigt `kaeptnslow/bordcrew`, Board `2`, `maxParallel` 1, `containerMemory` `6g`.
- `ls` zeigt Dateien wie `kaeptnslow__bordcrew__108.json`.

**4.5 Web-Vorschau einschalten und Factory starten (VM)**

Zugleich: 2 Aufträge parallel mit je 5 GB (2 × 5 + 1,5 Vorschau = 11,5 von 14 GB). Auf dem VPS war es 1 × 6 GB. Abfrage neuer Issues alle 3 Minuten (`pollSeconds` 180, auf dem VPS 300), gesetzt am 2026-12-13. Seit 2026-12-14 wieder 1 Auftrag (`maxParallel` 1): mehr Platz für GitHub-Runner und Mac-Runner, Vergleich der Laufzeiten. Umstellen: `jq ".maxParallel = 1"` statt der Zeile unten, dann `systemctl restart software-factory`.

Die Vorschau läuft ohne HTTPS unter `http://idefix.netz.kaeptnslow.de:4001`. Erreichbar ist sie nur für Geräte im eigenen Netz (Laptop, iPhone), der Weg dorthin ist verschlüsselt. Login: Nutzer `factory` und das Passwort aus diesem Schritt. Was gestartet wird, steht im Projekt unter `.factory/setup.json` → `preview`; Bordcrew startet dort die Web-Demo.

```sh
PW=$(openssl rand -base64 18 | tr -d '/+=' | cut -c1-16)
jq --arg pw "$PW" '.preview = {host: "idefix.netz.kaeptnslow.de", password: $pw, max: 1} | .maxParallel = 2 | .containerMemory = "5g"' /etc/software-factory/config.json > /root/config.neu && install -m 600 /root/config.neu /etc/software-factory/config.json && rm /root/config.neu
unset PW
jq -r .preview.password /etc/software-factory/config.json
systemctl restart software-factory
sleep 20
journalctl -u software-factory -n 30 --no-pager
```

Soll: Im Log steht keine Zeile mit `error`.

Das angezeigte Passwort im Passwortmanager speichern (Eintrag „Factory-Vorschau“, Nutzer `factory`).

Voraussetzungen außerhalb der VM:
- Zugriffsregel in Headscale für die Ports 4001–4005 (`bordcrew/docs/setup/headscale/policy.json`, ausrollen nach `bordcrew/docs/setup/MAC-MINI.md` Abschnitt 7).
- Ist die macOS-Firewall auf `idefix` an (`/usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate`), Lima freigeben:
  ```sh
  sudo /usr/libexec/ApplicationFirewall/socketfilterfw --add "$(readlink -f "$(which limactl)")"
  sudo /usr/libexec/ApplicationFirewall/socketfilterfw --unblockapp "$(readlink -f "$(which limactl)")"
  ```

Prüfen, sobald eine Vorschau läuft (die Factory nennt den Link im PR): Link am Laptop öffnen, mit `factory` und dem Passwort anmelden.

**4.6 Probelauf**

Ein kleines Issue mit Label `factory` anlegen oder auf den nächsten Auftrag warten. Soll: Das Board wechselt auf „In Prüfung“, und das Log in der VM (`journalctl -u software-factory -f`) zeigt den Lauf.

## 5. VPS aufräumen

Nach einer Woche ohne Probleme. Web und Headscale bleiben auf dem VPS.

```sh
ssh root@72.61.92.137
gh auth logout
rm /etc/software-factory/secrets.env
rm -rf /var/lib/software-factory/jobs
docker image rm software-factory-job:latest
```

Das alte Claude-Token verliert damit seinen Speicherort, es bleibt aber gültig, bis es abläuft. Zurück auf den VPS geht es bis zu diesem Schritt mit `systemctl enable --now software-factory`, vorher die Factory in der VM anhalten.

## 6. Betrieb

| Aufgabe | Befehl (idefix) |
|---|---|
| Log ansehen | `limactl shell factory sudo journalctl -u software-factory -f` |
| Laufende Einstellungen | `limactl shell factory sudo sh -c 'jq "{repos, maxParallel, containerMemory, vorschau: .preview.host}" /etc/software-factory/config.json; systemctl is-active software-factory; journalctl -u software-factory -o cat --no-pager | grep runner:started | tail -1'`. Maßgeblich ist die letzte Zeile `runner:started` |
| Nach `brew upgrade lima` | Firewall-Freigabe erneuern (neuer Pfad unter `Cellar`): Befehl aus 4.5 „Voraussetzungen außerhalb der VM“ |
| Neue Fassung der Factory übernehmen | `limactl shell factory sudo factory-rollout` |
| Messwerte | `limactl shell factory sudo factory-stats` |
| Factory anhalten | `limactl shell factory sudo systemctl stop software-factory` |
| VM neu starten | `limactl stop factory && limactl start factory` |
| Neustart des Macs | `sudo fdesetup authrestart`. Die VM startet danach von selbst |
| Platz in der VM | `limactl shell factory df -h /`; alte Arbeitskopien: `limactl shell factory sudo rm -rf /var/lib/software-factory/jobs/*` (nur, wenn kein Auftrag läuft) |

Nach einem Stromausfall startet der Mac, wartet aber auf das FileVault-Passwort. Erst danach starten die VM und die Factory.
