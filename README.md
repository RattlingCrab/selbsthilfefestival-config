# Selbsthilfefestival — Betriebskonfiguration

Wie die Seiten des Selbsthilfefestivals auf dem Server laufen: Stacks, Reverse Proxy, Umgebungsvariablen. **Betrieb, nicht Inhalt** — die Seiten selbst liegen in eigenen Repos.

> **Hier gehören keine Secrets hinein.** Passwörter und Webhook-URLs stehen in der Stack-Umgebung in Portainer. Dieses Repo dokumentiert nur, *welche* Variablen es gibt und was sie bewirken.

---

## Was wo liegt

| Repo | Inhalt | Image |
|---|---|---|
| `selbsthilfefestival-website` | Festivalseite 2026 | `ghcr.io/rattlingcrab/selbsthilfefestival-website` |
| `selbsthilfefestival-placeholder` | Platzhalterseite danach | `ghcr.io/rattlingcrab/selbsthilfefestival-placeholder` |
| `selbsthilfefestival-config` | **dieses Repo** — Betrieb | — |
| `lagh-selbsthilfe-festival` | Konzepte, Recherche, Designsystem | — |

```
stacks/
├── festival.yml         Portainer-Stack der Festivalseite
└── placeholder.yml      Portainer-Stack der Platzhalterseite
proxy/
└── Caddyfile.beispiel   Vorlage für den Reverse Proxy
.env.example             Welche Variablen es gibt
```

Die `docker-compose.yml` in den Seiten-Repos ist nur eine Vorlage für lokale Tests. **Was auf dem Server läuft, steht hier.**

---

## Der Passwortschutz

Die Festivalseite soll gebaut, deployt und angesehen werden können, **bevor** sie öffentlich ist. Dafür gibt es einen Schalter.

**Solange `SITE_PASSWORT` gesetzt ist:**

- die Seite verlangt Basic Auth
- `X-Robots-Tag: noindex, nofollow`
- `robots.txt` sperrt alle Suchmaschinen

**Ist die Variable leer:** Die Seite ist offen und indexierbar.

Der Schalter greift **beim Containerstart**, nicht beim Build. Zum Livegang genügt es, die Variable zu leeren und den Stack neu zu starten — kein neues Image, kein Release, keine Codeänderung.

### Warum im Container und nicht im Proxy

Der Schutz sitzt bewusst im Container, nicht in Caddy. So hängt er am Image und geht bei einer Proxy-Änderung nicht versehentlich verloren. Wer den Container irgendwo anders startet, bekommt den Schutz mit.

### Was vom Schutz ausgenommen ist

| Pfad | Warum |
|---|---|
| `/healthz` | Sonst gälte der Container als ungesund und die Deploy-Pipeline würde scheitern |
| `/robots.txt` | Suchmaschinen müssen sie lesen können, um die Sperre zu befolgen |

### Grenzen

Basic Auth ist ein **Sichtschutz, kein Sicherheitsmechanismus**. Er hält Suchmaschinen und zufällige Besucher fern. Das Passwort geht bei jedem Aufruf über die Leitung — hinter HTTPS unkritisch, ohne HTTPS wertlos. Für unveröffentlichte Programmentwürfe ist das angemessen; für echte Geheimnisse wäre es das nicht.

---

## Runbook

### Erstmalige Einrichtung

1. In Portainer einen Stack anlegen, Inhalt aus `stacks/festival.yml`.
2. In der Stack-Umgebung setzen:
   - `IMAGE_TAG=prod`
   - `SITE_BENUTZER=festival`
   - `SITE_PASSWORT=<Passwort ausdenken>`
3. Stack starten, `docker logs vbk_lagh_festival` prüfen — dort steht, ob der Schutz aktiv ist.
4. Im Repo `selbsthilfefestival-website` das Secret `PORTAINER_WEBHOOK_URL` und die Variable `DEPLOY_HEALTH_URL` setzen.
5. Reverse Proxy nach `proxy/Caddyfile.beispiel` einrichten.

### Ein Update ausrollen

Passiert von selbst: Release-PR mergen → Tag → Image → Webhook → Rollout. Nichts zu tun.

Von Hand:

```bash
docker compose pull && docker compose up -d
```

### Passwort ändern

`SITE_PASSWORT` in der Stack-Umgebung ändern, Stack neu starten. Kein Redeploy nötig.

### Livegang — die Seite öffentlich schalten

1. **Vorher prüfen:** Alle Platzhalter auf der Seite gefüllt? Impressum und Datenschutz gegengelesen? Anmeldung getestet?
2. `SITE_PASSWORT` in der Stack-Umgebung **leeren**.
3. Stack neu starten.
4. Im Log prüfen: `[schutz] Kein Passwort gesetzt - Seite ist oeffentlich.`
5. `https://<domain>/robots.txt` aufrufen — muss jetzt `Allow: /` zeigen.
6. Aufruf ohne Anmeldedialog gegenprüfen, am besten in einem privaten Fenster.

### Nach dem Festival auf die Platzhalterseite umstellen

1. Stack aus `stacks/placeholder.yml` anlegen und starten.
2. Im Reverse Proxy `reverse_proxy` auf `127.0.0.1:8084` ändern, dann `sudo systemctl restart caddy`.
3. Festival-Stack laufen lassen oder stoppen — das Image bleibt in der Registry und ist jederzeit zurückholbar.

### Rollback

`IMAGE_TAG` in der Stack-Umgebung auf eine feste Version setzen (z. B. `0.3.1`), Stack neu starten. Die Versionen stehen als Tags in der GitHub-Registry.

---

## Prüfliste vor dem Livegang

- [ ] Domain zeigt auf den Server, Zertifikat steht
- [ ] Alle Platzhalter auf der Seite gefüllt
- [ ] Impressum und Datenschutzerklärung juristisch gegengelesen
- [ ] Anmeldung getestet — mit Tastatur und mit Screenreader
- [ ] Test mit Menschen aus den Mitgliedsverbänden gelaufen
- [ ] `SITE_PASSWORT` geleert und Stack neu gestartet
- [ ] `robots.txt` zeigt `Allow: /`
- [ ] Seite ohne Anmeldedialog erreichbar
- [ ] `/healthz` antwortet mit `ok`
