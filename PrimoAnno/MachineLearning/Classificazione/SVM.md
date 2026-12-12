Il Support Vector Machines è uni degli strumenti più utilizzati per la [[Classificazione]] dei [[Fondamenti#Pattern|Pattern]].
> [!note] 
> Invece di stimare le **densità di probabilità** delle [[Fondamenti#^6hd444|Classi]], SVM determina le [[Bayes#^uuqdkl|Superfici Decisionali]] tra le [[Fondamenti#^6hd444|Classi]]

- SVM **lineare** e [[Fondamenti#Pattern|Pattern]] del [[Fondamenti#^kbet23|Training Set]] **linearmente separabili**
- SVM **lineare** e [[Fondamenti#Pattern|Pattern]] del [[Fondamenti#^kbet23|Training Set]] **non linearmente separabili**
  > [!note] Ci saranno errori di classificazione, in quanto non esiste alcun *iperpiano* in grado di separarli
  
- SVM **non lineare**, come una superficie di separazione complessa, senza ipotesi sulla separabilità dei [[Fondamenti#Pattern|Pattern]]
- Estensione Multiclasse

> [!tip] Idea alla Base
> Date due [[Fondamenti#^6hd444|Classi]] di [[Fondamenti#Pattern|Pattern]] **multidimensionali** linearmente separabili, tra tutti i possibili iperpiani di separazione, SVM determina l'**iperpiano in grado di separare le classi** con il maggior **margine** possibile
> > [!definition] Margine ^w9qwt3
> > Il **margine** è la distanza minima di punti delle due classi nel [[Fondamenti#^kbet23|Training Set]] dall'iperpiano individuato.
> 
> La massimizzazione del margine è legata alla **generalizzazione**: se i [[Fondamenti#Pattern|Pattern]] del [[Fondamenti#^kbet23|Training Set]] sono classificati con ampio margine si può *sperare* che anche [[Fondamenti#Pattern|Pattern]] del [[Fondamenti#^6f6m26|Test Set]] vicini al confine tra le classi siano gestiti correttamente.

> [!warning] Quando usare SVM?
> SVM permette di ottenere buoni risultati su dati numerici **omogenei**


> [!warning] Lineare o Non Lineare?
> Se la dimensionalità $d$ dello spazio è molto elevata si utilizza generalmente [[SVM#SVM Lineari|SVM Lineare]]. Infatti in uno spazio così grande i [[Fondamenti#Pattern|Pattern]] sono tipicamente molto sparsi e anche semplici [[#^y6s7p7|Iperpiani]] sono in grado di separare le [[Fondamenti#^6hd444|Classi]] efficacemente.
> > [!tip] L'[[Fondamenti#^ilmvgm|Iperparametro]] da tarare è $C$
> 
> Per bassa dimensionalità la scelta primaria è [[SVM#SVM Non Lineari|SVM Non Lineare]] con kernel [[SVM#Radial Basis Function (RBF) di ampiezza $\si$|RBF]].
> > [!tip] Gli [[Fondamenti#^ilmvgm|Iperparametri]] da tarare sono $C$ e $\si$
> 
> > [!note] Gli [[Fondamenti#^ilmvgm|Iperparametri]] si tarano su un [[Fondamenti#^9i1szx|Validation Set]] separato, oppure attraverso [[Fondamenti#K-Fold Cross Validation|Cross Validation]] sul [[Fondamenti#^kbet23|Training Set]]

> [!warning] Come gestire il caso [[SVM#SVM Multiclasse|Multiclasse]]?
> Tipicamente ci si affida alla soluzione **disponibile** nella libreria utilizzata.
> Se però il numero di [[Fondamenti#^6hd444|Classi]] è molto elevato, il costo può diventare inaccettabile per certe applicazioni.
# SVM Lineari
## Pattern Separabili
Date due [[Fondamenti#^6hd444|Classi]] di [[Fondamenti#Pattern|Pattern]] **linearmente separabili**, e un [[Fondamenti#^kbet23|Training Set]] $TS$ contenente $n$ campioni $\vc{\pt{x_1,\,y_1}}{\pt{x_n,\,y_n}}$, dove $x_i \in \Re^d$ sono i [[Fondamenti#Pattern|Pattern]] **multidimensionali** e $y_1\in\pg{+1,\,-1}$ le **etichette** delle due [[Fondamenti#^6hd444|Classi]], esistono diversi **iperpiani** in grado di eseguire la separazione voluta.
> [!note] Iperpiano ^y6s7p7
> Un generico **iperpiano** è definito dai parametri $\pt{w,\,b}$:
> $$
> D(x) = w\cdot x + b
> $$
> dove:
> - $w$ è il vettore normale dell'iperpiano
> - $x = x_p + r\cdot\frac{w}{\nm w}$
>   
> > [!tip] Si ottiene
> > $$
> > D(x) = w\cdot x + b = r\cdot \nm w
> > $$
> > con $r = \frac{D(x)}{\nm w}$ che rappresenta la **distanza del vettore** $x$ dall'iperpiano.

Dato che la distanza dei punti che giaciono sull'iperpiano $D(x) = +1$ dall'iperpiano di separazione, $D(x) = 0$, è $1/\nm w$, lo stesso vale anche per i punti sull'iperpiano $D(x) = -1$.
> [!note] Quindi il [[#^w9qwt3|Margine]] vale
> $$
> \tau = \frac{2}{\nm w}
> $$

L'iperpiano ottimo è quello che soddisfa i **vincoli di separazione dei [[Fondamenti#Pattern|Pattern]]** e **massimizza il [[#^w9qwt3|Margine]]** $\tau$:
$$
\begin{align}
	&\text{Minimizza: } \nm w^2 \\
	&\text{Vincoli: } y_i\ps{w\cdot x_i + b} - 1 \ge 0\qquad \text{per } i = 1,\,\dots,\,n
\end{align}
$$
> [!definition] Support Vector ^41yar1
> I [[Fondamenti#Pattern|Pattern]] che giaciono sul [[#^w9qwt3|Margine]] sono detti **support vector**.
> 
> Tali pattern definiscono completamente la soluzione del problema, che può essere espressa come **funzione di solo tali [[Fondamenti#Pattern|Pattern]]**, indipendentemente dalla dimensionalità dello spazio $d$ e dal numero $n$ di elementi del [[Fondamenti#^kbet23|Training Set]].

> [!note] Vantaggi dei [[Fondamenti#Pattern|Pattern]] Separabili
> - definizione della soluzione sulla base di un numero ridotto di [[#^41yar1|Support Vector]]
> - il numero di [[#^41yar1|Support Vector]] $n_{sv}$ indica la **complessità** del problema, limitando l'**errore medio** a $n_{sv}/n$
> - **scala** molto bene rispetto alla dimensionalità $d$ dello spazio delle feature
>   > [!note] 
>   > La complessità computazionale nel **training** è quadratica rispetto al numero $n$ di [[Fondamenti#Pattern|Pattern]] nel [[Fondamenti#^kbet23|Training Set]]

## Pattern Non Separabili
In questo caso **non tutti i [[Fondamenti#Pattern|Pattern]]** possono essere separati da un [[#^y6s7p7|Iperpiano]], ed è necessario **rilassare i vincoli di separazione**, per far sì che alcuni [[Fondamenti#Pattern|Pattern]] possano *valicare il confine* della [[Fondamenti#^6hd444|Classe]].

A tal fine si introducono $n$ variabili di **slack** positive $\xi_i$, $i = 1,\,\dots,\,n$ e si modificano i **vincoli di separazione**:
$$
y_i\ps{w\cdot x_i + b} \ge 1 - \xi_i \qquad \text{per } i = 1,\,\dots,\,n
$$
> [!note] 
> Per ogni pattern $x_i$ del [[Fondamenti#^kbet23|Training Set]], la variabile $\xi_i$ codifica la **deviazione dal [[#^w9qwt3|Margine]]**.
> 
> Per i [[SVM#Pattern Separabili|Pattern Separabili]] del [[Fondamenti#^kbet23|Training Set]] le corrispondenti variabili di **slack** assumono valore $0$.

Il problema di ottimizzazione diventa:
$$
\begin{align}
	&\text{Minimizza: } \frac{\nm w^2}{2} + \red{C}\cdot\sum_{i = \vc{1}{n}}\xi_i \\
	&\text{Vincoli: } y_i\ps{w\cdot x_i + b} \ge 1 - \xi_i \qquad \text{per } i = 1,\,\dots,\,n
\end{align}
$$
Il coefficiente $C$ indica l'**importanza relativa** degli errori di [[Classificazione]] rispetto all'ampiezza del [[#^w9qwt3|Margine]].
> [!warning] Si tratta di uno dei pochi [[Fondamenti#^ilmvgm|Iperparametri]] che l'utente deve scegliere

# SVM Non Lineari
SVM prevede un'importante estensione della teoria inizialmente sviluppata per [[#^y6s7p7|Iperpiani]], al caso [[SVM#SVM Non Lineari|Non Lineare]] di [[SVM#Pattern Separabili|Separazione dei Pattern]] con superfici anche molto complesse.

Viene definito un **mapping** $\Phi$ **non lineare** dei [[Fondamenti#Pattern|Pattern]] dallo spazio di partenza $\Re^d$ verso uno spazio $\Re^m$ con più alta dimensionalità:
$$
\Phi:\Re^d \to \Re^m,\,\Phi(x) = \ps{\vc{g_1(x)}{g_m(x)}}
$$
> [!note] 
> Nello spazio $\Re^m$, dove i gradi di libertà sono maggiori, i [[Fondamenti#Pattern|Pattern]] $\vc{\Phi(x_1)}{\Phi(x_n)}$ possono essere più facilmente [[SVM#Pattern Separabili|Separati]] da un [[#^y6s7p7|Iperpiano]] utilizzando la teoria nota.
> > [!tip] Ciò equivale a separare i [[Fondamenti#Pattern|Pattern]] $x_1,\,\dots,\,x_n$ in $\Re^d$ con superfici arbitrariamente complesse

## Kernel Functions
### Polinomio di grado $q$
Le componenti $g_i(x)$, $i = 1,\,\dots,\,m$ sono ottenute come tutte le possibili combinazioni di elevamento a potenze $\ge q$ delle componenti di $x$.
$$
K(x,\,x') = \ps{\pt{x\dots x'} + 1}^q
$$
### Radial Basis Function (RBF) di ampiezza $\si$
$$
K(x,\,x') = e^{-\frac{\nm{x-x'}}{2\si[2]}^2}
$$
### Sigmoid
> [!warning] Meno utilizzata

$$
K(x,\,x') = \tanh\pt{v\pt{x\cdot x'} + a}
$$
$v$ e $a$, [[Fondamenti#^ilmvgm|Iperparametri]], devono essere scelti opportunamente, una possibile scelta è: $v = 1,\,a = 1$.

> [!note] Utilizzando il kernel trick
> Si può risolvere il problema di ottimizzazione senza particolari rispetto al [[SVM#SVM Lineari|Caso Lineare]]: una volta determinati gli $\al[*]_i$, la **superficie di separazione** è esprimibile come:
> $$
> D(x) = \sum_{i = \vc{1}{n}}\al[*]_iy_i\cdot K(x,\,x_i) + b^*
> $$

# SVM Multiclasse
Per gestire più di due classi esistono diverse soluzioni:
- **one against one**
- **one against all**
## One Against All
Date $s$ [[Fondamenti#^6hd444|Classi]] $\vc{w_1}{w_s}$, per ogni [[Fondamenti#^6hd444|Classe]] $w_k$, si determina con SVM la **superficie di separazione** tra i [[Fondamenti#Pattern|Pattern]] di $w_k$ (etichettati a $+1$) da una parte, e i [[Fondamenti#Pattern|Pattern]] di tutte le rimanenti classi $w_h$, con $h \ne k$ ed etichettati a $-1$, dall'altra.

Ottenendo così la funzione $D_k(x)$ che indica quanto $x$ è **distante** dalla **superficie decisionale** in direzione di $w_k$. Maggiore è $D_k(x)$ più confidenti siamo dell'appartenenza di $x$ a $w_k$.
Al termine del **training**, si assegna il [[Fondamenti#Pattern|Pattern]] $x$ alla classe $k^*$ per cui è massima la distanza dalla [[Bayes#^uuqdkl|Superficie Decisionale]]:
$$
k^* = \argmax_{k}\pg{D_k(x)}
$$
> [!note] È necessario eseguire $s$ training SVM

