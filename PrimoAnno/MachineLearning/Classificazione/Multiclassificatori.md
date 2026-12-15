Un **multiclassificatore** è un approccio dove *diversi classificatori* sono utilizzati, normalmente in parallelo, per eseguire la [[Classificazione]] dei [[Fondamenti#Pattern|Pattern]]. Le decisioni dei singoli [[Classificazione|Classificatori]] sono *fuse* ad un certo livello del processo di [[Classificazione]].

> [!note] È stato dimostrato che l'utilizzo di **combinazione di [[Classificazione|Classificatori]]** può migliorare le *prestazioni*
> > [!warning] La *combinazione* è efficace solo quando i singoli [[Classificazione|Classificatori]] sono indipendenti tra loro
> > L'**indipendenza** è normalmente ottenuta:
> > - utilizzando **feature diverse**
> > - utilizzando **algoritmi diversi** per l'estrazione delle feature
> > - utilizzando **diversi algoritmi** di [[Classificazione]]
> > - addestrando lo stesso algoritmo di [[Classificazione]] su **porzioni diverse** del [[Fondamenti#^kbet23|Training Set]] (**bagging**)
> > - insistendo con l'addestramento sugli **erorri** commessi dai predecessori (**boosting**)
> 
> > [!tip] La *combinazione* può essere eseguita a *livello di decisione* o a *livello di confidenza*

# Fusione a Livello di Decisione
Ogni singolo [[Classificazione|Classificatore]] fornisce in output la propria **decisione** che consiste nella [[Fondamenti#^6hd444|Classe]] cui ha assegnato il [[Fondamenti#Pattern]]. Le decisioni possono essere **combinate** in diversi modi.
## Majority Vote Rule
È uno dei più noti e semplici metodi di fusione: ogni [[Classificazione|Classificatore]] **vota per una [[Fondamenti#^6hd444|Classe]]**, il [[Fondamenti#Pattern]] viene assegnato alla classe **maggiormente votata**.
> [!note] Più formalmente
> Se $\pg{\vc{C_1}{C_{nc}}}$ è un insieme di $nc$ [[Classificazione|Classificatori]], e:
> $$
> \te_{ij} = \begin{cases}
> 1 & \text{se }i\text{ è la classe votata da } C_{ij} \\
> 0 & \text{altrimenti}
> \end{cases} \qquad \text{per } 1 \ge i\ge s,\, 1\ge j\ge nc
> $$
> Allora il [[Fondamenti#Pattern]] è assegnato alla [[Fondamenti#^6hd444|Classe]] $t$ tale che:
> $$
> t = \argmax_{i = \vc{1}{s}}\pg{\sum_{j = \vc{1}{nc}}\te_{ij}}
> $$
### Prestazioni Teoriche
Dato un problema di [[Classificazione]] [[Fondamenti#^82zwtf|Binario]] e un **multiclassificatore** costituito da $nc$ [[Classificazione|Classificatori]] (dispari), la **majority vote rule** classifica il [[Fondamenti#Pattern]] come appartenente alla [[Fondamenti#^6hd444|Classe]] che ha ottenuto almeno $k = \frac{\pt{nc + 1}}{2}$ voti.

Sia $P$ la probabilità che ogni singolo [[Classificazione|Classificatore]] esegua la [[Classificazione]] correttamente, la probabilità $P_{multi}(nc)$ che la decisione del multiclassificatore sia **corretta** è esprimibile attraverso la [[Fondamenti#Distribuzione Binomiale]]:
$$
P_{multi}(nc) = \sum_{m=k}^{nc}\binom{nc}{m}P^m\pt{1-P}^{nc-m}
$$
> [!note] I casi favorevoli sono quelli in cui un numero di classificatori compreso tra $k$ e $nc$ hanno effettuato una [[Classificazione]] corretta.
## Borda Count
Ogni [[Classificazione|Classificatore]], invece di una **singola classe**, produce una **classifica** di tutte le [[Fondamenti#^6hd444|Classi]] a seconda della **probabilità** che a ciascuna di esse appartenga il [[Fondamenti#Pattern]] da [[Classificazione|Classificare]].
> [!note] I **rankings** sono convertiti in punteggi e poi sommati
> La [[Fondamenti#^6hd444|Classe]] con il punteggio finale più elevato è quella scelta dal **multiclassificatore**

> [!warning] Rispetto a [[Multiclassificatori#Majority Vote Rule]], considera anche i *non primi* di ogni [[Classificazione|Classificatore]]

## One Against All
Date $s$ [[Fondamenti#^6hd444|Classi]] $\vc{w_1}{w_s}$, per ogni [[Fondamenti#^6hd444|Classe]] $w_k$, si determina con SVM la **superficie di separazione** tra i [[Fondamenti#Pattern|Pattern]] di $w_k$ (etichettati a $+1$) da una parte, e i [[Fondamenti#Pattern|Pattern]] di tutte le rimanenti classi $w_h$, con $h \ne k$ ed etichettati a $-1$, dall'altra.

Ottenendo così la funzione $D_k(x)$ che indica quanto $x$ è **distante** dalla **superficie decisionale** in direzione di $w_k$. Maggiore è $D_k(x)$ più confidenti siamo dell'appartenenza di $x$ a $w_k$.
Al termine del **training**, si assegna il [[Fondamenti#Pattern|Pattern]] $x$ alla classe $k^*$ per cui è massima la distanza dalla [[Bayes#^uuqdkl|Superficie Decisionale]]:
$$
k^* = \argmax_{k}\pg{D_k(x)}
$$
## One Against One
L'approccio **one against one** consente di risolvere un problema di [[Classificazione]] multiclasse attraverso [[Fondamenti#^82zwtf|Classificatori Binari]].

Se $s$ sono le classi del problema, si addestrano $s\times \frac{(s-1)}{2}$ [[Fondamenti#^82zwtf|Classificatori Binari]]: tutte le possibili coppie **indipendentemente dall'ordine**. Durante la [[Classificazione]], il [[Fondamenti#Pattern|Pattern]] $x$ viene classificato da ogni [[Fondamenti#^82zwtf|Classificatore Binario]], che assegna un voto alla [[Fondamenti#^6hd444|Classe]] più probabile.

Al termine il [[Fondamenti#Pattern|Pattern]] $x$ è assegnato alla [[Fondamenti#^6hd444|Classe]] che ha ricevuto più voti ([[Multiclassificatori#Majority Vote Rule|Majority Vote Rule]]).
> [!note] È in genere più accurato di [[Multiclassificatori#One Against All|One Against All]]
> Anche se meno efficiente in quanto richiede l'addestramento di un numero maggiore di [[Classificazione|Classificatori]].

# Fusione a Livello di Confidenza
Ogni singolo [[Classificazione|Classificatore]] $C_j$ con $j = \vc{1}{nc}$ fornisce in output la **confidenza di [[Classificazione]]** del [[Fondamenti#Pattern|Pattern]] rispetto a ciascuna delle [[Fondamenti#^6hd444|Classi]], ovvero un vettore $conf_i = \ps{\vc{conf_{j1}}{conf_{js}}}$ in cui l'$i$-esimo elemento indica il grado di appartenenza del [[Fondamenti#Pattern|Pattern]] alla classe $i$-esima.

Diversi metodi di fusione sono possibili tra cui:
> [!note] Somma
> $$
> sum = \sum_{j = \vc{1}{nc}} conf_j \qquad t = \argmax_{i = \vc{1}{s}}\pg{sum_i}
> $$
> > [!note] Nella pratica è **preferibile** al [[#^9xl4e5|Prodotto]] in quanto più robusta.
> > Nel prodotto è sufficiente che un solo [[Classificazione|Classificatore]] indichi confidenza zero per una [[Fondamenti#^6hd444|Classe]] per portare a zero la confidenza del multiclassificatore.

> [!note] Prodotto ^9xl4e5
> $$
> prod = \prod_{j = \vc{1}{nc}} conf_j \qquad t = \argmax_{i = \vc{1}{s}}\pg{prod_i}
> $$
> È il metodo probabilisticamente più corretto, in quanto la [[Fondamenti#Probabilità Congiunta|Probabilità Congiunta]] si calcola come **prodotto** solamente nel caso di **indipendenza statistica**

> [!note] Massimo
> $$
> max_i = \max_{j = \vc{1}{nc}} \pg{conf_j} \qquad t = \argmax_{i = \vc{1}{s}}\pg{max_i}
> $$

> [!note] Minimo
> $$
> min_i = \min_{j = \vc{1}{nc}} \pg{conf_j} \qquad t = \argmax_{i = \vc{1}{s}}\pg{min_i}
> $$
> > [!warning] Il criterio può sembrare illogico
> > Viene scelto il **massimo dei minimi**, quindi una [[Fondamenti#^6hd444|Classe]] che non ha ricevuto confidenza troppo bassa da nessun [[Classificazione|Classificatore]]

## Variante della Somma
Una variante efficace, è quella della **somma pesata**, dove la somma dei vettori confidenza è eseguita **pesando** i diversi [[Classificazione|Classificatori]] in base al loro **grado di abilità** $g_j$.
$$
avgsum = \sum_{j = \vc{1}{nc}}g_j\cdot conf_j\qquad t = \argmax_{i = \vc{1}{s}}\pg{avgsum_i}
$$

I gradi di **abilità** possono essere definiti in base alle singole prestazioni dei [[Classificazione|Classificatori]], ad esempio in maniera *inversamente proporzionale* all'errore di [[Classificazione]].
> [!warning] Attenzione alla [[Classificazione#Normalizzazione|Normalizzazione]] dei *vettori di confidenza nel caso in cui essi non siano *probabilità*.

# Random Forest
> [!note] Appartiene alla famiglia di metodi di **Bagging**
> - Estrazione con re-imbussolamento di un sottoinsieme $S_j$ di [[Fondamenti#Pattern|Pattern]] dal [[Fondamenti#^kbet23|Training Set]]
> - Addestramento del [[Classificazione|Classificatore]] $C_j$ sul sottoinsieme $S_j$
> - Fusione dei [[Classificazione|Classificatori]]

In **Random Forest** i singoli [[Classificazione|Classificatori]] sono **decision tree classifiers**: sono uno strumento molto utilizzato in applicazioni con [[Fondamenti#^lobv65|Pattern Categorici]] o mixed.
> [!warning] Per [[Fondamenti#^ed2rux|Pattern Numerici]] puri in genere non sono competitivi con [[SVM]] se considerati singolarmente

Esistono diversi tipi di alberi, quello standard è **CART**: è un **albero binario** in cui ogni nodo divide i [[Fondamenti#Pattern|Pattern]] del [[Fondamenti#^kbet23|Training Set]] assegnandoli ai due nodi figli; questa suddivisione si basa sul confronto di una **singola feature** con una **soglia**.

> [!note] 
> Per la crescita dell'albero a partire da un [[Fondamenti#^kbet23|Training Set]], si sceglie in modo greedy ad ogni livello **la coppia che meglio separa le [[Fondamenti#^6hd444|Classi]]**.
> 
> > [!tip] Vedi [[Multiclassificatori#Apprendimento di un Albero CART|Apprendimento di un Albero CART]]

Per la [[Classificazione]] di un nuovo [[Fondamenti#Pattern|Pattern]] si visita l'albero e una volta giunti ad una foglia, si [[Classificazione|Classifica]] il [[Fondamenti#Pattern|Pattern]] sulla base della [[Fondamenti#^6hd444|Classe]] più comune nel nodo: [[Multiclassificatori#Majority Vote Rule|Majority Vote Rule]].


Per rendere maggiormente indipendenti i [[Classificazione|Classificatori]], per ogni nodo la scelta della **feature** migliore $k$ su cui **partizionare** non è fatta sull'interno insieme delle $d$ **feature** , ma su un sottoinsieme random di $d'$ **features**, tipicamente $d' = \sqrt d$.
> [!warning] In assenza di questo accorgimento, noto come **feature bagging**
> Molti tree sceglierebbero con elevata probabilità le stesse variabili (quelle più **discriminanti**).
> > [!tip] Pertanto opera simultaneamente due tipi di *bagging*: uno sui [[Fondamenti#Pattern|Pattern]] del [[Fondamenti#^kbet23|Training Set]] e uno sulle *features*.
> 
> > [!note] Grazie al *bagging* le prestazioni possono essere stimate con tecnica *Out Of Bag (OOB)* che non richiede un [[Fondamenti#^9i1szx|Validation Set]] separato


> [!note] Numero di Alberi
> Il numero di tree, [[Fondamenti#^ilmvgm|Iperparametro]] `n_estimators`, in una forest varia generalmente da alcune centinaia ad alcune migliaia.
> > [!warning] Aumentare `n_estimators` oltre al valore ottimale in genere non produce [[Fondamenti#Overfitting|Overfitting]].

Gli alberi possono essere fatti crescere fino a quando lo split dei nodi termina **naturalmente** oppure imponendo una massima profondità, utilizzando l'[[Fondamenti#^ilmvgm|Iperparametro]] `max_depth`, ottenendo un effetto **regolarizzante** riducendo l'[[Fondamenti#Overfitting|Overfitting]].
## Apprendimento di un Albero CART
Per ogni nodo l'algoritmo suddivide gli $m$ [[Fondamenti#Pattern|Pattern]] entranti del [[Fondamenti#^kbet23|Training Set]] in due sottoinsiemi **disgiunti** di dimensioni $m_{left}$ e $m_{right}$.

La suddivisione avviene considerando una **singola feature** $k$ e una soglia $t_k$. La coppia $\pt{k,\,t_k}$ è scelta come quella che produce i sottoinsiemi, pesati per dimensione, più puri minimizzando:
$$
J\pt{k,\,t_k} = \frac{m_{left}}{m}\cdot G_{left}+ \frac{m_{right}}{m}\cdot G_{right}
$$

$G_{left}$ e $G_{right}$ sono le **impurità** dei due sottoinsiemi, calcolabili con **Gini** o **Entropia**:
$$
\text{Gini} = 1 - \sum_{i=1}^s{p_i}^2 \\
\text{Entropia} = - \sum_{i=1}^s\log_2\pt{p_i}
$$
dove $p_i$ sono le **probabilità** delle [[Fondamenti#^6hd444|Classi]]
> [!note] Le due metriche portano a risultati spesso molto simili

# AdaBoost
Appartiene alla famiglia dei metodi di [[Fondamenti#^8aqvl1|Boosting]], dove più [[Classificazione|Classificatori]], tipicamente deboli,  sono combinati per realizzare un [[Classificazione|Classificatore]] più forte.
A differenza del [[Fondamenti#^xyutfg|Bagging]], l'apprendimento è **incrementale** e prevede di aggiungere a ogni iterazione un classificatore efficace sui **[[Fondamenti#Pattern|Pattern]] critici**.
> [!note] Ad ogni iterazione
> Si assegna un peso a ciascun [[Fondamenti#Pattern|Pattern]] del [[Fondamenti#^kbet23|Training Set]]. I [[Fondamenti#Pattern|Pattern]] [[Classificazione|Classificati]] erroneamente hanno peso maggiore e contribuiscono maggiormente nella scelta del prossimo [[Classificazione|Classificatore]].

Al termine dell'addestramento, il [[Classificazione|Classificatore]] finale è la **media pesata** di quelli più deboli (weak):
$$
H(x) = \sign\pt{\sum_{t = \vc{1}{T}}\al[t]h^t(x)}
$$
dove:
- $h(x) \to\pg{+1,\,-1}$ è il [[Classificazione|Classificatore]] introdotto all'iterazione $t$ e scelto tra i classificatori $h_j^t(x)$ disponibili all'iterazione $t$
- $\al[t]$ è il peso del classificatore $h^t(x)$ nell'ambito del **multiclassificatore**
## Scelta dei Pesi
I pesi di ogni [[Fondamenti#Pattern|Pattern]] vengono aggiornati ad ogni iterazione tenendo conto dell'errore dei [[Classificazione|Classificatori]], calcolato come:
$$
\al[t] = \half\ln\pt{\frac{1-\red{\eps[t]}}{\red{\eps[t]}}}
$$
dove $\red{\eps[t]} = \min \eps_j$:
$$
\eps_j = \sum_{i = \vc{1}{n}}{w_i}^t\cdot I\pt{{h_j}^t(x_i) \ne y_i} \\
I = \begin{cases}
1 & \text{cond = true} \\
0 & \text{altrimenti}
\end{cases}
$$

> [!note] Il *peso* ($\al[t]$) aumenta esponenzialmente quando l'errore si avvicina a $0$ e diventa negativo se l'errore è superiore e $0.5$
> ![[Pasted image 20261214102330.png|269x236]]

Successivamente vengono aggiornati i pesi:
$$
{w_i}^{t+1} = {w_i}^t\cdot e^z \qquad \text{dove } z = -\al[t]y_ih^t\pt{x-i} \\
y_ih^t(x_i) = \begin{cases}
1 & \text{se il pattern è completamente classificato} \\
-1 & \text{altrimenti} \\
\end{cases}
$$
> [!note] 
> - ${w_i}^{t+1}$ aumenta se $z > 0$: $\al[t]$ *positivo* e [[Classificazione]] **errata**, oppure $\al[t]$ *negativo* e [[Classificazione]] **corretta**
> - ${w_i}^{t+1}$ diminuisce se $z < 0$: nei due casi complementari

# Gradient Boosting
È una tecnica di [[Fondamenti#^8aqvl1|Boosting]] che invece di assegnare peso maggiore agli **hard examples**, cerca di addestrare i **nuovi weak models** sui **residuali** di errore prodotti dai predecessori.

> [!note] L'implementazione più semplice si applica al caso di **[[Regressione]] con loss MSE**

