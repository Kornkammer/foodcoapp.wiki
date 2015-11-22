Zunächst soll hier grob beschrieben werden, wie die Bilanz zu verstehen ist. Auf der linken Seite der Waage steht die Vermögensverwendung der FoodCoop. Die rechte Seite zeigt die Vermögensherkunft (also z.B. die Einzahlungen der Mitglieder) an. Die doppelte Buchführung in diesem Kapitel versuchen zu erklären würde zu weit führen, weshalb hier nur kurz beschrieben werden soll, welche wichtigen Informationen jede*r Nutzende aus der Bilanz ablesen kann.
1. Inventar wird finanziert über Einlagen.
2. Kosten werden gedeckt über Mitgliedsbeiträge.
3. Auf das Lager haben die Mitglieder Zugriff über ihr Guthaben. Anders formuliert: Das gesamte Guthaben aller Mitglieder zusammengerechnet sollte den Lagerbestand decken. Wenn dem nicht so ist, sollte sich jedes Mitglied selbst fragen, ob es selbst nicht wieder mal etwas einzahlen könnte.

![Abbildung 14](https://raw.githubusercontent.com/orangeman/kornkammer/gh-pages/images/Abb14_Bilanz.png)

Für alle, die noch bisschen mehr erfahren wollen in der Bilanz: Was sagen uns jetzt noch die vielen anderen Konten? 
Angefangen bei den **_aktiva_** finden wir dort noch Kasse, welche den Bargeldbestand repräsentiert, und die Bank, welche mit unserem Bankkontostand übereinstimmt. Unter Forderungen landen alle Ausgaben, die die FoodCoop hatte, die aber nicht automatisch zugewiesen werden konnten. Wenn beispielsweise Überweisungen vom FoodCoop Konto getätigt werden, die nicht etwa den Kosten zugeordnet werden konnten, landen sie zunächst in den Forderungen. Von dort muss sie der/die Kassenwart/in manuell umbuchen zu den Kosten (buchhalterisch ein Aktivtausch). 
Nun ein bisschen praktischeres **Beispiel**: 

Ich habe mein Guthaben gestern per Überweisung mit 50€ aufgeladen, um heute damit einkaufen gehen zu können. Nun bin ich in der FC und stelle fest, dass entweder der Bankkontoauszug noch nicht importiert wurde oder das Geld noch nicht auf dem Bankkonto der FC angekommen ist. Damit ich jetzt aber nicht wieder mit leeren Händen nach Hause gehen muss, lade ich mir mein Guthaben manuell über Einzahlen auf und gebe als Zahlungsart Bank an. Somit „behaupte“ ich, 50€ schon bezahlt zu haben und die FC auf der _aktiva_ Seite stellt an mich die Forderung, dieser Behauptung nachzukommen. Da keine Buchung ohne Gegenbuchung stattfinden darf (deswegen der Begriff der doppelten Buchführung), steigt auf der _passiva_ Seite mein Guthaben um 50€ an. Wenn nun der Bankkontoauszug das nächste Mal importiert wird und mein Geld kam an, wird diese Forderung beglichen und der Bankkontostand auf der _aktiva_ Seite steigt an (wieder ein Aktivtausch).

Auf der _**passiva**_ Seite finden wir noch Spenden und Verbindlichkeiten. Nette Gesten landen also unter Spenden. Verbindlichkeiten stellt das Pardon dar zu den Forderungen auf der _aktiva_ Seite. Also alle Einnahmen, die nicht automatisch zugewiesen werden können, werden als Verbindlichkeit verbucht. Auch hier ein **Beispiel**: 

Ein Mitglied überweist seine Einlage, ohne dieses Schlüsselwort im Verwendungszweck anzugeben. Der Kontoauszug wird importiert, auf der _aktiva_ Seite erhöht sich der Bankkontostand, auf der _passiva_ steht eine Verbindlichkeit (eben diese 40€ der nicht zugeordneten Einlage). Der/die Kassenwart/in stellt fest, dass dies die Einlage des neuen Mitglieds sein muss und bucht diese Verbindlichkeit um zu den Einlagen. Es findet ein Passivtausch statt.
Ein anderes **Beispiel**: Es kommt eine Spende in Höhe von 500€, um damit Abfüllbehälter zu bauen. Im Verwendungszweck der Überweisung fehlt das Stichwort Spende und somit wird es den Verbindlichkeiten zugewiesen. Diese Verbindlichkeit muss nun beglichen werden (Gegenbuchung ist der Anstieg des Bankkontostands auf der _aktiva_ Seite um 500€). Nun werden die Behälter gebaut mit den 500€ dieser Spende. Somit findet auf der _aktiva_ Seite wieder ein Aktivtausch statt: Bankkontostand sinkt, Inventar steigt. Auf der _passiva_ Seite dasselbe Prinzip, ein Passivtausch: Wir stellen fest, dass es sich bei diesem Betrag um eine Spende handelt und die Verbindlichkeit wird beglichen, indem der Spendenstand ansteigt um denselben Betrag. 

### Aus Sicht des _Check In_
Wie kommen wir überhaupt auf unsere komplexere Benutzeroberfläche? Einfach auf unserem bekannten Startbildschirm gleichzeitig auf _Kaufen_ und _Bilanz_ drücken und schon wechseln wir die Oberfläche.
Das Symbol, auf das der weiße Pfeil zeigt, führt uns in die _Bilanz_.
![Abbildung 15](https://raw.githubusercontent.com/orangeman/kornkammer/gh-pages/images/Abb15_Bilanz_CI.png)

#### Umbuchen
Generell sind wir in der Lage, jeden einzelnen Posten manuell umzubuchen - von daher ist es auch nicht tragisch, wenn einmal fehlerhafte Buchungen durchgeführt werden - aber es ist natürlich Zeitaufwand...
Die Funktion _Umbuchen_ soll nun an zwei Beispielen erklärt werden.

##### Beispiel: Ein Mitglied tritt aus → bekommt die Einlage und den überschüssigen Mitgliedsbeitrag zurück
Aktuelle Stand: Mitglied hat Einlage (40€) und Mitgliedsbeitrag (21€) bezahlt und gekündigt. Beides wurde ihm in einer gemeinsamen Überweisung zurückerstattet.
Wir klicken auf Forderung, suchen nach dem Betreff _Kornkammer_ und den Betrag 61€. Die Gewissheit, ob es sich bei der Auszahlung von 61€ auch darüber handelt, bekommen wir mit Klick darauf und den Blick auf _Kontosätze_. Nun können wir uns dessen sicher sein, drücken erneut auf die _Kornkammer_ Buchung unter Forderungen und klicken nun auf _Umbuchen_. 
![Abbildung 16](https://raw.githubusercontent.com/orangeman/kornkammer/gh-pages/images/Abb16_umbuchen.png)

Die App führt uns automatisch ins _Check In_. Wieder in die Bilanz über Symbol in der obigen Leiste, auf der _passiva_ Seite die Einlagen öffnen, die 40€ von Stefan raussuchen, darauf klicken, _Umbuchen_. Dasselbe noch mit Beiträge → 21€ von Stefan.
Nun zeigt uns das Bild, dass, wenn wir die Buchung über den grünen Pfeil abschließen, eine Forderung beglichen wird und je eine Einlage und Beitrag abgebucht wird.
![Abbildung 17](https://raw.githubusercontent.com/orangeman/kornkammer/gh-pages/images/Abb17_Umbuchung_abschliessen.png)

#### Beispiel: Nicht automatisch zugeordnete Überweisung (=Forderung) zu Inventar buchen
Nun befassen wir uns mit dem praktischen Fall: Ein Mitglied hat den Kauf eines Tablets für die FoodCoop vorfinanziert und hat nun den Betrag 135,68 zurücküberwiesen bekommen. Da im Verwendungszweck das Schlüsselwort _Inventar_ nicht gefunden wurde, kann es nicht zugeordnet werden und wir müssen diese Buchung manuell dem Inventar zuordnen.
Der erste Schritt ist wieder derselbe: Bilanz, öffnen der Forderungen, klicken auf _Samsung Tablet_ und _Umbuchen_ auswählen. 
![Abbildung 18](https://raw.githubusercontent.com/orangeman/kornkammer/gh-pages/images/Abb18_Tablet_umbuchen.png)
Nun klicken wir im _CI_ auf dieses kleine PLUS-Zeichen, welches im Einkaufskorb zu finden ist. Standardmäßig hat es den gleichen Preis, den auch die offene Teilbuchung des Tablets hat. (dies muss aber nicht so sein. Wenn wir beispielsweise eine Buchung aufteilen in mehrere verschiedene, dann können wir den Preis auch ändern. Siehe nächstes Beispiel.) Als Namen geben wir den Namen des Tablets ein: _Asus Nexus 7 Tablet_
![Abbildung 19](https://raw.githubusercontent.com/orangeman/kornkammer/gh-pages/images/Abb19_Produktnamen_eingeben.png)
Jetzt noch oben mit Longpress auf _Kosten ansammeln_ und stattdessen _Inventar_ auswählen und schon wird _Inventar angeschafft_ und eine _Forderung beglichen_.
![Abbildung 20](https://raw.githubusercontent.com/orangeman/kornkammer/gh-pages/images/Abb20_Buchung_Tablet.png)
Ein Klick auf Fertig und im _CI_ können wir die Buchung via grünen Pfeil abschließen. Jedoch könnten wir genauso diese einzelne Buchung mit Klick auf das Symbol, auf das der weiße Pfeil zeigt, exportieren und irgendwann anders auf einem anderen Gerät importieren. Dies kann praktisch werden, wenn wir daheimm arbeiten wollen, Buchungen umbuchen und das nächste Mal in der FoodCoop wieder importieren. Wie dies funktioniert, sei in [Transaktionen importieren](github) beschrieben.

#### Beispiel: Eine Forderungen in mehrere Kostenpunkte umbuchen
Zunächst wieder das gleiche Spielchen. Wir suchen uns die Forderung, die wir umbuchen möchten. In diesem Fall nehmen wir mal _Rückzahlung_ im Wert von 74€. Diese Rückzahlung setzt sich aus verschiedenen Einkäufen für die Abfüllbehälter zusammen. Wie oben wollen wir diese Forderung nun umbuchen. Wir befinden uns wieder im _CI_.

Hier müssen wir jetzt vier einzelne Produkte hinzufügen (wie im vorherigen Beispiel beschrieben über Klick auf PLUS-Zeichen):
1. Schleifpapier 11,95€
2. Schrauben 10,77€
3. Verpflegung 35€
4. Sonstiges 16,28€
![Abbildung 21](https://raw.githubusercontent.com/orangeman/kornkammer/gh-pages/images/Abb21_Buchung_aufteilen.png)
Nun möchte die App standardmäßig diese Produkte aus dem Lager raus nehmen. Da Forderung begleichen und Lager entleeren beides aus der Sicht der FoodCoop "Negativbuchungen" sind, erscheinen diese rot. Jedoch wollen wir ja eine Forderung begleichen und Inventar dafür anschaffen. Also klicken wir wieder mit Longpress auf _aus Lager raus_ und wählen _Inventar_ stattdessen aus. Nun wollen wir aber nicht _Inventar abschreiben_, sondern _anschaffen_. Hier müssen wir manuell bisschen rumtricksen: Vor jedem unserer 4 neuen Produkte steht eine Menge _1_. Jeweils darauf klicken und ändern in _-1_. Somit sollten wir jetzt wieder einen grünen Pfeil unten sehen und diese Forderung begleichen können. 
![Abbildung 22](https://raw.githubusercontent.com/orangeman/kornkammer/gh-pages/images/Abb22_Mengen_aendern.png)
![Abbildung 23](https://raw.githubusercontent.com/orangeman/kornkammer/gh-pages/images/Abb23_Inventar_anschaffen.png)