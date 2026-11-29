# Datenschutzerklärung & Impressum – Learn Snacker - HTML-Player

**Stand:** 29. November 2026

---

## 1. Impressum (Angaben gemäß § 5 DDG)

**Diensteanbieter / Verantwortlicher im Sinne der DSGVO:**  
Claus Gumbmann  
Heinrich-Böll-Str. 29  
90587 Veitsbronn  
Deutschland  

**Kontakt:**  
E-Mail: [spalier-02talg@icloud.com](mailto:spalier-02talg@icloud.com)

---

## 2. Grundsatz: Maximale Privatsphäre & Lokale Datenhaltung

Diese Datenschutzerklärung gilt für die iOS- und iPadOS-Anwendung **Learn Snacker - HTML-Player** sowie für die zugehörige Informationsseite auf GitHub Pages.

Learn Snacker - HTML-Player wurde speziell für den datensparsamen und vertrauensvollen Einsatz im Bildungsbereich, an Schulen und zum individuellen Lernen entwickelt. Sämtliche Funktionen stehen ohne Registrierung zur Verfügung. Ihre Daten verbleiben vollständig auf Ihrem eigenen Gerät:

- **Kein Tracking & Keine Werbung:** Es werden keinerlei Werbenetzwerke, Analyse-Tools, Tracking-Dienste oder Telemetrie-Frameworks eingesetzt.
- **Kein Benutzerkonto:** Es ist keine Registrierung, keine Anmeldung und keine Eingabe persönlicher Identifikatoren (wie Name, E-Mail-Adresse oder Passwörter) erforderlich.
- **100 % Lokale Speicherung:** Alle Lernmodule, Arbeitsnotizen, Markierungen, Lesezeichen und Lernfortschritte verbleiben ausschließlich lokal in der geschützten App-Sandbox auf Ihrem Endgerät.
- **Kein Server-Backend:** Die App betreibt kein eigenes Server-Backend und überträgt zu keinem Zeitpunkt Nutzungs- oder Inhaltsdaten an externe Server.

**Rechtsgrundlage der Verarbeitung (DSGVO):**  
Rechtsgrundlage für die lokale Datenverarbeitung auf Ihrem Endgerät ist Art. 6 Abs. 1 lit. b DSGVO (Vertragserfüllung bzw. Bereitstellung der App-Funktionen auf Ihre Veranlassung hin).

---

## 3. Funktionsweise von Learn Snacker - HTML-Player & Datenerfassung

LearnSnacker dient als interaktive Offline-Lernumgebung für modulare Lerneinheiten („Learning Snacks“ im HTML- und ZIP-Format). Die Datenverarbeitung beschränkt sich auf das technisch Notwendige zur lokalen Bereitstellung der Lernfunktionen:

### a) Lokale Speicherung von Lernmodulen
Beim Import von Lernmodulen (über ZIP-Archive oder HTML-Dateien) werden die Dateien im privaten Anwendungsbereich (`Application Support/LearningModules`) auf Ihrem Endgerät entpackt und gespeichert. Es erfolgt kein Upload auf externe Server.

### b) Isolierte Modul-Ausführung (Sandbox)
Die Wiedergabe von Lerninhalten erfolgt in einer isolierten Web-Ansicht (WebKit / `WKWebView`). Der Zugriff ist strikt auf das Verzeichnis des jeweiligen Moduls beschränkt (`loadFileURL(_:allowingReadAccessTo:)`), sodass Lerninhalte weder auf andere Module noch auf sonstige Daten Ihres Geräts zugreifen können.

### c) Notizen, Merksätze & Lesezeichen
Persönliche Arbeitsnotizen, Merksätze, offene Fragen, Aufgaben und gesetzte Lesezeichen (inklusive der jeweiligen Modulseite und Scroll-Position) werden über Apples lokales SwiftData-Framework ausschließlich auf Ihrem Gerät persistiert.

### d) Lernfortschritt & Lokaler Modulzustand (`localStorage`)
Zwischenstände oder Antworten innerhalb eines interaktiven Lernmoduls werden über eine lokale Brücke isoliert für das jeweilige Modul gespeichert. Sie können diesen Fortschritt jederzeit zurücksetzen.

### e) Externe Weblinks
Sollte ein Lernmodul Verlinkungen zu externen Webseiten (`http`, `https` oder `mailto`) enthalten, werden diese innerhalb des Moduls blockiert. Ein Aufruf erfolgt nur nach Ihrer ausdrücklichen Bestätigung im Standard-Webbrowser des Betriebssystems (z. B. Safari).

### f) Schul-iPad-Modus (Automatischer Reset)
Für den Einsatz auf geteilten Geräten in Schulen oder Bildungseinrichtungen bietet LearnSnacker die Funktion „Auf Schul-iPads beim nächsten Start zurücksetzen“. Ist diese Option aktiviert, werden beim darauffolgenden Start alle importierten Module, Notizen, Lesezeichen und lokalen Zustände restlos und unwiderruflich vom Gerät gelöscht. Ein Zurücksetzen ist zudem jederzeit manuell in der App möglich.

---

## 4. Geräteberechtigungen & Externe Dienste

- **Keine sensiblen Geräteberechtigungen:** Die App verlangt und nutzt keinen Zugriff auf Standortdaten (GPS), Kamera, Mikrofon, Kontakte, Kalender oder die Fotomediathek.
- **Dateizugriff (iOS-Dokumentenauswahl):** Ein Zugriff auf das Dateisystem erfolgt ausschließlich über den Standard-Systemdialog von iOS/iPadOS, wenn Sie aktiv eine Datei oder ein ZIP-Archiv zum Importieren auswählen.
- **Keine Drittanbieter-Dienste & SDKs:** Es sind keinerlei Drittanbieter-Dienste (wie Firebase, Google Analytics, Crash-Reporter o. Ä.) in die App eingebunden.

---

## 5. Rechte der betroffenen Personen & Aufsichtsbehörde (DSGVO)

Als betroffene Person stehen Ihnen nach der Datenschutz-Grundverordnung (DSGVO) die gesetzlichen Rechte auf Auskunft (Art. 15 DSGVO), Berichtigung (Art. 16 DSGVO), Löschung (Art. 17 DSGVO), Einschränkung der Verarbeitung (Art. 18 DSGVO) und Datenübertragbarkeit (Art. 20 DSGVO) zu.

**Volle lokale Kontrolle & Datenlöschung:**  
Da keine personenbezogenen Daten an Server übertragen werden, liegt die vollständige Datenhoheit direkt auf Ihrem Endgerät:

- Sie können Module, Notizen und Lesezeichen jederzeit einzeln in der App löschen.
- Über die Einstellungsfunktion können Sie alle Daten der App mit einem Klick zurücksetzen.
- Beim Löschen (Deinstallieren) der App werden alle lokalen Daten restlos und automatisch durch das Betriebssystem entfernt.

Zudem haben Sie das Recht, sich bei einer Datenschutzaufsichtsbehörde zu beschweren (Art. 77 DSGVO). Die für den Verantwortlichen zuständige Aufsichtsbehörde ist:

**Bayerisches Landesamt für Datenschutzaufsicht (BayLDA)**  
Promenade 18  
91522 Ansbach  
Deutschland  
Website: [https://www.lda.bayern.de](https://www.lda.bayern.de)

---

## 6. Hosting der Website (GitHub Pages)

Diese Informationsseite bzw. Datenschutzerklärung wird über **GitHub Pages**, einen Webhosting-Dienst der GitHub Inc. (88 Colin P Kelly Jr St, San Francisco, CA 94107, USA; Tochtergesellschaft der Microsoft Corporation), bereitgestellt.

Beim Aufruf dieser Seite erfasst GitHub technisch bedingt Server-Logfiles (wie IP-Adresse, Datum und Uhrzeit des Abrufs, übertragene Datenmenge, aufgerufene Seite, Browsertyp und Betriebssystem), um die sichere und fehlerfreie Auslieferung der Webseite zu gewährleisten. Rechtsgrundlage ist Art. 6 Abs. 1 lit. f DSGVO (berechtigtes Interesse an der sicheren Bereitstellung des Webangebots).

Weitere Einzelheiten finden Sie in der [Datenschutzerklärung von GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-privacy-statement).
