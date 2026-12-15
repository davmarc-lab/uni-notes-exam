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

> [!note] Training
> L'addestramento di una [[Reti Neurali#^c9wi6e|Rete Neurale]] consiste nel **determinare il valore dei psei** $w$ che determinano il **mapping desiderato** tra input e output.

# Backpropagation
