# Versuchsplan: Luftfeuchte und Kleidung

Stand: 18. November 2026, ergänzt am 4. Dezember 2026 (Zusatzauswertung zu I3)

Dieser Plan prüft zwei Hypothesen an mir selbst: H15 (Luftfeuchte) und H1 (Kleidung). Die Kriterien, was für und was gegen eine Hypothese spricht, stehen hier **vor** Beginn fest und werden während des Versuchs nicht geändert.

Eine leere Vorlage für das Tagesprotokoll liegt in `tagesprotokoll-vorlage.csv`. Die Datei lässt sich mit Excel oder LibreOffice öffnen. Die ausgefüllten Tageswerte bleiben privat; die Ergebnisse veröffentliche ich nach Abschluss des Versuchs.

## Ablauf

Der Versuch dauert 14 Wochen, optional 16. Zuerst kommt die Luftfeuchte, weil sie in Studie 2 konstant gehalten werden muss.

| Tage | Studie | Phase | Bedingung |
| --- | --- | --- | --- |
| 1–14 | 1 Luftfeuchte | Beobachtung | Befeuchter aus, normal bekleidet. Luftfeuchte schwankt von selbst. |
| 15–21 | 1 Luftfeuchte | A | Befeuchter aus |
| 22–28 | 1 Luftfeuchte | B | Befeuchter an, Ziel 45–55 % |
| 29–35 | 1 Luftfeuchte | A | Befeuchter aus |
| 36–42 | 1 Luftfeuchte | B | Befeuchter an, Ziel 45–55 % |
| 43–56 | 2 Kleidung | A | Zu Hause normal bekleidet |
| 57–70 | 2 Kleidung | B | Zu Hause möglichst unbekleidet |
| 71–84 | 2 Kleidung | A | Zu Hause normal bekleidet |
| 85–98 | 2 Kleidung | B | Zu Hause möglichst unbekleidet |
| 99–112 | 2 Kleidung | C (optional) | Zu Hause Kompressionskleidung |

In Studie 2 läuft der Luftbefeuchter durchgehend, Ziel 45–55 %. Die Raumtemperatur bleibt in allen Phasen gleich und so warm, dass ich unbekleidet nicht friere. Kälte würde die Muskelspannung selbst erhöhen und das Ergebnis verfälschen.

## Was ich täglich notiere

Abends zur selben Uhrzeit, möglichst vor dem Blick auf das Hygrometer:

| Spalte | Bedeutung |
| --- | --- |
| Anspannung | Gesamte Körperspannung heute, 0 = keine, 10 = stärkste vorstellbare. **Hauptmessgröße.** |
| Gelenkknacken | 0 = keins, 1 = wenig (1–5-mal), 2 = mittel (6–20-mal), 3 = viel (über 20-mal) |
| Bewegungen | Anzahl der Episoden mit unwillkürlichen Muskelbewegungen |
| Darm | Darmbeschwerden, 0 bis 10 |
| Schlaf | Schlafqualität der letzten Nacht, 0 = sehr schlecht, 10 = sehr gut |
| Stunden zu Hause | Wie lange ich heute zu Hause war |
| Füße | barfuß, Socken oder Schuhe (überwiegend zu Hause) |
| Luftfeuchte, Raumtemperatur | Hygrometer-Werte, nach der Bewertung abgelesen |
| Besonderes | Krankheit oder Infekt, Medikationswechsel, Stress, Sport, ungewöhnliches Essen, Reisen; seit 4. Dezember Ort neuer Aphthen und Pickel (z. B. „Aphthe Unterlippe links“) |
| Aphthen neu, Pickel neu | Seit 4. Dezember: Zahl neuer Aphthen und neuer Pickel, auch 0 |
| Stuhlgänge | Seit 4. Dezember: Zahl der Stuhlgänge heute |

## Vorab festgelegte Kriterien

Für jede Studie vergleiche ich den Mittelwert der Anspannung in den A-Phasen mit dem in den B-Phasen.

**Studie 1, Luftfeuchte (H15)**

- **Spricht für H15:** Die Anspannung ist mit Befeuchter im Mittel mindestens 1,5 Punkte niedriger, **und** beide B-Phasen liegen jeweils unter der A-Phase davor.
- **Spricht gegen H15:** Der Unterschied ist kleiner als 0,5 Punkte, oder die Richtung ist in den beiden Durchgängen gegensätzlich.
- **Unklar:** alles dazwischen. Dann wird Studie 1 mit einem weiteren Durchgang wiederholt.
- **Zusätzlich:** In der Beobachtungsphase (Tage 1–14) prüfe ich, ob die Anspannung an trockenen Tagen höher war.

**Studie 2, Kleidung (H1)**

- **Spricht für H1:** Die Anspannung ist unbekleidet im Mittel mindestens 1,5 Punkte niedriger, **und** beide B-Phasen liegen jeweils unter der A-Phase davor.
- **Spricht gegen H1:** Der Unterschied ist kleiner als 0,5 Punkte, oder die Richtung ist in den beiden Durchgängen gegensätzlich.
- **Unklar:** alles dazwischen.
- **Phase C:** Ist die Anspannung mit Kompression ähnlich niedrig wie unbekleidet, geht es eher um die Art des Reizes als um die Bedeckung. Ist sie so hoch wie normal bekleidet oder höher, spricht das für die Bedeckung als Faktor.

Gelenkknacken, Bewegungen, Darm und Schlaf werte ich als Nebenmessgrößen aus. Sie können das Bild ergänzen, entscheiden aber nicht über das Ergebnis.

## Zusatzauswertung zu I3 (ergänzt am 4. Dezember 2026)

Diese Auswertung prüft den Einfall I3 aus der [Ideensammlung](../ideen.md): Hohe Anspannung geht anderen Beschwerden voraus und treibt sie mit an. Ich habe sie während des laufenden Versuchs ergänzt, aber bevor ich dazu etwas berechnet habe. Der Zeitpunkt ist durch den Git-Commit und die Veröffentlichung auf GitHub belegt. Die Kriterien für H15 und H1 oben bleiben unverändert.

**Zielgröße** sind die Darmbeschwerden. Der Schlaf wird genauso ausgewertet, ergänzt das Bild aber nur.

### Vorbereitung der Tabelle

Die Auswertung geht in Excel oder LibreOffice, in einer Kopie des Tagesprotokolls. Die Spaltenbuchstaben gelten für die Vorlage: G = Anspannung, J = Darm, K = Schlaf, Q = Aphthen neu, R = Pickel neu, S = Stuhlgänge. Die folgenden Hilfsspalten kommen dahinter; die Formeln stehen für Zeile 2 und werden nach unten kopiert.

| Spalte | Inhalt | Formel oder Regel |
| --- | --- | --- |
| T | Block | Jede Phase bekommt eine eigene Nummer: Beobachtung = 1, die A- und B-Phasen von Studie 1 = 2 bis 5, von Studie 2 = 6 bis 9, Phase C = 10. Wird Studie 1 wiederholt, geht es mit 11 weiter. |
| U | Ausschluss | 1 an Tagen mit Krankheit, Infekt oder Medikationswechsel, an den zwei Tagen danach und an allen Tagen einer abgebrochenen Phase; sonst 0. |
| V | Schlafprobleme | `=WENN(K2="";"";10-K2)` (hohe Werte = schlechter Schlaf) |
| W | Anspannung, phasenbereinigt | `=WENN(ODER(G2="";U2=1);"";G2-MITTELWERTWENNS(G:G;T:T;T2;U:U;0))` |
| X | Darm, phasenbereinigt | wie W, mit J statt G |
| Y | Schlafprobleme, phasenbereinigt | wie W, mit V statt G |
| Z | Stuhlgang-Abweichung | `=WENN(S2="";"";ABS(S2-MEDIAN(S:S)))` (Abstand zur eigenen üblichen Zahl; mehr und weniger Stuhlgänge zählen beide als Abweichung) |
| AA | Stuhlgang-Abweichung, phasenbereinigt | wie W, mit Z statt G |
| AB | Paar gültig | `=WENN(UND(T3=T2;ANZAHL(W2;X2;W3;X3)=4);1;0)` |
| AC | Anspannung heute | `=WENN(AB2=1;W2;"")` |
| AD | Darm heute | `=WENN(AB2=1;X2;"")` |
| AE | Anspannung morgen | `=WENN(AB2=1;W3;"")` |
| AF | Darm morgen | `=WENN(AB2=1;X3;"")` |

Fehlende Werte bleiben leer. Eine 0 ist ein gültiger Wert und darf nie für „nicht eingetragen“ stehen. Die Phasenbereinigung zieht von jedem Wert den Mittelwert seiner Phase ab; so erzeugen die Phasenwechsel selbst keinen scheinbaren Zusammenhang.

Für die Ausschlüsse gilt in dieser Auswertung die Regel oben. Für H15 und H1 bleibt es bei „Gesundheit geht vor“: Eine Phase mit Medikationswechsel wird dort gesondert ausgewertet.

### 1. Was kommt zuerst: Anspannung oder Darmbeschwerden?

Eine Korrelation misst, wie stark zwei Messreihen gemeinsam steigen und fallen (−1 bis +1). Werte, die von Tag zu Tag ähnlich bleiben, erzeugen allein dadurch scheinbare Vorläufe. Deshalb verwende ich eine **Teilkorrelation**: Sie rechnet den Vortageswert der Größe heraus, die vorhergesagt werden soll.

- **Vorwärts:** Anspannung heute mit Darm morgen, ohne den Einfluss von Darm heute
  `=(KORREL(AC:AC;AF:AF)-KORREL(AC:AC;AD:AD)*KORREL(AD:AD;AF:AF))/WURZEL((1-KORREL(AC:AC;AD:AD)^2)*(1-KORREL(AD:AD;AF:AF)^2))`
- **Rückwärts:** Darm heute mit Anspannung morgen, ohne den Einfluss von Anspannung heute
  `=(KORREL(AD:AD;AE:AE)-KORREL(AC:AC;AD:AD)*KORREL(AC:AC;AE:AE))/WURZEL((1-KORREL(AC:AC;AD:AD)^2)*(1-KORREL(AC:AC;AE:AE)^2))`

Kriterien:

- **Spricht für I3:** Vorwärts ist mindestens 0,2 **und** mindestens 0,15 größer als Rückwärts.
- **Spricht gegen I3:** Vorwärts ist kleiner als 0,1 (kein erkennbarer Vorlauf der Anspannung), **oder** Rückwärts ist mindestens 0,2 und mindestens 0,15 größer als Vorwärts (dann gehen eher die Beschwerden der Anspannung voraus).
- **Unklar:** alle übrigen Fälle, außerdem immer, wenn es weniger als 60 gültige Paare gibt (`=SUMME(AB:AB)`).

Für den Schlaf lege ich dieselben Paarspalten mit den Schlafproblemen (Y) statt Darm (X) an und rechne dieselben Formeln. Der Schlafwert beschreibt die Nacht vor dem Eintrag. Vorwärts heißt damit: Anspannung heute mit der folgenden Nacht. Rückwärts heißt: die Nacht vor heute mit der Anspannung morgen. So vergleiche ich keine zwei Werte, die am selben Abend eingetragen wurden.

Für die Stuhlgänge ebenso, mit der Stuhlgang-Abweichung (AA) statt Darm. Sie wird erst seit dem 4. Dezember 2026 erfasst; auch für sie gilt die Mindestzahl von 60 gültigen Paaren.

In einer groben Simulation mit Zufallsdaten ergab sich ohne echten Vorlauf in 3 bis 5 % der Fälle „spricht für I3“. Bei einem mittleren echten Vorlauf ergab sich in 2 bis 5 % der Fälle „spricht gegen I3“.

### 2. Bessern sich die Beschwerden mit, wenn die Anspannung sinkt?

Verglichen werden die Rohwerte der Darmbeschwerden, ohne ausgeschlossene Tage. Jede Studie wird zuerst für sich bewertet:

- **Auswertbar** ist eine Studie, wenn ihr unverändertes Ergebnis für die Anspannung oben „spricht für H15“ bzw. „spricht für H1“ lautet.
- **Spricht für I3:** In der auswertbaren Studie ist der Darm-Mittelwert der B-Phasen mindestens 1 Punkt niedriger als der der A-Phasen, **und** der Darm-Mittelwert jeder B-Phase liegt unter dem der A-Phase davor.
- **Spricht gegen I3:** In der auswertbaren Studie unterscheiden sich die Darm-Mittelwerte von A und B um weniger als 0,5 Punkte, oder sie sind in B höher.
- **Spricht ebenfalls gegen I3:** In einer Studie sinkt die Anspannung von A nach B um weniger als 0,5 Punkte oder steigt, die Darmbeschwerden bessern sich aber um mindestens 1 Punkt, und jede B-Phase liegt unter der A-Phase davor. Dann wirkt die Maßnahme auf anderem Weg als über die Anspannung.
- **Spricht ebenfalls gegen I3:** Eine B-Phase wird abgebrochen, weil sich Darm oder Schlaf deutlich verschlechtern.
- Sonst ist das Ergebnis einer Studie unklar oder, wenn sie nicht auswertbar ist und keiner der Gegen-Punkte zutrifft, entfällt es.

Zusammengeführt: **für I3**, wenn mindestens eine Studie „für“ und keine „gegen“ ergibt; **gegen I3**, wenn mindestens eine „gegen“ und keine „für“ ergibt; sonst **unklar**. Für den Schlaf gilt dasselbe mit den Schlafproblemen, für die Stuhlgänge mit der Stuhlgang-Abweichung; bei ihr zählen nur Phasen, die ab dem 4. Dezember 2026 vollständig erfasst sind.

Mittelwerte einzelner Phasen schwanken schon durch Zufall um 1 bis 2 Punkte. Deshalb muss jede B-Phase für sich unter der A-Phase davor liegen.

### 3. Aphthen und Pickel

Ab dem 4. Dezember 2026 trage ich täglich die Zahl neuer Aphthen und neuer Pickel ein, auch 0 (Spalten Q und R). Eine Hilfsspalte prüft, ob in den drei Tagen danach mindestens eine neue Aphthe auftrat: `=WENN(SUMME(Q3:Q5)>0;1;0)`. Dann vergleiche ich zwei Anteile, ohne ausgeschlossene Tage: Tage mit Anspannung 7 oder mehr, auf die eine neue Aphthe folgte, und Tage mit Anspannung 3 oder weniger, auf die eine folgte. Das Gleiche für Pickel.

- **Hinweis für I1 bzw. I2:** Der Anteil nach hoher Anspannung ist mindestens doppelt so groß wie nach niedriger, bei mindestens 5 neuen Aphthen bzw. Pickeln insgesamt.
- **Hinweis gegen I1 bzw. I2:** Der Anteil nach hoher Anspannung ist gleich groß oder kleiner.
- **Unklar:** alle übrigen Fälle.

Die Zahlen werden klein sein. Das Ergebnis ist deshalb nur ein Hinweis, keine Entscheidung.

### Gesamturteil zu I3

- **Gestützt:** Für den Darm ergeben Auswertung 1 und Auswertung 2 jeweils „spricht für I3“.
- **Geschwächt:** Für den Darm ergibt mindestens eine der beiden Auswertungen „spricht gegen I3“ und keine „spricht für I3“.
- **Unklar:** alle übrigen Fälle. Entfällt Auswertung 2, ist auch ein „spricht für“ aus Auswertung 1 nur ein Hinweis.

Die Stuhlgänge dienen als Kontrolle, weil sie gezählt und nicht eingeschätzt werden: Lautet das Gesamturteil „gestützt“, ergibt aber die Stuhlgang-Abweichung in Auswertung 1 oder 2 „spricht gegen I3“, wird das Gesamturteil zu „unklar“. Schlaf, Aphthen und Pickel werden berichtet, ändern das Gesamturteil aber nicht.

### Grenzen dieser Auswertung

- Ein zeitlicher Vorlauf zeigt keine Ursache. Anspannung und Darm können beide einem dritten Einfluss folgen, etwa Essen, Wetter oder seelischer Belastung. Folgen beide einer trägen, gemeinsamen Ursache, ergab die Simulation in 10 bis 15 % der Fälle fälschlich „spricht für I3“.
- Anspannung, Darm und Schlaf sind meine eigenen Einschätzungen vom selben Abend, ohne Verblindung. Eine gute oder schlechte Abendstimmung kann alle drei zugleich verschieben und echte Vorläufe verdecken. Deshalb zähle ich seit dem 4. Dezember 2026 zusätzlich die Stuhlgänge. Sie decken aber nur einen Teil des Versuchs ab und erfassen nicht alle Darmbeschwerden.
- Seit dieser Ergänzung weiß ich, dass ich eine Mitbesserung von Darm und Schlaf erwarte. Das kann meine Einträge färben.
- Die Schwellen beruhen auf einer groben Simulation, nicht auf einer genauen Berechnung.

## Grenzen

- Ich weiß in jeder Phase, welche Bedingung gilt. Meine Erwartung kann die Bewertung beeinflussen. Ein Ergebnis, das für eine Hypothese spricht, ist deshalb ein Hinweis, kein Beweis. Ein Ergebnis, das dagegen spricht, wiegt umso schwerer.
- Andere Einflüsse wie Wetter, Stress oder Infekte können eine Phase verfälschen. Deshalb gibt es zwei Durchgänge, und deshalb notiere ich Besonderes.
- Ein Einzelfall gilt nur für mich.

## Gesundheit geht vor

- Vor Beginn bespreche ich den Versuch mit meinem Arzt. Ändert sich während des Versuchs eine Medikation, notiere ich das unter „Besonderes“; die betroffene Phase wird gesondert ausgewertet.
- Die ärztliche Abklärung meiner Beschwerden läuft parallel und wird nicht auf das Ende des Versuchs verschoben.
- Wenn sich die Beschwerden in einer Phase deutlich verschlechtern, breche ich die Phase ab und notiere das. Auch das ist ein Ergebnis.
