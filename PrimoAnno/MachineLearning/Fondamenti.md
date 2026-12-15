# Pattern
> [!note] Data Point ^sc5yqp
> Un **campione** nel dominio di interesse è definito **data point**.
> 
> > [!warning]
> > Si utilizza **pattern** come sinonimo di data point.

Diversi tipi di pattern:
> [!note] Numerici ^ed2rux
> Sono valori associati a caratteristiche misurabili o conteggi, Tipicamente continui in ogni caso soggetti a ordinamento.
>> [!tip] Rappresentabili come vettori numerici nello spazio multidimensionale.

> [!note] Categorici ^lobv65
> sono valori associati a caratteristiche qualitative e alla presenza/assenza di una caratteristica, talvolta ordinati.
>>[!tip] Gestiti da sistemi a regole e alberi di classificazione
>
>Attraverso tecniche di **encoding** o **embedding** è possibile mapparli su numeri, e utilizzare modelli che operano su dati numerici.
>>[!warning] Attenzione a ordinal encoding arbitrari che non preservano semantica

> [!note] Sequenze ^o8t4f6
>  Sono pattern sequenziali con relazioni spaziali o temporali, spesso di lunghezza variabile. La posizione nella sequenza e le relazioni con i predecessori e successori sono molto importanti.
>> [!tip] Allineamento spaziale/temporale e "memoria" per tener conto del passato

> [!note] Altri Dati Strutturati
> Output organizzati in strutture complesse quali alberi e grafi, ad esempio nella traduzione di una frase in linguaggio naturale, l'output desiderato è l'insieme dei *parse tree* plausibili.

> [!note] Dati Tabulari
> I dati sono organizzati in una tabella, come nei database, nelle cui colonne troviamo gli attributi (**features**) e nelle righe i record ([[#^sc5yqp|Data Point]]).
> > [!warning] I dati possono essere incompleti e fortemente sbilanciati
> > Non è semplice definire una metrica di similarità tra record.

> [!note]  Encoding
> Dato un campo materiale con i seguenti $5$ valori possibili: {Acciaio, Cemento, Ghisa, Polietilene, PVC}, è possibile codificarlo in due modi:
> > [!definition] One-Hot Encoding
> >  Si rimuove il campo e al suo posto si aggiungono tanti campi quanti sono i valori distinti.
> >  Ciascun campo è associato a un materiale diverso e può assumere solo valore 0 o 1.
> >  > [!warning] Svantaggioso con un numero elevato di pattern
> 
> > [!definition] Ordinal Encoding ^13mzhw
> > Si trasforma il campo originale in campo numerico associando ai materiali dei valori ordinali.
> > [!warning] Alcuni modelli interpretano numeri vicini come fattore di somiglianza 
> 
> > [!tip] I multi-classificatori basati su alberi tollerano bene [[#^13mzhw|Ordinal Encoding]] o altri embedding più complessi

# Classificazione
> [!definition] Classificazione ^imtf0x
> Operazione di assegnazione di una [[#^6hd444|Classe]] a un [[#Pattern]], si usa spesso anche il termine riconoscimento.
> Si apprende una **funzione** capace di eseguire il **mapping dallo spazio dei pattern allo spazio delle classi**.
> 
> Vedi [[Classificazione]]

> [!definition] Classificazione Binaria ^82zwtf
> Un problema di **classificazione binaria** assegna ad ogni [[Fondamenti#Pattern]] soltanto una di due [[#^6hd444|Classi]].

> [!definition] Classe ^6hd444
> Una **classe** è un insieme di pattern aventi proprietà comuni.
> > [!note] Il concetto di classe è **semantico**.

> [!definition] Regressione ^9xduv1
> Operazione di **assegnazione** di un valore continuo a un [[#Pattern]], utile per la predizione di valori continui.
> > [!tip] Risolvere un problema di regressione corrisponde ad **apprendere una funzione** approssimante delle coppie input/output date.

> [!example] Problemi di Regressione
> - Stima dei prezzi di vendita, del rischio, ...
> - Predizione di energia prodotta
> - Object Detection

> [!definition] Clustering ^m0d08z
> Individuazione di gruppi, chiamati **cluster**, di [[#Pattern]] con caratteristiche simili.
> Le **classi** del problema non sono note e i [[#Pattern]] non sono etichettati: la natura non supervisionata del problema lo rende più complesso della [[#^imtf0x|Classificazione]].
> > [!tip] Spesso il numero dei *cluster* è noto a priori

> [!example] 
> - Definizione di gruppi utenti
> - Raggruppamento di individui in base alle caratteristiche
> - Partizionamento dei geni in gruppi

> [!definition] Riduzione di Dimensionalità ^0pg8ov
> Riduzione del numero di **dimensioni** dei [[#Pattern]] di input.
> Consiste nell'apprendimento di un **mapping** da $R^d$ a $R^k$, con $k < d$.
> > [!warning] L'operazione comporta una perdita di informazioni
> > L'obiettivo principale è quello di mantenere **informazioni importanti**, dipendenti dalla specifica applicazione
> 
> > [!tip] 
> > Molto utile per rendere trattabili problemi con dimensionalità molto elevata, per scartare informazioni ridondanti e/o instabili

# Representation Learning
Il successo di molte applicazioni di machine learning dipende dall'efficacia di rappresentazione dei [[#Pattern]] in termini di **features**.
> [!note] 
> La definizione di features ad-hoc per le diverse applicazioni prende il nome di **feature engineering**

Le tecniche di **deep learning**, come le *Convolutional Neural Networks*, apprendono le feature direttamente dai raw data: utilizzano come input i *raw data*, estraendo automaticamente le feature necessarie per risolvere il problema.
# Modelli Discriminativi e Generativi
> [!definition] Modelli Discriminativi
> Hanno l'obiettivo di assegnare un nuovo [[#^sc5yqp|Data Point]] a una classe.
> > [!warning] Apprendere il **decision boundary** che separa le classi

> [!definition] Modelli Generativi ^slqltv
> Apprendono, esplicitamente o implicitamente, la **distribuzione probabilistica** degli esempi usati per il loro addestramento.
> Dopo l'addestramento possono:
> - generare nuovi dati sintetici
> - modificare o trasformare l'input
> - classificare l'input comparando le probabilità che sia generato dalle diverse classi

> [!note] Generative AI
> Fa largo uso di [[#^slqltv|Modelli Generativi]] basati su reti neurali profonde.
> Il termine *generative* può essere ambiguo in quanto le tecniche di **GenAI** possono anche risolvere problemi che non richiedono la produzione creativa di contenuti.
> > [!tip] Generativo si riferisce ai sottostanti modelli generativi usati

# Apprendimento
> [!definition] Addestramento Supervisionato ^p7uys8
> Sono note le classi dei [[#Pattern]] utilizzati per l'addestramento, avente il **training set** etichettato.
> > [!note] Tipico nella [[#^imtf0x|Classificazione]], [[#^9xduv1|Regressione]] e alcune tecni[[#^0pg8ov|Riduzione di Dimensionalità]]

> [!definition] Addestramento Non Supervisionato ^xri2zl
> Non sono note le classi dei [[#Pattern]] utilizzati per l'addestramento, avente il **training set** parzialmente etichettato.
> > [!note] Situazione tipica nel [[#^m0d08z|Clustering]], e nella maggior parte di [[#^0pg8ov|Riduzione di Dimensionalità]]
> > [!example] Anomaly Detection
> > È spesso considerata un'applicazione **unsupervised**: si hanno molti esempi di funzionamento normale, ma pochi casi di errore

> [!definition] Addestramento Semi-Supervisionato
> Il **training set** è parzialmente etichettato, e la distribuzione dei [[#Pattern]] **non etichettati** può aiutare a ottimizzare la regola di [[#^imtf0x|Classificazione]]

> [!definition] Addestramento Batch ^fcmqbv
> L'addestramento è effettuato una sola volta su un **training set** dato. Terminato il training, il sistema passa in *working mode* e non è in grado di apprendere ulteriormente

> [!definition] Addestramento Incrementale
> A seguito dell'addestramento iniziale, sono possibili ulteriori sessioni di addestramento.
> - **scenari**: sequenze di [[#^fcmqbv|Batch]], **Unsupervised Tuning**
> - **rischio**: **Catastrofic Forgetting** dove il sistema dimentica quello che ha appreso in precedenza

> [!definition] Addestramento Naturale
> Addestramento continuo, attivo in working mode con coesistenza di [[#^p7uys8|Approccio Supervisionato]][[#^xri2zl|Non]]

## Metodi
> [!definition] Bagging ^xyutfg
> Si applica lo stesso algoritmo di [[#^imtf0x|Classificazione]] su **porzioni diverse** del [[#^kbet23|Training Set]]

> [!definition] Boosting ^8aqvl1
> Si addestra il modello sugli **errori** commessi dai "predecessori"

# Reinforcement Learning
L'obiettivo è quello di apprendere un comportamento ottimale a partire dalle esperienze passate.

Un agente esegue azioni che modificano l'ambiente, quando ottiene risultati positivi riceve una ricompensa, chiamata **reward**, che può essere ritardata rispetto all'azione, o alla sequenza di azioni, che l'hanno determinata.
> [!note] L'obiettivo è quello di apprendere l'azione ottimale in ciascuno stato, in modo da massimizzare la somma dei *reward* ottenuti

> [!warning] Nella pratica è molto difficile ottenere esempi che siano allo stesso tempo corretti e rappresentativi di tutte le situazioni
> Il classico [[#^p7uys8|Approccio Supervisionato]] non è facilmente applicabile

# Parametri e Funzione Obiettivo
Il comportamento di un modello $M$ di machine learning è regolato da un set di parametri $\theta$.
L'apprendimento consiste nel determinare il valore ottimo $\theta^*$ dei parametri.

> [!definition] Funzione Obiettivo  ^haqy47
>Dato un training set, $Train$, e l'insieme di parametri, la **funzione obiettivo** $f(Train,\, M(\theta))$ può indicare:
>- l'**ottimalità della soluzione** da massimizzare:
>  $$
>  \theta^* = \argmax_\theta f\,(Train,\,M(\theta))
> $$
> - l'**errore o perdita** (*loss-function*) da minimizzare: ^uoo6ks
>  $$
>   \theta^* = \argmin_\theta f\pt{Train,\,M(\theta))}
> $$
>$f\pt{Train,\,M(\theta))}$ può essre ottimizzata:
> - **esplicitamente** con metodi che operano a partire dalla sua definizione matematica
> - **implicitamente** con *metodi euristici* che modificano i parametri in modo coerente con $f$

> [!definition] Iperparametri ^ilmvgm
> Gli **iperparametri** $H$ definiscono i dettagli architetturali del modello e della corrispondente procedura di *training*.
> $$
> M\pt{H,\,\theta}
> $$
> >[!note] Definiti prima della fase di apprendimento
> >- numero di neuroni di una rete neurale
> >- numero di vicini $k$ in un classificatore $k-NN$
> >- grado di un polinomio utilizzato per una [[#^9xduv1|Regressione]]
> >- tipo di [[#^uoo6ks|Loss Function]]

## Set di Dati
> [!definition] Training Set ^kbet23
> Il **training set** è l'insieme di [[#Pattern]] su cui addestrare il modello, ovvero trovare il valore ottimo per i parametri $\theta$

> [!definition] Validation Set ^9i1szx
> Il **validation set** è l'insieme di [[#Pattern]] su cui tarare gli [[#^ilmvgm|Iperparametri]] $H$

> [!definition] Test Set ^6f6m26
> Il **test set** è l'insieme di [[#Pattern]] su cui valutare le prestazioni finali

La suddivisione dei [[#Pattern]] in [[#^kbet23|Train]], [[#^9i1szx|Validation]] e [[#^6f6m26|Test]] è spesso predefinita, per rendere confrontabili i risultati.
Si può optare per:
- Set disgiunti
- K-Fold Cross Validation
### Set Disgiunti
Se i dati sono sufficientemente numerosi per la complessità del problema e del modello scelto, si possono usare i **set disgiunti**.
> [!tip] Aumentare la partizione di [[#^kbet23|Train]] consente di addestrare meglio il modello

D'altro canto [[#^9i1szx|Validation]] e [[#^6f6m26|Test]] troppo piccoli non permettono di misurare le prestazioni e la *generalizzazione*.
> [!note] La dimensione del [[#^9i1szx|Validation]]/[[#^6f6m26|Test]] dipende anche dall'entità dell'errore atteso

Lo split può essere casuale oppure mirato. Nel caso di *serie temporali*, dove il sistema è addestrato su un periodo storico per produrre previsioni per un periodo successivo, uno split random non è corretto in quanto il [[#^kbet23|Training Set]] include [[#^sc5yqp|Data Point]] temporalmente vicini a quelli di [[#^6f6m26|Test]].
### K-Fold Cross Validation
Una scelta più robusta degli [[#^ilmvgm|Iperparametri]] si ottiene con la procedura di **K-Fold Cross Validation**.

Nell'ipotesi di $N$ [[#Pattern]] totali e $k = 5$:
- una parte vengono utilizzati per il [[#^6f6m26|Test]]
- i rimanenti vengono suddivisi in $k$ gruppi, chiamati **fold**
![[Pasted image 20261209181821.png]]

Per ogni combinazione di [[#^ilmvgm|Iperparametri]] $H$ che si vuole valutare:
- si esegue $k$ volte il training scegliendo uno dei **fold** come [[#^9i1szx|Valid]] e i rimanenti come [[#^9i1szx|Valid]]
- si calcola l'accuratezza $avg\_acc$, come **media/mediana** delle $k$ accuratezze sui rispettivi [[#^9i1szx|Valid]]
> [!note] Si sceglie la combinazione di iperparametri con migliore $avg\_acc$

Scelti gli [[#^ilmvgm|Iperparametri]] ottimali si riaddestra il modello su tutto il [[#^kbet23|Training Set]] e si verificano le prestazioni sul [[#^6f6m26|Test Set]].
> [!warning] Leave One Out
> Caso estremo di [[#K-Fold Cross Validation]] dove i **fold** hanno dimensione $1$. Visto il costo computazionale, si utilizza quando i [[#Pattern]] sono pochi

> [!warning] Vedi [[Classificazione#^7cy9mk|Normalizzazione]]

### Cherry Picking
Scelta degli [[#^ilmvgm|Iperparametri]], architettura, modello, in base al [[#^6f6m26|Test Set]].
In questo modo si ha **overfitting** del [[#^6f6m26|Test Set]], specialmente quando le dimensioni del [[#^6f6m26|Test Set]] sono limitate.

### Scelta Automatica degli Iperparametri
La ricerca di valori ottimali per gli [[#^ilmvgm|Iperparametri]] può essere lunga e noiosa.
#### Grid Search
Per ogni [[#^ilmvgm|Iperparametro]] si definisce un insieme di valori da provare. Il sistema è valutato  su tutte le combinazioni di valori di tutti gli [[#^ilmvgm|Iperparametri]].
> [!warning] Può essere molto costoso: raffinamento incrementale dei valori

#### Random Search
Sorteggia casualmente valori di [[#^ilmvgm|Iperparametri]] dai range/distribuzioni specificate, eseguendo un numero prefissato di iterazioni.
#### Auto ML
I sistemi **Auto-ML** effettuano la scelta automatica del modello migliore, per la risoluzione di un problema. Oltre al modello possono essere scelte automaticamente tecniche di data/feature processing.
> [!note] Solitamente eseguito su risorse remote, ma esistono versioni per computazione locale

## Metriche per le Prestazioni
Una possibile metrica si ottiene utilizzando direttamente la [[#^haqy47|Funzione Obiettivo]], si preferisce una misura legata direttamente alla semantica del problema.

In un problema di [[#Classificazione]] l'accuratezza di classificazione è la percentuale di [[#Pattern]] correttamente classificati.
> [!note] L'errore di classificazione è il *complemento*

$$
\text{Accuratezza} = \frac{\text{pattern correttamente classificati}}{\text{pattern classificati}}
$$
In un problema di [[#^9xduv1|Regressione]] si valuta in genere il **Root Mean Squared Error**, ovvero la radice della media dei quadrati degli scostamenti tra valore vero e valore predetto.
$$
RMSE = \sqrt{\frac{1}{N}\sum_{i=1\,\dots\,N}\pt{pred_i - true_i}^2}
$$
### Matrice di Confusione
La **matrice di confusione** è molto utile nei problemi di [[#Classificazione]] per capire come sono distribuiti gli errori.
Una cella della matrice $(r,\,c)$ riporta il numero di casi in cui il sistema ha predetto di classe $c$ un [[#Pattern]] di classe vera $r$.
> [!tip] Idealmente la matrice dovrebbe essere diagonale: valori elevati fuori dalla diagonale indicano casi di errore

### Metriche per Classificazione Binaria
Dato un [[#Classificazione|Classificatore]] [[#^82zwtf|Binario]] e $T = P + N$ [[#Pattern]] da [[#^imtf0x|Classificare]] ($P$ positivi e $N$ negativi), il risultato può essere:
- > [!definition] True Positive (TP) ^b3iknd
  >Un [[#Pattern]] **positivo** è stato *correttamente* assegnato ai **positivi**
  
- > [!definition] True Negative (TN)
  >Un [[#Pattern]] **negativo** è stato *correttamente* assegnato ai **negativi**
  
- > [!definition] False Positive (FP) ^khr6lu
  >Un [[#Pattern]] **negativo** è stato *erroneamente* assegnato ai **positivi**, detto anche errore di **Tipo 1** o **False**
  
- > [!definition] False Negative (FN) ^4fl4ja
  >Un [[#Pattern]] **positivo** è stato *erroneamente* assegnato ai **negativi**, detto anche errore di **Tipo 2** o **Miss**
  

> [!note] Passando da errori a *Frequenze/Probabilità*, che corrisponde a *normalizzare per righe la [[#Matrice di Confusione]]*
> > [!definition] TPR
> > $$
> > \text{True Positive Rate} = \frac{TP}{P}
> > $$
> 
> > [!definition] TNR
> > $$
> > \text{True Negative Rate} = \frac{TN}{N}
> > $$
> 
> > [!definition] FPR ^c65u5g
> > $$
> > \text{False Positive Rate} = \frac{FP}{N}
> > $$
> 
> > [!definition] FNR ^o9ro4i
> > $$
> > \text{False Negative Rate} = \frac{FN}{P}
> > $$
> 
> 
>> [!tip] Con questa notazione
>> L'accuratezza di [[Classificazione]] può essere scritta come:
>> $$
>> \text{Accuracy} = \frac{TP + TN}{T = P+N}
>> $$

### DET e ROC
In un problema di [[Classificazione]] [[#^82zwtf|Binaria]] i pattern possono essere predetti come positivi, o negativo, confrontando l'output della classe positiva con una soglia $t$.
> [!warning] Soglie restrittive elevate riducono i [[#^khr6lu|False Positive]] a discapito dei [[#^4fl4ja|False Negative]]
> Viceversa soglie tolleranti (basse) riducono i [[#^4fl4ja|False Negative]] a discapito dei [[#^khr6lu|False Positive]]

![[Pasted image 20261210121219.png]]


> [!definition] DET (Detection Error Tradeoff) ^zgb92v
> Queste due curve possono essere condensate in una curva **DET (Detection Error Tradeoff)** che nasconde la soglia
> ![[Pasted image 20261210121443.png|400]]


> [!definition] ROC (Receiver Operating Characteristic)
> In ordinata riporta [[#^b3iknd|True Positive]] invece di [[#^4fl4ja|False Negative]]
> ![[Pasted image 20261210121602.png|400]]
> > [!tip] Ribaltata verticalmente rispetto a [[#^zgb92v|DET]]

#### Area Under Curve
> [!note] Il sistema migliore è quello la cui curva è *più alta*

Per calcolare correttamente la curva più alta si calcola l'area sotto ad ogni curva, chiamata **Area Under Curve (AUC)**. Rappresentata da uno scalare $[0,\,1]$ che caratterizza la prestazione media.
> [!note] Si utilizza il metodo dei trapezi


### Precision
La **Precision** indica quanto è accurato il sistema e si calcola:
$$
\text{Precision} = \frac{TP}{TP+FP}
$$
> [!example] Che percentuale di documenti selezionati è pertinente?
### Recall
La **Recall** indica quanto il sistema sia selettivo, calcolata come:
$$
\text{Recall} = \frac{TP}{TP + FN} = \frac{TP}{P} = TPR
$$
> [!tip] Già disponibile nella [[#Matrice di Confusione]]

> [!example] Di tutti i documenti pertinenti quanti ne sono stati selezionati?

### Indicatori Compatti
Gli **indicatori compatti**, a singolo valore, sono utili per comparare l'accuratezza di diversi modelli.
#### F1-Score
Comprende valori continui in $[0,\,1]$ e viene calcolato come **media armonica** di [[#Precision]] e [[#Recall]]:
$$
\text{F1-Score} = 2\times \frac{\text{Precision }\times\text{ Recall}}{\text{Precision }+\text{ Recall}}
$$
> [!note] La media armonica
> Corrisponde alla **media aritmetica** se la [[#Precision]] è uguale alla [[#Recall]], ed allo stesso tempo penalizza maggiormente quando i valori sono diversi

#### Average Precision (AP)
È una sorta di [[#Area Under Curve|AUC]] sul grafico [[#Recall]]/[[#Precision]]:
$$
AP = \sum_n\pt{R_n-R_{n-1}}P_n
$$
dove $P_n$ e $R_n$ sono i valori di [[#Precision]] e [[#Recall]] alla soglia $n$.
> [!note] Si utilizza il metodo dei rettangoli, a differenza di [[#Area Under Curve]]

# Object Detection
> [!definition] Detection
> Per ogni oggetto presente in un'immagine o frame di un video, la **detection** determina la probabilità di appartenenza alla [[#^6hd444|Classe]] più probabile e la corrispondente *bounding box*

Diversi sono i tipi di errore tra cui: oggetto non trovato, classe errata, bounding box sbagliata o imprecisa.
> [!definition] Average Precision (AP) ^zzku4g
> Calcolata per oggetti di una singola classe su tutto il database

> [!definition] Mean Average Precision (mAP)
> Media di [[#^zzku4g|AP]] su tutte le classi

Per calcolare [[#^b3iknd|TP]] e [[#^khr6lu|FP]] si considera una prediction corretta quando la classe è giusta e la Intersection over Union delle due bounding box è maggiore di un valore scalare dato.
## Problemi Closed e Open Set
Si assume che il pattern da classificare appartenga a una delle classi note (**closed set**). 
In molti casi reali invece i pattern da classificare possono appartenere a una delle classi note o a nessuna di queste (**open set**).
> [!note] Due soluzioni
> - si aggiunge alle classi un'ulteriore **classe fittizia** (il resto del mondo) e si aggiungono al [[#^kbet23|Training Set]] i cosiddetti *esempi negativi*
> - si consente al sistema di non assegnare il [[#Pattern]]. A tal fine si definisce una **soglia** e si assegna il [[#Pattern]] alla classe più probabile solo quando la probabilità è superiore alla soglia

## Anomaly Detection
L'obiettivo è quello di capire se si sta verificando una **situazione anomala** prima che sia troppo tardi

Si può approcciare il problema **apprendendo** in modo [[#^xri2zl|Non Supervisionato]] la singola classe del funzionamento normale.
Dopo l'addestramento il modello analizza lo stato del sistema e produce un allarme, chiamata **anomalia**, quando questo si *discosta* dal funzionamento normale.
### Sistemi Biometrici
I sistemi biometrici eseguono la **verifica dell'identità** $1$ a $1$ o **identificazione** $1$ a $N$ di un soggetto sulla base di una caratteristica fisica o comportamentale.

> [!note] Verifica dell'identità
> Viene assimilato ad un problema di [[Classificazione]] [[#^82zwtf|Binario]]:
> - [[#^khr6lu|False Positive]] e [[#^4fl4ja|False negative]] prendono il nome di **False Acceptance** e **False Rejection**
> - [[#^c65u5g|FPR]] e [[#^o9ro4i|FNR]] prendono il nome di **False Acceptance Rate** e **False Rejection Rate**

> [!note] Identificazione
> È un problema [[#Problemi Closed e Open Set|Open Set]] multiclasse, dove gli errori sono: **False Positive Identification Rate** e **False Negative Identification Rate** 
# Convergenza
> [!note] Il primo obiettivo durante l'addestramento è la **convergenza** sul [[#^kbet23|Training Set]]

Si ha convergenza quando:
- la **loss**, output della **loss function**, ha andamento **decrescente**
- l'**accuratezza** ha andamento **crescente**
>[!warning]
>- se la loss non decresce, il sistema non converge:
>	- il metodo di ottimizzazione non è efficace
>	- gli [[#^ilmvgm|Iperparametri]] sono fuori range
>	- il **learning rate** è inadeguato
>	- ci sono errori di implementazione
>- se la decresce ma l'accuratezza non cresce, probabilmente è stata scelta una loss function errata
>- se l'accuratezza non si avvicina al 100% sul [[#^kbet23|Training Set]], i **gradi di libertà** classificatore non sono sufficienti per gestire la complessità del problema

## Generalizzazione
Per **generalizzazione** si intende la capacità di trasferire l'elevata accuratezza raggiunta su [[#^kbet23|Training Set]] al [[#^9i1szx|Validation Set]].
> [!warning] 
> Se i gradi di libertà del classificatore sono eccessivi, si raggiunge un'elevata accuratezza sul [[#^kbet23|Training Set]], ma non sul [[#^9i1szx|Validation Set]]

### Overfitting
Nel caso in cui si raggiunge un'elevata accuratezza sul [[#^kbet23|Training Set]], ma non sul [[#^9i1szx|Validation Set]], si parla di **overfitting di Train**.
> [!warning] Si verifica molto facilmente quando [[#^kbet23|Train]] è di piccole dimensioni

> [!tip] Early Stopping
> Nei processi di addestramento iterativo, dopo un certo numero di iterazioni l'accuratezza su [[#^9i1szx|Valid]] non aumenta più, e può iniziare a decrescere, a causa dell'**overfitting**.
> In questi casi si può **arrestare l'addestramento** nel punto ideale, chiamato **early stopping**

#### Controllare l'Overfitting
Per massimizzare la [[#Generalizzazione]], i gradi di libertà del classificatore non devono essere eccessivi, ma adeguati rispetto alla complessità del problema.

Inoltre influenzano la regolarità della soluzione appresa, la quale può essere controllata aggiungendo un fattore regolarizzante alla **loss-function** che penalizza le soluzioni irregolari

# Distanze e Similarità
## Distanza Euclidea

$$
L_k\pt{a,\,b} = \pt{\sum_{i=1}^d\ab{a_i-b_i}^k}^{\frac{1}{k}}
$$

## Similarità Coseno
Una similarità molto utilizzata in applicazioni di **information retrieval**, **data mining** e **text mining** è la **similarità coseno**.

Geometricamente, dati due vettori $a$ e $b$ la **similarità coseno** corrisponde al coseno dell'angolo tra di essi:
$$
\text{CosSimilarity}\pt{a,\,b} = \frac{a^t\cdot b}{\nm a\cdot \nm b}
$$
> [!note] Due vettori *identici* hanno similarità $1$ e due vettori *opposti* $-1$

> [!tip] 
> È noto infatti che il **prodotto scalare** tra due vettori è:
> $$
> a^t\cdot b = \nm a\cdot \nm b\cdot \cos\pt{\theta}
> $$
## Distanza Coseno
La **distanza coseno** è semplicemente:
$$
\text{CosDistance}\pt{a,\,b} = 1 - \text{CosSimilarity}\pt{a,\,b}
$$
> [!warning] La distanza coseno non è una metrica

## Distanza Angolare
$$
\text{AngularDistance}\pt{a,\,b} = \frac{\cos^{-1}\pt{\text{CosSimilarity}\pt{a,\,b}}}{\pi}
$$

# Probabilità
## Probabilità Congiunta
La **probabilità congiunta** è la probabilità che due o più eventi si verifichino.
- **eventi qualsiasi**
  $$
  P\pt{A\cap B} = P(A) \cdot P\pt{B\,|\, A}
  $$
- **eventi indipendenti**, ovvero che un evento non influenza l'altro
  $$
  P\pt{A\cap B} = P(A) \cdot P(B)
  $$
# Distribuzioni
## Distribuzione Binomiale
Permette di calcolare con quale probabilità estraiamo $k$ palline rosse da un'urna contenente $n$ palline, se $p$ è la probabilità di estrarne una rossa in un singolo tentativo.
$$
P(x) = \binom{n}{k}\cdot p^{k}\cdot\pt{1-p}^{n-k}
$$
## Distribuzione Multinormale
$$
f(x) = \frac{1}{\pt{2\pi}^\frac{d}{2}\cdot\ab{\Si}^{\half}}\cdot e^{-\half \pt{x-\mu}^t\cdot \Si[-1]\cdot\pt{x-\mu}}
$$
Dove $\ab{\Si}$ è il **determinante** della **matrice di covarianza**.

