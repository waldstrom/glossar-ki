# Alphabetisches KI-Glossar 

## Zur Erklärung der Terminologie in Computer Vision, Deep Learning, Machine Learning und der Anwendung dieser Techniken in der Fernerkundung.

Adrian Meyer, 9\. Oktober 2025  
Ungenauigkeiten oder Fehlinformationen bitte melden.  
Institut Geomatik, [adrian.meyer@fhnw.ch](mailto:adrian.meyer@fhnw.ch) 

---

# Accuracy (Genauigkeit)

Ein grundlegendes Maß für die Gesamtleistung eines Klassifikationsmodells. Es berechnet den Anteil der korrekt vorhergesagten Instanzen an der Gesamtzahl der Instanzen. Mit anderen Worten, es zeigt an, wie oft das Modell richtig liegt. In der Fernerkundung ist die Genauigkeit entscheidend, um zu beurteilen, wie zuverlässig unsere Klassifikationen sind, beispielsweise bei der Erstellung von Land Cover Karten. Eine hohe Genauigkeit bedeutet, dass das Modell die meisten Datenpunkte korrekt klassifiziert hat, während eine niedrige Genauigkeit darauf hinweist, dass das Modell häufig Fehler macht.

---

# Activation Function (Aktivierungsfunktion)

Eine mathematische Funktion, die auf die Ausgabe eines Neurons in einem neuronalen Netz angewendet wird, um Nichtlinearitäten einzuführen. Dies ermöglicht es dem Netzwerk, komplexe Muster in den Daten zu lernen. Beispiele für Aktivierungsfunktionen sind ReLU (Rectified Linear Unit), die negative Werte auf Null setzt und positive Werte linear weitergibt, Sigmoid, die Werte zwischen 0 und 1 komprimiert, und Tanh, die Werte zwischen \-1 und 1 skaliert. Die Wahl der Aktivierungsfunktion kann die Leistung und das Lernverhalten des Netzwerks erheblich beeinflussen.

---

# Adam Optimizer

Ein fortschrittlicher Optimierungsalgorithmus für das Training neuronaler Netze. Adam steht für "Adaptive Moment Estimation" und kombiniert die Vorteile von zwei anderen Algorithmen, AdaGrad und RMSProp. Er berechnet adaptive Lernraten für jeden Parameter basierend auf den ersten und zweiten Momenten der Gradienten. Dies führt zu schnellerer Konvergenz und stabilerem Training, insbesondere bei großen und komplexen Modellen. Adam ist in der Deep-Learning-Community aufgrund seiner Effizienz und Einfachheit sehr beliebt.

---

# Autoencoder

Ein spezieller Typ von neuronalen Netzen, der darauf trainiert ist, seine Eingabedaten zu rekonstruieren. Ein Autoencoder besteht aus zwei Hauptkomponenten: einem Encoder, der die Eingabedaten in eine niedrigdimensionale, komprimierte Repräsentation umwandelt, und einem Decoder, der diese Repräsentation verwendet, um die Originaldaten wiederherzustellen. Autoencoder werden häufig für Dimensionsreduktion, Merkmalsextraktion und zur Bereinigung von Daten verwendet. In der Fernerkundung können sie helfen, wichtige Merkmale aus hochdimensionalen Bilddaten zu extrahieren.

---

# Backpropagation (Rückpropagation)

Ein Algorithmus zum Training neuronaler Netze, bei dem der Fehler vom Ausgang des Netzes rückwärts durch die Schichten propagiert wird, um die Gewichte der Verbindungen zu aktualisieren. Durch die Berechnung des Gradienten des Fehlers hinsichtlich jedes Gewichts ermöglicht die Rückpropagation, dass das Netzwerk lernt, indem es seine Gewichte so anpasst, dass der Fehler minimiert wird. Dieser Prozess wird iterativ wiederholt und ist entscheidend für das effektive Training tiefer neuronaler Netze.

---

# Batch / Batchgröße

Ein Batch ist eine Gruppe von Dateninstanzen, die das Modell gleichzeitig während des Trainings verarbeitet. Die Batchgröße bestimmt, wie viele Datenpunkte in einer solchen Gruppe enthalten sind. Eine geeignete Batchgröße kann das Training beschleunigen und die Speicheranforderungen optimieren. Kleine Batchgrößen können zu rauschhaften Gradienten führen, was die Konvergenz verlangsamen kann, während zu große Batchgrößen zu hohen Speicherverbrauch und weniger häufigen Gewichtsaktualisierungen führen können.

---

# Batch Normalization

Eine Technik zur Beschleunigung und Stabilisierung des Trainings tiefer neuronaler Netze. Sie normalisiert die Eingaben jeder Schicht, indem sie deren Mittelwert und Standardabweichung anpasst. Dies reduziert den internen Covariate Shift, das Phänomen, bei dem sich die Verteilungen der Schicht-Eingaben während des Trainings ändern. Batch Normalization ermöglicht höhere Lernraten und reduziert die Notwendigkeit anderer Regularisierungsmethoden wie Dropout.

---

# Black Box

Ein Black Box Model ist ein Machine-Learning-Modell, dessen interne Entscheidungsprozesse für den Benutzer nicht transparent oder schwer verständlich sind. Obwohl solche Modelle, wie tiefe neuronale Netze, oft hohe Vorhersagegenauigkeiten erreichen, ist es schwierig nachzuvollziehen, wie sie zu ihren Entscheidungen gelangen. In sensiblen Bereichen wie der Geomatik kann dies problematisch sein, da die Nachvollziehbarkeit und Transparenz von Entscheidungen wichtig sind.

---

# Bootstrapping

Eine statistische Methode, bei der durch wiederholtes Ziehen von Stichproben mit Zurücklegen aus einem Datensatz Schätzungen über eine Population gemacht werden. In Machine Learning wird Bootstrapping oft in Ensemble-Methoden wie dem Random Forest verwendet, wo jeder Entscheidungsbaum auf einer anderen Bootstrap-Stichprobe trainiert wird. Dies führt zu robusteren Modellen und reduziert die Varianz, indem es die Stabilität der Vorhersagen erhöht.

---

# Change Detection

Change Detection ist der Prozess der Identifizierung von Veränderungen in Objekten oder Phänomenen über mehrere Zeitpunkte hinweg. In der Fernerkundung wird dies häufig eingesetzt, um Umweltveränderungen, städtische Entwicklungen oder Auswirkungen von Naturkatastrophen zu überwachen. Machine-Learning-Algorithmen analysieren Zeitreihen von Satellitenbildern, um signifikante Veränderungen zu erkennen und zu quantifizieren.

---

# Class Imbalance

Class Imbalance tritt auf, wenn die Anzahl der Beispiele in den verschiedenen Klassen eines Datensatzes stark variiert. In der Fernerkundung könnte dies bedeuten, dass etwa bestimmte Land Cover Klassen viel häufiger vorkommen als andere. Dieses Ungleichgewicht kann dazu führen, dass Machine-Learning-Modelle die Mehrheitsklasse bevorzugen und die Minderheitsklassen vernachlässigen. Techniken wie Weighted Loss Functions oder Resampling-Methoden werden verwendet, um dieses Problem zu adressieren.

---

# COCO (Common Objects in Context)

COCO ist ein umfangreicher Datensatz, der in der Computer Vision für Aufgaben wie Objekterkennung, Segmentierung und Bildbeschreibung verwendet wird. Er enthält über 200.000 Bilder mit detaillierten Annotationen für über 80 Objektkategorien. Der COCO-Datensatz ist besonders wertvoll für das Training und die Evaluierung von Modellen, die in realistischen Szenarien funktionieren sollen, da die Bilder vielfältige und komplexe Szenen mit mehreren Objekten enthalten.

---

# Confidence Score

Der Confidence Score ist ein Maß dafür, wie sicher ein Machine-Learning-Modell in seiner Vorhersage ist. Er gibt an, mit welcher Wahrscheinlichkeit das Modell glaubt, dass seine Vorhersage korrekt ist. Bei Klassifikationsproblemen wird der Confidence Score oft als die Wahrscheinlichkeit der vorhergesagten Klasse ausgedrückt. Ein hoher Score bedeutet, dass das Modell sehr sicher ist, während ein niedriger Score darauf hinweist, dass das Modell weniger Vertrauen in seine Vorhersage hat. Der Confidence Score wird verwendet, um Entscheidungen zu bewerten und potenziell unsichere Vorhersagen zu kennzeichnen.

---

# Confusion Matrix (Konfusionsmatrix)

Eine Tabelle, die die Leistung eines Klassifikationsmodells veranschaulicht, indem sie die tatsächlichen Klassen mit den vom Modell vorhergesagten Klassen vergleicht. Die Matrix enthält True Positives, False Positives, True Negatives und False Negatives. Sie hilft dabei, Metriken wie Precision (Präzision), Recall (Empfindlichkeit) und F1-Score zu berechnen. In der Fernerkundung kann die Konfusionsmatrix genutzt werden, um die Genauigkeit verschiedener Klassen in einer Land Cover Karte zu evaluieren.

---

# Convolutional Layer (Faltungsschicht)

Eine grundlegende Schicht in Convolutional Neural Networks (CNNs), die Faltungsoperationen auf Eingabedaten durchführt. Sie verwendet Filter (auch Kerne genannt), um lokale Merkmale wie Kanten, Ecken und Texturen zu erkennen. Jeder Filter gleitet über das Eingabebild und erzeugt eine Merkmalkarte, die die Anwesenheit bestimmter Merkmale an verschiedenen Positionen repräsentiert. Faltungsschichten ermöglichen es CNNs, hierarchische Merkmale zu lernen und sind besonders effektiv bei der Verarbeitung von Bilddaten.

---

# Convolutional Neural Network (CNN)

Ein spezialisierter Typ von neuronalen Netzen, der für die Verarbeitung von Daten mit Gitterstruktur, wie Bildern oder Zeitreihen, entwickelt wurde. CNNs nutzen Faltungsschichten, Pooling-Schichten und voll verbundene Schichten, um Merkmale aus den Daten zu extrahieren und zu verarbeiten. Sie sind besonders effektiv in der Computer Vision und werden in der Fernerkundung für Aufgaben wie Bildklassifikation, Objekterkennung und Segmentierung eingesetzt.

---

# Cross-Entropy Loss

Eine Verlustfunktion, die die Differenz zwischen der vorhergesagten Wahrscheinlichkeitsverteilung und der tatsächlichen Verteilung misst. Sie wird häufig in Klassifikationsproblemen verwendet, um zu quantifizieren, wie gut das Modell die korrekte Klasse vorhersagt. Eine geringere Cross-Entropy bedeutet, dass die vorhergesagten Wahrscheinlichkeiten näher an den tatsächlichen Klassen liegen. Sie bestraft falsche Vorhersagen stärker und fördert genauere Klassifikationen.

---

# Cross-Validation (Kreuzvalidierung)

Eine Technik zur Bewertung der Generalisierungsfähigkeit eines Modells, bei der der Datensatz in mehrere Teilmengen aufgeteilt wird. Das Modell wird mehrfach trainiert und validiert, wobei in jeder Iteration eine andere Teilmenge als Validierungsdatensatz verwendet wird. Dies hilft, ein zuverlässigeres Maß für die Modellleistung zu erhalten und die Auswahl der Hyperparameter zu optimieren. Kreuzvalidierung reduziert das Risiko von Overfitting auf einen bestimmten Datensatz.

---

# Data Augmentation

Methoden zur künstlichen Erweiterung des Trainingsdatensatzes durch Anwendung verschiedener Transformationen auf die vorhandenen Daten. Bei Bildern können dies Rotationen, Spiegelungen, Skalierungen oder Farbveränderungen sein. Data Augmentation hilft, Overfitting zu reduzieren, indem es dem Modell ermöglicht, robustere Merkmale zu lernen, die gegenüber Variationen in den Eingabedaten unempfindlich sind. Dies ist besonders nützlich, wenn nur begrenzte Trainingsdaten verfügbar sind.

---

# Data Dimensionality 

Die Anzahl der Merkmale oder Variablen in einem Datensatz. Hohe Dimensionalität kann zu Herausforderungen wie dem "Fluch der Dimensionalität" führen, bei dem die Daten zunehmend spärlich werden und die Modellleistung beeinträchtigt wird. In der Fernerkundung können Daten mit hoher Dimensionalität auftreten, z. B. bei hyperspektralen Bildern mit vielen spektralen Bändern. Methoden wie PCA oder Autoencoder können verwendet werden, um die Dimensionalität zu reduzieren.

---

# Data Fusion

Data Fusion ist der Prozess der Integration von Daten aus verschiedenen Quellen, um umfassendere und genauere Informationen zu erhalten. In der Fernerkundung können Daten aus verschiedenen Sensoren, wie optischen und Radar-Satelliten, kombiniert werden. Machine-Learning-Modelle profitieren von der Datenfusion, indem sie reichhaltigere Informationen erhalten, die zu besseren Vorhersagen und Analysen führen.

---

# Data Imbalance 

Ein Problem, bei dem die Klassen in einem Datensatz nicht gleichmäßig vertreten sind. Zum Beispiel könnten in einem Datensatz zur Landbedeckung Wälder viel häufiger vorkommen als Gewässer. Dies kann dazu führen, dass Machine-Learning-Modelle dazu neigen, die Mehrheitsklasse zu bevorzugen und die Minderheitsklasse zu vernachlässigen. Techniken wie OverSampling, UnderSampling oder spezialisierte Metriken können verwendet werden, um dieses Ungleichgewicht zu behandeln.

---

# Decision Tree (Entscheidungsbaum)

Ein baumartiges Modell, das Entscheidungen trifft, indem es Daten auf der Grundlage von Merkmalen in Untergruppen aufteilt. Jeder Knoten stellt eine Entscheidung oder einen Test auf einem Attribut dar, und jeder Zweig entspricht dem Ergebnis dieser Entscheidung. Die Blätter des Baumes repräsentieren die Endvorhersagen oder Klassen. Entscheidungsbäume sind einfach zu interpretieren und können sowohl für Klassifikations- als auch für Regressionsaufgaben verwendet werden.

---

# Diskretisierung

Diskretisierung ist der Prozess der Umwandlung kontinuierlicher Variablen in diskrete Kategorien oder Intervalle. Dies kann notwendig sein, wenn bestimmte Algorithmen oder Modelle nur mit kategorialen Daten arbeiten können oder um die Interpretierbarkeit zu erhöhen. In der Fernerkundung könnte man z. B. kontinuierliche Höheninformationen in Höhenklassen einteilen. Diskretisierung kann jedoch auch Informationsverlust bedeuten und sollte daher mit Bedacht eingesetzt werden.

---

# Dropout

Eine Regularisierungstechnik für neuronale Netze, bei der während des Trainings zufällig ausgewählte Neuronen deaktiviert werden. Dies verhindert, dass sich Neuronen zu sehr auf bestimmte Merkmale spezialisieren, und zwingt das Netzwerk, redundante Repräsentationen zu lernen. Dropout reduziert Overfitting und verbessert die Generalisierungsfähigkeit des Modells. Während der Inferenzphase (Testphase) werden alle Neuronen aktiviert, wobei die Gewichte entsprechend skaliert werden.

---

# Dropout Rate

Der Anteil der Neuronen, die während einer Trainingsepoche zufällig deaktiviert werden. Eine höhere Dropout-Rate führt zu stärkerer Regularisierung, kann aber auch das Lernen verlangsamen. Typische Werte liegen zwischen 0,2 und 0,5. Die optimale Dropout-Rate hängt von der spezifischen Anwendung und dem Modell ab und muss oft empirisch bestimmt werden.

---

# Early Stopping

Eine Regularisierungsmethode, bei der das Training eines Modells vorzeitig beendet wird, wenn sich die Leistung auf dem Validierungsdatensatz nicht mehr verbessert. Dies verhindert, dass das Modell beginnt, die Trainingsdaten zu überanpassen (Overfitting). Early Stopping spart auch Rechenzeit und Ressourcen, da unnötiges weiteres Training vermieden wird. Es ist eine einfache und effektive Technik, um die Generalisierungsfähigkeit zu erhöhen.

---

# Ensemble Learning

Eine Methode, bei der mehrere Modelle kombiniert werden, um bessere Vorhersagen zu erzielen als jedes einzelne Modell für sich. Durch die Aggregation von Modellen wie Entscheidungsbäumen, neuronalen Netzen oder anderen Algorithmen kann die Gesamtleistung verbessert und die Varianz reduziert werden. Bekannte Ensemble-Methoden sind Bagging (z. B. Random Forest), Boosting (z. B. AdaBoost) und Stacking.

---

# Epoche

Eine vollständige Iteration über den gesamten Trainingsdatensatz während des Trainings eines Machine-Learning-Modells. Nach jeder Epoche wurden alle Trainingsdaten einmal dem Modell präsentiert, und die Gewichte wurden entsprechend aktualisiert. Mehrere Epochen sind oft notwendig, um ein Modell zu trainieren, bis es konvergiert, d. h., bis sich die Modellleistung nicht mehr signifikant verbessert..

---

# Explainable AI (XAI)

Explainable AI bezieht sich auf Methoden und Techniken, die es ermöglichen, die Entscheidungen von Machine-Learning-Modellen nachvollziehbar und interpretierbar zu machen. Dies ist besonders wichtig in Bereichen, in denen Transparenz und Vertrauen entscheidend sind. In der Fernerkundung hilft XAI dabei, zu verstehen, warum ein Modell eine bestimmte Klassifizierung oder Vorhersage getroffen hat, was die Akzeptanz und Validierung der Ergebnisse fördert.

---

# F1-Score

Ein Leistungsmaß für Klassifikationsmodelle, das das harmonische Mittel von Precision (Präzision) und Recall (Empfindlichkeit) darstellt. Der F1-Score bietet ein ausgewogenes Maß zwischen diesen beiden Metriken, insbesondere bei Datensätzen mit unausgewogenen Klassenverhältnissen. Ein hoher F1-Score deutet darauf hin, dass das Modell sowohl wenige falsch positive als auch wenige falsch negative Vorhersagen macht.

---

# Faster R-CNN

Faster R-CNN ist ein fortgeschrittener Objekterkennungsalgorithmus, der sowohl die Objektdetektion als auch die Klassifikation in einem einzigen neuronalen Netzwerk integriert. Es verbessert die Geschwindigkeit und Genauigkeit gegenüber seinen Vorgängern R-CNN und Fast R-CNN durch die Einführung von Region Proposal Networks (RPNs), die potenzielle Objektbereiche direkt vorhersagen. Dies ermöglicht eine End-to-End-Trainierbarkeit und beschleunigt den Detektionsprozess erheblich. In der Fernerkundung wird Faster R-CNN verwendet, um Objekte wie Fahrzeuge, Gebäude oder natürliche Merkmale in Satellitenbildern effizient zu erkennen.

---

# Feature Cardinality

Feature Cardinality bezieht sich auf die Anzahl der Variablen oder Features, die sich in einem Trainingsdatensatz befinden. Bei One-Hot-Encoded kategorialen Merkmalen ist dies die Anzahl der Kategorien. Hohe Kardinalität kann Herausforderungen bei der Modellierung darstellen, da sie zu hohem Speicherbedarf und komplexeren Modellen führen kann. Insbesondere Autokorrelation von ähnlichen Werten verwandter Variablen kann einfachere ML-Verfahren stören. In solchen Fällen können Techniken wie die Dimensionalitätsreduktion (PCA), Merkmalsauswahl, Reduktion der Kategorien oder die Verwendung von Embeddings hilfreich sein.

---

# Feature Engineering

Der Prozess der Erstellung und Auswahl relevanter Merkmale aus Rohdaten, um die Leistung von Machine-Learning-Modellen zu verbessern. In der Fernerkundung könnte dies die Berechnung von Vegetationsindizes wie NDVI (Normalized Difference Vegetation Index) oder die Extraktion von Texturmerkmalen aus Bilddaten beinhalten. Gutes Feature Engineering kann die Modellleistung erheblich steigern und ist oft entscheidend für den Erfolg eines Projekts.

---

# Feature Extraction

Die automatische oder manuelle Auswahl und Transformation von Rohdaten in eine repräsentative Menge von Merkmalen, die für das Training eines Modells verwendet werden können. In der Computer Vision könnten dies Kanten, Formen oder Farbmerkmale sein. Feature Extraction reduziert die Datenmenge und erleichtert es dem Modell, relevante Muster zu erkennen. Im Deep Learning wird die Feature Extraction oft automatisch gelöst, während im klassischen Machine Learning die Feature Extraktion manuell ausgeführt werden muss (Feature Engineering).

---

# Fine-Tuning

Das erneute Training eines vortrainierten Modells auf einem neuen Datensatz, um es an eine spezifische Aufgabe anzupassen. Dabei werden die bereits gelernten Gewichte als Ausgangspunkt verwendet und weiter angepasst. Fine-Tuning ist effizienter als das Training eines Modells von Grund auf, da es weniger Daten und Rechenzeit erfordert. In der Fernerkundung kann ein auf allgemeinen Bilddaten trainiertes Modell für spezifische Klassifikationsaufgaben angepasst werden.

---

# Fully Connected Layers

Fully Connected Layers sind Schichten in einem neuronalen Netz, bei denen jedes Neuron mit jedem Neuron der vorherigen Schicht verbunden ist. Sie kommen typischerweise am Ende von Convolutional Neural Networks vor und dienen dazu, die extrahierten Merkmale in finale Klassifikationen oder Vorhersagen zu überführen. Obwohl sie leistungsstark sind, haben Fully Connected Layers viele Parameter und können zu Overfitting führen, weshalb sie oft mit Regularisierungsmethoden kombiniert werden.

---

# GAN (Generative Adversarial Network)

Ein neuronales Netzwerk-Framework, das aus zwei Modellen besteht: einem Generator und einem Diskriminator. Der Generator versucht, realistische Daten zu erzeugen, während der Diskriminator versucht, zwischen echten und vom Generator erzeugten Daten zu unterscheiden. Beide Modelle werden gleichzeitig trainiert und verbessern sich gegenseitig. GANs werden verwendet, um realistische synthetische Daten zu erzeugen, wie z. B. Bilder oder Texturen.

---

# Gini Index

Der Gini Index ist ein Maß für die Ungleichheit oder Unreinheit einer Verteilung und wird häufig in Entscheidungsbäumen verwendet, um die Qualität eines Splits zu bewerten. Ein Gini Index von 0 bedeutet, dass alle Elemente einer Knotenklasse angehören (reine Aufteilung), während ein höherer Wert auf eine größere Mischung von Klassen hinweist. Die Minimierung des Gini Index bei jedem Split führt zu reineren Untergruppen und verbessert die Klassifikationsleistung des Entscheidungsbaums.

---

# Gradient Descent

Ein Optimierungsalgorithmus zur Minimierung der Verlustfunktion eines Modells, indem die Gewichte in Richtung des negativen Gradienten angepasst werden. Der Gradient zeigt die Richtung des steilsten Anstiegs an, sodass der negative Gradient den steilsten Abstieg repräsentiert. Durch iterative Updates nähern sich die Gewichte den optimalen Werten an. Gradient Descent ist ein grundlegender Bestandteil des Trainings von neuronalen Netzen.

---

# Hidden Layers

Hidden Layers sind die Schichten in einem neuronalen Netz zwischen der Eingabe- und der Ausgabeschicht. Sie sind für die Verarbeitung und Transformation der Eingabedaten verantwortlich, um komplexe Muster und Beziehungen zu lernen. Die Anzahl und Größe der Hidden Layers bestimmen die Tiefe und Kapazität des Netzwerks. Mehr Hidden Layers ermöglichen das Lernen komplexerer Funktionen, erhöhen aber auch das Risiko von Overfitting und können das Training erschweren.

---

# High-Level API

Eine High-Level API (Application Programming Interface) bietet Entwicklern eine abstrahierte und benutzerfreundliche Schnittstelle zur Implementierung komplexer Funktionen. In der Deep-Learning-Entwicklung ermöglichen High-Level APIs wie Keras oder die High-Level-Module von TensorFlow und PyTorch das einfache Erstellen und Trainieren von Modellen ohne tiefes Eintauchen in die zugrunde liegenden Details. Dies erleichtert den Einstieg und beschleunigt die Entwicklungszeit.

---

# Hyperebene

Eine Hyperebene ist eine generalisierte Version einer zweidimensionalen Ebene in höheren Dimensionen. In Machine Learning, insbesondere bei Support Vector Machines, wird eine Hyperebene verwendet, um Daten in einem hochdimensionalen Raum zu trennen. Das Ziel ist es, die Hyperebene so zu positionieren, dass sie die verschiedenen Klassen mit maximalem Abstand (Margin) voneinander trennt, um die Generalisierungsfähigkeit des Modells zu maximieren.

---

# Hyperparameter

Parameter, die vor dem Training eines Modells festgelegt werden und das Lernverhalten oder die Architektur des Modells steuern. Beispiele sind die Lernrate, die Batchgröße, die Anzahl der Schichten in einem neuronalen Netz oder der Wert von k in k-Nearest Neighbors. Hyperparameter werden nicht während des Trainings gelernt und müssen oft durch Experimentieren oder mittels Techniken wie Grid Search optimiert werden.

---

# Imagenet

ImageNet ist eine umfangreiche Datenbank von Bildern, die für Forschungszwecke in der Computer Vision erstellt wurde. Sie enthält über 14 Millionen Bilder, die in mehr als 20.000 Kategorien organisiert sind. ImageNet ist bekannt für den ImageNet Large Scale Visual Recognition Challenge (ILSVRC), einem Wettbewerb, der die Entwicklung fortschrittlicher Bildklassifikationsmodelle wie AlexNet, VGG, ResNet und Inception förderte. Vortrainierte Modelle auf ImageNet werden häufig für Transfer Learning in verschiedenen Anwendungen verwendet.

---

# Inference (Inferenz)

Der Prozess, bei dem ein trainiertes Modell verwendet wird, um Vorhersagen auf neuen, zuvor ungesehenen Daten zu treffen. In der Praxis bedeutet dies, das Modell auf echte Daten anzuwenden, um z. B. die Landnutzung in Satellitenbildern zu klassifizieren oder Objekte in Bildern zu erkennen. Die Inferenzphase ist entscheidend für die praktische Anwendung von Machine-Learning-Modellen.

---

# Instance Segmentation

Eine Aufgabe in der Computer Vision, bei der jedes einzelne Objekt in einem Bild nicht nur erkannt, sondern auch pixelgenau segmentiert wird. Das bedeutet, dass jedes Objekt eine eigene Maskierung erhält, die seine genaue Form und Position im Bild angibt. In der Fernerkundung wird Instance Segmentation verwendet, um genaue Karten von Objekten wie Gebäuden, Fahrzeugen oder Baumkronen zu erstellen.

---

# IoU (Intersection over Union)

Eine Metrik zur Bewertung der Genauigkeit von Objekterkennungs- und Segmentierungsalgorithmen. Sie wird berechnet, indem die Fläche der Überlappung zwischen der vorhergesagten Region und der tatsächlichen Region durch die Fläche ihrer Vereinigung geteilt wird. Ein höherer IoU-Wert deutet auf eine bessere Übereinstimmung hin. IoU ist besonders nützlich, um die Leistung in Aufgaben wie Semantic oder Instance Segmentation zu messen..

---

# Kappa Coefficient

Der Kappa-Koeffizient ist ein statistisches Maß zur Bewertung der Übereinstimmung zwischen zwei Klassifikationen, korrigiert um die Übereinstimmung, die durch Zufall entstehen könnte. Ein Wert von 1 bedeutet perfekte Übereinstimmung, während ein Wert von 0 darauf hinweist, dass die Übereinstimmung nicht besser als Zufall ist.

---

# K-Means Clustering

Ein unüberwachter Lernalgorithmus, der Datenpunkte in k Gruppen (Cluster) unterteilt, indem er die Summe der Quadrate der Distanzen innerhalb jedes Clusters minimiert. Jeder Cluster wird durch seinen Zentroiden repräsentiert. K-Means wird verwendet, um Muster oder Strukturen in unbeschrifteten Daten zu entdecken.

---

# Kategorische Features

Kategorische Features sind Merkmale, die diskrete Werte oder Kategorien annehmen, wie z. B. Farbe, Material, Kanton oder Land Cover Type. Sie repräsentieren qualitative Daten und erfordern spezielle Behandlung in Machine-Learning-Modellen, da viele Algorithmen numerische Eingaben erwarten. Techniken wie One-Hot Encoding oder Embedding können verwendet werden, um kategoriale Merkmale in numerische Form zu überführen, sodass sie vom Modell verarbeitet werden können.

---

# Kernelfunktion

Eine Kernelfunktion ist eine Methode in der Mustererkennung, die es ermöglicht, nichtlineare Beziehungen zwischen Datenpunkten durch Abbildung in einen höherdimensionalen Raum zu modellieren. In Support Vector Machines (SVMs) werden Kernelfunktionen verwendet, um lineare Trennungen in diesem höherdimensionalen Raum zu finden, die in den ursprünglichen Daten nichtlinear sind. Gängige Kernelfunktionen sind der lineare, polynomialer und der Radial Basis Function (RBF) Kernel.

---

# Keras

Keras ist eine benutzerfreundliche, High-Level Deep-Learning-API, die in Python geschrieben ist. Sie läuft auf Backend-Engines wie TensorFlow, Microsoft Cognitive Toolkit oder Theano. Keras ermöglicht das schnelle Prototyping und die einfache Implementierung neuronaler Netze durch eine intuitive und modulare Gestaltung. Es unterstützt sowohl Convolutional als auch Recurrent Neural Networks und kann auf GPUs und CPUs laufen, was es zu einem beliebten Werkzeug für Forschung und Entwicklung macht.

---

# kNN (k-Nearest Neighbors)

Ein einfacher, nicht-parametrischer Klassifikations- und Regressionsalgorithmus. Bei der Klassifikation ordnet kNN einem neuen Datenpunkt die Klasse zu, die bei den k nächsten Nachbarn am häufigsten vorkommt. Die Distanz zwischen Datenpunkten wird in der Regel mittels euklidischer Distanz berechnet. kNN ist leicht zu implementieren, kann aber bei großen Datensätzen rechenintensiv sein.

---

# Label Error / Label Noise

Ein Label bezeichnet einen annotierten Einzeleintrag in einem trainierbaren Datensatz. Label Noise bezieht sich auf einzelne oder systematische Fehler oder Ungenauigkeiten in den Labels eines Datensatzes. In der Fernerkundung kann dies etwa durch fehlerhafte manuelle Klassifikationen oder ungenaue Sensoren entstehen. Label Noise kann die Leistung von Machine-Learning-Modellen beeinträchtigen, da das Modell versucht, aus fehlerhaften Informationen zu lernen. Methoden zur Erkennung und Korrektur von Label Noise sind wichtig, um die Modellgenauigkeit zu verbessern.

---

# Learning Rate (Lernrate)

Ein Hyperparameter, der die Schrittweite bestimmt, mit der die Gewichte des Modells während des Trainings aktualisiert werden. Eine zu hohe Lernrate kann dazu führen, dass das Modell oszilliert oder divergiert, während eine zu niedrige Lernrate zu langsamem Training und möglicherweise zu einem lokalen Minimum führt. Die richtige Einstellung der Lernrate ist entscheidend für ein effektives Training.

---

# Learning Rate Scheduler

Ein Mechanismus, der die Lernrate während des Trainings dynamisch anpasst, um die Modellleistung zu optimieren. Beispielsweise kann die Lernrate reduziert werden, wenn der Validierungsfehler nicht mehr abnimmt. Lernraten-Scheduler helfen, schneller zu konvergieren und die Gefahr des Overfittings zu reduzieren.

---

# LLM (Large Language Model)

Ein Large Language Model ist ein umfangreiches Sprachmodell, das auf großen Textdatensätzen trainiert wurde und in der Lage ist, natürlichsprachliche Aufgaben wie Textgenerierung, Übersetzung oder Fragebeantwortung auszuführen. Beispiele sind GPT, Claude oder Gemini. Obwohl LLMs hauptsächlich in der Verarbeitung natürlicher Sprache (NLP) eingesetzt werden, können Konzepte und Techniken daraus auch in anderen Bereichen wie der Computer Vision relevant sein, insbesondere bei multimodalen Modellen.

---

# Long Short-Term Memory (LSTM)

Eine spezielle Art von rekurrenten neuronalen Netzen (RNNs), die entwickelt wurden, um das Problem des Gradient Vanishing in langen Sequenzen zu lösen. LSTMs verfügen über interne Speicherzellen und Gate-Strukturen, die es ihnen ermöglichen, Informationen über längere Zeiträume hinweg zu behalten. Sie werden häufig in Anwendungen wie Sprachverarbeitung, Zeitreihenvorhersage und Übersetzung eingesetzt.

---

# Loss / Validation Loss

Die Loss-Funktion misst die Differenz zwischen den vorhergesagten Werten des Modells und den tatsächlichen Werten. Ein geringerer Verlust bedeutet, dass das Modell besser passt. Der Validierungsverlust wird auf einem separaten Datensatz berechnet, der nicht zum Training verwendet wird. Ein steigender Validierungsverlust bei sinkendem Trainingsverlust kann ein Hinweis auf Overfitting sein.

---

# Mask R-CNN

Mask R-CNN ist eine Erweiterung von Faster R-CNN, die neben der Objekterkennung auch die präzise Segmentierung auf Pixelebene ermöglicht. Das Modell fügt eine zusätzliche Ausgabeschicht hinzu, die für jedes erkannte Objekt eine binäre Maske erzeugt, die seine genaue Form und Position darstellt. Dies ermöglicht nicht nur die Identifizierung von Objekten, sondern auch das Verständnis ihrer räumlichen Ausdehnung. In der Fernerkundung kann Mask R-CNN zur detaillierten Kartierung von Landbedeckungen, Vegetationsarten oder urbanen Strukturen verwendet werden.

---

# Masken (semantisch)

Semantische Masken sind Pixelkarten, bei denen jedem Pixel eines Bildes eine Klasse oder Kategorie zugewiesen wird. Im Gegensatz zur Instance Segmentation, die einzelne Objekte unterscheidet, gruppiert die semantische Segmentierung alle Pixel gleicher Klasse zusammen, ohne zwischen verschiedenen Instanzen zu unterscheiden. In der Fernerkundung werden semantische Masken beispielsweise bei Land Cover Karten verwendet, bei denen jedes Pixel Kategorien wie Wald, Wasser oder städtisches Gebiet repräsentiert. 

---

# mIoU (Mean Intersection over Union)

Der Mean Intersection over Union ist eine Metrik, die den Durchschnitt der IoU-Werte über alle Klassen hinweg berechnet. Sie wird häufig zur Bewertung der Leistung von Segmentierungsalgorithmen verwendet, insbesondere in Aufgaben der semantischen Segmentierung. Ein höherer mIoU-Wert zeigt an, dass das Modell im Durchschnitt eine bessere Übereinstimmung zwischen den vorhergesagten und den tatsächlichen Segmentierungen erreicht. In der Fernerkundung ist mIoU wichtig für die Bewertung von Landbedeckungsklassifikationen auf Pixelbasis.

---

# MNIST

MNIST ist ein bekannter Datensatz, der handgeschriebene Ziffern enthält und häufig als Benchmark für Bildklassifikationsalgorithmen verwendet wird. Er besteht aus 60.000 Trainingsbeispielen und 10.000 Testbeispielen von Ziffern von 0 bis 9\. Trotz seiner Einfachheit ist MNIST ein guter Einstiegspunkt für das Training und die Evaluierung von einfachen neuronalen Netzen und Convolutional Neural Networks.

---

# Multilayer Perceptron (MLP)

Ein Multilayer Perceptron ist ein einfacher Typ von neuronalen Netzen, der aus mindestens drei Schichten besteht: einer Eingabeschicht, einer oder mehreren Hidden Layers und einer Ausgabeschicht. MLPs sind vollständig verbunden, das heißt, jedes Neuron ist mit jedem Neuron der vorherigen und nachfolgenden Schicht verbunden. Sie können nichtlineare Funktionen modellieren und werden für Klassifikations- und Regressionsaufgaben eingesetzt. MLPs bilden die Grundlage für komplexere Netzwerkarchitekturen.

---

# Nichtlinearität

Nichtlinearität in neuronalen Netzen ermöglicht es, komplexe Beziehungen zwischen Eingaben und Ausgaben zu modellieren, die nicht durch einfache lineare Funktionen beschrieben werden können. Ohne Nichtlinearität könnten neuronale Netze nur lineare Muster lernen. Aktivierungsfunktionen wie ReLU oder Sigmoid fügen diese Nichtlinearität hinzu, sodass das Modell in der Lage ist, komplexe Muster zu erfassen. Dies macht sie entscheidend für das Lösen von Aufgaben wie Bild- und Sprachverarbeitung, bei denen lineare Modelle unzureichend wären.

---

# Non-Max Suppression

Ein Verfahren in der Objekterkennung, das dazu dient, überlappende Bounding Boxes zu reduzieren. Nachdem das Modell mehrere mögliche Positionen für ein Objekt vorhergesagt hat, entfernt Non-Max Suppression die weniger wahrscheinlichen Vorschläge, indem es nur das Fenster mit der höchsten Wahrscheinlichkeit (Konfidenz) behält. Dies führt zu präziseren Lokalisierungen und verhindert Mehrfachdetektionen desselben Objekts.

---

# Normalisierung (von Bilddaten)

Der Prozess der Anpassung der Pixelwerte in Bildern, um sie auf einen einheitlichen Maßstab zu bringen. Dies kann durch Subtraktion des Mittelwerts und Division durch die Standardabweichung oder durch Skalierung der Werte in einen bestimmten Bereich (z. B. 0 bis 1\) erfolgen. Normalisierung verbessert die Trainingsstabilität und kann die Konvergenz des Modells beschleunigen.

---

# Object Detection

Ein Computer-Vision-Aufgabengebiet, das darauf abzielt, Objekte innerhalb eines Bildes zu lokalisieren und zu klassifizieren. Im Gegensatz zur Bildklassifikation, die nur bestimmt, welche Objekte in einem Bild vorhanden sind, identifiziert die Objekterkennung die Position (oft durch Bounding Boxes) und die Klasse jedes Objekts. Techniken wie R-CNN, YOLO und SSD sind gängige Methoden für die Objekterkennung und werden in Anwendungen wie autonomem Fahren und Überwachung eingesetzt.

---

# One-Hot Encoding

Eine Technik zur Umwandlung kategorialer Variablen in numerische Form, indem jede Kategorie als binärer Vektor dargestellt wird. In diesem Vektor ist nur an der Position, die der Kategorie entspricht, eine Eins, alle anderen Positionen sind Null. One-Hot Encoding ermöglicht es, kategoriale Daten in Machine-Learning-Modellen zu verwenden, die numerische Eingaben erfordern.

---

# Optimizer

Algorithmen, die den Prozess der Gewichtsaktualisierung im Modell während des Trainings steuern. Beispiele sind Stochastic Gradient Descent (SGD), Adam, RMSProp und AdaGrad. Optimizer beeinflussen, wie schnell und effektiv ein Modell lernt. Die Wahl des richtigen Optimizers kann die Konvergenz beschleunigen und die endgültige Modellleistung verbessern.

---

# Overfitting

Ein Zustand, in dem ein Machine-Learning-Modell die Trainingsdaten zu genau gelernt hat, einschließlich des Rauschens und der Ausnahmen, was zu einer schlechten Generalisierungsfähigkeit auf neue Daten führt. Overfitting ist erkennbar, wenn die Trainingsgenauigkeit hoch ist, die Validierungsgenauigkeit jedoch niedrig. Techniken wie Regularisierung, Early Stopping und Data Augmentation können helfen, Overfitting zu vermeiden.

---

# Oversampling

Eine Methode zur Behandlung von Datenungleichgewicht, bei der zusätzliche Instanzen der Minderheitsklasse generiert werden, um das Gleichgewicht zwischen den Klassen zu verbessern. Dies kann durch einfaches Duplizieren vorhandener Instanzen oder durch Generieren synthetischer Beispiele (z. B. mit SMOTE) erfolgen. OverSampling hilft, Modelle zu trainieren, die die Minderheitsklasse besser erkennen.

---

# PCA (Prinicipal Component Analysis)

Ein statistisches Verfahren zur Dimensionsreduktion, das die Varianz in den Daten maximiert, indem es neue orthogonale Achsen (Hauptkomponenten) findet. PCA projiziert die Daten auf einen niedrigdimensionalen Raum, wobei möglichst viel der ursprünglichen Varianz erhalten bleibt. In der Fernerkundung kann PCA verwendet werden, um die Anzahl der spektralen Bänder zu reduzieren und die Rechenleistung zu verbessern.

---

# Pooling

Eine Operation in CNNs zur Reduzierung der räumlichen Größe der Merkmalsdarstellungen. Typische Methoden sind Max-Pooling, das den maximalen Wert in einem Fenster auswählt, und Average-Pooling, das den Durchschnitt berechnet. Pooling verringert die Anzahl der Parameter, reduziert die Rechenlast und hilft, das Modell gegenüber kleinen Verschiebungen und Verzerrungen robust zu machen.

---

# Pose Estimation

Pose Estimation ist eine Computer-Vision-Technik, die die Position und Orientierung von Objekten oder Personen in Bildern oder Videos bestimmt. In der menschlichen Pose Estimation geht es darum, die Gelenkpositionen des Körpers zu erkennen, um Bewegungen zu analysieren. In der Fernerkundung kann Pose Estimation für die Ausrichtung von Satellitenbildern oder die Bestimmung der Position von Objekten im 3D-Raum verwendet werden.

---

# Precision (Präzision)

Eine Metrik zur Bewertung von Klassifikationsmodellen, die den Anteil der korrekt als positiv klassifizierten Instanzen an allen als positiv klassifizierten Instanzen angibt. Hohe Präzision bedeutet, dass das Modell wenige falsch positive Vorhersagen macht. Präzision ist besonders wichtig in Anwendungen, bei denen falsch positive Ergebnisse kostspielig oder problematisch sind.

---

# Pretrained Models

Das initiale Training eines Modells auf einem großen, allgemeinen Datensatz, bevor es auf eine spezifische Aufgabe angepasst wird. Das vortrainierte Modell hat bereits allgemeine Merkmale gelernt, die in vielen Aufgaben nützlich sind. Durch anschließendes Fine-Tuning auf einem spezifischen Datensatz kann das Training beschleunigt und die Leistung verbessert werden. In der Fernerkundung kann ein Modell, das auf allgemeinen Bilddaten vortrainiert wurde, für spezifische Klassifizierungsaufgaben angepasst werden.

---

# PyTorch

PyTorch ist ein Open-Source Deep-Learning-Framework, das von Facebook entwickelt wurde. Es bietet eine dynamische Computational Graph-Architektur, die flexibler und intuitiver zu verwenden ist als statische Graphen. PyTorch ist bei Forschern und Entwicklern beliebt, da es einfache und effiziente Möglichkeiten bietet, neuronale Netze zu erstellen, zu trainieren und zu debuggen. Es unterstützt sowohl CPUs als auch GPUs und verfügt über umfangreiche Bibliotheken für Computer Vision und Natural Language Processing.

---

# Random Forest

Ein Ensemble-Lernverfahren, das aus einer Sammlung von Entscheidungsbäumen besteht. Jeder Baum wird auf einer zufälligen Teilmenge der Daten und Merkmale trainiert. Die Vorhersagen der einzelnen Bäume werden kombiniert (durch Mehrheitsvotum oder Mittelwert), um die endgültige Vorhersage zu treffen. Random Forests verbessern die Vorhersagegenauigkeit und reduzieren Overfitting im Vergleich zu einzelnen Entscheidungsbäumen.

---

# Recall (Sensitivität)

Eine Metrik, die den Anteil der tatsächlich positiven Instanzen angibt, die korrekt als positiv identifiziert wurden. Hoher Recall bedeutet, dass das Modell wenige falsch negative Vorhersagen macht. Recall ist besonders wichtig in Anwendungen, bei denen das Verpassen positiver Fälle kostspielig oder gefährlich ist, z. B. bei der Erkennung von Krankheiten.

---

# Recurrent Neural Network (RNN)

Eine Klasse von neuronalen Netzen, die speziell für die Verarbeitung von Sequenzdaten entwickelt wurden. RNNs verfügen über Schleifen, die es ermöglichen, Informationen von vorherigen Zeitschritten zu behalten. Dies macht sie geeignet für Aufgaben wie Sprachverarbeitung, Zeitreihenanalyse und Textgenerierung. Allerdings können Standard-RNNs Probleme mit langen Abhängigkeiten haben, weshalb Erweiterungen wie LSTM und GRU entwickelt wurden.

---

# Regularization

Techniken, die darauf abzielen, Overfitting zu reduzieren, indem sie die Komplexität des Modells bestrafen. Beispiele sind L1-Regularisierung (Lasso), die zur Merkmalsauswahl führen kann, und L2-Regularisierung (Ridge), die große Gewichte bestraft. Regularisierung wird durch Hinzufügen eines Strafterms zur Verlustfunktion erreicht. Sie hilft, ein Gleichgewicht zwischen Modellkomplexität und Generalisierungsfähigkeit zu finden.

---

# ReLU (Rectified Linear Unit)

Eine nichtlineare Aktivierungsfunktion, die in neuronalen Netzen weit verbreitet ist. Sie gibt den Eingabewert zurück, wenn er positiv ist, und Null, wenn er negativ ist. ReLU beschleunigt das Training durch seine Einfachheit und hilft, das Gradient Vanishing Problem zu reduzieren. Variationen wie Leaky ReLU oder Parametric ReLU versuchen, einige der Nachteile von ReLU zu beheben.

---

# Reinforcement Learning

Ein Lernparadigma, bei dem ein Agent durch Interaktion mit einer Umgebung lernt, indem er Aktionen auswählt und Belohnungen erhält. Das Ziel des Agents ist es, eine Strategie (Policy) zu entwickeln, die die kumulative Belohnung maximiert. Verstärkendes Lernen wird in Bereichen wie Robotik, Spiel-KI und autonomen Systemen eingesetzt.

---

# ResNet (Residual Network)

Eine tiefe neuronale Netzwerkarchitektur, die Residual-Verbindungen zwischen den Schichten verwendet. Diese Verbindungen erlauben es, Informationen über mehrere Schichten hinweg zu übertragen und erleichtern das Training sehr tiefer Netzwerke. ResNets haben den Vorteil, dass sie das Gradient Vanishing Problem reduzieren und in vielen Computer-Vision-Aufgaben hervorragende Leistungen erzielen.

---

# ROC Curve (Receiver Operating Characteristic)

Eine grafische Darstellung der Leistung eines binären Klassifikationssystems, indem die True Positive Rate (Empfindlichkeit) gegen die False Positive Rate aufgetragen wird. Die ROC-Kurve zeigt den Kompromiss zwischen Sensitivität und Spezifität bei verschiedenen Schwellenwerten. Ein Modell mit einer Kurve näher an der oberen linken Ecke gilt als besser. Die Fläche unter der ROC-Kurve (AUC) ist ein quantitatives Maß für die Gesamtleistung.

---

# Saliency Map

Eine visuelle Darstellung, die hervorhebt, welche Teile eines Eingabebildes am meisten zur Entscheidung eines neuronalen Netzes beitragen. Salienzkarten helfen dabei, die inneren Arbeitsweisen von Deep-Learning-Modellen zu interpretieren und zu verstehen, warum ein Modell eine bestimmte Vorhersage trifft. Dies ist besonders nützlich in Bereichen, in denen die Interpretierbarkeit entscheidend ist.

---

# Semantic Segmentation

Die Aufgabe, jedes Pixel in einem Bild einer bestimmten Klasse zuzuordnen. Im Gegensatz zur Objekterkennung, die nur Bounding Boxes liefert, ermöglicht die semantische Segmentierung eine detaillierte Klassifizierung auf Pixelbasis. In der Fernerkundung kann dies zur Erstellung präziser Landbedeckungskarten verwendet werden, indem jedes Pixel Kategorien wie Wald, Wasser oder städtisches Gebiet zugeordnet wird.

---

# Semi-Supervised Learning / Sparse Labeling

Sparse Labeling tritt auf, wenn nur ein kleiner Teil der Daten gelabelt ist, während der Großteil ungelabelt bleibt. Dies ist in der Fernerkundung häufig der Fall, da das manuelle Labeln von Satellitenbildern zeitaufwendig und kostspielig sein kann. Semi-Supervised Learning kombiniert Methoden des überwachten und unüberwachten Lernens, indem es sowohl gelabelte als auch ungelabelte Daten verwendet. In vielen Fernerkundungsanwendungen sind gelabelte Daten begrenzt oder schwer zu erhalten. Semi-Supervised Learning ermöglicht es, die verfügbaren gelabelten Daten effizienter zu nutzen und gleichzeitig Informationen aus den ungelabelten Daten zu extrahieren, was zu besseren Modellen führt.

---

# Softmax

Eine Aktivierungsfunktion, die verwendet wird, um die Ausgaben eines neuronalen Netzes in Wahrscheinlichkeiten umzuwandeln, sodass die Summe aller Ausgaben eins ist. Softmax skaliert die Rohwerte (Logits) exponentiell und normalisiert sie. Sie wird häufig in der letzten Schicht von Klassifikationsnetzwerken verwendet, um die Wahrscheinlichkeit jeder Klasse zu berechnen.

---

# SSD / MobileNet

SSD (Single Shot MultiBox Detector) ist ein Echtzeit-Objekterkennungsalgorithmus, der Objekte in Bildern in einem einzigen Durchgang erkennt, ohne die Notwendigkeit von Region Proposal Networks. MobileNet ist eine effiziente und leichte neuronale Netzwerkarchitektur, die speziell für mobile Geräte entwickelt wurde. Die Kombination von SSD mit MobileNet ergibt ein schnelles und ressourcenschonendes Modell, das ideal für Anwendungen mit begrenzter Rechenleistung ist. In der Fernerkundung kann SSD/MobileNet für die Echtzeit-Detektion von Objekten in Drohnendaten eingesetzt werden, um beispielsweise schnelle Überwachungsaufgaben durchzuführen.

---

# Supervised Learning (Überwachtes Lernen)

Ein Lernparadigma, bei dem ein Modell aus gelabelten Trainingsdaten lernt, um Vorhersagen zu treffen. Die Daten bestehen aus Eingabe-Ausgabe-Paaren, und das Ziel ist es, eine Funktion zu finden, die die Eingaben auf die korrekten Ausgaben abbildet. Beispiele sind Regression (Vorhersage kontinuierlicher Werte) und Klassifikation (Zuordnung zu Kategorien).

---

# Support Vector Machine (SVM)

Ein überwachter Lernalgorithmus, der versucht, Datenpunkte durch einen Hyperplane zu trennen, sodass der Abstand (Margin) zwischen den Klassen maximiert wird. SVMs sind effektiv in hochdimensionalen Räumen und können durch die Verwendung von Kernel-Funktionen nichtlineare Trennungen durchführen. Sie werden in Klassifikations- und Regressionsaufgaben eingesetzt.

---

# Synthetische Daten

Synthetische Daten sind künstlich generierte Daten, die genutzt werden, um Machine-Learning-Modelle zu trainieren oder zu testen. So können Sparse oder Weakly Supervised Labels erweitert werden, indem bestimmte Szenarien simuliert werden. Die Verwendung synthetischer Daten kann auch helfen, Datenschutzprobleme zu umgehen und das Training von Modellen in Bereichen zu ermöglichen, in denen echte Daten schwer zugänglich sind.

---

# Tensor

Ein mehrdimensionales Array, ähnlich wie ein Skalar (nullte Ordnung), Vektor (erste Ordnung) oder Matrix (zweite Ordnung). In Deep-Learning-Frameworks wie TensorFlow oder PyTorch werden Tensoren verwendet, um Daten und Modellparameter darzustellen. Sie ermöglichen effiziente Berechnungen auf GPUs und sind das grundlegende Datenformat in neuronalen Netzen.

---

# TensorFlow

Ein Open-Source-Framework für maschinelles Lernen und künstliche Intelligenz, entwickelt von Google Brain. TensorFlow ermöglicht die Erstellung und das Training von neuronalen Netzen durch die Verwendung von Datenflussgraphen. Es unterstützt sowohl Low-Level-Operationen für fortgeschrittene Benutzer als auch High-Level-APIs wie Keras für eine einfachere Modellierung. TensorFlow ist weit verbreitet in Forschung und Produktion aufgrund seiner Flexibilität und Skalierbarkeit.

---

# Transferability

Transferability bezieht sich auf die Fähigkeit eines Machine-Learning-Modells, das auf einem bestimmten Datensatz oder in einem bestimmten Kontext trainiert wurde, erfolgreich auf andere Datensätze oder Kontexte angewendet zu werden. In der Fernerkundung ist dies wichtig, da Modelle oft auf Daten aus einer Region trainiert und in einer anderen angewendet werden. Hohe Transferability spart Zeit und Ressourcen und erhöht die Praktikabilität von Modellen.

---

# Transformer Architecture

Eine neuronale Netzwerkarchitektur, die auf dem Attention Mechanism basiert und ursprünglich für Aufgaben der natürlichen Sprachverarbeitung entwickelt wurde. Im Gegensatz zu rekurrenten Netzen verarbeitet der Transformer Sequenzen parallel, was zu erheblichen Geschwindigkeitsvorteilen führt. Transformermodelle wie BERT und GPT haben in vielen Bereichen, einschließlich maschineller Übersetzung und Textgenerierung, führende Ergebnisse erzielt.

---

# Transfer Learning

Die Methode, Wissen, das aus einer Aufgabe gelernt wurde, auf eine verwandte, aber unterschiedliche Aufgabe zu übertragen. Durch die Verwendung eines vortrainierten Modells als Ausgangspunkt kann die Trainingszeit reduziert und die Leistung verbessert werden. In der Fernerkundung kann ein Modell, das auf allgemeinen Bildern trainiert wurde, für spezifische Anwendungen wie die Klassifizierung von Satellitenbildern angepasst werden.

---

# Underfitting

Ein Zustand, in dem ein Modell nicht komplex genug ist, um die zugrunde liegenden Muster in den Daten zu erfassen. Sowohl die Trainings- als auch die Validierungsgenauigkeit sind niedrig. Underfitting kann durch die Verwendung eines komplexeren Modells, längeres Training oder das Hinzufügen relevanter Merkmale behoben werden.

---

# Undersampling

Eine Technik zur Behandlung von Datenungleichgewicht, bei der Instanzen der Mehrheitklasse entfernt werden, um das Gleichgewicht zwischen den Klassen herzustellen. Dies reduziert die Anzahl der verfügbaren Daten, kann aber helfen, ein Modell zu trainieren, das die Minderheitsklasse besser erkennt. Vorsicht ist geboten, um wichtige Informationen nicht zu verlieren.

---

# Unsupervised Learning (Unüberwachtes Lernen)

Ein Lernparadigma, bei dem Modelle Muster oder Strukturen in unmarkierten Daten finden, ohne dass es Zielvariablen gibt. Methoden wie Clustering (z. B. K-Means) oder Dimensionsreduktion (z. B. PCA) fallen unter unüberwachtes Lernen. Es wird verwendet, um verborgene Muster zu entdecken oder Daten zu segmentieren.

---

# U-Net

Eine CNN-Architektur, die speziell für die Bildsegmentierung entwickelt wurde. Sie besteht aus einem Enkodierungspfad, der Merkmale extrahiert und die räumliche Dimension reduziert, und einem Dekodierungspfad, der die räumliche Auflösung wiederherstellt. Skip-Verbindungen zwischen entsprechenden Schichten ermöglichen die Kombination von niedrig- und hochauflösenden Merkmalen. U-Net ist besonders effektiv in medizinischer Bildgebung und Fernerkundungsanwendungen.

---

# Validation Dataset (Validierungsdatensatz)

Ein separater Datensatz, der während des Trainings verwendet wird, um die Modellleistung zu überwachen und Hyperparameter zu optimieren. Im Gegensatz zum Testdatensatz, der erst nach Abschluss des Trainings verwendet wird, hilft der Validierungsdatensatz dabei, Entscheidungen während des Trainings zu treffen, wie z. B. Early Stopping oder die Auswahl des besten Modells.

---

# Variable Importance

Ein Maß dafür, wie viel Einfluss ein Merkmal oder eine Variable auf die Vorhersage eines Modells hat. In Entscheidungsbäumen und Random Forests kann die Variable Importance anhand der Verringerung des Gini Index oder der Entropie berechnet werden, wenn die Variable zur Aufteilung verwendet wird. Das Verständnis der Variablenwichtigkeit hilft, Modelle zu interpretieren und irrelevante oder redundante Merkmale zu identifizieren.

---

# Weakly Supervised Labels

Weak Supervision bezieht sich auf Lernmethoden, bei denen das Modell mit unvollständigen, ungenauen oder unstrukturierten Labels trainiert wird. Dies ist nützlich, wenn das Sammeln präziser Labels schwierig oder teuer ist. In der Fernerkundung kann Weak Supervision genutzt werden, um Modelle mit Daten zu trainieren, die aus Crowdsourcing oder automatisierten Prozessen stammen.

---

# Weight Decay

Eine Regularisierungstechnik, bei der ein Strafterm zur Verlustfunktion hinzugefügt wird, der proportional zur Größe der Gewichte ist. Dies führt dazu, dass die Gewichte während des Trainings tendenziell kleiner werden, was Overfitting reduziert. Weight Decay ist eine Form der L2-Regularisierung und wirkt der Komplexität des Modells entgegen.

---

# Weight Initialization

Die Methode, mit der die Anfangswerte der Gewichte in einem neuronalen Netz festgelegt werden. Eine gute Gewichtsinitialisierung kann die Konvergenz des Trainings beschleunigen und Probleme wie das Gradient Vanishing oder Exploding reduzieren. Häufig verwendete Methoden sind die zufällige Initialisierung nach Xavier oder He.

---

# YOLO

YOLO (You Only Look Once) ist ein hochperformanter Objekterkennungsalgorithmus, der das gesamte Bild in einem einzigen neuronalen Netz verarbeitet. Anstatt Regionen vorzuschlagen und sie einzeln zu klassifizieren, teilt YOLO das Bild in ein Raster und führt Vorhersagen für jedes Rasterzelle durch. Dies ermöglicht eine sehr schnelle Objekterkennung mit akzeptabler Genauigkeit. YOLO ist besonders nützlich in Anwendungen, die Echtzeit-Analysen erfordern, wie z. B. Verkehrsüberwachung oder autonome Navigation. In der Fernerkundung kann YOLO verwendet werden, um effizient große Bilddatenmengen auf Objekte wie Schiffe, Fahrzeuge oder Gebäude zu analysieren.

---

# Zero-Shot Learning

Zero-Shot Learning ist eine Methode, bei der ein Modell in der Lage ist, Klassen zu erkennen, die es während des Trainings nicht gesehen hat. Dies wird durch die Nutzung von semantischen Informationen oder Attributen erreicht, die die Beziehung zwischen bekannten und unbekannten Klassen herstellen. In der Fernerkundung kann Zero-Shot Learning verwendet werden, um neue Land Cover Klassen zu identifizieren, ohne dass explizite Trainingsdaten für diese Klassen vorhanden sind.

---

 

