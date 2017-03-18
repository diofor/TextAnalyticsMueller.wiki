# TextAnalyticsMueller Wiki
Willkommen im Wiki für das Praxisprojekt Textanalytics!

## Einleitung
Mein Praxisprojekt beschäftigte sich mit zwei Aspekten der Textanalyse auf Tweets. Der erste Aspekt war die Bestimmung des Sentiments und der zweite Aspekt war die Einordnung in ein Target.
Hierbei ist zu beachten, dass die Kategorisierung nach Target natürlich nur möglich ist, wenn auch Trainingsdaten für die entsprechenden Klassen vorhanden sind. Dies ist später im Bereich der Evaluation noch einmal wichtig.

## Herangehensweise
Zur Bestimmung des Sentiments, aber auch des Targets wird zunächst einmal eine Häufigkeitsverteilung verwendet.
Dabei wird zu jedem relevanten Wort des Tweets erst einmal die Anzahl der Vorkommnisse in den Trainingsdaten aus einer FrequencyDistribution ermittelt. 
![Beispiel1](https://github.com/diofor/TextAnalyticsMueller/blob/master/Sprachtechnologie%20Vortrag%20Beispiel%201.png)
Diese Werte werden dann in eine Verteilung über die einzelnen Worte umgewandelt.
![Beispiel2](https://github.com/diofor/TextAnalyticsMueller/blob/master/Sprachtechnologie%20Vortrag%20Beispiel%202.png)
Die so erhaltenen Werte werden nun einfach addiert und die wahrscheinlichste Klasse lässt sich einfach über das Maximum ablesen.
![Beispiel3](https://github.com/diofor/TextAnalyticsMueller/blob/master/Sprachtechnologie%20Vortrag%20Beispiel%203.png)

### SentiWordNet
Die Bestimmung des Sentiments wird noch durch einen weiteren Faktor verfeinert. Wenn sich die beiden Sentiments mit den höchsten Werten nur um 40% unterscheiden gehen wir davon aus, dass die Aussagekraft der reinen Häufigkeitsverteilung nicht stark genug ist.
Um hier bessere Ergebnisse zu erzielen wird in dem eben genannten Fall ein Korrekturfaktor mit Hilfe von [SentiWordNet](http://sentiwordnet.isti.cnr.it) gebildet. 
![SentiWordNet Erklärung](https://github.com/diofor/TextAnalyticsMueller/blob/master/Sprachtechnologie%20Vortrag%20SentiWordNet.png)