# PowerPoint Karaoke

Dies ist eine Webanwendung zur Durchführung von PowerPoint-Karaoke-Spielen.

## Setup-Anleitung

1.  **PHP SQLite-Erweiterung sicherstellen:**
    *   Stelle sicher, dass in deiner `php.ini` die Zeile `extension=pdo_sqlite` (oder `extension=php_pdo_sqlite.dll` auf Windows) nicht auskommentiert ist. Bei XAMPP ist dies normalerweise standardmäßig aktiviert.

2.  **Datenbank und Tabellen installieren:**
    *   Rufe die Datei `install.php` in deinem Browser auf: `http://localhost/PowerPoint-Karaoke/install.php`.
    *   Dadurch wird die Datenbankdatei `powerpoint_karaoke.sqlite` im Hauptverzeichnis erstellt und die notwendigen Tabellen angelegt.
    *   **WICHTIG:** Lösche oder benenne die `install.php` nach der erfolgreichen Ausführung um Sicherheitsrisiken zu vermeiden.

3.  **Berechtigungen setzen:**
    *   Stelle sicher, dass der Webserver (XAMPP) Schreibrechte für den Ordner `/uploads/` hat, damit Bilder hochgeladen werden können.
    *   Der Webserver benötigt außerdem Schreibrechte für das Hauptverzeichnis, um die `.sqlite`-Datei erstellen zu können.
