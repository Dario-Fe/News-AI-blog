---
tags: ["Business", "Generative AI", "Ethics & Society"]
date: 2026-12-28
author: "Dario Ferrero"
---

# Qwen4-35B-A3B GSQ-RCO: lokal mit Vollgas
![qwen4-ista-daslab.jpg](qwen4-ista-daslab.jpg)

*Ein 35-Milliarden-Parameter-Modell auf einer 16-GB-Karte laufen zu lassen, mit fast dreifacher Geschwindigkeit gegenüber dem letzten Test – das ist die Art von Versprechen, die einen zweiten Blick verdient, bevor sie zu Begeisterung wird. Im [vorherigen Artikel](https://aitalk.it/it/qwen4-35b-a3b) haben wir Qwen4-35B-A3B in der Q4_K_S-Version von Unsloth getestet und dabei eine Durchschnittsnote von etwa 4,7 von 5 sowie rund 17 Token pro Sekunde in LM Studio erzielt. Ausgezeichnete Noten, aber ein etwas träges Nutzungserlebnis – so eines, bei dem man Zeit zum Kaffee kochen hat, während das Modell den Absatz zu Ende bringt.*

Jetzt kommt noch ein anderer Weg. [ISTA-DASLab](https://github.com/ist-daslab), das Labor des Institute of Science and Technology Austria, bekannt für seine Arbeiten zur Kompression von Modellen, hat eine [Serie von GSQ-RCO-Quantisierungen von Qwen4](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) veröffentlicht, die Ergebnisse nahe am Originalmodell bei sehr reduziertem Speicherbedarf verspricht. Das Modell von Alibaba ist erst seit wenigen Tagen erschienen und die Unterstützung in llama.cpp ist noch frisch, daher sollte alles, was Sie hier lesen, als Momentaufnahme von Dezember 2026 verstanden werden – nicht als Urteil.

Die Frage ist einfach: Wenn die Qualität dieselbe bleibt und sich die Geschwindigkeit verdreifacht, ändert sich dann wirklich etwas? Ich habe den IQ3_XXS-Schnitt gewählt, den ausgewogensten der vier verfügbaren, und denselben Testkatalog von Unsloth mit denselben Prompts und denselben Einstellungen wiederholt – für einen direkten Vergleich. Eine Klarstellung vorweg: GSQ-RCO existiert nur bis 3,50 Bit pro Gewicht (IQ3_S). Es gibt keine Q4-, Q5- oder Q6-Schnitte, und wer mehr Präzision sucht, muss zu anderen Quantisierungen greifen, die ohne die hier besprochene Tensor-für-Tensor-Optimierung auskommen.

## Der Prüfstand

Das Labor ist das gewohnte: Ryzen 7 7700, 32 GB DDR5-RAM und eine Radeon RX 9060 XT mit 16 GB VRAM. Die Details stehen im [ersten Teil der Serie](https://aitalk.it/it/qwen3.5-locale-puntata1). Für die Chat-Tests habe ich LM Studio verwendet, für den Praxistest mit dem Pi-Agenten llama.cpp.

In LM Studio beträgt der Kontext 30.945 Token, alle 41 Ebenen liegen auf der GPU, 8 Threads, ein Batch von 2048 und 512 sowie 8 aktive Experten von 256. Der Value-Cache und das Reasoning-Level blieben bei den Standardwerten, identisch für Unsloth und GSQ-RCO, denn ein ehrlicher Vergleich ändert immer nur eine Sache zur Zeit. In llama.cpp steigt der Kontext auf 200.192 Token, mit der Option `--jinja` für den Tool-Aufruf. Die Multi-Token-Prediction (MTP), die das Modell mehr Wörter auf einmal erraten und dann überprüfen lässt, habe ich deaktiviert. Auf meinem System hob die Lesekosten des Prompts den Vorteil wieder auf. Die Datei wurde am 12. Dezember heruntergeladen, enthält also bereits das von den Autoren am 7. aktualisierte MTP-Level.

*Technische Anmerkung: Das Modell besteht aus zwei Dateien. Die zweite ist eine Tabelle mit 20 Milliarden Parametern, die „n-gram“, auf die das System zeilenweise vom Disk zugreift, ohne VRAM zu belegen. Sie muss separat heruntergeladen und als zweite Datei des Modells umbenannt werden (Qwen4-35B-A3B-GSQ-RCO-IQ3_XXS-00002-of-00002). Ich habe die Q8_0-Version mit 21,76 GB verwendet. Die offizielle Karte empfiehlt die BF16-Version mit 40,96 GB, mit der alle ihre Ergebnisse gemessen wurden, und gibt an, die erste nicht ausprobiert zu haben.*

## Bits dort, wo sie gebraucht werden

Quantisieren bedeutet, die Genauigkeit, mit der die Zahlen geschrieben sind, aus denen ein Modell besteht, zu reduzieren, damit es weniger Speicher braucht. Die klassische Methode ist uniform: dieselbe Anzahl von Bits für alle, so als würde man alle Fotos eines Albums in derselben Qualität komprimieren. ISTA-DASLab hat anders argumentiert, und das Ergebnis entsteht aus zwei getrennten Forschungen.

Die erste, [GSQ](https://arxiv.org/abs/2604.18556), lehrt jede Gewichtsgruppe, welches Werteschema zu wählen ist, um möglichst wenig zu verlieren. Die zweite, [RCO](https://arxiv.org/abs/2605.00649), ist eine Art Bauleiter mit einem festen Budget an Bits zur Verteilung: Sie entscheidet, welchen Quantisierungstyp jeder Tensor erhält, und misst die Wirkung auf die finale Aufgabe. Wo eine Struktur das Modell trägt, bekommt sie mehr Bits; wo sie redundante ist, weniger. Beim IQ3_XXS-Schnitt sind die 3,25 Bit ein Mittelwert. Die dichten Teile wie die Attention nutzen Formate von 4 bis 6 Bit, während die 256 Experten pro Ebene deutlich tiefer liegen, mit klarer Dominanz von IQ3_S in den Ausgabe-Projektionen. Der Name des Schnitts ist also ein Profil-Etikett, keine Beschreibung.

Qwen4-35B-A3B ist eine Mischung aus Experten: 35 Milliarden Parameter insgesamt, aber nur 3 Milliarden pro Token aktiv, weil jede Schicht 8 von 256 Experten plus einen geteilten aktiviert. Die Attention ist hybrid, mit 30 linearen und 10 Sparse-Attention-Schichten, und der native Kontext reicht bis eine Million Token. Zu diesen 35 Milliarden kommt die erwähnte Tabelle mit 20 Milliarden hinzu. Das Modell liest Text und Bilder (dafür braucht es eine separate Datei mit 0,90 GB, den visuellen Projektor) und unterstützt Tool-Aufrufe mit einem dedizierten Chat-Modell.

Die von den Autoren angegebenen Zahlen sind bemerkenswert, sofern man sie mit Vorsicht liest. IQ3_XXS erreicht 95,00 auf AIME25 gegen 95,33 des Originalmodells, 87,54 gegen 88,72 auf GPQA-Diamond, 71,24 gegen 70,86 auf LiveCodeBench, 62,9 gegen 61,8 auf Terminal-Bench und 63,7 gegen 62,8 auf DeepSWE. Der Durchschnitt der fünf Aufgaben liegt bei 76,08 gegen 75,91, also 100,2 %. Aber zwei Ergebnisse von fünf liegen leicht darunter, und dieselben Autoren räumen ein, dass die Unterschiede im statistischen Rauschen liegen: Der Standardfehler beträgt auf AIME und GPQA etwa zwei Punkte, und zwei Tests wurden mit nur einem Seed ausgeführt. Alle Scores werden zudem beim maximalen Reasoning-Level gemessen. Zu behaupten, es „schlage das Original“, wäre falsch; „es liege innerhalb der Fehlerspanne des Originals“ ist korrekt und gerade genug überraschend.
![tabella2.jpg](tabella2.jpg)
[Abbildung von der offiziellen Karte auf huggingface](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)

## Vierzehn Tests, ein Vergleich

Für die Tests habe ich das Schema der anderen Teile verwendet und denselben Katalog auf beiden Modellen wiederholt. Die Tests sind zwölf, plus eine geführte Überprüfung (3b) und eine praktische Version des Werkzeugs (11b). Die Geschwindigkeit von Unsloth liegt immer bei etwa 17 Token pro Sekunde, also ist GSQ-RCO jedes Mal fast dreimal schneller; ich werde es nicht in jedem Absatz wiederholen.

**Wissenschaftliches Reasoning, 5/5 bei 50,1 t/s.** Ich habe gebeten, die Aufhebung der elektroschwachen Symmetrie, die Rolle des Higgs-Feldes und den Grund zu erklären, warum das Photon masselos bleibt. Die Antwort ist technisch einwandfrei: korrekte Eichgruppe, Erwartungswert von 246 GeV, W- und Z-Massen, Weinberg-Winkel, Goldstone-Bosonen, Zählung der Freiheitsgrade. Qualität identisch zu Unsloth.

**Multimodalität, 5/5 bei 51,76 t/s.** Eine schlecht fotografierte Excel-Tabelle. Sie las Titel, Blätter und Spalten, berichtete exakte Werte (Umsatz von 1.796.342 Euro, 310 Bestellungen; im Dezember 2018 mit −51.931 Euro) und erkannte Saisonalität und den umgekehrten Zusammenhang zwischen Bestellungen und Durchschnittswert. Gleichauf mit Unsloth.

**Code, maximaler Zyklus in einem Graphen, 4/5 bei 49,78 t/s.** Ehrgeizige Lösung, aber mit Bugs: falsches Pruning und unvollständige Funktionen, genau wie die Konkurrentin.

**Geführte Selbstkorrektur, 4,5/5 bei 49,14 t/s.** Beim Wiederlesen des Codes erkannte sie die fünf Probleme und fand vier weitere, darunter eine ineffiziente Intersection und ein unnützer Zyklus. Dieselbe Note wie Unsloth, mit mehr gefundenen Fehlern.

**Mehrsprachige Planung, 4/5 bei 50,78 t/s.** Fünf Tage in Japan für einen französischen Kunden, mit einem Abschnitt auf Italienisch. Detaillierter Reiseplan und korrektes Französisch, mit Patzern wie „mercado externo“ und „spectacular“. Der italienische Teil ist gepflegter als der von Unsloth.

**Langer Kontext, 5/5 bei 49,53 t/s.** Ein 240-seitiges PDF und eine Frage zur Videogenerierung. Sie nannte die Seiten 126 und 127, Abschnitt 2.3, die Abbildungen 2.3.11 und 2.3.12 sowie die Prozentwerte – mit mehr Details als die Konkurrentin bei gleicher Note.

**Räumliches Reasoning, 4/5 bei 52,22 t/s.** Ein unordentliches Zimmer zu beschreiben und aufzuräumen. Detaillierter (Baldachin, Bettdecke, offene Tür), mit begründeter Strategie und ohne Sprachfehler – anders als Unsloth.
![test.jpg](test.jpg)


**Mehrstufiger Agent, 5/5 bei 49,69 t/s.** Eine Web-App für die Haushaltsausgaben planen. Acht Sprints gegen sieben, spezielle Kritikpunkte für Italien, Familienkennung für Multiuser, Testdaten für italienische Banken.

**Lange Konversation, 4,75/5 bei etwa 49,5 t/s.** Vier Runden über den Stack, WebSocket gegen Polling, Datenbankschema und Skalierbarkeit. Perfektes Gedächtnis und ein exzellenter Abschnitt darüber, was man nicht braucht (Microservices, Kubernetes, Kafka), aber Fehler beim Codieren in der ersten Runde und eine weniger klare Wahl in der zweiten. Hier verliert sie etwas gegen Unsloth, die eine 5 bekam.

**Strategischer Planer, 5/5 bei 50,28 t/s.** Ein CEO mit 10 Millionen Dollar gegen einen aggressiven Wettbewerber. Spezifische Budgets, ein Abschnitt „Was man nicht tun sollte“ und sechs Halbjahre, aber mehr Tippfehler, Patzer auf Englisch und ein Fehler beim Codieren.

**Abstrakter Datenanalyst, 5/5 bei 52,79 t/s.** Drei widersprüchliche Aussagen über Blorpi, Zippy und Quark. Sie formalisierte mit Mengen, erkannte das Paradoxon und baute ein konkretes Modell. Zwei englische Wörter am falschen Platz.

**Theoretischer Tool-Aufruf, 5/5 bei 50,61 t/s.** Eine Abhängigkeitsdatei aktualisieren, sie überprüfen und die Installation starten und dabei die Fehler diagnostizieren. Reichhaltiger als bei Unsloth, mit Abhängigkeitsdiagramm, Fehlertabelle und abschließender Verifikation.

**Praktischer Tool-Aufruf, 5/5 bei etwa 50 t/s.** Mit dem Pi-Agenten und llama.cpp dieselbe Anfrage im Ernst. Sie las die Datei, änderte sie und verifizierte sie; als die Installation an einer alten pandas-Version scheiterte, die nicht mit Python 3.14 kompatibel war, diagnostizierte sie das Problem, stellte die Umgebung wieder her und schlug zwei Lösungen vor. Mehr Diagnosebefehle als die Konkurrentin.

**Fortgeschrittene Programmierung, 5/5 bei 52,15 t/s.** Sie erkannte das Fehlen logischer Bugs, wies auf den nicht-idiomatischen Stil hin, schrieb mit einer Listenkomprehension um und verfasste sechs sinnvolle Tests mit Verifikationstabelle.

Die beiden Notenserien sind praktisch ununterscheidbar: GSQ-RCO schließt bei 4,73 ab, und auf denselben Noten liegt Unsloth nicht darunter. Wo GSQ-RCO besser ist, das liegt an der Fülle der Details, nicht an der Note.

*Extra-Test, zweisprachig, 48,84 t/s.* Derselbe Japan-Reiseplan auf Englisch und Italienisch erzeugte 4 Fehler in der englischen und 8 in der italienischen Version. Die Patzer betreffen also nicht nur das Italienische. Unsloth hatte weniger, was auf einen Effekt der stärkeren Quantisierung hindeutet – doch die Hypothese ist noch zu bestätigen.
![tabella1.jpg](tabella1.jpg)

Durchschnitt 4,73 von 5. Durchschnittliche Geschwindigkeit in LM Studio etwa 50,5 t/s. In llama.cpp mit Pi beim Übersetzen eines langen Artikels mit 200.000 Token-Kontext etwa 31,5 t/s. Ebenfalls in LM Studio etwa 56 t/s mit dem Value-Cache im q8-Format (ein separater Test, nicht die Bedingung der vierzehn Tests) und Spitzen von 70 t/s in Einzeltests.

## Geschwindigkeit: wem ist sie zu verdanken?

Der Faktor drei ist real, aber alles der Quantisierung zuzuschreiben wäre ein Fehler. Auf meinem System verwendet GSQ-RCO 14,03 GB VRAM und passt fast vollständig auf die Karte. Die Q4_K_S von Unsloth hat eine Gesamtdatei von fast 35 GB, aber ein Teil ist die n-gram-Tabelle, die auf dem Disk bleibt. Die Gewichte, die tatsächlich auf der Karte landen, sind – nach meiner Schätzung, nicht Messung – rund 20 GB, zu viel für die verfügbaren 16. Während der Generierung zeigte Windows alle 16 GB dedizierten Speicher voll und 10 GB geteilten Speicher, also System-RAM über den PCIe-Bus erreichbar, weit langsamer als VRAM. Bei einem Modell, das bei jedem Token Gewichte liest, genügt das, um einen großen Teil des Unterschieds zu erklären. Die nützliche Lehre für alle mit 16 GB: Entscheidend ist, ob es auf die Karte passt oder nicht.

Dann gibt es noch die These vom „Software-Limit“, die die Autoren andeuten und die teilweise zutrifft. Auf NVIDIA-Karten erreicht [Strata](https://github.com/Niko1221/Strata) [104 t/s auf einer RTX 4070 gegen 46,5 von llama.cpp](https://pub.towardsai.net/qwen4-on-a-2014-xeon-reaches-104-tokens-per-second-strata-against-llama-cpp-ddd9c08c1a5d), und in einem [Experiment auf einer RTX 3090](https://01.me/en/2026/12/qwen4-rtx3090-300-tokens/) mit MTP erreicht man etwa 300 t/s gegen 110–134 von llama.cpp. Das sind Zahlen, die mit anderer Hardware und anderen Dateien erzielt wurden, also nicht mit meinen vergleichbar. Strata läuft zudem für die offizielle Karte auf nur einer NVIDIA-GPU, und meine ist AMD. Ich kann also nicht versprechen, dass derselbe Weg für Radeon-Besitzer offen ist. Auch die Speicherbandbreite der Karte und die Reife des Backends spielen eine Rolle – zwei Faktoren, die keine Quantisierung löst. Italo Calvino widmete der Schnelligkeit einen Abschnitt seiner *Amerikanischen Lektionen* und stellte sie unter das Motto *festina lente*: eile langsam. Das gilt auch hier, denn Geschwindigkeit nützt wenig, wenn sie mit Präzision bezahlt wird – und MTP bleibt ein aufgeschobenes Versprechen.
![tabella-confronto.jpg](tabella-confronto.jpg)

## Wem nützt es wirklich?

Wer 16 GB VRAM hat und einen schnellen Assistenten zum Programmieren, Planen, Analysieren von Dokumenten oder Bildern will, findet in dieser Version heute die vernünftigste Wahl. Sie überzeugt bei Aufgaben mit Tools – ihrem natürlichen Terrain – und durch die Reichhaltigkeit der Antworten. Wer viel auf Italienisch arbeitet oder von fehlerfreiem theoretischem Code abhängt, sollte dagegen sorgfältig lesen: Die Patzer auf Englisch, die Tippfehler und die Codierungsfehler sind häufiger, und die Weitschweifigkeit kann ermüdend werden. Für alle mit weniger als 16 GB kann man versuchen, die Experten in den RAM zu verlagern – unter Inkaufnahme einer Verlangsamung.

Einige Aussagen müssen relativiert werden. „Läuft auf dem Laptop“ stimmt nur theoretisch: Man braucht eine 16-GB-Karte und etwa 37 GB Platz für die Modelldateien, plus die n-gram-Tabelle auf einem schnellen Disk. „Leistung gleich dem Originalmodell“ stimmt innerhalb der Unsicherheit der Messungen – nicht mehr. Und Unsloths Variante bleibt die beste Wahl, wenn sprachliche Präzision wichtiger ist als Geschwindigkeit.

Der interessanteste Punkt betrifft jedoch die Zukunft: Die datengetriebene Quantisierung, die Bits dorthin verteilt, wo sie gebraucht werden, erscheint als solideres Verfahren als uniforme Kompression. Es bleibt zu klären, ob die Geschwindigkeit ihr zu verdanken ist oder einer Karte, die endlich nicht mehr um Hilfe beim RAM bitten muss.