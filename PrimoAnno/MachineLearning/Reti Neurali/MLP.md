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

> [!note] Addestramento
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
