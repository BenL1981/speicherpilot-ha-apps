## 1.5

- Feste Obergrenzen für Reserve-Freigaben: Liegt ein Wert der genehmigten Ausnahme über `reserve_max_preis_eur` (1,00 €/kWh), `reserve_max_netz_kwh` (60 kWh) oder `reserve_max_kosten_eur` (30 €), gilt der Plan des Fahrzeugs als ungültig (Ladepunkt off, ERROR „über der festen Obergrenze“). Ein Einheitenfehler im Solver (ct statt €) erreicht EVCC nicht mehr als `smartCostLimit`.
- Direktstopp nach Absturz: Zeigt die Zustandsdatei beim Start eine laufende Freigabe (Reserve oder Nachlauf, „Ladefreigabe ein und freigegeben“), stoppt die Brücke EVCC auch dann direkt, wenn schon der erste Takt Home Assistant nicht erreicht.
- Weniger Warnungen nach Neustarts: Eine Reserve-Freigabe, die ein gültiger, frischer Plan nicht mehr nennt (vom Solver beendet, z. B. „Mindestreserve erreicht“), wird im Konto sofort als beendet gespeichert. Nach dem nächsten Neustart erscheint sie nicht mehr als Fortsetzungskandidat; bereits beendete Einträge werden beim Start nicht mehr als WARNING gemeldet. Echte Fortsetzungen bleiben unverändert und sichtbar.
- Python-Brücke 1.2.16. Drei neue Einstellungen mit Vorgabe (nicht in `apps.yaml`), sonst keine Sensoren, Attribute, Einheiten, Statuswerte oder Zustandsformate geändert (`schema` 1). Einzelheiten in RELEASE_EV_BRUECKE_1.5.md.

## 1.4

- Versionszählung: Auf EV-Brücke 1.3.23 folgt EV-Brücke 1.4.
- Gemeinsame Zahlenumwandlung: Die Brücke nutzt `as_float` aus `speicherpilot_zahlen.py` statt einer eigenen Kopie. Verhalten unverändert (gleiche Ergebnisse für Zahl, Text, `None`, NaN und ±Unendlich, geprüft gegen die frühere Kopie).
- Python-Brücke bleibt 1.2.15. Keine Sensoren, Attribute, Einheiten, Statuswerte oder Zustandsdateien geändert, keine neue Einstellung. Gehört zu Solver 1.6 und Auswertung 1.6. Einzelheiten in RELEASE_EV_BRUECKE_1.4.md.

## 1.3.23

- Eine genehmigte Reserve-Freigabe übersteht einen Neustart der Brücke (Vorfall 14.11.2026: Ein Brücken-Update beendete eine genehmigte, noch nicht begonnene Freigabe; eine neue Zustimmung war nötig). Die Freigabe aus der Zustandsdatei wird fortgesetzt, wenn ein gültiger, frischer Plan dieselbe `plan_id` mit genau den gespeicherten Bedingungen nennt und das Restbudget belegt ist: Die Ladung hatte nachweislich nicht begonnen, oder der EVCC-Sitzungszähler deckt den Ausfall ab. Die Grenzen (Energie, Kosten, Preis, Fenster) gelten für gespeicherten Stand, Ausfallzeit und neue Ladung zusammen; für die Zeit seit dem letzten Speichern wird zusätzlich der ungünstigste Fall zum Höchstpreis gebucht: volle Leistung für ein Speicherintervall (0,054 kWh) und, wenn die Ladung beim letzten Speichern lief, für das ganze Alter des gespeicherten Stands. Auch Energie, die vor der Entscheidung aus dem EVCC-Zähler gezählt wird, kostet den Höchstpreis.
- Im Zweifel bleibt es beim bisherigen Ende „Brückenneustart – Freigabe nicht fortgesetzt“, jetzt mit dem Grund in Klammern: Zustandsdatei defekt oder im Zweifel, Plan nennt die Freigabe nicht mehr oder mit anderen Bedingungen, EVCC-Zähler neu begonnen oder nicht gespeichert, Uhr vor dem gespeicherten Stand, Stand einer laufenden Ladung älter als 15 Minuten, kein gültiger Plan binnen 15 Minuten, manueller Stopp während des Ausfalls oder nicht auszuschließen (fortgesetzt wird nur, wenn es keine gespeicherte Beobachtung gab oder die NRGkick-Ladefreigabe unverändert ein ist), Entscheidungshelfer nach der Zustimmung neu geschrieben (Neustart von Home Assistant, auch ohne Ereignis an die App). Ein Zweifel nach unlesbarer Zustandsdatei endet nicht mehr durch einen Plan, der eine ausstehende Wiederherstellung meldet. Testladungen und Freigaben aus einer Datei von 1.3.20 werden nie fortgesetzt. Ein Neustart von Home Assistant verwirft Freigaben wie bisher.
- Der Beginn einer Reserve-Ladung wird gespeichert, bevor der erste Freigabebefehl an EVCC geht; die Ladung startet dadurch einmalig einen Takt (10 s) später. Lässt sich die Zustandsdatei nicht schreiben, startet keine Reserve-Freigabe. Reguläre Netzfreigabe, Stopps und Notstopp hängen weiterhin nicht vom Speichern ab.
- Neues Attribut `fahrzeuge.<name>.reserve.fortsetzung` (`offen` | `fortgesetzt` | `abgelehnt`, Grund, nachgebuchte Energie). Neue optionale Einstellungen `restart_continue_max_age_s` (900), `restart_continue_max_wait_s` (900) und `decision_change_tolerance_s` (60). Die Brücke prüft `freigabe_gueltig_bis`, wenn der Plan es nennt (Solver 1.3.22).
- Format der Zustandsdatei weiter `schema` 1 (je Kontoeintrag zusätzlich `angenommen`, `gestartet`, `bedingungen`, die 1.3.17 bis 1.3.20 übergehen). Bestehende Sensoren, Attribute, Einheiten und Statuswerte sind unverändert. Python-Brücke 1.2.15. Gehört zu Solver 1.3.22; Einzelheiten und gemischte Versionen in RELEASE_1.3.23.md.

## 1.3.20

- Ein manuelles Ausschalten der NRGkick-Ladefreigabe, während die Brücke nicht läuft oder neu startet, wird beim ersten Takt nach dem Start erkannt: Die Brücke speichert während einer Netz- oder Reserve-Freigabe, dass die Ladefreigabe ein war. Ist sie nach dem Start aus, wurde sie danach geschaltet, und zwar nicht von EVCC oder der Integration, und ist das Fahrzeug angeschlossen, gilt das als manueller Stopp wie im laufenden Betrieb (Ruhezeit bis zur vollen Stunde nach dem Ausschalten, höchstens eine Stunde; nur eine Person, die wieder einschaltet, hebt sie auf). Bisher gab die Brücke das Fahrzeug nach 120 s wieder frei.
- Ohne eindeutigen Beleg wird kein Stopp angenommen (Ladefreigabe wieder ein, von EVCC/Integration ausgeschaltet, eigener Stopp der Brücke, Notstopp, Fahrzeug nicht angeschlossen, gespeicherter Zustand älter als 15 Minuten, keine oder alte Zustandsdatei). Sind Ladefreigabe, EV-Automatik oder Steckerzustand beim Start nicht lesbar, wartet die Prüfung (`offen`), bis sie lesbar sind oder der gespeicherte Zustand zu alt ist. Der Grund steht je Fahrzeug im neuen Attribut `schalter_start`.
- Eigener EVCC-Stopp der Brücke (Beenden, fehlgeschlagener Takt): Der gespeicherte Zustand wird nur für Ladepunkte entfernt, deren Stopp EVCC bestätigt hat. Beim Beenden wird ein kurz zuvor gemeldetes Ausschalten von Hand noch als manueller Stopp gespeichert.
- Grenze: Schaltet EVCC die Ladefreigabe vor dem Start der Brücke selbst wieder ein, ist der Stopp nicht belegbar (`schalter_start.ergebnis` = `unklar`) und das Fahrzeug wird nach Plan freigegeben.
- Neue optionale Einstellung `restart_switch_max_age_s` (900). Während einer Netzfreigabe mit eingeschalteter Ladefreigabe wird die Zustandsdatei jetzt höchstens einmal je Minute geschrieben; kann dabei nur dieser neue Eintrag nicht gespeichert werden, steht das in `zustand_speicherfehler`, gilt aber nicht als Störung für den Wächter. Format der Zustandsdatei weiter `schema` 1 (ein zusätzlicher Eintrag `switch_seen`, den 1.3.17 übergeht).
- Bestehende Sensoren, Attribute, Einheiten und Statuswerte sind unverändert. Python-Brücke 1.2.14. Solver und Arbiter sind nicht betroffen.

## 1.3.17

- Ein manueller Stopp (NRGkick-Ladefreigabe von Hand aus) und seine Ruhezeit bis zur nächsten vollen Stunde überstehen einen Neustart der Brücke. Bisher gab die Brücke das Fahrzeug nach einem Neustart (auch nach dem automatischen Neustart durch den Herzschlag) nach 120 s wieder frei. Grenze: Ein Stopp von Hand, während die Brücke nicht läuft oder gerade neu startet, wird weiterhin nicht erkannt.
- Die Schutzpause nach Netzbezug bei teurem Strom oder SENEC-Entladung (`pv_schutz_bis`) übersteht einen Neustart ebenfalls.
- Reserve-Freigaben: Energie, Kosten und Ende einer Freigabe werden gespeichert. Eine Freigabe, die beim Neustart bekannt war, wird nie fortgesetzt und nie von null neu gezählt; die Brücke meldet dem Solver die bis dahin gelieferte Energie und das Ende „Brückenneustart – Freigabe nicht fortgesetzt“. Lief die Freigabe beim letzten Speichern, wird der Nachlauf weiter gezählt, einschließlich der Energie, die EVCC während des Ausfalls gezählt hat.
- Defekte Notstopp-Datei beim Start: Bisher brach der Start der Brücke mit einem Fehler ab und es wurde nichts mehr gesteuert. Jetzt wird die Datei als `.defekt` beiseitegelegt, alle Fahrzeuge werden wie nach einem Notstopp gesperrt (NRGkick-Ladefreigabe aus, Status `fehler`), bis die EV-Automatik aus- und wieder eingeschaltet wird. Eine fehlende Datei (Neuinstallation) sperrt nichts.
- Defekte Zustandsdatei beim Start: wird als `.defekt` beiseitegelegt; alle Fahrzeuge ruhen bis zur nächsten vollen Stunde wie nach einem manuellen Stopp, und eine bereits genehmigte Reserve-Freigabe wird nicht ausgeführt.
- Neue Datei `speicherpilot_ev_bruecke_state.json` im Zustandsordner; die Notstopp-Datei behält Namen und Format. Neue Attribute im Brückensensor: `zustand_start`, `zustand_speicherfehler`, `notstopp_datei_defekt`. Eine Sperre aus einer defekten Notstopp-Datei trägt in `notstopp_nrgkick` zusätzlich `datei_defekt: true`. Neue optionale Einstellungen `state_max_age_h` (72) und `state_save_interval_s` (60).
- Bestehende Sensoren, Attribute, Einheiten und Statuswerte sind unverändert. Python-Brücke 1.2.13.
- Image-Bau: Die AppDaemon-Basis 0.19.3 (AppDaemon 4.5.13) ist jetzt mit Digest festgelegt; der Inhalt der Basis ändert sich nicht. Port 5050 bleibt unverändert nur im internen Supervisor-Netz erreichbar.

## 1.3.16

- Gemeinsames Speichermodul 1.1 (in allen drei Images): Die Dateisperre der Zustandsdateien wartet beim Speichern höchstens 2 s und bei der Anmeldung beim App-Start höchstens 15 s statt unbegrenzt. Bleibt sie beim Speichern belegt, meldet die Brücke das wie jeden anderen Speicherfehler der Notstopp-Sperre (`notstopp_speicherfehler`, Wächter `stoerung`), die Sperre im Arbeitsspeicher gilt weiter und die Speicherung wird in jedem Takt wiederholt. Eine belegte Sperre hält den Takt damit nicht mehr an.
- Nach dem Speichern wird auch der Ordner auf den Datenträger geschrieben, damit die neue Datei einen Stromausfall übersteht.
- Grenze: Ein hängender Datenträger kann das Öffnen, Schreiben und `fsync` selbst weiter aufhalten; dafür gibt es keine Zeitgrenze.
- Der Python-Code der Brücke (1.2.12), Sensoren, Attribute, Einheiten, Statuswerte und Einstellungen sind unverändert.

## 1.3.11

- Der Notstopp schaltet die NRGkick-Ladefreigabe auch dann aus, wenn die Notstopp-Sperre nicht gespeichert werden kann (voller oder schreibgeschützter Datenträger). Ausgeschaltet wird vor dem Speichern, sodass auch ein hängender Datenträger den Stopp nicht verzögert. Die Sperre bleibt im Arbeitsspeicher aktiv, der Speicherfehler wird einmal gemeldet und die Speicherung in jedem Takt wiederholt. Grenze: Eine nicht gespeicherte Sperre geht bei einem Neustart der Brücke verloren, auch bei dem Neustart, den der Container-Wächter wegen des Speicherfehlers auslöst.
- Eine langsame oder fehlgeschlagene Diagnoseveröffentlichung allein stoppt das Laden nicht mehr. Sie wird als Warnung protokolliert, im Status angezeigt (`diagnosefehler_zuletzt`) und im nächsten Takt wiederholt. Fehler beim Lesen von HA oder beim Senden von Ladebefehlen lösen weiterhin den direkten EVCC-Sicherheitsstopp aus.
- Nach einem direkten Sicherheitsstopp bleiben die Ladepunkte für die übliche Stopp-Haltezeit (120 s) aus, statt im nächsten Takt sofort wieder freigegeben zu werden (`sicherheitsstopp_bis`).
- Ein nicht lesbarer Plan eines Fahrzeugs schaltet nur dieses Fahrzeug aus (Grund „Plan ungültig: …“, `plan_ungueltig`); das andere Fahrzeug folgt weiter seinem Plan.
- Bestehende Attribute, Einheiten und Statuswerte bleiben unverändert; es kommen nur Attribute hinzu.

## 1.3.9

- Unveränderte Befehlsauffrischungen werden weiter gesendet und auf DEBUG protokolliert. Neue Befehle und EVCC-Sollabweichungen bleiben auf INFO sichtbar.
- Schwankende HA-Abfragedauern allein lösen keine zusätzliche Statusveröffentlichung aus; der Diagnose-Herzschlag und sofortige fachliche Zustandsänderungen bleiben erhalten.
- PV-Bereitschaft nach dem Anstecken erklärt einen noch älteren, vom getrennten Fahrzeug stammenden Plantext eindeutig.
- Unveränderte Sicherheitsprüfungen, Netzwerkzeitbudgets, Befehlsreihenfolge, Wiederholungen und Ladeentscheidungen.

## 1.3.8

- Frische HA-Zustände gezielt über die dokumentierte Template-API abrufen; kein vollständiger Export aller Entitäten im normalen Sicherheitstakt.
- Zeitstempel, Benutzerkontext und Attribute bleiben vollständig erhalten. Bei fehlenden Template-Rechten bleibt der bisherige frische REST-Abruf verfügbar.
- Kommunikationsfehler werden kontrolliert gemeldet; direkter EVCC-Sicherheitsstopp, erneute Befehlszustellung und Fortschrittsüberwachung bleiben aktiv. Keine Verwendung alter Zustände nach einem Timeout.
- HA-Abfragedauer und letzter Kommunikationsfehler sind im Brückensensor sichtbar. Echte Programmfehler bleiben als Rückruffehler erkennbar.
- Unveränderte Wartezeiten: HA maximal 2,5 Sekunden, gemeinsames Arbeitsbudget 7 Sekunden, separater Sicherheitsstopp maximal 1,5 Sekunden.

## 1.3.5

- HA-Zustandsabruf wartet bis zu 2,5 statt 1,5 Sekunden, um kurze Antwortverzögerungen zu überbrücken.
- Gemeinsames 7-Sekunden-Zeitbudget, EVCC-Wartezeiten und direkte Sicherheitsstopp-Anforderung bei fehlgeschlagenem Abruf bleiben erhalten.
- Regression prüft eine erfolgreiche 2-Sekunden-Antwort, verbleibendes Zeitbudget und Sicherheitsstopp nach Timeout.

## 1.3.4

- Lesbare UTF-8-Protokolle: AppDaemon-ASCII-Umwandlung deaktiviert; persönliche App-Einstellungen bleiben erhalten.
- Auswertungsimage enthält highspy 1.15.1 für Ex-post und prüft die Abhängigkeit beim Start.
- Containerprüfungen rechnen jetzt auch im Auswertungsimage eine echte kleine Optimierung und prüfen Sonderzeichen gegen AppDaemons Logger.
- Dauerhaft fehlgeschlagene Auswertungsjobs werden als fachliche Warnung sichtbar; Liveness- und Hängerüberwachung bleiben aktiv, ohne Neustartschleife bei fachlichen Warnungen.

