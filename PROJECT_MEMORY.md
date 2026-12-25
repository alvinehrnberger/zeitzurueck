# PROJECT_MEMORY — ZeitZurück®

*Stand: 25. Dezember 2026 · lebendes Dokument im Repository `zeitzurueck`*

---

## Wofür dieses Dokument da ist

Nicht **was** gebaut wurde — das steht im Code. Sondern **warum**, und was dabei verworfen wurde.

Der Code lässt sich in einer Woche neu schreiben. Die Überlegung dahinter nicht.

**Regel:** Kurz halten. Überholtes **streichen**, nicht anhäufen. Kein Tagebuch — wenn eine Entscheidung durch eine bessere ersetzt wird, verschwindet die alte.

---

## Wo wir stehen

Marke **ZeitZurück®** registriert (AT Nr. 336036, 23.07.2026). Fünf Seiten live, Chat, Termine, Rechnungen, Archiv, Mails und Automatisierung laufen wirklich. **Der Angebotsweg läuft seit 5.8. komplett durch und ist geprüft:** anlegen, senden, Mail mit zwei Knöpfen, Bestätigungsseite, annehmen, Auftrag wieder offen. In Aussicht: Evolution Ears, Caesar Handmade Guitars, Elektro Barisits. Der eigene Montageservice ist Client Zero.

**Kein zahlender Kunde.** Der Engpass ist seit Wochen nicht das Können, sondern der Kontakt.

---

## Getroffene Entscheidungen

### Preise bleiben bei 59 € und 89 €
Niemand hat je „zu teuer" gesagt. Eine Senkung ohne Marktsignal verschenkt Marge und beantwortet eine ungestellte Frage.
**Verworfen:** sofortige Senkung, drei Stufen, Preis pro Endkunde.
**Offen:** Gründerpreise für Roli und Alex — erst nach einer Vereinbarung.

### Wir vermarkten keine KI, sondern Professionalität
KI ändert sich ständig, Professionalität nicht. Betriebe kaufen kein Werkzeug, sondern ein Ergebnis. Der Chat stellt sich nicht als „digitaler Assistent" vor — lügt auf direkte Frage aber auch nicht.

### Der Chat verspricht keine neuen Kunden
Kunden bringt Google, die Empfehlung, das Firmenschild. Haltbar ist: *Wer ohnehin da war, geht nicht mehr verloren, und die Anfragen kommen vorinformiert herein.*
**Alvins Formulierung, besser als der erste Entwurf:** Der Interessent bekommt seine Antworten in der Sekunde, in der er recherchiert. Was hereinkommt, ist eine informierte Anfrage — besser für beide, und es spart Zeit.
**Warum das trägt:** Es ist zählbar. Die Monatsmail belegt es. „Wir bringen Kunden" kann niemand belegen.

### Rechnungen: Archiv statt Sperre
Ursprünglich sollten Bearbeiten und Löschen nach dem Versand gesperrt werden. Falscher Ansatz — das eigentliche Problem war, dass **nichts aufbewahrt wurde**. Das PDF entstand bei jedem Öffnen neu und existierte sonst nur in zwei Postfächern.
**Entscheidung:** Bei jedem Versand wird die Fassung eingefroren und unveränderbar abgelegt. Danach darf bearbeitet werden, weil die Spur bleibt.
**Verworfen:** Überschreiben der alten Fassung. Ein Archiv, das die heutige Wahrheit zeigt statt der verschickten, beantwortet die falsche Frage.
**Flexibilität ist gewollt:** Empfänger, Text und Betrag dürfen nachträglich geändert werden. Wir sind nicht die Finanzpolizei — das Risiko trägt der Aussteller.

### Rechnungsberichtigung statt Vollstorno
§ 11 UStG erlaubt, dass eine Rechnung aus mehreren Dokumenten besteht. Für eine Empfängeränderung genügt ein Berichtigungsdokument mit eindeutigem Bezug. Vollstorno mit neuer Nummer ist zulässig, aber unnötig.
**Zu prüfen in der Kanzlei** — gemeinsam mit: Kartenzahlung als Barumsatz, Klarna, UID-Pflicht bei EU-Leistungsbezug (Stripe sitzt in Irland).

### Ein Nummernkreis für ein Einzelunternehmen
Montage, ZeitZurück und Veranstaltungstechnik laufen auf **eine** Person, **eine** Steuermappe. Ein durchgehender Zähler, das Präfix ist nur ein Etikett: M 03 → V 04 → M 05. `DEMO` zählt getrennt und kommt nicht ins Archiv.
**Auslöser für eine Änderung:** sobald ZeitZurück eine eigene Gesellschaft wird.

Seit 9.9.2026 gilt daneben: ein **Kundenbetrieb** mit `rechnung_eigen` hat seinen eigenen Kreis. Die Datenbank vergibt die Nummer (`naechste_rechnungsnummer` mit `p_betrieb`). Berni läuft so. Bestehende Nummern werden nicht umgeschrieben.

**Nicht umgestellt, weil unsicher:** Caesar hat `rechnung_eigen = false` und kein eigenes Rechnungsprofil (kein Präfix, keine Adresse, keine Bank). Würde die App ihn trotzdem auf einen eigenen Zähler setzen, kämen Nummern ohne Präfix oder mit Alvins Montage-Kopf. Alvins HAUS-Kreis bleibt, bis eine eigene Gesellschaft da ist — das steht so in `HAUS.md`. Vor der ersten echten Caesar-Rechnung: Profil und `rechnung_eigen` setzen, Startnummer festlegen, dann erst der eigene Kreis.

### Keine Registrierkasse, aber SEPA-Lastschrift
Registrierkassenpflicht entsteht erst über 15.000 € Jahresumsatz **und** 7.500 € Barumsatz. Überweisung zählt nicht — der typische Kunde ist gar nicht betroffen. Eine RKSV-Kasse wäre ein eigenes Produkt mit eigener Haftung.
**Für die eigenen Abo-Einnahmen: SEPA statt Karte.** Karten gelten als Barumsatz und laufen auf die Grenze zu; SEPA ist eine Kontobewegung. Über Stripe tritt Stripe als Zahlungsempfänger mit eigener Gläubiger-ID auf — keine eigene CI, kein Bankvertrag. Und rund ein Viertel der Kartengebühr.
**Der Bar-Knopf bleibt neutral.** Was der Betrieb daraus macht, ist seine Verantwortung.

### Vorführung über einen Nummernkreis, nicht über einen zweiten Betrieb
Ein Demo-Betrieb hätte die Kette zerrissen — Chat, Kalender und alle Abläufe hängen an einer Betriebskennung. Der Reiz des Vorführens ist gerade, dass alles *wirklich* durchläuft. Also Kreis `DEMO` im selben Betrieb.

### Das Backend ist optional — die kleinere Stufe ist die stärkere
Die 59er-Stufe umgeht die gesamte Rechtszone: Aufbewahrung, Berichtigung, Nummernkreis, Registrierkasse. Die 89er trägt das Risiko.

### Kein Firmenname nach dem Nachnamen
Der Betrieb soll übergebbar sein, oder leise beendbar. Ein Betrieb, der nach der Person heißt, ist beides nicht. Der Name darf nur versprechen, was der Gewerbeschein deckt — Entscheidung nach dem WKO-Termin.

### Ein Gehirn für alle Chats *(steht — Montage läuft darauf)*
Heute hat jeder Chat seinen eigenen Text. Ein gefundener Fehler muss fünfmal repariert werden; bei zwanzig Kunden ist das das Ende des Geschäftsmodells.
**Trennung:** **Hausordnung** (erfinde nichts, triff keine rechtlichen Aussagen, lies Angaben aus dem Gespräch, frag nicht doppelt) gilt für alle. **Betriebswissen** (was er tut, was nicht, Preise, häufige Fragen) ist je Betrieb.
**Gebaut am 4. August.** Die Hausordnung liegt einmal in der Datenbank, versioniert. Das Betriebswissen liegt je Betrieb daneben. Eine Ansicht setzt beides zusammen; der Chat lädt nur noch den fertigen Text.
**Der Beweis:** an diesem Tag wurden zwei Regeländerungen ausschließlich in der Datenbank gemacht — n8n wurde dabei kein einziges Mal angefasst.
**Und der Anschluss:** Der Startfragebogen sammelt das Betriebswissen bereits ein. Künftig lädt der Chat es selbst. Damit wird aus „ich baue jedem einen Chat" ein „er füllt den Fragebogen aus und hat einen". Das ist der Unterschied zwischen Auftragsarbeit und Produkt.

### Der Kalender darf melden, nicht löschen
Ein im Kalender gelöschter Termin löscht **nicht** den Auftrag. An einem Auftrag hängen Stunden, Rechnung, Archiv — ein Wisch am Handy darf das nicht auslösen. Später höchstens ein Hinweis „Termin ist nicht mehr im Kalender".

### Zahlungseingänge: Kontozugang, nicht Stripe beim Kunden
Stripe sieht nur, was durch Stripe läuft — der Handwerker bekommt Überweisungen. Ihm Stripe aufzudrängen ändert die Zahlungsweise **seiner** Kunden und kostet ihn Gebühren auf jede Rechnung. Der richtige Weg ist **PSD2-Kontoeinsicht** (Klarna Kosma, Tink, finAPI): Eingang nach Betrag und Zahlungsreferenz zuordnen.
**Zurückgestellt:** alle 90 Tage neue Zustimmung, Kosten je Konto, größter Baustein bisher.
**Ausnahme:** Betriebe, die an Private verkaufen und Anzahlungen nehmen — für Evolution Ears ist Stripe sinnvoll.

### Der Auftragsverarbeitungsvertrag hängt am Fragebogen, nicht an einer Unterschrift
Art. 28 Abs. 9 DSGVO lässt **elektronische Form** ausdrücklich zu — es braucht keine Signatur und keinen Ausdruck. Der Vertrag liegt als PDF im Briefkopf bereit, der Fragebogen führt ihn mit Namen, Funktion, E-Mail und einem Pflichthaken zu. Gespeichert werden Zustimmung, Zeitpunkt, Fassung und die **Prüfsumme des PDF**, das der Betrieb tatsächlich gesehen hat. Damit ist auch Jahre später belegbar, welchem Text zugestimmt wurde.
**Der eine ehrliche Punkt darin:** das Sprachmodell läuft in den USA. Anthropic bleibt (Qualität), also steht die Drittlandübermittlung offen im Vertrag statt versteckt in einer Anlage.

### Aufbewahrung von Chatverläufen: gestuft, nicht pauschal
Ein Gespräch ohne Buchung ist nach **12 Monaten** weg. Wurde daraus ein Auftrag, bleibt es **3 Jahre** — die Gewährleistungsfrist. Art. 17 Abs. 3 lit. e DSGVO trägt das: Aufbewahrung zur Rechtsverteidigung. Ein nächtlicher Lauf räumt selbständig auf.
**Verworfen:** eine einheitliche Frist. Kurz genug für den Datenschutz und lang genug für den Streitfall gibt es nicht als eine Zahl.
**Fürs Lernen egal:** wir lernen aus Gesprächen der letzten Wochen, nicht der letzten Jahre.

### Ein Klick in einer Mail darf nichts auslösen
Am 30. Juli kamen drei einander widersprechende Mails an, weil ein Postfach-Scanner Links im Hintergrund geöffnet hatte. Seitdem gilt: **GET zeigt nur, POST handelt.** Wer im Angebot auf „annehmen" klickt, landet auf einer Seite und muss dort noch einmal bestätigen.
**Verworfen:** der bequemere Ein-Klick-Weg. Ein Angebot, das ein Virenscanner annimmt, ist schlimmer als ein Klick mehr.

### Löschen sperren heißt: in der Datenbank, nicht im Knopf
Eine versendete Rechnung lässt sich nicht mehr löschen — durchgesetzt über eine Regel in der Datenbank, zusätzlich beschränkt auf die Rolle *Inhaber*. `DEMO` bleibt löschbar, damit das Vorführen den Zähler nicht verbraucht.
**Der Fallstrick:** eine gesperrte Löschung liefert keinen Fehler, sondern null Zeilen. Ohne Prüfung hätte die App „gelöscht" gemeldet und nichts getan.

### Angebot und Auftrag sind dasselbe Ding in zwei Zuständen
Ein Kostenvoranschlag ist keine zweite Datenwelt, sondern eine Rechnung mit `art = 'angebot'`, eigener Nummer (`A …`) und Gültigkeitsdatum. Wird es angenommen, wird der Auftrag wieder ein normaler offener Auftrag — dieselben Stunden, dieselbe Rechnung, kein Umtragen.
**Anlass:** Caesar Handmade Guitars. Dort ist der Voranschlag der Normalfall, nicht die Ausnahme.

### Der Name ist „Alvin Ehrnberger Montage & Mehr“ *(umgesetzt am 5.8.)*
Damit fiel die frühere Regel „kein Firmenname nach dem Nachnamen“. Bei einem Ein-Personen-Betrieb ist Übergebbarkeit ohnehin Theorie, und der eigene Name ist ehrlicher als ein Kunstwort. **Zwei Wahrheiten, eine Quelle:** `betriebe.name` trägt den amtlichen Wortlaut, die neue Spalte `betriebe.marke` den Auftritt („Montage & Mehr“ groß, „Alvin Ehrnberger“ klein darunter). App, PDF, Mails, beide Websites (zeitzurück.at-Referenzkarte + montageservice-Repo) und das Chat-Gehirn (`betrieb_wissen`) sind umgestellt; die View `v_chat_gehirn` kennt nur noch den neuen Namen. Die früheren drei Schreibweisen sind Geschichte.
**Wichtig:** „Montage & Mehr“ allein war nicht zu haben — es gibt bereits eine „Montage & Mehr e.U.“ in Puch bei Hallein. Der eigene Name davor macht die Bezeichnung unterscheidungskräftig; der WKO-Termin am 7.8. bestätigt nur noch den Wortlaut (WKO-Rechtsservice zur Verwechslungsfrage befragen). Domain montageundmehr.at ist frei — sichern als Weiterleitung, Hauptauftritt mit Namen (z. B. ehrnberger-montage.at prüfen).

### BRAND.md ist die eine Quelle für die Marke
Farben, Schrift, Formen und Ton liegen als `BRAND.md` im Repo, mit Verweis darauf, wo die Werte im Code leben (app.html, `betriebe`-Tabelle, n8n-Vorlagen). Wer gestaltet, liest zuerst dort; ändert sich die Marke, ändert sich zuerst diese Datei.
**Verworfen:** ein Designsystem in Claude Design. Es wäre eine zweite Quelle, die bei jeder Änderung nachgezogen werden müsste — und bauen können wir ohnehin nur hier.

### Handy über den Home-Bildschirm, kein App Store
Die Web-App lässt sich am Telefon wie eine App installieren — ohne Apple-Konto, Review und Dauerwartung. Ein Store-Auftritt bringt dem ersten zahlenden Kunden nichts.
**Aufs Regal:** nach dem ersten zahlenden Kunden, dann bewusst (z. B. Capacitor-Hülle).

### Opus statt Fable für diese Arbeit
Opus 5 liegt bei agentischem Programmieren vorn (43 % gegen 33 %) und ausdrücklich bei numerischem Denken und Präzision. Fable 5 ist auf lange autonome Läufe und Mehr-Agenten-Orchestrierung ausgelegt — das tun wir nicht; wir arbeiten in engen Schleifen mit Rückkopplung. Die 50 % Fable im Max-Plan sind zusätzlicher Spielraum, keine bessere Wahl.

### Interne Notizen gehören nicht auf die öffentliche Seite
GitHub Pages liefert jede Datei im Repository aus. `PROJECT_MEMORY.md`, `HAUS.md` und `BRAND.md` waren unter zeitzurück.at lesbar. `_config.yml` schließt `.md`, `.yml` und Prüfskripte aus — dasselbe Muster wie bei Legal und Admin. Wer eine neue interne Datei anlegt, trägt sie dort ein.

### Die App schickt das Anmelde-Token mit, n8n prüft noch nicht
`auftrag-kalender` und `rechnung-senden` waren ohne Anmeldung aufrufbar. Die App sendet jetzt das Supabase-Access-Token der angemeldeten Person: als `token` im JSON und als `Authorization: Bearer …`. Das Token wird bei `onAuthStateChange` nachgezogen. Extra-Felder ignoriert n8n, solange die Abläufe unverändert sind — der Versand darf dadurch nicht stehenbleiben.

**Was n8n danach prüfen muss** (gleiches Muster wie Legal-Diktat: Token gegen Supabase `/auth/v1/user`):

1. Token aus `body.token` lesen, sonst aus dem Header `Authorization: Bearer …`. Fehlt es oder ist `/auth/v1/user` nicht 200 mit einer `id`: abweisen, nichts anlegen, nichts senden, keinen Kalender anfassen.
2. Handwerk-Projekt prüfen: `https://adggxentvqnnghiprlbt.supabase.co/auth/v1/user` mit dem Publishable Key dieses Projekts — nicht das Legal-Projekt.
3. `betrieb_id` aus dem Aufruf nehmen. Bei `rechnung-senden` schickt die App `betrieb_id` jetzt mit. Der Benutzer muss in `betrieb_mitglieder` zu genau diesem `betrieb_id` stehen. Sonst abweisen.
4. Erst danach Kalender ändern oder Mail senden.

Ohne Schritt 3 könnte ein angemeldeter Betrieb den Kalender oder den Rechnungsversand eines anderen Betriebs auslösen.

### Fremde Zeichen im Chat und in der App nicht als HTML lesen
Was ein Besucher tippt, und was der Quali-Webhook zurückgibt, darf nicht als HTML in die Seite. Nutzerblasen setzen `textContent`. Die Termin-Zeile in der App escaped Kundenname und Aufgabe. Die übrigen App-Ansichten taten das schon.

### CDN-Skripte festnageln
`@supabase/supabase-js@2` und jsPDF kommen mit genauer Version, `integrity` und `crossorigin`. Ein untergeschobenes Skript vom CDN läuft dann nicht. Neue Version nur zusammen mit neuem Hash.

### Rechnungsprofil nur aus der Datenbank, nie aus der öffentlichen App
`app.html` liegt im öffentlichen Repository und auf zeitzurück.at. Bankverbindung, Wohnadresse, Handynummer und die private Gmail-Adresse standen dort im Klartext, weil Alvins eigene Belege ohne `rechnung_eigen` auf fest eingetragene Werte zurückfielen. Seit 25.12.2026 liest die App Kopf, Kontakt und Bank nur noch aus der angemeldeten Zeile in `betriebe`. Fehlt das Profil, zeigt der Beleg „Rechnungsprofil fehlt“ statt fremder oder erfundener Daten. Die alten Werte bleiben in der Git-Historie; wer das Repository schon geklont hat, hat sie gesehen.
**Verworfen:** die Werte weiter im Code lassen, nur unkenntlich machen. Was im öffentlichen HTML steht, ist öffentlich.

---

## Was steht

**Rechnungen:** Nummernkreise M · ZZ · V · DEMO über ein Burger-Menü, gemeinsamer Zähler für Alvins Einzelunternehmen. Kundenbetriebe mit eigenem Profil zählen getrennt. Kopf, Kontakt und Bank kommen immer aus `betriebe`, nie aus `app.html`. Die Nummer vergibt die Datenbank, nicht der Browser. Archiv friert jede verschickte Fassung ein (Supabase Storage, privat, nur `SELECT` und `INSERT` — die Datenbank verweigert Ändern und Löschen). Storno, Bearbeiten, „Geänderte Rechnung senden". Leistungsdatum als Pflichtangabe, automatisch aus dem Auftragstermin. Rechnungsadresse getrennt von der Arbeitsadresse. Zahlungsreferenz (`RG-M03-2026`) in der Mail.

**Termine:** Anlegen, **Verschieben** (Kalender zieht nach, Kunde bekommt eine Verlegungsmail), Löschen. Die Kalenderkennung holt sich der Ablauf beim Anlegen selbst aus dem Kalender, statt sich auf den Chat zu verlassen. Warnung, wenn ein Termin in der Vergangenheit liegt — mit Nennung des Jahres.

**Chat:** läuft auf der gemeinsamen Hausordnung, Regeln ändert man in der Datenbank statt in n8n. Trifft keine gewerberechtlichen Aussagen, kennt Alvins echte Grenze (kein Wasser- und Stromanschluss, alles Übrige an einer Küche schon), fragt Kontaktdaten nur wenn sie fehlen, bietet Lieferung ohne Preisnennung an. Drei pulsierende Punkte und nach 3,5 s ein Wartehinweis. Jedes Gespräch wird protokolliert und ist als Sitzung nachlesbar — Grundlage für den wöchentlichen Durchgang.

**Recht und Papier:** Auftragsverarbeitungsvertrag als PDF im Briefkopf, elektronisch über den Fragebogen zugestimmt, mit Prüfsumme belegt. Impressum ohne die abgeschaltete EU-OS-Plattform. Datenschutzerklärung nennt Stripe Payments Europe, Limited (Dublin) für Abo-Zahlungen und nur die Empfänger, die der Code bzw. der laufende Stripe-Rückruf trägt. Aufbewahrung gestuft und automatisch aufgeräumt.

**Geld:** Zahlungsreferenz auf PDF und in der Mail. Die SEPA-Strecke steht seit 6.8. komplett und ist einmal echt durchgespielt: Stripe-Sandbox trägt das ZeitZurück-Kleid (Logo, Petrol, Gold), der Gründungskunden-Zahlungslink verlangt den IBAN am ersten Tag (199,– sofort, 90 Tage gratis, dann 30,–/Monat), der Webhook-Endpunkt meldet `invoice.paid` und `invoice.payment_failed` an n8n, die Signatur wird über den Roh-Text geprüft (Schlüssel in `geheimnisse`, für App und Besucher unlesbar). Abo-Zahlungen ohne Referenz legt der Rückruf **selbst als ZZ-Rechnung an** — fortlaufende Nummer nach demselben Rezept wie `nummernkreis.js`, als bezahlt vermerkt, Zahlart `lastschrift` (seit 6.8. in der Datenbank erlaubt) — und meldet Fehlschläge mit eigener Warn-Mail. Scharf geschaltet wird nach den Kanzlei-Antworten: Link und Webhook einmal im Live-Konto nachziehen, Live-Schlüssel eintragen — zehn Minuten.

**Angebote:** eigener Nummernkreis `A`, Angebotslayout ohne Zahlungssatz, Gültigkeitsdatum, Hinweis auf § 5 KSchG. Zwei Knöpfe in der Kundenmail, dahinter eine Bestätigungsseite (Fußzeile nur „ZeitZurück®") — der Klick zeigt nur, erst das abgeschickte Formular handelt. Angenommen macht den Auftrag wieder offen, abgelehnt vermerkt ihn; beides meldet sich per Mail. Abgelaufen und doppelt beantwortet haben eigene, ruhige Seiten. Seit 5.8.: PDF-Anhang heißt `Angebot-…`, Betreff „Ihr Angebot", keine Zahlungsreferenz in der Angebotsmail, Angebote sind aus den Belegen raus (erreichbar über den Auftrag: „Angebot ansehen"), Auftragsliste und Detail sagen denselben Stand („Angebot offen / versendet / angenommen / abgelehnt"), „Pauschale" steht bei der Leistung (Beleg und PDF), Verwalten ohne Storno-Knopf.

**Offen (Sicherheit, 25.12.2026):** n8n-Abläufe „Auftrag in Kalender" und „Rechnung senden" müssen das mitgeschickte Token prüfen (siehe oben). Bis dahin bleibt der Eingang offen, die App sendet das Token schon mit. · Caesar vor der ersten echten Rechnung ein eigenes Rechnungsprofil und `rechnung_eigen` geben — ohne Profil zeigt der Beleg jetzt „Rechnungsprofil fehlt“, nicht mehr Alvins Bank. · Nach dem Merge prüfen, dass `/PROJECT_MEMORY.md` nicht mehr öffentlich ist und dass `app.html` keine IBAN mehr enthält. Die alten Werte bleiben in der Git-Historie. · Berni hat Adresse und Kontakt, aber keine Bank in `betriebe`; falls die Honorarnote eine Bank tragen soll, dort eintragen. · Wenn ZeitZurück-Rechnungen `office@` statt der Adresse in `betriebe.email` zeigen sollen, diese eine Adresse in der Betriebszeile setzen.

**Offen:** WKO-Termin 7.8. (Wortlaut + Verwechslungsfrage bestätigen; Juristisches eher übers WKO-Rechtsservice) · Alex das Angebot machen — nach seinem Ja: Betrieb Caesar anlegen (Fragebogen + Übergabe-Checkliste), Chat auf die Hausordnung, Zahlungslink schicken · `montageundmehr.at` liegt im Warenkorb, gekauft wird nach der Gewerbeschein-Klärung · Demo zeigt nur Demo-Daten · Mailvorlagen auf die Betriebsfarben · Logo in den PDF-Kopf (`logo_url`) · die übrigen vier Chats auf die Hausordnung umhängen · Handy-Durchgang über alle Seiten · Stripe scharf schalten (nach Kanzlei-Antworten; Erinnerung am 10.8. eingerichtet) · Zeiten-Reiter: Feineinstellung scharf schalten oder ausblenden · Listen-Suche: gebaut, aber Auslieferung hängt am GitHub-Pages-Vorfall — nach dem Durchrutschen mit Alvins Demo-Aufträgen testen. · Preis-Reiter in der App bauen (dieselben Tabellen wie der Chat). · Halbautomatische Preis-Mail bauen (Vorschlag per n8n, Ein-Klick-Bestätigung). · ZZ-Homepage-Chat: Wenn ein Interessent über eine Kundenseite kommt („ich habe euch über Caesar Handmade Guitars entdeckt"), braucht er einen eigenen, warmen Introsatz — er soll sich gehört fühlen statt „aso, nur ein Chat" zu denken; erst danach die Frage „Was ist Ihnen eine Stunde Ihrer Zeit wert?" (Alvins Fund vom 6.8. abends). · ZZ-Homepage: Sobald die Rechtsanwälte-Edition startet, neben „Für kleine Betriebe" eine Auszeichnung „Neu: Für Rechtsanwälte" zeigen.

---

## Wo wir morgen weitermachen

*Stand 7. August, Abend. Der Tag gehörte fast ganz ZeitZurück® Legal.*

**Heute erledigt (7.8., Legal-Tag):**

Der WKO-Termin war informativ. Die Gewerbe sind sortiert: Veranstaltungstechnik gelöscht (Alvin war dort Tonhelfer, nicht Veranstalter), Montage und Montage von Regalsystemen bleiben. Für Ausbau, Trockenbau und Ähnliches gibt es kein freies Gewerbe — dafür braucht es einen Befähigungsnachweis. Die meisten melden Hausbetreuung an und pfuschen; das machen wir nicht.

**Auf der Handwerk-Seite:** Das Logo sitzt im Rechnungskopf (async vorgeladen, weil buildPDF synchron ist; Seitenverhältnis wird in beide Richtungen skaliert). Der Zeiten-Reiter ist scharf geschaltet, mit einem Satz statt eines Warnhinweises. Datum und Uhrzeit lassen sich über Chips wählen statt über das rohe Feld. Veranstaltungstechnik läuft im Briefkopf unter Alvins eigenem Namen.

**ZeitZurück® Legal** ist der eigentliche Fortschritt des Tages. Eigenes Repo `zeitzurueck-legal`, eigenes Supabase-Projekt in Frankfurt, live über GitHub Pages. Die Produktseite steht im ZeitZurück-Layout mit Legal-Farben. Der Demo-Chat ist echt: Intake, Rechtsgebiet, Routing, Rechtsschutz-Sequenz bis zur Frage nach der freien Anwaltswahl (Alvins Fund aus der Praxis — ohne freie Wahl gibt die Versicherung die Kanzlei vor, und das klärt man besser vor dem Erstgespräch als danach).

**Unterlagen im Chat:** Foto oder PDF geht über drei Wege hinein — Klammer, Ziehen und Ablegen, Einfügen aus der Zwischenablage. Der häufigste Praxisfall ist nicht „ich brauche einen Anwalt für X", sondern „ich habe dieses Schreiben bekommen und kenne mich nicht aus". Genau darauf antwortet der Assistent jetzt zweistufig: erst zwei, drei einfache Sätze für den Menschen, dann ein Block „Für die Kanzlei zusammengefasst" mit Dokumentart, Absender, Empfänger, Datum, Beträgen, allen genannten Terminen, Aktenzeichen und einer eigenen Zeile für Unklares. Getestet mit einer erfundenen zweiten Mahnung — alles richtig übernommen, nichts erfunden, nichts bewertet.

**Das Dashboard (Alvin nennt es „App")** hat drei Bereiche. **Heute** ist die Tagesübersicht und das Erste nach der Anmeldung: Begrüßung, ein Satz mit dem ganzen Tag darin, Termine und Fristen von heute, was Aufmerksamkeit braucht, und was in den nächsten sieben Tagen heranrückt. **Anfragen** ist auf zwei Listen geschrumpft — Offen zum Abarbeiten und Erledigt; dringend, fehlende Angaben und unsichere Einordnung stehen jetzt als Merkmal auf der Karte statt als eigene Warteschlange. **Fristenbuch** hat zwei Ansichten: die Doppelseite wie im Papierbuch (links Mo–Mi, rechts Do–So, je Tag Termine und Fristen in getrennten Spalten) und die ganze Woche zum Scrollen mit allen Details. In eine freie Zeile klicken legt einen Eintrag an.

**Der Vorschlag als eigener Zustand** zieht sich durch alles: schraffiert, gestricheltes Etikett, Herkunft benannt, Übernehmen oder Verwerfen. Denn die Fristen berechnet die Kanzlei — wir zeigen, erinnern und schlagen vor.

**Bei den Kundenseiten:** Kopf- und Fußzeile laufen bei Caesar, Evolution Ears und Barisits jetzt über die volle Breite wie bei ZeitZurück. Barisits hat Impressum und Datenschutz als Rohbau bekommen, mit gold markierten Lücken aus dem Fragebogen. Offen dort: Fußzeile auf die gemeinsame Struktur, Navigation nach rechts neben die Telefonnummer, Chat auf „Guten Tag".

**Am Abend dazugekommen (7.8.):** Die **Tagesübersicht „Heute"** ist der erste Reiter im Legal-Dashboard — Begrüßung nach Uhrzeit, ein Satz mit dem ganzen Tag darin, Termine und Fristen, was Aufmerksamkeit braucht, was in sieben Tagen heranrückt. Dazu ein **Lautsprecher, der den Tag vorliest** (im Browser selbst, nichts wird übertragen; „./." wird als „gegen" gesprochen, BG als Bezirksgericht) mit **wählbarer Stimme**, und ein **Drucker** für die Zettel-Fraktion. Ab 17 Uhr dreht sich die Ansicht zum **Abendbriefing**: statt heute steht morgen im Kasten, und darunter der Satz, um den es geht — *„Nichts davon geht über Nacht verloren."* **Zurückwischen** führt jetzt zurück statt aus der Seite hinaus. Datenbankseitig steht die Grundlage, damit der **Demo-Chat echte Anfragen** schreibt: Spalte `sitzung` und eine eng geführte Funktion, die nur Demo-Zeilen anlegt und eine Anfrage in Ruhe lässt, sobald ein Mensch sie angefasst hat.

**Was wir verkaufen — gefunden am 7.8. abends:** *Wir geben nicht nur Zeit zurück. Wir geben Ruhe zurück.* Dazu Alvins Sätze *„damit Sie abends abschalten können"* und *„Sie gehen nach Hause. Ihre Kanzlei denkt weiter."* Von SOL der Grundsatz *„ZeitZurück ist keine KI-Firma, sondern eine Abläufe-Firma"* und der Identitätssatz *„Menschen bezahlen Fachleute für ihr Können. Sie bezahlen ZeitZurück dafür, dass dieses Können nicht unter der Verwaltung begraben wird."* Eine Korrektur an „wir sind sein Gehirn": Ein Gehirn entscheidet, wir nicht. **Wir sind das Gedächtnis der Kanzlei.** Alle Sätze liegen im Projekt unter „Positionierung in Sätzen".

**Preise recherchiert (7.8.):** JUPUS, der direkte Wettbewerber im Kanzlei-Intake, verlangt 97 € je Nutzer plus 97 € Plattformgebühr monatlich, Einrichtung kostenfrei — eine Dreier-Kanzlei zahlt dort rund 388 €. Daraus folgt: 150 € für eine ganze Kanzlei ist zu billig, 1.500 € Einrichtung sind gegen den Markt. **Entschieden am selben Abend: 249 € im Monat, ganze Kanzlei, alle Nutzer, alles inklusive, keine Nutzerzählerei und keine Zusatzkosten. Einrichtung kostenfrei bei zwölf Monaten Laufzeit. Gründungspreis 199 € für die ersten drei Kanzleien. Der Preis steht offen auf der Seite.** Offen bleibt nur, die tatsächlichen Modellkosten je Kanzlei zu messen — nicht um den Preis zu ändern, sondern um die Marge zu kennen.

**Entschieden am 7.8.:**

*Produktsprache statt Einzelstücke.* Alle Kundenseiten teilen die Architektur und unterscheiden sich in Identität — Farben, Schrift, Fotos, Wortwahl, Tonfall des Chats. Gleicher Grundriss, anderes Haus. Alvins Ziel: dass die Kunden unserer Kunden das für so normal halten wie Google oder eine KI zu benutzen. Individualisierung wird angeboten, aber bepreist, sonst wird aus dem Produkt eine Agentur.

*Wir behaupten nicht, das Layout sei getestet.* Wir sagen, was stimmt: Es folgt einer Logik — ein Versprechen, eine Handlung, keine Umwege — und ab dem ersten Kunden messen wir es. Daraus wird ein eigenes Produktmerkmal: vier Zahlen je Betrieb (Besuche, gestartete Chats, abgeschickte Anfragen, daraus entstandene Termine), ein Reiter, monatlich per Mail.

*Farben und Zugänge bei Legal:* Was der Mandant sieht, gehört der Kanzlei — Intake auf ihrer Domain, in ihren Farben. Was der Anwalt sieht, bleibt ZeitZurück — die App ist Werkzeug, nicht Auftritt.

*Gemeinsame Fußzeile für alle Kundenseiten:* links der Firmenname, darunter „Powered by ZeitZurück®", rechts Impressum und Datenschutz.

*„Guten Tag", nie „Grüß Gott"* — in allen ZeitZurück-Chats.

**Alvins Leitsatz für das Legal-Dashboard**, aufgeschrieben, weil er die Positionierung ist: Es soll das Erste sein, was ein Anwalt am Morgen sieht — ein Überblick über die E-Mails (was wichtig ist und was nur Lärm), der Tag auf einen Blick, und am liebsten erzählt es ihm das, während er sich die Zähne putzt. Vier verkaufbare Versprechen: besser eingeteilter Tag, vorbereiteter Start, gesparte Zeit, mehr verrechenbare Stunden. Die Tagesübersicht ist der erste der drei Bausteine; es folgen der sortierte Posteingang und das Vorlesen. Dazu neu auf der Liste: Videotermine über das Dashboard (vorher Verschwiegenheit, Serverstandort und Aufzeichnung klären).

---

*Stand 6. August, Abend. Caesar ist fertig geschnürt — es fehlt nur noch sein Ja.*

**Heute erledigt (Caesar-Tag):** Die **Muster-Rechnung für Caesar** mit seinen echten Daten (aus seiner Rechnung 20261035: Adresse, IBAN, FN) im neuen Beleg-Design, mit seinem Logo-C als C von CAESAR — alles auf einer Linie, eine Größe, „aus einem Guss". Dieselbe Wortmarke live auf der Caesar-Website (Hero, Navigation, Fußzeile — die HTML liest ein einziges `caesar-c-hell.png`). Das **Logo-C neu aufgebaut**: In seiner PDF steckt es nur als 112-Pixel-Bild; jetzt in 8-facher Auflösung mit weichen Kanten, ohne Kreis, auf Alvins Wunsch Stufe 3 (~12 % schlanker). Der **Gründungskunden-Einseiter** als PDF (Anker „regulär 89,–", volles Büro, keine Registrierkassenpflicht). Und die **ganze SEPA-Strecke** (siehe „Geld") — inklusive Ende-zu-Ende-Test als „Alexander Höller (TEST)" mit Stripes Test-IBAN: Checkout → Einzug → Webhook → Rechnung ZZ 03/2026 automatisch angelegt und als bezahlt vermerkt → Mail an Alvin. Testdaten danach restlos entfernt (Rechnung gelöscht, Test-Abo storniert), die Nummer bleibt für die erste echte Rechnung frei. Alex weiß von alledem noch nichts — der Test lief mit Alvins Mailadresse, im Testmodus verschickt Stripe keine Kundenmails.

**Entschieden am Rand:** Die Montage-Seite behält bewusst ihr eigenes, zentriertes Layout — mindestens bis nach Caesar. Zwei verschieden aussehende Seiten auf derselben Engine sind auch ein Verkaufsargument: keine Vorlage von der Stange. Beim Caesar-Bau wird das Standard-Layout geschärft, dann fällt die Entscheidung mit frischem Blick neu.

**Am Abend dazugekommen:** Die Listen-Suche ist gebaut — ein eigener Baustein am Ende von nummernkreis.js, der die fertigen Karten filtert, leere Abschnitte versteckt und „x von y Einträgen" zeigt, mit klebrigem Suchfeld über den Listen. Ausgeliefert ist sie noch nicht: Ein GitHub-Pages-Vorfall blockiert das zeitzurueck-Repo (ein nicht abbrechbarer Zombie-Lauf), ein Wecker prüft alle 45 Minuten; notfalls morgen gemeinsam die Pages-Einstellung neu speichern. Außerdem: Impressum und Datenschutz für Caesar sind live (vier gold markierte offene Angaben = die vier Fragen an Alexander), die Schriften der Caesar-Seite werden jetzt selbst gehostet (Google Fonts raus), und die Visitenkarte ist final — mit der richtigen Nummer +43 676 46 77 626 (die alte Karte hatte eine falsche). Beschlossen: ein Preis-Reiter in der App (schreibt in dieselben Supabase-Tabellen, aus denen der Chat liest — eine Quelle) plus eine halbautomatische Preis-Mail (n8n macht einen Vorschlag, ein Klick bestätigt).

**Als Nächstes:** Morgen (7.8.) der WKO-Termin. Danach das Gespräch mit Alex — das Paket liegt bereit: Muster-Rechnung mit seinem Logo, Einseiter, Zahlungslink. Sagt er ja, folgt der Rest aus Fragebogen und Übergabe-Checkliste: Betrieb Caesar anlegen (Farben, Logo, Wissen — echte Preise erst von ihm), Chat auf die Hausordnung, Link schicken, fertig. Roli (Evolution Ears) danach mit Front Office. An Caesar wird erst nach dem Termin und seinem Ja weitergearbeitet. Danach wartet Alvins **ZeitZurück-für-Rechtsanwälte-Pitch** (Brainstorming mit SOL liegt vor — Alvin glaubt: das wird groß).

**Neue Kundenseiten** entstehen erst mit einem echten, ausgefüllten Fragebogen. Der Fragebogen ist dafür geprüft und trägt fast alles; was er bewusst nicht sammelt, holt die Übergabe-Checkliste unten.

## Nach dem Fragebogen — die Übergabe-Checkliste

Was der Fragebogen bewusst nicht einsammelt und vor dem ersten Beleg da sein muss:
Bankdaten (IBAN/BIC/Bank — persönlich besprechen, nie ins Formular) · Logo-Dateien in brauchbarer Auflösung · Zugänge zu Domain, E-Mail-Anbieter und Google-Konto · Arbeitszeiten und Urlaub in der App gegenprüfen · AVV-Bestätigung ist im Fragebogen bereits enthalten.

---

## Bewusst verschoben — und warum

| Verschoben | Warum |
|---|---|
| Anzahlung und Teilrechnung | Erst wenn ein Betrieb es braucht. Frage steht im Fragebogen. |
| Mahnwesen | Kein Kunde, keine offenen Posten. |
| Gründerpreise live in Stripe | Sandbox steht (Link, Preise, Webhook). Live erst nach Kanzlei-Antworten und einem Ja. |
| EU-Marke | ~800 € ohne Umsatz nicht sinnvoll. Frist hängt am AT-Anmeldetag. |
| Gemeinde Wolfsgraben | **Gestrichen** auf Alvins Wunsch. Warme Tür, aber keine vierte Baustelle ohne ersten Kunden. |
| Eigene Domain Montageservice | Hängt am Namen, der am WKO-Termin hängt. Solange steht `n8n.cloud` in Kundenmails. |
| n8n v3 | Durchsicht aller Abläufe im Oktober. |

---

## Gelernt

- **Wir hätten fast die Preise gesenkt, ohne dass je ein Mensch „zu teuer" gesagt hat.** Zweifel braucht ein Signal von außen, nicht von innen.
- **Erfundene Daten sind schlimmer als fehlende.** Lieber „das weiß ich nicht" als eine glaubwürdige Erfindung.
- **Der Chat erfindet seltener, als man denkt — man schreibt es ihm hinein.** Die Gewerbe-Absage, die einen Auftrag gekostet hätte, stand wörtlich im Prompt. Erst nachlesen, dann dem Modell die Schuld geben.
- **Alles, was zuverlässig sein muss, gehört in deterministischen Code.** Der Chat sollte eine Kalenderkennung weiterreichen; es stand ausdrücklich im Text; er gab `null`. Das Modell darf formulieren und einordnen — keine Schlüssel tragen.
- **Behaupten ist billig, Prüfen ist die Arbeit.** Eine Suche nach `'M'` fand das Präfix nicht, weil im Code `'M '` steht, mit Leerzeichen.
- **Rechte sind kein Nebenschauplatz.** Die Archivtabelle war für die App gar nicht beschreibbar, und gleichzeitig durfte die App sie per `TRUNCATE` leeren. Beides gefunden, weil der Ablauf mit einer Probedatei durchgespielt wurde statt „sieht richtig aus".
- **Ein Wächter, dessen Fehlschlag niemandem auffällt, ist kein Wächter.** Der tägliche Weckruf gegen das Pausieren der Datenbank war vier Tage tot.
- **Der gewünschte Zustand darf keinen Alarm auslösen.** Ein Termin, der schon gelöscht ist, ist kein Fehler.
- **Ein offensichtlich falscher Wert muss Widerspruch auslösen.** Ein Auftrag wurde auf 2024 gebucht und lief kommentarlos durch. Nicht der Code war schuld — es fehlte die Rückfrage.
- **Nie eine Datei hochladen, ohne den Inhalt zu prüfen.** `app.html` wurde einmal mit dem Wort „null" überschrieben, weil eine Variable beim Seitenwechsel verloren ging. Seitdem bricht der Upload bei unplausibler Größe ab.
- **Eine Sperre, die nur „nichts passiert" meldet, wird für Erfolg gehalten.** Die Datenbank verweigert das Löschen einer verschickten Rechnung — ohne Fehler, mit null Zeilen. Die App hätte „gelöscht" gesagt.
- **Nicht jeder Klick kommt von einem Menschen.** Postfächer öffnen Links, bevor jemand sie sieht.
- **Eine Änderung an zwei Stellen ist eine Änderung, die man einmal vergisst.** Der Nummernkreis stand in zwei Dateien; repariert war nur eine, und die Vorführung verbrauchte echte Rechnungsnummern.
- **Gegen die Daten kommt kein Verbot an.** Der Chat fragte Kunden nach dem IKEA-Modell. Drei immer schärfere Verbote im Prompt haben nichts geändert — die Zeittabelle selbst hieß `KALLAX Regal`, `PAX Schrank`. Erst als die Zeilen nach Art und Größe benannt waren, hörte er auf. Wenn Anweisung und Daten sich widersprechen, gewinnen die Daten.
- **In den Daten stecken Annahmen, die niemand beschlossen hat.** Dieselbe Tabelle unterstellte, dass jeder Kunde bei IKEA kauft. Wer ein Regal vom Tischler hatte, wurde nach einem BILLY gefragt.
- **Dasselbe Ding an zwei Stellen — dreimal in drei Tagen.** Nummernkreis, Angebotsnummer, Belegansicht: jedes Mal lag die Logik in `app.html` *und* in `nummernkreis.js`, jedes Mal habe ich nur eine gepflegt und gemeldet, es sei erledigt.
- **Eine Signaturprüfung testet man mit einem echten Ereignis — sie war seit dem Bau kaputt.** Der Stripe-Rückruf verglich die Unterschrift mit einem nachgebauten JSON-Text statt mit dem Roh-Text der Anfrage; jede echte Meldung wäre still verworfen worden. Aufgefallen erst beim Durchspielen mit einem echten Checkout.
- **Der Status ist nicht die Auslieferung.** Ein GitHub-Pages-Vorfall färbte alle Läufe rot — bei Caesar war trotzdem längst alles live (nur die Statusmeldung war abgestürzt), beim zeitzurueck-Repo blockierte ein nicht abbrechbarer Zombie-Lauf die Auslieferung wirklich. Zwei verschiedene Wahrheiten hinter identisch roten Kreuzen: Erst der Blick auf die echte Live-Seite zählt, in beide Richtungen.
- **Das Nummernkreis-Rezept lebt jetzt an drei Stellen.** `app.html`, `nummernkreis.js` und der Stripe-Rückruf in n8n zählen dieselbe Folge. Wer die Zählweise ändert, ändert sie dreimal — das steht hier, damit es niemand vergisst.
- **In fremdem Code, den man nicht lesen kann, schneidet man nicht.** Besser ein eigener Baustein am Dateiende, der sich zuletzt einhängt und still scheitert, als fünf geratene Änderungen mitten hinein.
- **Prüfen kommt vor Hochladen, nicht danach.** Einmal falsch maskierte Zeilenumbrüche, sofort committet — die App war kaputt, bis die alte Fassung zurück war.
- **Wer eine Liste filtert, muss den anderen Weg dorthin bauen.** Angebote aus den Belegen genommen, ohne Verweis vom Auftrag: das Angebot war nicht mehr erreichbar.
- **Ein schmaler Daten-Auszug lässt breite Leser still verhungern.** `_alleRechnungen` lud vier Spalten für den Nummernzähler; vier Bausteine lasen daraus Stand, Datum und Verweise — und scheiterten wortlos. Wer eine Abfrage schmal hält, muss wissen, wer die breiten Zeilen erwartet.
- **Wer nicht sieht, rät — und rät fünfmal.** Eine einzige Beschriftung hat fünf Anläufe gekostet, weil ich aus dem Quelltext erschlossen habe, was auf dem Bildschirm steht. Erst als der Baustein aufhörte, Datensätze zu suchen, und stattdessen las, was ohnehin dastand — eine Nummer wie `A 01/2026` *ist* ein Angebot —, war es in einem Zug erledigt.
- **Zwei Zeilen aus der Konsole schlagen zwei Stunden Vermutung.** Alvins Ausgabe `{"r":1,"j":157}` hat meine Erklärung in Sekunden widerlegt. Ich hätte viel früher danach fragen sollen.
- **Betriebe kaufen kein Werkzeug.** Sie kaufen, dass das Telefon nicht mehr für Dinge läutet, die keine Arbeit sind.
- **Der Vorsprung ist keine Technik, sondern Ortskenntnis.** Jeder kann einen Chat einbauen. Niemand sonst lernt die fünf Fragen, die der Frau vom Elektriker im Wienerwald wirklich gestellt werden.

---

## Wie wir mit fremden Testern arbeiten

Nicht helfen. Jede Stelle, an der man eingreifen möchte, ist genau die Stelle, die repariert gehört.
Nicht die Meinung mitschreiben, sondern **wo jemand zögert**. Die Pausen sind die Information.
Die **Wörter des Testers** übernehmen. Sagt jemand „Termin ausmachen" und bei uns steht „Anfrage senden", heißt der Knopf falsch.

---

## Offene Fragen

- Ist die 89er-Stufe genug wert, oder ist der Chat allein das Produkt?
- Welches Gewerbe wird die erste echte Spezialisierung?
- Wie verteidigen wir uns, wenn Plattformanbieter eigene KI-Assistenten mitliefern?
- Reicht ein Chat ohne Backend, wenn der Betrieb ohnehin einen Steuerberater hat?
- **Wer ist der erste zahlende Kunde — und bis wann?**

---

## Die eine unbequeme Zeile

Alles hier ist richtig und nützlich. Nichts davon ersetzt ein Gespräch mit einem Handwerker.

Die Technik wird jede Woche besser. Die Zahl der gefragten Menschen ist bei null geblieben. Wenn dieses Dokument in drei Monaten doppelt so lang ist und die zweite Zahl immer noch null, war es Beschäftigung.
