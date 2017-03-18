# How to use

## Vorraussetzungen
Die Vorraussetzungen beschränken sich grundsätzlich erst einmal darauf, dass die zu analysierenden Tweets in einem Tab-separiereten Formal vorliegen, wie im [SemEval-2016 Task 6](http://alt.qcri.org/semeval2016/task6/). 

[Beispiel](http://alt.qcri.org/semeval2016/task6/data/uploads/semeval2016-task6-trialdata.txt)


Außerdem ist es wichtig zu beachten, dass der erweitere Ansatz welcher mit SentiWordNet arbeitet ein PartOfSpeech-Tagging erfordert.
Beispielhaft kann dazu die Pipeline "PipelineFDandSentiWordnet" betrachtet werden.

## Output
Jeder JCas hängt nach dem durchlaufen der Annotatoren der Typ DetectedInformation an.
Dieser trägt die Werte Sentiment und Target als uima.cas.String mit und ermöglicht so den Zugriff auf die detektierten Werte.

