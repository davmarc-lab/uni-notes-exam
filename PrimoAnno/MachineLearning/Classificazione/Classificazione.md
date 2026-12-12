I problemi di classificazione vengono posti in *termini probabilistici*: se tutte le **distribuzioni in gioco** sono note l'approccio Bayesiano costituisce la migliore regola di classificazione possibile.

Sia $V$ uno spazio di [[Fondamenti#Pattern|Pattern]] $d$-dimensionali e $W = \pg{w_1,\,\dots,\,w_s}$ un insieme di $s$ classi disgiunte costituite da elementi di $V$.

> [!definition] Densità di Probabilità Condizionale ^qd7q3i
> Per ogni $x\in V$ e per ogni $w_i\in W$, indichiamo con $\dba{x}{w_i}$ la **densità di probabilità condizionale**, o condizionata, di $x$ data $w_i$, ovvero la densità di probabilità che il prossimo [[Fondamenti#Pattern|Pattern]] sia $x$ sotto l'ipotesi che la sua classe di appartenenza sia $w_i$.

> [!definition] Probabilità a Priori ^bajqih
> Per ogni $w_i\in W$, indichiamo con $P(w_i)$ la **probabilità a priori** di $w_i$, ovvero la probabilità, **indipendente dall'osservazione**, che il prossimo [[Fondamenti#Pattern|Pattern]] da classificare sia di classe $w_i$.
> 
> > [!note]
> > Possono essere estratte dalle percentuali dei *campioni* che nel [[Fondamenti#^kbet23|Training Set]] appartengono alle diverse [[Fondamenti#^6hd444|Classi]], o in caso di assenza di informazioni possono essere poste tutte uguali a zero

> [!definition] Densità di Probabilità Assoluta
> Per ogni $x\in V$ indichiamo con $p(x)$ la **densità di probabilità assoluta** di $x$, ovvero la **densità di probabilità** che il prossimo [[Fondamenti#Pattern|Pattern]] da classificare sia $x$.
> $$
> p(x) = \sum_{i = 1}^s\dba{x}{w_i}\cdot P(w_i) \qquad \text{dove } \sum_{i=1}^sP(w_i) = 1
> $$

> [!definition] Probabilità a Posteriori ^pgqrz3
> Per ogni $w_i\in W$ e per ogni $x\in V$ indichiamo con $\dba{w_i}{x}$ la **probabilità a posteriori** di $w_i$ dato $x$, ovvero la probabilità che avendo osservato il [[Fondamenti#Pattern|Pattern]] $x$, la classe di appartenenza sia $w_i$.
> Per il **teorema di Bayes**:
> $$
> \dba{w_i}{x} = \frac{\dba{x}{w_i}\cdot P(w_i)}{p(x)}
> $$
# Normalizzazione
Per evitare i problemi legati a diversi spazi di variazioni delle **feature**, particolarmente fastidiosi per alcune tecniche, si consiglia di **normalizzare** i [[Fondamenti#Pattern|Pattern]].
> [!definition] Min-Max Scaling
> Per ogni feature $i$-esima si calcolano il massimo $max_i$ e il minimo $min_i$, per poi applicare una trasformazione lineare (**scaling**) che tipicamente mappa $min_i$ a $0$ e $max_i$ a $1$.
> $$
> x' = \frac{\pt{x-min_i}}{\pt{max_i-min_i}}
> $$

> [!definition] Standardization
> Per ogni feature $i$-esima si calcola la **media** $mean_i$ e la **deviazione standard** $stddev_i$ e si trasformano i valori come:
> $$
> x' = \frac{\pt{x-mean_i}}{stddev_i}
> $$
> > [!note] Dopo la trasformazione tutte le feature hanno, sul [[Fondamenti#^kbet23|Training Set]], media $0$ e deviazione standard $1$

> [!tip] Entrambe le tecniche operano sulle singole feature in maniera *indipendente*

> [!warning] Attenzione ^7cy9mk
> I parametri della normalizzazione, come minimi e massimi, si calcolano **solo sul [[Fondamenti#^kbet23|Training Set]]** e la trasformazione si applica a tutti i dati ([[Fondamenti#^kbet23|Training]], [[Fondamenti#^9i1szx|Validation]] e [[Fondamenti#^6f6m26|Test]]).
> 
> Nel caso di [[Fondamenti#K-Fold Cross Validation|K-Fold Cross Validation]] la normalizzazione dovrebbe essere ripetuta $k$ volte.

Una tecnica di **normalizzazione** efficace, ma più costosa, che opera **simultaneamente** su tutte le feature tenendo conto della loro correlazione è la [[Classificazione#Whitening Transform|Whitening Transform]], o **PCA Whitening**.
> [!warning] Molto in voga prima del [[Deep Learning]], ma ora poco utilizzata

## Whitening Transform
L'**ellissoide** corrispondente allo spazio delle feature viene **sfericizzato** a priori e viene in seguito usata la [[Fondamenti#Distanza Euclidea|Distanza Euclidea]].
> [!note] Whitening Transform vs [[Classificazione#Distanza Mahalanobis|Distanza Mahalanobis]]
> La [[Classificazione#Distanza Mahalanobis|Distanza Mahalanobis]] [[Classificazione#Normalizzazione|Normalizza]] ogni componente sulla base della **matrice di covarianza** $\Si$.
> > [!warning] Tiene conto delle correlazioni e pesa maggiormente feature non correlate


![[Pasted image 20261210195759.png|500]]

Da non sottovalutare l'importanza della **correlazione tra features** come aspetto negativo per la [[Fondamenti#Classificazione|Classificazione]]. Infatti, l'utilizzo di feature correlate **riduce** il potere discriminante.
> [!note] Nel caso ideale tutte le feature sono statisticamente indipendenti
> Due feature **altamente discriminanti** se prese individualmente, ma tra loro fortemente correlate, sono nel complesso **meno discriminanti** di una terza feature leggermente più discriminante di ognuna delle precedenti
# Metric Learning
Consiste nell'[[Fondamenti#^p7uys8|Addestramento Supervisionato]] della **metrica**, da utilizzare in una determinata applicazione, dai dati del [[Fondamenti#^kbet23|Training Set]].
L'obiettivo è quello di determinare una trasformazione degli input che:
- **avvicini** [[Fondamenti#Pattern|Pattern]] della stessa [[Fondamenti#^6hd444|Classe]]
- **allontani** [[Fondamenti#Pattern|Pattern]] di [[Fondamenti#^6hd444|Classi]] diverse

La [[Fondamenti#Distanza Euclidea|Distanza Euclidea]] nello spazio originale è:
$$
dist(a,\,b) = \sqrt{\pt{a-b}^t\cdot\pt{a-b}} = \nm{a-b}_2
$$
Un tipico approccio di **metric learning lineare** determina una matrice $G$ che trasforma gli input, e continua ad applicare la [[Fondamenti#Distanza Euclidea|Distanza Euclidea]] agli input trasformati:
$$
dist(a,\,b) = \nm{Ga-Gb}_2
$$
> [!note] Possibile anche un approccio *non lineare*
> $$
> dist(a,\,b) = \nm{G\phi\pt a- G\phi\pt b}_2
> $$
> dove $\phi$ è una funzione **non lineare**.

> [!warning] Vedi [[Fondamenti#Similarità Coseno|Similarità Coseno]] e [[Fondamenti#Distanza Coseno|Distanza Coseno]]
