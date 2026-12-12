Dato un [[Fondamenti#Pattern|Pattern]] $x$ da classificare in una delle $s$ classi $w_1,\,\dots,\,w_s$ di cui sono note:
- le [[Classificazione#^bajqih|Probabilità a Priori]] $P(w_1),\,\dots,\,P(w_s)$
- le [[Classificazione#^qd7q3i|Densità di Probabilità Condizionali]] $\dba{x}{w_1},\,\dots,\,\dba{x}{w_s}$
La regola di classificazione di Bayes assegna $x$ alla classe $b$ per cui è massima la [[Classificazione#^pgqrz3|Probabilità a Posteriori]]:
$$
b = \argmax_{i = 1,\,\dots,\,s}\pg{\dba{w_i}{x}}
$$
> [!note] Massimizzare la [[Classificazione#^pgqrz3|Probabilità a Posteriori]]
> Significa **massimizzare** la [[Classificazione#^qd7q3i|Densità di Probabilità Condizionale]] tenendo conto della [[Classificazione#^bajqih|Probabilità a Priori]] delle classi.
> > [!tip] La regola si dimostra ottima in quanto minimizza l'**errore di classificazione**

> [!example] Nel caso di $2$ classi e $d = 1$
> $$
> P(\text{error}) = \int_{\Re_1}\dba{x}{w_2}P(w_2)\,\id + \int_{\Re_2}\dba{x}{w_1}P(w_1)\,\id
> $$

> [!note] Grande Vantaggio di Bayes
> Un grande **vantaggio** del classificatore di Bayes, è legato al fatto che esso produce un valore di output probabilistico che può essere utilizzato come **confidenza**.
> 
> Infatti un classificatore può assegnare un [[Fondamenti#Pattern|Pattern]] $x$ a una classe $w_i$ con diversi livelli di **certezza**, o confidenza, che possono essere impiegati per.
> - scartare [[Fondamenti#Pattern|Pattern]] in applicazioni [[Fondamenti#Problemi Closed e Open Set|Open Set]] con soglia
> - costruire un **multi-classificatore**
> 
> > [!tip] Se non si è interessati alla confidenza
> > Nella formula di Bayes non è necessario dividere per $p(x)$ il numeratore, e la regola diventa:
> > $$
> > b = \argmax_{i = 1,\,\dots,\,s}\pg{\dba{x}{w_i}\cdot P(w_i)}
> >$$
### Approccio Parametrico
Si fanno ipotesi sulla forma delle distribuzioni e si apprendono i parametri fondamentali del [[Fondamenti#^kbet23|Training Set]].
> [!note] 
> Generalmente l'approccio parametrico si utilizza quando, oltre ad avere una ragionevole certezza, o **speranza**, che la forma della distribuzione sia adeguata, la dimensione del [[Fondamenti#^kbet23|Training Set]] non è sufficiente per una buona stima delle **densità**:
> - minor numero di gradi di libertà
> - minor rischio di [[Fondamenti#Overfitting|Overfitting]] quando il [[Fondamenti#^kbet23|Training Set]] è piccolo

#### Distribuzione Normale ($d = 1$)

La densità di probabilità della **distribuzione normale** per $d = 1$ è:
$$
p(x) = \frac{1}{\si\sqrt{2\pi}}\cdot e^{-\frac{\pt{x-\mu}^2}{2\si[2]}}
$$
dove $\mu$ è il **valore medio** e $\si$ è la **deviazione standard**, o scarto quadratico medio, e il suo quadrato $\si[2]$ la **varianza**.
#### Distribuzione Normale Multivariata
> [!note] Per evitare confusione
> - $x_i$ è il [[Fondamenti#Pattern|Pattern]] $i$-esimo (vettore)
> - $x_i^j$ è la componente $j$-esima del [[Fondamenti#Pattern|Pattern]] $i$-esimo (scalare)

La densità di probabilità nella **distribuzione multinormale**, per $d > 1$:
$$
p(x) = \frac{1}{\pt{2\pi}^{d/2}|\Si|^{1/2}}\cdot e^{-\half\cdot \pt{x-\mu}^t\cdot\Si[-1]\cdot\pt{x-\mu}}
$$
dove $\mu = \ps{\vc{\mu^1}{\mu^d}}$ è il **vettore medio**, e $\Si = \ps{\si[ij]}$ è la **matrice di covarianza** di dimensione $(d\times d)$.
Inoltre si assume che:
- i vettori siano **vettori colonna** (l'apice $t$ indica la trasposta)
- $\ab{\Si}$ e $\Si[-1]$ sono rispettivamente il **determinante** e l'inversa di $\Si$
- la **matrice di covarianza** è sempre **simmetrica** e **definita positiva**, pertanto ammette l'inversa.
  > [!note] Essendo simmetrica il numero di *parametri* che la definisce è $d\cdot\frac{\pt{d+1}}{2}$
- gli elementi diagonali $\si[ii]$ sono le **varianze** dei rispettivi $x^i$, ovvero $\pt{\si[i]}^2$
- gli elementi non diagonali $\si[ij]$ sono le **covarianze** tra $x^i$ e $x^j$:
	- se $x_i$ e $x_j$ sono statisticamente indipendenti, allora $\si[ij] = 0$
	- se $x_i$ e $x_j$ sono correlati positivamente, allora $\si[ij] > 0$
	- se $x_i$ e $x_j$ sono correlati negativamente, allora $\si[ij] < 0$
##### Distanza Mahalanobis
La distanza di **Mahalanobis** $r$ tra $x$ e $\mu$, è definita dall'equazione:
$$
r^2 = \pt{x-\mu}^t\cdot \Si[-1]\cdot \pt{x-\mu}
$$
definisce i bordi a **densità costante** in una Distribuzione Multinormale.
> [!tip] Viene usata spesso in sostituzione della [[Fondamenti#Distanza Euclidea|Distanza Euclidea]] ^o857c0
> È in grado di **pesare** le diverse componenti tenendo conto dei relativi **spazi di variazione** e della loro **correlazione**

> [!note] 
> Un semplice approccio [[Fondamenti#Anomaly Detection|Anomaly Detection]] consiste nel **fitting gaussiano**, calcolo di $\mu$ e $\Si$, dai soli [[Fondamenti#Pattern|Pattern]] di funzionamento normale del sistema.
> I nuovi [[Fondamenti#Pattern|Pattern]], la cui **distanza di Mahalanobis** eccede una soglia data, sono considerati **anomalie**.
> > [!warning] È efficace però solo quando la distribuzione dei dati è *gaussiana*

##### Classificatore di Bayes con Distribuzioni Multinormali
La classificazione è eseguita utilizzando la **regola Bayesiana**: lo spazio è **suddiviso** in regioni non connesse.
> [!definition] Decision Boundary ^uuqdkl
> Un **decision boundary**, o **decision surface** (superficie decisionale), è una zona di confine tra regioni che il classificatore associa a [[Fondamenti#^6hd444|Classi]] diverse.
> > [!warning] Sul boundary la classificazione è ambigua
> 
> > [!note] Possono assumere forme diverse

> [!warning] In questo caso la $p(x)$ della multivariata corrisponde alla $\dba{x}{w_i}$ del [[Fondamenti#Pattern|Pattern]] $i$-esimo

### Approccio Non Parametrico
> [!note] Si apprendono le distribuzioni dal [[Fondamenti#^kbet23|Training Set]]

Non vengono fatte ipotesi sulle distribuzioni dei [[Fondamenti#Pattern|Pattern]] e le densità di probabilità sono **stimate direttamente** dal [[Fondamenti#^kbet23|Training Set]].

> [!warning] Problema della stima accurata
> È ritenuto da molti un problema più complesso della classificazione

In generale la stima delle densità è affrontabile in **spazi a dimensionalità ridotta** e diventa *critica* al crescere della dimensionalità (**curse of dimensionality**): il volume dello spazio aumenta così tanto che i [[Fondamenti#Pattern|Pattern]] diventano **troppo sparsi**.
> [!tip] In uno spazio dove i [[Fondamenti#Pattern|Pattern]] sono sparsi occorrono molti più esempi per fare stime di densità affidabili
#### Stima delle Densità
La probabilità che un [[Fondamenti#Pattern|Pattern]] $x$ cada all'interno di $\Re$ è:
$$
P_1 = \int_{\Re} p(x')\,\id[x']
$$
Dati $n$ [[Fondamenti#Pattern|Pattern]] **indipendenti**, la probabilità che $k$ di questi cadano nella regione $\Re$ è calcolabile attraverso la **distribuzione binomiale**:
$$
P_k = \binom{n}{k} {P_1}^k\pt{1-P-1}^{n-k}
$$
il cui valore medio è $k = n\cdot P_1$, e quindi $P_1 = \frac{k}{n}$.

Assumendo che la regione $\Re$, di volume $V$, sia piccola e che quindi $p(\cdot)$ non vari significativamente all'interno di essa:
$$
P_1 = \int_{\Re} p(x')\,\id[x'] \approx p(x)\cdot V \\
p(x) = \frac{P_1}{V} = \frac{k}{n\cdot V}
$$
#### Parzen Window
La regione $\Re$, denominata finestra, **window**, è costituita da un ipercubo $d$-dimensionale, definito dalla funzione $\vphi$:
$$
\vphi(u) = \begin{cases}
	1 & \ab{u_j}\le\half,\,j = 1,\,\dots,\,d \\
	0 & \text{altrimenti}
\end{cases}
$$
Dato un generico ipercubo centrato in $x$ e avente lato $h_n$, con volume $V_n = {h_n}^d$, il numero di [[Fondamenti#Pattern|Pattern]] del [[Fondamenti#^kbet23|Training Set]] che cadono all'interno dell'ipercubo è dato da:
$$
k_n = \sum_{i=1}^n\vphi\pt{\frac{x_i-x}{h_n}}
$$
sostituendo $k_n$ si ottiene:
$$
p_n(x) = \frac{1}{n\cdot V_n}\cdot\sum_{i=1}^n\vphi\pt{x_i-x}{h_n},\qquad \text{con } V_n = {h_n}^d
$$
> [!note] Nel caso in cui il numero di [[Fondamenti#Pattern|Pattern]] non sia elevato
> La dimensione della finestra $V_n$, e quindi il lato $h_n$, ha un **forte impatto** sul risultato, infatti:
> - se la finestra è **piccola** la stima risulta piuttosto rumorosa, molto affranta dai campioni e **statisticamente instabile**
> - se la finestra è **grande** la stima è più **stabile** ma piuttosto vaga e sfuocata

Si dimostra che per ottenere [[Fondamenti#Convergenza|Convergenza]], la dimensione della finestra deve essere calcolata tenendo conto del numero di campioni del [[Fondamenti#^kbet23|Training Set]]:
$$
V_n = \frac{V_1}{\sqrt{n}}, \qquad\text{dove } V_1 \text{ è un iperparametro}
$$
##### Parzen Window con Soft Kernel
Nella pratica invece di funzioni finestra *ipercubo*, si utilizzano **kernel function** più **soft** grazie alle quali ogni [[Fondamenti#Pattern|Pattern]] $x_i$ contribuisce alla stima di densità in un intorno di $x$ in accordo con la distanza da $x$.
> [!note] In questo modo le [[#^uuqdkl|Superfici Decisionali]] risultano più regolari (*smoothed*)

Le kernel function devono essere funzioni densità, sempre $\ge 0$ e con integrale su tutto lo spazio uguale a $1$.
Utilizzando la [[#Distribuzione Normale Multivariata|Funzione Multinormale]], con $\mu = \ps{\vc{0}{0}}$ e $\Si = I$:
$$
\vphi(u) = \frac{1}{\pt{2\pi}^{d/2}}\cdot e^{-\frac{u^tu}{2}}
$$