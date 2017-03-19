# Evaluation

## Performance
FD steht in diesem Kontext für FrequencyDistribution und nennt die Art des Ansatzes.
### Accuracy
![Accuracy](https://github.com/diofor/TextAnalyticsMueller/blob/master/Accuracy.png)
### F-Measure
![F-Measure](https://github.com/diofor/TextAnalyticsMueller/blob/master/F-Measure.png)


## Trainings und Testdaten
Die Daten für die Trainingsphase des Systems und auch die Testdaten entstammen dem [SemEval-2016 Task 6](http://alt.qcri.org/semeval2016/task6/). 

## Vorverarbeitungsschritte
* ArktweetTokenizer 
* OpenNlpPosTagger
* StopWordRemover aus DKPro Core

Außerdem wurden die einzelnen Worte in Lowercase überführt bevor die Häufigkeitsverteilungen gebildet wurden.