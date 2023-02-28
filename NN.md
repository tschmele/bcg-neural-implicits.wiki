# NN:
# Our Neurales Netzwerk:
Für die Konfiguration werden uns zwei Hauptmodus, **Train** und **Test** angeboten (_codiert_).
Zunächst muss die jeweilige _Modus_Funktion_ (train oder test) ausgewählt werden. Dann werden verschiedene _Loss_Funktionen_ identifiziert und die geeignete oder passende codiert. Hier gab es bei uns viele Fehler, bis das Problem (_Error_) behoben war.
Dann sollte die Größe des Datensatzes bestimmt und mit dem Ordner **datenset_generation** verknüpft werden.

### Training Modus:
Pfad zum initial model, mit dem das Training fortgesetzt werden soll. Keine für Training von Epochen auf, batch size und Anzahl der zu trainierenden Epochen, die durchgelaufen werden sollten, learning rate und report loss jede n batches wird hier eingegeben.

### Training step for one batch:
Führt einen training step for a batch of training data, wenn ein Modell, ein Optimierer und eine loss gegeben sind. Gibt den loss des batches zurück.

### Validation step for one batch:
Führt einen Validierungsschritt für einen batch von Validierungsdaten durch, wobei ein Modell und eine Verlustfunktion gegeben sind.
Gibt den Verlust des Stapels und die Netzwerkausgabe zur Berechnung der Genauigkeit zurück.

### Main Function:
Nach dem _Model _Darstellung und _loss _Klassifizierung, laden wir die training data und test data aus **dataset_generation** hier in **Main_NN** rein.
Hier laden wir eine loop durch die Epochen und aktivieren den Trainings- und Evaluationsmodus und durchlaufen in jedem Modus eine loop durch die Batches.

# Dataset:
Nach Prüfung und Abwägung verschiedener Aspekte wurde die Entscheidung getroffen, einen selbst erstellten Datensatz zu codieren.
Der Code für die Verarbeitung von Datenproben kann unübersichtlich und schwer zu pflegen sein. Idealerweise wollen wir, dass unser Code für die Datensätze von unserem Code für das Modelltraining entkoppelt ist, damit er besser lesbar und modular ist. PyTorch bietet zwei Datensatzarten an: torch.utils.data.DataLoader und torch.utils.data.Dataset, mit denen sowohl vorgeladene Datensätze als auch eigenen Daten verwenden zu können. 
Die PyTorch-Domänenbibliotheken bieten eine Reihe von vorgeladenen Datensätzen (z. B. Fashion**MNIST**), die die Unterklasse torch.utils.data.Dataset bilden und spezifische Funktionen für die jeweiligen Daten implementieren, Die zum Prototyping und Benchmarking des Modells verwendet werden konnte.
Eine benutzerdefinierte Dataset-Klasse muss drei Funktionen implementieren: ___init__, __len__, und __getitem___. 

### __init__:
Die Funktion **__init__** wird einmal bei der Instanziierung des Dataset-Objekts ausgeführt. Sie initialisiert das Verzeichnis mit den Bildern, die Anmerkungsdatei und die beiden Transformationen.

### __len__:
Die Funktion **__len__** gibt die Anzahl der Stichproben in unserem Datensatz zurück.

### __getitem__:
Die Funktion **__getitem__** lädt eine Probe aus dem Datensatz mit dem angegebenen Index **idx** und gibt sie zurück. Anhand des Index identifiziert sie den Speicherort des Bildes auf der Festplatte, konvertiert es mit _read_image_ in einen Tensor, holt die entsprechende Bezeichnung aus den csv-Daten in _self.img_labels_, ruft die Transformationsfunktionen für sie auf (falls zutreffend) und gibt das Tensor-Bild und die entsprechende Bezeichnung in einem Tupel zurück.
Aber in unser Arbeit wurde sehr simpler implementiert wurde, da wir keine Image oder Mesh aus dem Zeitlichen und Ressourclichen gründe testen wollten.


# Models:
Es wurde erst ein einfaches Modell durch Unterklassifizierung von th.nn.Module definiert und dann konstruktoriert. 
In Unserem Fall wie vorher abgeklärt wurde keine _flatten_Funktion_ ( _self.flatten = th.nn.Flatten()_ ), weil unsere Daten keine Bild oder Mesh beinhaltet, sondern nur Punkten.
Deswegen laut Paper acht **Hidden Layer** und ein Output. Input wäre 3 (X, Y, Z) Daten mal 32 Knoten bis achte Layer (jede Layer _Linear_ und _ReLU_) und die Output Layer (die neunte) _Linear_ mit _Tanh_ Funktion und ein Output.
Durch die Forward Funktion definiert die Berechnung in Vorwärtsrichtung. Sie wird von pytorch aufgerufen und wenn das Modell ausgewertet wird. Die Eingabe wird einfach durch die im Konstruktor definierten Layers geleitet.
Es wird durch alle Layers durlaufen gelassen und danach am Ende wird die Output return.
