Um nicht immer nur an dem einen Gerät beispielsweise Buchhaltung machen zu können, das in der FoodCoop lagert und womöglich zur selben Zeit verwendet werden mag, können wir natürlich Buchungen auf einem anderen Gerät fertig machen, dann exportieren und auf dem Endgerät wieder importieren. Voraussetzung ist natürlich, dass beide Geräte etwa auf dem selben Stand sind. Wie dies in der Praxis optimiert werden kann, wird sich zeigen. Eine bisher erprobte Idee ist, in der Coop ein [Backup](Github) zu erzeugen, um dieses dann auf dem privaten Gerät zu importieren. Nun können entspannt von zu Hause aus Umbuchungen getätigt werden, die später auf dem Gerät in der Coop wieder importiert werden.

#### Transaktionen exportieren (CI)

Wir bewegen uns im _Check In_ und tätigen eine Umbuchung wie unter [Bilanz](Github) beschrieben. Bevor wir sie aber wirklich mit Klick auf den grünen Pfeil verbuchen, exportieren wir diese mit Klick auf das Teilen Symbol rechts oben (wieder die drei Punkte mit Linien verbunden). Über welchen Weg wir diese Transaktion exportieren wollen, sei uns wieder freigestellt, aber hängt natürlich beispielsweise von einer Internetverbindung ab. 

#### Transaktionen importieren (CI)

Genauso wie beim Import des Bankauszugs muss die csv einer Umbuchungstransaktion, für die wir eine eigene Formatierung eingeführt und die Dateiendung deshalb auf _knk_ umbenannt haben, über irgendeinen Weg auf das Endgerät in der FoodCoop gelangen. Dort wird die Datei einfach wieder angeklickt und mit der _FoodCoApp_ geöffnet. Es öffnet sich automatisch wieder diese Transaktion im _CI_, die wir mit Klick auf den grünen Pfeil verbuchen können. 
![Abb27_Transaktionen_importieren](Github)