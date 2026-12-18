> [!note] Hebbian Rule ^roiuli
> Se due neuroni, tra loro connessi da una o più **sinapsi**, sono ripetutamente attivati simultaneamente allora le **sinapsi** che li connettono sono **rinforzate**.


> [!definition] Rete Neurale ^c9wi6e
> Una **rete neurale** è composta da gruppi di [[#^yx8m9l|Neuroni Artificiali]] organizzati in livelli.
> Tipicamente sono presenti: un livello di **input**, un livello di **output** e uno o più livelli **nascosti**.


> [!definition] Neurone Artificiale ^yx8m9l
> ![[Reti Neurali-1797326110914.webp|289x202]]
> Un **neurone artificiale** è definito come:
> $$
> \begin{align}
> &net_i = \sum_{j = \vc{1}{d}}w_{ji}\cdot in_j + w_{0i} \\
> &out_i = f(net_i)
> \end{align}
> $$
> dove:
> - $\vc{in_1}{in_d}$ sono i $d$ ingressi che il neurone $i$ riceve
> - $\vc{w_{1i}}{w_{di}}$ sono i pesi, chiamati **weight**, che determinano l'efficacia delle connessioni sinaptiche
> - $w_{0i}$, detto **bias**, è un ulteriore peso che si considera collegato ad un **input fittizio** con valore sempre $1$ (utile per tarare il punto di lavoro ottimale del neurone)
> - $net_i$ è il **livello di eccitazione** globale del neurone
> - $f(\cdot)$ è la **funzione di attivazione** che determina il comportamento del neurone, ovvero il suo $out$, in funzione del **livello di eccitazione** $net_i$

> [!definition] Funzione di Attivazione ^yiv4w3
> È una **funzione** temporizzata: quando $net_i$ supera **una certa soglia**, il neurone spara uno *spike* per poi tornare a riposo.
> Le reti neurali più utilizzate operano con **livelli continui** e $f(\cdot)$ è una **funzione non lineare** ma **continua** e **differenziabile**.

Una delle funzioni di attivazione più utilizzate è la **sigmoide** nelle varianti:
> [!note] Sigmoide ^mv1d8v
> O anche chiamata **Standard Logistic Function**
> $$
> f(net) = \si(net) = \frac{1}{1+e^{-net}}
> $$
> ```plot
> range: [-6, 6, -1, 1.2]
>  y = 1 [gray, dashed]
> 1/(1+e^(-x))
> ```
> La cui derivata è pari a:
> $$
> \sigma'\pt{net} = \frac{\dd}{\dd net}\pt{\frac{1}{1 + e^{-net}}} = \frac{e^{-net}}{\pt{1 + e^{-net}}^2} = \si\pt{net}\pt{1- \si\pt{net}}
> $$

> [!note] Tangente Iperbolica ^jwk5kw
> Può essere ottenuta dalla [[#^mv1d8v|Sigmoide]] ($\red{\si}$) scalandola e traslandola
> $$
> f(net) = \tau(net) = 2\red{\si}\pt{2\cdot net}-1
> $$
> ```plot
> range: [-6, 6, -1, 1.2]
> tanh(x)
> y = 1 [gray, dashed]
> y = -1 [gray, dashed]
> ```
> La cui derivata è:
> $$
> \tau'(net) = 1-\tau(net)^2
> $$
> > [!tip] $\tanh$ è leggermente più complessa della [[#^mv1d8v|Sigmoide]] ma [[Fondamenti#Convergenza|Converge]] più rapidamente in quanto *simmetrica* rispetto allo zero

# Tipologie di Reti Neurali
> [!note] Feedforward ^6jht6h
> Nelle reti **feedforward** le connessioni collegano i neuroni di un livello con i neuroni di un livello **successivo**.
> > [!warning] Non sono consentite connessioni all'indietro o connessioni verso lo stesso livello

> [!note] Recurrent
> Nelle reti **ricorrenti** sono previste *connessioni di feedback*, in genere verso neuroni dello stesso livello. Complica notevolmente il flusso di informazioni e l'addestramento, richiedendo di considerare il comportamento in più istanti temporali.
> 
> Queste reti sono più indicate per la gestione di [[Fondamenti#^o8t4f6|Sequenze]], in quanto dotate di un **effetto memoria**, di breve termine.
