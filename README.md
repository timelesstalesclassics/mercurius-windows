## Mercurius für Windows

Schlanke E-Mail mit Tastatur und Maus: IMAP und SMTP, **nur verschlüsselt** (TLS oder STARTTLS, das
Zertifikat des Servers wird geprüft). Lesen, antworten, weiterleiten, Anhänge, mehrere Konten,
Ordner, Suche über Claude. Windows 10 (ab 1809) oder 11, 64 Bit, keine Administratorrechte.

### Installieren und aktualisieren

In **PowerShell** (Startmenü → „PowerShell“) eingeben:

```powershell
irm https://github.com/timelesstalesclassics/mercurius-windows/releases/latest/download/installieren.ps1 | iex
```

Das Skript lädt die neueste Version, prüft ihre SHA-256-Prüfsumme und legt sie nach
`%LOCALAPPDATA%\Programs\Mercurius` – mit Startmenü-Eintrag und Eintrag unter
*Einstellungen → Apps* (dort auch entfernen). Ist Claude Desktop installiert, fragt es, ob
Mercurius dort als Verbindung eingetragen werden soll.

**Updates:** in Mercurius **?** (Hilfe) → **u** sucht nach Updates → **i** installiert →
**n** startet neu. Geladen wird nur auf Tastendruck; die Prüfsumme wird mit GitHub verglichen.
Das Skript oben kann jederzeit erneut laufen.

Die `mercurius.exe` lässt sich auch direkt herunterladen und starten; Windows SmartScreen warnt
dann, weil das Programm nicht signiert und selten geladen ist. Über das Skript kommt keine Warnung.

### Bedienen

Beim ersten Start richten Sie ein Konto ein (bekannte Anbieter wie Hostinger, Gmail, GMX,
WEB.DE, T-Online, Posteo, iCloud füllen die Server selbst aus). Danach: **↑ ↓** wählen,
**Enter** lesen, **n** neu, **a** antworten, **w** weiterleiten, **Entf** löschen,
**k** Konten, **?** Hilfe, **q** beenden. Den Text schreiben Sie im eingebauten Editor
(**Strg+T**, zurück mit **Strg+X** oder **Esc**), gesendet wird mit **Strg+S** nach Rückfrage.
Anhänge kommen aus „Downloads“ oder über die Dateiauswahl von Windows (**o**); gespeicherte
Anhänge landen in „Downloads“.

**HTML-Mails** erscheinen wie gestaltet (über Microsoft Edge WebView2, das unter Windows 10/11
dabei ist) – aber ohne Skripte, ohne Cookies und ohne Nachladen: Bilder aus dem Netz (oft
Zählpixel) bleiben gesperrt, bis Sie **b** drücken (**B**: für diesen Absender immer). Links
öffnet Ihr Browser. **t** schaltet zwischen HTML und Text. `.eml`-Dateien öffnen Sie per
Doppelklick bzw. „Öffnen mit → Mercurius“.

Mercurius hat ein eigenes Fenster mit eigenem Symbol in der Taskleiste und eine Menüleiste. **Strg+Plus/Minus**
(oder Strg+Mausrad) ändert die Schriftgröße, **Strg+0** setzt sie zurück; Fenstergröße und
Schrift merkt sich Mercurius. Einfügen mit **Strg+V**.

### Ablage und Sicherheit

Konten und Einstellungen: `%APPDATA%\Mercurius`. Passwörter sind mit Windows (DPAPI)
verschlüsselt – lesbar nur für Ihren Windows-Benutzer auf diesem PC. Mercurius verbindet nie
unverschlüsselt.

### Steuerung durch Claude (Claude Desktop)

Das Installationsskript trägt die Verbindung auf Wunsch ein. Von Hand: in Claude Desktop unter
*Einstellungen → Entwickler → Konfiguration bearbeiten* in `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "mercurius": {
      "command": "C:\\Users\\<Name>\\AppData\\Local\\Programs\\Mercurius\\mercurius.exe",
      "args": ["mcp"]
    }
  }
}
```

Zugreifen darf Claude erst, wenn Sie es in Mercurius einschalten: **k** (Konten) → **c**
(„Claude-Zugriff“). Dann kann Claude Post lesen, suchen, markieren, verschieben, Entwürfe
anlegen und Anhänge in „Downloads“ speichern. **Senden** darf Claude nur bei Konten, für die
Sie „Claude darf senden“ einschalten (k → b); sonst öffnet Claude eine fertige Mail im
Schreibfenster des laufenden Mercurius und Sie senden selbst. Die Verbindung zur laufenden App
ist nur lokal (Named Pipe Ihres Windows-Benutzers).
