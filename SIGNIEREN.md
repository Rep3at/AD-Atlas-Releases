# Signieren mit Freigabe

Ein Update von AD Atlas gilt nur mit gültiger Signatur. Der Schlüssel dafür liegt in der geschützten Umgebung `release` dieses
Repositorys. Der Workflow [Signieren](.github/workflows/signieren.yml) kommt erst nach einer Freigabe von Hand an ihn heran.

## Einmalig einrichten

Vor dem ersten Release mit diesem Ablauf (2.28.0), in dieser Reihenfolge:

1. **Umgebung anlegen:** *Settings › Environments › New environment*, Name genau `release`.
2. **Freigabe verlangen:** *Required reviewers* anhaken und das eigene Konto eintragen. *Prevent self-review* bleibt aus, sonst kann
   der Besitzer die eigenen Läufe nicht freigeben.
3. **Administratoren einschließen:** *Allow administrators to bypass configured protection rules* abschalten.
4. **Nur main:** bei *Deployment branches and tags* „Selected branches and tags“ wählen und `main` eintragen.
5. **Schlüssel eintragen:** unter *Environment secrets* das Secret `UPDATE_SIGNING_KEY` anlegen, Inhalt der Datei
   `update-signing-key.pem` samt der Zeilen `BEGIN` und `END`. Nicht als *Repository secret*, dort gilt die Freigabe nicht.
6. **Veröffentlichte Dateien festschreiben:** *Settings › General*, Abschnitt *Releases*, *Enable release immutability* anhaken.
   Danach kann niemand die Dateien eines veröffentlichten Releases austauschen. Das gilt nur für künftige Releases.
7. **Nach dem ersten erfolgreichen Release:** im privaten Repository unter *Settings › Secrets and variables › Actions* das alte
   Secret `UPDATE_SIGNING_KEY` löschen. Erst dann schützt die Freigabe wirklich.

`RELEASES_TOKEN` im privaten Repository bleibt, wie es ist: nur dieses Repository, nur *Contents: Read and write*. Es darf **nicht** das
Recht *Workflows* bekommen, sonst könnte es den Signierablauf selbst ändern.

Was die Freigabe nicht verhindert: Mit einem gestohlenen `RELEASES_TOKEN` ließe sich ein eigenes, unsigniertes Release anlegen. Die App
nimmt so ein Update nicht an, wer AD Atlas zum ersten Mal von Hand herunterlädt, sieht den Unterschied aber nicht.

## Bei jedem Release

1. Der Merge der neuen Version im privaten Repository baut die Pakete und legt hier einen Entwurf ohne Signaturen an.
2. Unter *Actions › Signieren* wartet ein Lauf auf Freigabe. Seine Zusammenfassung nennt die SHA-256-Werte der Dateien
   und den Text des Releases.
3. Mit der Zusammenfassung des Release-Laufs im privaten Repository vergleichen, dann *Review deployments › Approve and deploy*.
4. Der Workflow signiert, prüft die Signatur gegen den Schlüssel der App und veröffentlicht.

Startet der Lauf nicht von selbst: *Actions › Signieren › Run workflow*, Version eintragen. Ablehnen oder Liegenlassen veröffentlicht
nichts und hält spätere Versionen nicht auf. Bricht ein freigegebener Lauf ab, einfach neu starten. Den Entwurf kann man dann unter *Releases* löschen.
