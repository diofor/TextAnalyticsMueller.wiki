# Evaluation

## Performance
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

Außerdem wurden die die Häufigkeitsverteilungen nur über die vollständig klein geschriebenen Worte gebildet.