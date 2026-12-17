# Dragon Merge: Testfassung 0.1.50 (Windows)

Stand: 17.12.2026. Für Windows 10 und 11, je rund 47 MB.

| Fassung | Wofür | Download |
|---|---|---|
| **Normal** | Zum Spielen | [Dragon-Merge-Setup.exe](https://github.com/Yadion/dragon-merge-download/raw/main/Dragon-Merge-Setup.exe) |
| **DEV** | Zum gezielten Testen: Dev-Menü (F10), eigener Spielstand | [Dragon-Merge-DEV-Setup.exe](https://github.com/Yadion/dragon-merge-download/raw/main/Dragon-Merge-DEV-Setup.exe) |

Beide Fassungen können nebeneinander installiert sein.

## Installieren

1. Datei herunterladen und doppelklicken.
2. Windows warnt, weil die Datei nicht signiert ist: „Weitere Informationen“, dann „Trotzdem ausführen“.
3. Dem Assistenten folgen. Adminrechte sind nicht nötig.

Für ein Update einfach die neue Setup ausführen, der Spielstand bleibt. Entfernen geht über Windows-Einstellungen > Apps.

## Patchnotes

Besonders hilfreich für 0.1.50: Fehlt dir eine Information, die vorher dauerhaft zu sehen war? Und wie klingt der neue Etappen-Ton?

### Dragon Merge 0.1.50: Weniger Text, mehr Bild

*17.12.2026*

Der Bildschirm war voller Schrift: 15 Bestände in der ersten Minute, Namen auf jeder Station, Zahlen unter jedem Turm, drei Log-Zeilen, die im Kampf nie verschwanden, und vieles doppelt. Mit 0.1.50 steht nur noch da, was du gerade brauchst. Der Rest kommt beim Draufzeigen.

---

#### Geändert: Die Kopfleiste wächst mit dir

- In der ersten Minute siehst du Neutral, Feuer als gedimmte Vorschau, Gold und die Zonenleiste. Mehr gibt es da noch nicht.
- **Mit dem ersten Tor** kommen Beute-Element, Dauerbonus, Ur-Essenz und Tore dazu.
  - Jedes neue Element erscheint, sobald das vorige frei ist.
  - Sternsteine erscheinen, sobald du einen hast, spätestens am Ende des ersten Kapitels.
- Was einmal da war, bleibt da, auch wenn der Bestand wieder auf 0 fällt. Alte Spielstände sehen sofort alles, was ihnen zusteht.
- Die kleine Zahl der Reinen Essenz steht nur noch bei Elementen, von denen du welche hast.
- Der Dauerbonus zeigt „+21%“. Dass er für ATK und HP gilt, steht im Tooltip.
- **Mindestens Größe 12:** Alle Beschriftungen in Kopfleiste und Menüs waren zum Teil nur 9 bis 11 groß.

#### Geändert: Die Basis ist ruhiger

- **Stationsnamen nur beim Draufzeigen.** In der Einführung stehen sie weiter immer da. Die Pfeile, wo etwas zu tun ist, bleiben.
- **Keine Zahlen mehr unter den Türmen.** Den Stand zeigt die leuchtende Treppe. Beim Draufzeigen steht kurz „Erde 40/100“.
- **Sanduhr:** „Zeitwende“ steht nur da, wenn sie bereit ist, jetzt auf einer dunklen Platte statt auf der Flamme. Alles andere beim Draufzeigen.

#### Geändert: Weniger doppelt

- **Oben links steht nur noch eine Meldung**, die nach 5 Sekunden ausblendet, auch im Kampf. Bisher standen dort drei Zeilen, im Kampf für immer.
- Meldungen, die schon anders zu sehen sind, stehen nicht mehr zusätzlich dort. Das betrifft:
  - Ortswechsel und Beschwörungsergebnis
  - Torsieg mit Szene, Erfolge und Ereignisse
  - Niederlagen und Wächtersprüche
  - Ur-Essenz-Funde und „Rückmeldung gespeichert“ mit Ordnername

  Im Protokoll im Info-Reiter und in deiner Rückmeldung stehen sie weiter vollständig. Die Essenz eines Torsiegs steht jetzt auf der Tafel der Torszene.
- **Ziel:** Kein „Ziel:“ mehr davor, kein „Klicke hier.“ und keine Wege wie „(Beschwören > Drachenei)“.
  - In der Einführung bleibt die Zeile frei, solange die Karte unten links den Schritt zeigt. Ist sie weggeklickt, steht dort kurz „Einführung 3/8“.
- **Kampf:**
  - Das Banner „Etappe 6: Elementarwelle“ entfällt. Der Name leuchtet stattdessen kurz in der Zonenleiste auf.
  - Die Bossleiste nennt nur den Namen.
  - Drachennamen erscheinen beim Draufzeigen.
  - Die Tempoanzeige „x5“ im Feld ist weg, der Knopf zeigt das Tempo.
- **Turm:** Beim Farmen erscheint nur noch die Beute statt „SIEG 12 +3.4K“.
- Der Vormarsch-Knopf heißt nur noch „Bis zum Tor“, „Halten“ oder „Durchs Tor“.

#### Geändert: Der Level-Knopf

- Er heißt nur noch „Level +1“. Wird er grau, steht dort, was fehlt, zum Beispiel „Fehlt: 1.2K“. Die Rechnung steht im Tooltip.
- Bisher wurden die Kosten auf dem Knopf abgeschnitten.

#### Geändert: Tiefe am Tor

- Geschosse, Treffer und Spezialangriffe werden zum Tor hin kleiner, wie die Gegner.
- Feuerwand und Flutwelle laufen bis in die Toröffnung und verschwinden dort, statt auf der Mauer zu stehen.
- Der Schein am Tor füllt den Torbogen und fällt flach auf die Straße. Bisher lag ein Kreis vor dem Tor.

#### Geändert: Töne für Siege

- **Eigener, leiser Ton für geschaffte Etappen**, Turm-Ebenen und das Farmen. Bisher war eine Etappe stumm.
- Das Horn spielt nur noch bei Torboss, Wächter und Ebene 100 im Turm. Bisher spielte es auch bei jeder Turm-Ebene, beim Farmen, beim Golddrachen und bei der Zeitwende.
- Die Zeitwende endet auf dem tiefen Schlag, die frühe Zeitwende mit rieselndem Sand.

#### Behoben

- **Intro:** Die Basis schimmerte über einer halben Sekunde lang durch den Wald. Die Altarflamme brannte, während der Drache noch darin stand. Jetzt zündet sie, wenn er losgeht.
- Im Level-Tooltip von Neutral-Drachen stand „Neutral 100%, Neutral 70%“.

---

### Dragon Merge 0.1.49: Das Spiel sagt dir, was passiert

*17.12.2026*

Viel Wichtiges stand bisher nur in drei kleinen Zeilen im Log, und bei offenem Menü gar nicht. Knöpfe blieben grün, obwohl nichts ging, und der Guide nannte alte Regeln. Mit 0.1.49 sagt dir das Spiel dort Bescheid, wo du gerade hinschaust.

---

#### Geändert: Wichtiges kommt dort an, wo du hinschaust

- **Ansagen liegen über den Menüs.** „Stern 4!“ und andere Feiern sind jetzt auch im Team-Menü und beim Händler zu sehen, auch in der Pause. Bisher spielten sie verdeckt dahinter. Es steht immer nur eine Ansage da, die neue ersetzt die alte.
- **Fenster für Wichtiges:**
  - Stern 3 nennt die neue Passive.
  - Stern 5 zeigt, was das Erwachen bringt.
  - Am Ende eines Turms erklärt ein Fenster beim ersten Mal, wie Forschung weitere Ebenen öffnet. Danach kommt nur noch eine Ansage.
- **Ansagen** gibt es jetzt auch für gefundene Ur-Essenz, einen vollen Sammelbalken und das Ergebnis des Uralt-Rituals. Der seltene Torbonus von +1 Ur-Essenz steht auf der Tafel des Torsiegs.

#### Geändert: Knöpfe sagen, was fehlt

- **„Level +1“ wird grau, solange Essenz fehlt**, und zeigt den Stand, zum Beispiel „Level +1: 12 von 40“. Die Rechnung mit Neutral zu 70 % und anderen Elementen zu 40 % steht im Tooltip.
- Kommt Essenz dazu, wird der Knopf grün, ohne dass du das Menü neu öffnen musst. Das gilt auch für den Stern.
- Graue Knöpfe nennen den Grund im Tooltip: Verschmelzen, Ei, Verbesserung, Erforschen, Sternstein und Uralt-Ritual.

#### Geändert: Hinweise und Ziel

- **Hinweiskarten kommen nicht mehr zu spät.** Ist der Anlass vorbei, etwa weil das Ei schon geschlüpft ist, erscheint die Karte nicht. Einmalige Anlässe wie das Torsiegel landen still im Buch, alle anderen kommen beim nächsten passenden Moment.
- Eine Karte, die nicht mehr passt, hält die übrigen nicht mehr auf. Während ein Fenster offen ist, erscheinen keine Karten.
- **Das Ziel oben links ist anklickbar** und führt hin: ins Team, auf die Karte, in die Forschung oder zur Zeitwende.
  - Niederlagen gehen jetzt vor: Der letzte Versuch am Tor steht vor einem freien Teamplatz.
  - „Auto-Team“ steht nicht mehr im Ziel, denn Basis und Kampf haben diesen Knopf nicht.
  - In der Einführung zeigt die Zeile den Schritt, etwa „Schritt 3 von 8“, und führt mit einem Klick zu ihm.
- Im Buch bekommt das Ziel den Knopf „Zeig mir“.

#### Geändert: Tastatur

- Neue Tasten: **M** Karte, **K** Kampf, **H** Basis, **T** Team. Sie wirken nur, wenn der passende Knopf gerade da ist.
- Knöpfe behalten keinen Fokus mehr. Die Leertaste pausiert also immer und drückt nicht den zuletzt geklickten Knopf ein zweites Mal.

#### Behoben: Der Guide nennt die echten Regeln

| Karte | Stand bisher | Richtig |
|---|---|---|
| Echo | „Jeder 5. Rekord: 1 Sternstein und 5 Ur-Essenz“ | jeder Rekord +6 % ATK und HP und 10 Ur-Essenz, jeder 5. dazu 3 Sternsteine |
| Elementarriss | „dreifache Beute“ | sechsfache Essenz, doppeltes Gold |
| Verschmelzen | „die Hälfte der Kopien“ | 1 von 3 Kopien, mit Wunschelement 2 von 4 |
| Sterne | nur Kopien | dazu Reine Essenz für Stern 3 bis 5, Ur-Essenz für Stern 5 und 6 |
| Torsiegel | „jedes Tor“ | jedes neue Tor |
| Kessel und Nest | nur Kessel und Ritual im Nest | alle Eier, mit Platz im Nest und Katalysator |

Die Zahlen kommen jetzt aus dem Code.

#### Behoben: Beschädigter Spielstand

- Ist der Spielstand beschädigt, versucht das Spiel erst die zuletzt geschriebene Datei, dann die Sicherung. Ein Fenster sagt, was geladen wurde.
- Ist alles unlesbar, startet nicht mehr still ein neues Spiel.
  - Ein Fenster fragt, ob du neu beginnen oder das Spiel beenden willst.
  - Bis dahin wird nichts überschrieben.
  - Esc schließt diese Frage nicht.

---

### Dragon Merge 0.1.48: Die Zeitwende lohnt sich ehrlich

*17.12.2026*

Bisher konnte man mit vielen besiegten Toren mehrere Zeitwenden hintereinander auslösen, ohne zu kämpfen. Wer dagegen regelmäßig die Zeit drehte, war danach schwächer als vorher. Mit 0.1.48 kostet die Zeitwende weiter etwas, macht dein Team aber stärker. Das Nest bekommt eine Regel für alle Eier.

---

#### Geändert: Zeitwende

- **Das Fenster zeigt, wie stark dein Team danach ist**, zum Beispiel „Schaden 129 %, Leben 132 % von heute“.
- **Anker alle 5 statt 25 Stufen:** Gold-Verbesserungen verlieren bei der Zeitwende höchstens 4 Stufen statt bis zu 24.
- **Zeitsegen:** 0,25 % je erreichter Zone statt 0,5 %. Je Zone über deinem Rekord gibt es weiter 1 %. Damit wird der Rekord zum wichtigsten Grund für den Segen.
  - Nach 10 Zeitwenden sind es rund +123 % statt +198 %.
  - Wer regelmäßig die Zeit dreht, ist danach trotzdem nicht schwächer, sondern bei 101 bis 107 % Schaden.
  - Bisher waren es 86 bis 94 %.
- **Keine Kettenzeitwenden mehr:** Die nächste Zeitwende geht frühestens 5 Zonen nach der Startzone. Die erste bleibt ab Zone 6 möglich.
- **Frühe Zeitwende:** Sie führt jetzt zurück in die Schnellstart-Zone statt in Zone 1, aber ohne deren Essenz.
- Ist eine Zeitwende möglich, nennt das Ziel jetzt dein Rekord-Tor: „Ziel: Rekord-Tor 36. Zeitwende möglich.“
- **Alte Spielstände behalten ihren Zeitsegen.** Kleinere Anker nehmen niemandem etwas weg.

#### Geändert: Offline und Ruhe zählen wie der Kampf

- Offline und beim Warten in der Basis zählen jetzt **Goldrausch** und **Zeitsegen** beim Gold, genau wie im Kampf. Bisher fehlten sie.
- Die **Forschung** eines Elements erhöht jetzt auch offline dessen Essenz.

#### Neu: Eine Regel für alle Eier

- **Mehr Brutplätze aus Toren:**
  - Am Anfang brüten 3 Eier gleichzeitig. Alle 20 Tore kommt ein Brutplatz dazu, bis höchstens 5.
  - Der Torsieg meldet den neuen Platz.
  - Die übrigen Plätze im Nest bleiben Warteplätze.
- **Feste Brutzeit je Eiart:**

| Ei | Brutzeit |
|---|---|
| Zufällig | 1 min |
| Selten | 2 min |
| Episch | 10 min |
| Golden | 30 min |

  Bisher brütete ein Zufallsei im Mittel länger als ein seltenes.
- **Kessel und Uralt-Ritual** brauchen jetzt einen freien Platz im Nest, wie gekaufte Eier. Bei vollem Nest bleibt „Ei brauen“ grau, und es kostet nichts.
- **Einführung:** Nur die ersten 3 Eier schlüpfen sofort. Danach gilt auch hier das Nest. Bisher schlüpften auf einen Klick Dutzende Eier auf einmal.

#### Behoben

- Der Tipp zum Verschmelzen nannte noch 6 Kopien für ein Wunschelement. Richtig sind 4.
- Bei vier oder fünf Brutplätzen rücken die Eier im Nest zusammen, und der Knopf zum Abkürzen zeigt den Preis kurz („10.2K G“).

---

### Dragon Merge 0.1.47: Die Zeit wird spürbar

*17.12.2026*

Die Zeitwende war bisher eine Regel im Hintergrund: Man verlor fünfmal am Tor und wurde plötzlich zurückgeworfen. Mit 0.1.47 sieht man die Zeit ablaufen. Vor dem letzten Versuch wählt man bewusst, und nach jeder Zeitwende erklärt eine Tafel, was sie gebracht hat.

---

#### Neu: Die Sanduhr zählt deine Versuche

- Unter der Sanduhr in der Basis stehen **fünf Marken**, eine für jeden Versuch am Tor.
- Nach einer Niederlage am Tor **beugt sich der Schatten über die Sanduhr**: Sand rieselt, eine Marke erlischt. Erst danach erscheint die Tafel mit Ursache und Rat.
- Schließt man die Tafel mit X, zeigt der Schatten den Sand noch einmal.
- Ein **Torsieg dreht die Sanduhr um**, alle Marken leuchten wieder.
- Unter der Mindestzone ruht die Sanduhr grau mit der Aufschrift „Zeitwende ab Zone N“.

#### Neu: Der letzte Versuch ist deine Entscheidung

Vor dem fünften Versuch fragt das Spiel, ganz gleich ob man über „Zum Tor“ oder die Karte startet:

- **Letzter Versuch:** Man wagt das Tor noch einmal.
- **Zeit jetzt drehen:** Man nimmt die Zeitwende sofort und bekommt das Zeitpaket (20 %) mit.

Wie bisher greift das Team das Tor vor dem letzten Versuch nie von selbst an, auch nicht mit „Durchs Tor“ oder mit dem Kästchen zum Weiterkämpfen.

#### Neu: Das Zeitpaket zerfällt in Runen

| Das Paket bekommt Risse | und verpufft in Runen |
|---|---|
| ![Zeitpaket mit Rissen](bilder/0.1.47_risse.jpg) | ![Runen steigen auf](bilder/0.1.47_zerfall.jpg) |

Geht der letzte Versuch verloren, erscheint das Zeitpaket noch einmal mit seinem Inhalt. Dann bekommt es Risse, zerfällt in Runenzeichen und verweht. Danach dreht sich die Zeit, ohne Paket.

#### Neu: Ergebnis der Zeitwende

- Die Szene der Zeitwende dauert jetzt **6 s statt 10,6 s**.
- Danach bleibt eine Tafel stehen: **Dazu** (Zeitsegen, Forschung), **Zeitpaket**, **Zurück** (Zone, Gold-Verbesserungen), **Bleibt** und **Start**.
- Ein Klick springt zur Tafel, ein zweiter schließt sie. Mit dem Kästchen „Nach Niederlagen von selbst weiterkämpfen“ schließt sie sich nach 8 s von selbst.

#### Neu: Töne für Niederlage und Zeitwende

- Eigene Töne für die **Niederlage** und den **Sog** in die Basis. Bisher waren Etappe, Turm und Chronos stumm, am Tor klang es wie ein falscher Klick.
- Die Zeitwende hat eine eigene **Tonfolge**: Ticken, rieselnder Sand, ein tiefer Schlag.
- Das Zerfallen des Pakets klingt nach **Rissen und verwehenden Runen**.

> Die Töne sind neu. Rückmeldung erwünscht.

---

#### Geändert

- **Forschungstafel:** Vor der Mindestzone heißt der Knopf „Frühe Zeitwende“ und ist nicht mehr grün. Bisher stand dort „Zeit zurückdrehen“, obwohl nur die frühe Zeitwende möglich war.
- **Ansagen** wie „Zeitwende N“, „EBENE BESIEGT“, „SIEG“ und „TOR BESIEGT“ werden nicht mehr sofort gelöscht, wenn die nächste Etappe beginnt.

#### Behoben

- In den Optionen brach das Wort „Vormarsch“ Buchstabe für Buchstabe um.
- Das Verbesserungsfenster passt sich jetzt sofort dem Goldstand an. Bisher musste man es neu öffnen.

---

### Dragon Merge 0.1.46: Niederlagen mit Sinn

*17.12.2026*

Bisher ging es nach einer Niederlage oft von selbst weiter, ohne dass man wusste, warum man verloren hatte. Jetzt wartet das Team, nennt die Ursache und lässt dich wählen. Dazu kommen ein einfacher Schalter für das Vorrücken, eine Karte, die zu deinem Fortschritt passt, und kürzere Wege.

---

#### Neu: Die Tafel nach jeder Niederlage

Nach jeder Niederlage sammelt sich das Team in der Basis. Das gilt für Etappe, Tor, Turm, Farmen und Chronos. Eine Tafel nennt:

- **die Ursache:** zum Beispiel „Pyrelord hatte noch 18 % Leben. Die Zeit war um.“ oder „Pyrelord fiel als Erster, nach 12 s.“
- **den Mut**, der dem nächsten Versuch hilft,
- **einen Rat**, was jetzt hilft: ein starkes Element, eine fehlende Rolle, ein besserer Drache auf der Bank, eine Verbesserung oder ein Level, das du dir leisten kannst.

Dazu kommen die Knöpfe **Nochmal** (am Tor „Nochmal zum Tor“ oder „Letzter Versuch“), **Team stärken** und **Karte**. Die Karte fehlt nach Chronos und in der Einführung. Ist eine Zeitwende möglich, zeigt die Tafel am Tor außerdem die verbleibenden Versuche und bietet „Zeit zurückdrehen“ an.

- Von selbst weiter geht es nur mit dem Kästchen **„Nach Niederlagen von selbst weiterkämpfen“**. Ab Werk ist es aus. Ist es an, zählt der erste Knopf „Nochmal (5)“ herunter, und nach 5 s geht es weiter.
- Vor dem letzten Versuch am Tor wartet das Team immer auf dich, auch mit Kästchen.
- **Ruhe-Ertrag:** Wartet das Team länger als 60 s, sammelt es im Offline-Tempo, höchstens 8 Stunden lang. Ein wartendes Spiel ist also nicht schlechter als ein geschlossenes.

#### Neu: Vormarsch statt Auto-Tor und Auto-Kampf

Ein Knopf mit drei Stellungen, gleich in Kampf, Basis, Karte und Optionen:

| Stellung | Was das Team tut |
|---|---|
| **Halten** | wiederholt seine Etappe und öffnet nach jedem Tor die Karte. Nach 3 Niederlagen in Folge wartet es auch mit Kästchen |
| **Bis zum Tor** | läuft bis Etappe 10 und wiederholt sie, das Tor startest du selbst |
| **Durchs Tor** | greift auch den Torboss an, vor dem letzten Versuch wartet es auf dich |

Das Spiel stellt den Vormarsch nie selbst um. Alte Spielstände werden übernommen.

#### Neu: Die Karte folgt deinem Fortschritt

- Wählbar sind geschaffte Etappen, die nächste und die laufende. Gesperrte Säulen sind vergittert, der Knopf sagt zum Beispiel „Erst Etappe 4“.
- Das Tor öffnet, sobald Etappe 10 einmal geschafft ist. Für „Zum Tor“ im Kampf gilt dasselbe.
- Zonen mit besiegtem Tor sind ganz offen.

#### Geändert: Kürzere Wege

- Die ganze Reise (rund 9 s) kommt nur noch beim Wechsel in eine neue Zone und beim ersten Aufbruch nach Start oder Zeitwende. Sonst dauert sie rund 2 s.
- **Behoben:** Beim Wechsel in den Kampf schien die Reisekarte halb durch, und ein schwarzer Balken verdeckte die Kopfleiste. Jetzt bleibt die Kopfleiste stehen, und die Karte ist verschwunden, bevor das Team erscheint.
- „Klicken überspringt“ steht jetzt auch in der Reise. Auf der Reisekarte heißt das Tor „Tor“ statt „G“.

---

### Dragon Merge 0.1.42 bis 0.1.45: Balance

*17.12.2026*

Nach acht Minuten Spiel mit Tempo x5 kamen fünf Rückmeldungen:

- Bosse sterben sofort.
- Es gibt zu viele Ereignisse.
- Eier sind Massenware.
- Sterne lohnen sich nicht.
- Die Zeitwende kostet nichts.

Diese vier Versionen packen die fünf Punkte an. Alle Zahlen sind Startwerte.

---

#### 0.1.42: Bosse halten stand, Ereignisse werden selten

- **Schutzschwellen:** Nach je 10 % verlorener HP ist ein Boss kurz unverwundbar (0,25 s), und der Treffer endet an der Schwelle. Ein einzelner starker Schlag kann einen Boss deshalb nicht mehr ganz wegputzen.
  - Das gilt für Treffer, Brand, Reaktionen und Explosionen, nicht für Chronos.
  - Der Lebensbalken hat zehn Abschnitte, und an jeder Schwelle blitzt der Boss auf.
- **Ereignisse:** Höchstens eines je 4 Minuten Spielzeit. Dafür geben Golddrache und Riss die doppelte Beute.

#### 0.1.43: Eier brüten im Nest

- Gekaufte Eier schlüpfen nicht mehr sofort. Sie **brüten im Nest**, auch offline. Wie lange, hängt von der Seltenheit ab. In der Einführung schlüpfen sie noch sofort.
- Das Nest fasst anfangs 3 Eier. Alle 10 Tore kommt ein Platz dazu, bis höchstens 8.
- Statt „10 Eier“, „Max“ und „Alle Elemente“ gibt es den Knopf **„Nest füllen“**.
- Wie bisher lässt sich die Brutzeit mit Gold abkürzen.
- **Verschmelzen** ist billiger: 3 statt 4 Kopien, mit Wunschelement 4 statt 6.

> **Bekannt:** Ein Zufallsei brütet im Mittel länger (rund 3,5 min) als ein seltenes (2 min). Die geplanten 30 s kommen nicht vor, und Plätze aus Toren sind bisher nur Warteplätze. Das wird in 0.1.48 behoben (Punkte B6 bis B8).

#### 0.1.44: Sterne lohnen sich

- Jeder Stern gibt **+25 % statt +15 %** ATK, HP und Verteidigung. Das Detailfenster zeigt den Sternbonus.
- Höhere Sterne kosten mehr, und zwar seltene Stoffe:

| Stern | Kosten |
|---|---|
| 3 | 2 Kopien, 5 Reine Essenz |
| 4 | 4 Kopien, 20 Reine Essenz |
| 5 | 8 Kopien, 50 Reine Essenz, 1 Ur-Essenz |
| 6 | 3 Sternsteine, 5 Ur-Essenz |

- Der Tooltip nennt, was noch fehlt. Der Level-Knopf zeigt die Essenz, zum Beispiel „Level +1: 7440 Dunkel“.

#### 0.1.45: Die Zeitwende kostet etwas und bringt mehr

- **Zeitsegen nach Fortschritt:** 0,5 % ATK und HP je erreichter Zone, dazu 1 % je Zone über deinem Rekord. Essenz steigt um das Fünffache davon, Gold um das Dreifache.
  - Alte Spielstände bekommen 5 % je bisheriger Zeitwende.
- **Anker:** Gold-Verbesserungen fallen auf volle 25 Stufen zurück. Aus Stufe 74 wird 50, Stufe 75 bleibt.
- **Frühe Zeitwende** ab Zone 2: Sie bringt keinen Bonus, macht aber das Beute-Element wieder frei wählbar.
- **Schnellstart:** Nach der Zeitwende geht es in der Zone weiter, die 30 % deiner besiegten Tore entspricht. Dazu kommen 25 % der Essenz aus den übersprungenen Zonen.
- Fenster und Forschungstafel zeigen, was die Zeitwende bringt und was sie kostet.

> **Bekannt:** Mit vielen besiegten Toren lassen sich mehrere Zeitwenden ohne Kampf hintereinander auslösen, und der Zeitsegen ist höher als geplant. Behoben in 0.1.48.

---

## Ältere Versionen

- **0.1.41:** Sanduhr und Schatten nach einer Niederlage am Tor.
- **0.1.40:** Einführung hält bei Ansagen an, Drachen auf der Bühne anklickbar, Treppe zwischen Turm-Ebenen.
- **0.1.39:**
  - Hinweise am richtigen Ort.
  - Wechsel im Kampf mit Abklingzeit.
  - Gegner mit Schatten.
  - Geschosse folgen dem Ziel.
- **0.1.38:** Rückmeldung direkt im Spiel, über den Knopf neben DEV oder mit F8.
- **0.1.37:** Neue Symbole für Reiter, Knöpfe und Verbesserungen.
- **0.1.36:** Erste Gegner und die ersten fünf Torbosse neu gezeichnet.
- **0.1.35:** Golddrache, Riss und Händler mit großem Bild, alle Zustände im Kampf neu gezeichnet.
- **0.1.34:** Alle Textfenster als gezeichnetes Fenster mit Bild, Spezialangriffe der sechs Elemente neu.
- **0.1.33:** Automatisches Speichern auch in Basis, Pause und auf der Karte.

## Rückmeldung

Was war unklar, wo hat es gehakt, wann wurde es langweilig oder zu schwer? Schreib es unter [Issues](https://github.com/Yadion/dragon-merge-download/issues) oder direkt an mich. Hilfreich sind Tornummer und Spielzeit (Menü > Info). In der DEV-Fassung kopiert „Stand kopieren“ im Dev-Menü alles Nötige.

## Prüfsummen (SHA-256)

```
61026366d3e27a19f6f6a562718c2dbbe7902be5b94ed040621e385b28f22b0a  Dragon-Merge-Setup.exe
21222883b6f804a498d2a28d6137b92f3348aa63f14f1eb217f8ba87b3f85971  Dragon-Merge-DEV-Setup.exe
```
