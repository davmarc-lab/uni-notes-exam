> [!note] Multilayer Perceptron

> [!definition] MLP ^2qzafj
> Un **Multilayer Perceptron** è una [[Reti Neurali#^6jht6h|Rete Feedforward]] con **almeno 3 livelli** e con [[Reti Neurali#^yiv4w3|Funzione di Attivazione]] **non lineari**.

Un teorema noto come **universal approximation theorem** asserisce che ogni funzione continua che mappa intervalli di numeri reali su un intervallo di numeri reali può essere **approssimata** da un [[#^2qzafj|MLP]] con un solo **hidden layer**.
# Forward Propagation
Con **forward propagation** si intende la propagazione delle informazioni in avanti: dal livello di **input** a quello di **output**.
> [!note] Una volta aver addestrato la rete
> È possibile processare [[Fondamenti#Pattern|Pattern]] attraverso **forward propagation**.

> [!note] Numero di Pesi
> Data una rete a $3$ livelli: in **input** $d$ neuroni, $n_h$ **neuroni nascosti** e in **output** $s$ neuroni.
> Il numero totale di **pesi** è:
> $$
> d\times n_h + s\times n_h + n_H + s
> $$
> > [!tip] Gli ultimi due ($n_H$ e $s$) corrispondono ai pesi dei bias

> [!note] Addestramento ^zwh7bw
> L'addestramento di una [[Reti Neurali#^c9wi6e|Rete Neurale]] consiste nel **determinare il valore dei pesi** $w$ che determinano il **mapping desiderato** tra input e output.
# Backpropagation
Prima dell'inizio dell'addestramento **i pesi** sono inizializzati con valori **random in range specifici**.
Siano:
- $z = \ps{\vc{z_1}{z_s}}$ l'output prodotto dalla rete, [[MLP#Forward Propagation|Forward Propagation]], in corrispondenza del [[Fondamenti#Pattern|Pattern]] $x = \ps{\vc{t_1}{t_d}}$ di [[Fondamenti#^6hd444|Classe]] $g$ fornito in input
- $t = \ps{\vc{t_1}{t_s}}$ l'output desiderato, dove $t_i = 1$ per $i = g$, $t_i = -1$ altrimenti
Scegliendo come **loss function** la *somma dei quadrati degli errori*, l'errore per il [[Fondamenti#Pattern|Pattern]] $x$ è:
$$
J\pt{w,\,x} \equiv \half\sum_{c = \vc{1}{s}}\pt{t_c-z_c}^2
$$
che quantifica quanto l'output prodotto per il [[Fondamenti#Pattern|Pattern]] $x$ si discosta da quello desiderato.
> [!note] 
> - La dipendenza dai pesi $w$ è implicita in $z$
> - L'errore $J(w)$ sull'interno [[Fondamenti#^kbet23|Training Set]] è la media di $J(w,\,x)$ su tutti i [[Fondamenti#Pattern|Pattern]] $x$ appartenenti al [[Fondamenti#^kbet23|Training Set]]
> - La somma dei quadrati degli errori **non è una loss ottimale** per la [[Classificazione]]

$J(w)$ può essere ridotto **modificando i pesi** $w$ in direzione opposta al gradiente di $J$. Il **gradiente** indica la direzione di maggior crescita di una funzione e muovendoci in direzione **opposta** riduciamo al massimo l'errore.

Quando la minimizzazione dell'errore avviene attraverso passi in direzione opposta al gradiente l'algoritmo **backpropagation** è denominato anche **gradient descent**.

Si considerano le modifiche:
- dei pesi $w_{jk}$ **hidden-output**
- dei pesi $w_{ij}$ **input-hidden**

> [!note] Hidden Output ^47hrma
> $$
> w_{jk} = w_{jk} + \eta\cdot\delta_k\cdot y_j
> $$
> con:
> - $\dt_k = \pt{t_k-z_k}\cdot f'\pt{net_k}$
> - $\eta$ è il **learning rate**
> 
> > [!tip] Se si usano i *bias*
> > Il peso $w_{0k}$ si aggiorna ponendo $y_0 = 1$

> [!note] Input Hidden ^7432yb
> $$
> w_{ij} = w_{ij} + \eta\cdot \dt_j\cdot x_i
> $$
> con:
> - $\dt_j = f'(net_j)\cdot\sum_{c = \vc{1}{s}}w_{jc}\cdot\dt_c$
> 
> > [!tip] Se si usano i **bias**
> > Il peso $w_{0j}$ si aggiorna ponendo $x_0 = 1$

## Versione Online
Nella versione **online** i [[Fondamenti#Pattern|Pattern]] del [[Fondamenti#^kbet23|Training Set]] sono presentati sequenzialmente e i pesi sono aggiornati dopo la presentazione di ogni [[Fondamenti#Pattern|Pattern]].
> [!note] 
> Per ogni [[Fondamenti#Pattern|Pattern]] si eseguono il forward e il back step e si aggiornano i pesi di [[#^47hrma|Hidden Output]] e [[#^7432yb|Input Hidden]].
> 
> > [!warning] Problemi di efficienza e robustezza

La [[Fondamenti#Convergenza|Convergenza]] si valuta monitorando l'andamento del loss e l'accuratezza sul [[Fondamenti#^9i1szx|Validation Set]].
## Stochastic Gradient Descent
È l'approccio più utilizzato per implementare [[MLP#Backpropagation|Backpropagation]]: ad ogni epoca, gli $n$ [[Fondamenti#Pattern|Pattern]] del [[Fondamenti#^kbet23|Training Set]] sono **ordinati** in modo casuale e poi suddivisi, considerandoli sequenzialmente, in gruppi chiamati **mini-batch** di uguale dimensione $size_{mb}$.
Se:
- $size_{mb} = 1$ $\longrightarrow$  [[MLP#Versione Online|Versione Online]]
- $size_{mb} = n$ $\longrightarrow$ **full batch**

> [!note] I valori del gradiente
> Sono **accumulati** in variabili temporanee, una per ciascun peso; l'aggiornamento dei pesi avviene solo quando tutti i [[Fondamenti#Pattern|Pattern]] di un **mini-batch** sono stati proessati.

> [!note] 
> Per ogni epoca, si prendono tutti i **mini-batch**.
> Per ognuno di essi si resetta il gradiente, e si prendono i [[Fondamenti#Pattern|Pattern]] singolarmente effettuando il forward e il backward.
> Una volta terminato un batch, si aggiornano i pesi, fino a quando non si valutano tutti i **mini-batch**.
### Terminologia
![[MLP-1797618983726.webp|282x204]]
> [!note] Per epoca
> Si intende la presentazione, una alla volta, alla rete di tutti i [[Fondamenti#Pattern|Pattern]] del [[Fondamenti#^kbet23|Training Set]].

> [!note] Per iterazione
> Si intende la presentazione, una alla volta, dei [[Fondamenti#Pattern|Pattern]] costituenti un **mini-batch** e il conseguentemente aggiornamento dei pesi.

Invece $n / size_{mb}$ è il numero di iterazioni per epoca: se non intero all'ultima *iterazione* si processano meno [[Fondamenti#Pattern|Pattern]].
> [!warning] Alcuni tool richiedono il numero totale di *iterazioni*
> In questo caso il numero di epoche, non necessariamente intero, si calcola:
> $$
> num_{epoch} = \frac{num_{iter}\cdot size_{mb}}{n}
> $$

### Tarare il mini-batch size
Definire il valore ottimale di $size_{mb}$ non è banale.
> [!note] Se si considera la sola **efficienza**
> Un valore maggiore di $size_{mb}$ aumenta la velocità dell' [[#^zwh7bw|Addestramento]] (meno aggiornamenti del gradiente e processing più efficiente di mini-batch grandi).
> 
> > [!warning] 
> > $size_{mb}$ in modelli di grandi dimensioni è limitato dalla memoria sulla GPU

> [!note] Relativamente alla **generalizzazione**
> I modelli generalizzano maggiormente quando [[Fondamenti#Convergenza|Convergono]] a **flat minima**.
> 
> Mini-batch piccoli o di medie dimensioni sono più **esplorativi** e meno attratti da *sharp minima*, da cui con grandi mini-batch è difficile uscire.

> [!note] $size_{mb}$ e il learning rate $\eta$ non sono *indipendenti*
> In genere con mini-batch più grandi si può usare un learning rate più aggressivo grazie a un effetto *media* più forte nelle correzioni.
> 
> > [!tip] Alcuni propongono un aumento lineare di $\eta$ all'aumentare di $size_{mb}$

