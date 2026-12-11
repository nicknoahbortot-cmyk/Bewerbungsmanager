# Bewerbungsmanager 2.3 (Supabase)

## Vor der Veröffentlichung

1. Auf beiden Geräten in Version 2.2 unter «Datensicherung und Einstellungen» eine vollständige JSON-Sicherung exportieren. Nicht den Browser-Speicher löschen.
2. Die Project URL und der öffentliche Publishable Key sind in `supabase-config.js` eingetragen. Vergleiche die URL mit dem Supabase-Dashboard. Niemals Datenbankpasswort, `service_role` oder Secret Key eintragen.
3. In Supabase prüfen: öffentliche Registrierung und anonyme Anmeldung aus; E-Mail-Anmeldung an. Die Tabelle `public.applications` und der private Bucket `attachments` mit den zuvor eingerichteten Zugriffspolicies müssen existieren. Die Data API muss die Tabelle bereitstellen.
4. Die Dateien aus diesem Verzeichnis (nicht den Ordner selbst) im bisherigen GitHub-Repository an derselben Stelle ersetzen bzw. hinzufügen. Das bisherige Repository und die GitHub-Pages-Adresse beibehalten. Keine Sicherungsdateien oder Zugangspasswörter auf GitHub hochladen.
5. App auf beiden Geräten neu öffnen. Gegebenenfalls nochmals neu laden, bis VERSION 2.3 angezeigt wird. Mit dem in Supabase erstellten Benutzer anmelden.

## Alte Daten übernehmen

Die bisherige IndexedDB wird nicht gelöscht oder überschrieben. Auf beiden Geräten erscheint bei vorhandenen Altdaten «Alte Stellen übernehmen». Zuerst Sicherung exportieren, dann übernehmen. Mögliche Dubletten werden angezeigt; unterschiedliche Einträge können bewusst als separate Kopie erhalten werden. Identische Einträge ohne Anhänge werden übersprungen. Bei Konflikten wird kein bestehender Cloud-Eintrag automatisch überschrieben. Alternativ kann die frühere JSON-Sicherung importiert werden. Prüfe Einträge und Anhänge auf beiden Geräten; lokale Altdaten bleiben bis zur manuellen Löschung erhalten. Nicht mehrfach importieren, sonst können gelöschte Einträge wieder angelegt werden.

## Synchronisierung und Grenzen

Neue Einträge, Änderungen und Löschungen werden direkt in Supabase gespeichert. Die Ansicht aktualisiert sich beim Öffnen, bei Rückkehr zur App und im Vordergrund alle 30 Sekunden (ausser während einer offenen Bearbeitung). «Jetzt synchronisieren» ermöglicht einen manuellen Abgleich. Änderungen erfordern Internetzugang; es gibt keine Offline-Warteschlange. Bei einem Fehler wird keine erfolgreiche Synchronisierung zugesichert. Gleichzeitige Änderungen derselben Stelle werden anhand von `updated_at` auf Konflikte geprüft. Beim Import vieler Einträge kann bei einem Fehler ein Teil bereits gespeichert sein; erneute Synchronisierung und Kontrolle sind dann erforderlich. Dateianhänge werden beim Öffnen/Export aus dem privaten Bucket geladen, maximal 20 MB pro Datei. Ein abgebrochener Upload oder Netzwerkfehler kann unreferenzierte Dateien hinterlassen.

Die App nutzt Supabase JS über das offizielle CDN. Die Konfiguration enthält keine geheimen Schlüssel. JavaScript-Syntax geprüft; echter Browser-/Supabase-End-to-End-Test steht noch aus. Erst nach erfolgreichem Test auf beiden Geräten Browserdaten löschen. Regelmässig zusätzliche vollständige Sicherungen exportieren.
