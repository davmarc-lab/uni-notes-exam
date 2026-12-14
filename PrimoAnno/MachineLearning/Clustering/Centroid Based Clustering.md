# K-Means
**K-Means** è un metodo computazionalmente molto semplice e altrettanto semplice da implementare: spesso è la prima scelta per risolvere i problemi.

> [!note] Minimizza implicitamente le distanze dai centroidi
> > [!warning] Richiede in input il numero di cluster $s$
> > Produce buoni risultati a patto di fornire una ragionevole soluzione iniziale e un numero adeguato di classi.

Il tipo di iterazione è iterative e locale, pertanto il metodo può [[Fondamenti#Convergenza|Convergere]] a massimi locali della soluzione, solitamente in pochi passi $< 10$.

Identifica cluster **iper-sferici** nel caso in cui venga utilizzata la [[Fondamenti#Distanza Euclidea|Distanza Euclidea]] come misura di distanza tra i [[Fondamenti#Pattern|Pattern]] o cluster **iper-ellissoidali** nel caso di [[Bayes#Distanza Mahalanobis|Distanza Mahalanobis]].
> [!note] Algoritmo
> 1. Sceglie casualmente $s$ [[Fondamenti#Pattern|Pattern]] da utilizzare come centroidi iniziali
> 2. Assegna ogni [[Fondamenti#Pattern|Pattern]] al cluster per cui è minima la **distanza**
> 3. Calcola i centroidi dei cluster come media dei rispettivi [[Fondamenti#Pattern|Pattern]]
> 4. Torna al punto 2
> > [!tip] I cluster sono modificati iterativamente a seguito del ricalcolo del loro centroide
> 
> L'algoritmo [[Fondamenti#Convergenza|Converge]] quando i centroidi sono **stabili** e quindi le partizioni **non cambiano**.

## Limitazioni
Minimizzando le distanze dai centroidi, non è in grado di identificare cluster dalla forma non sferica.

## Soluzione Iniziale
Diverse varianti per generare buone soluzioni iniziali e determinare il **numero di classi**.
Per minimizzare il **rischi di convergenza** verso minimi locali, l'algoritmo può essere eseguito più volte a partire da soluzioni iniziali diverse:
- random
- prodotte da un diverso metodo euristico
- prodotte da un metodo evoluzionistico (caso di algoritmi genetici)

## Validazione

Le tecniche di **validazione** tendono a valutare a posteriori la *bontà* delle soluzioni prodotte per diversi valori di $s$.
> [!warning] Considerando il criterio di minimizzazione delle distanze dai centroidi, e lasciando k-means con diversi valori di $s$
> È molto facile ottenere valori ridotti di $J_e$ per valori elevati di $s$.
> > [!tip] Possibile soluzione
> > Penalizzare le soluzioni con molti cluster:
> > $$
> > J_e^* = J_e + \text{penalty}\cdot s
> > $$

> [!note] Discontinuità nel grafico
> Un modo più efficace per determinare il **numero ottimale di cluster** è quello di cercare **punti di inflessione**, chiamati **elbow**, nel valore di $J_e$ al variare di $s$.
> > [!tip] 
> > Se i [[Fondamenti#Pattern|Pattern]] formano raggruppamenti evidenti e ben identificabili, dovremmo riscontrare una discontinuità nel grafico di $J_e$ al variare di $s$

> [!note] Silhouette Score
> Un criterio più *oggettivo*, che funziona per **[[Fondamenti#Pattern|Pattern]] sferici** è quello di calcolare il **silhouette score** come media dei **silhouette coefficient** di ciascun [[Fondamenti#Pattern|Pattern]] e scegliere $s$ che lo minimizza:
> $$
> \text{Silhouette Coefficient} = \frac{(b-a)}{\max\pt{a,\,b}}
> $$
> dove $a$ è la **distanza media** intra cluster del [[Fondamenti#Pattern|Pattern]] e $b$ è la distanza tra **il [[Fondamenti#Pattern|Pattern]] e i [[Fondamenti#Pattern|Pattern]] del cluster** a esso più vicino (escluso quello di appartenenza).
> > [!warning] Computazionalmente pesante per grandi dataset

# Fuzzy K-Means
La variante **Fuzzy** del [[Centroid Based Clustering#K-Means|K-Means]] consente ad un [[Fondamenti#Pattern|Pattern]] di appartenere con un certo **grado di probabilità** a diverse classi, con il seguente criterio di **ottimizzazione**:
$$
J_{fuz} = \sum_{i = \vc{1}{s}}\sum_{j = \vc{1}{n}}{\ps{\ba{C_i}{x_j, \Te}}^m \cdot \nm{x_j - \te_i}^2}
$$
dove $\ba{C_i}{x_j, \Te}$ è la **probabilità** che dato il [[Fondamenti#Pattern|Pattern]] $x_j$ e l'insieme $\Te = \pg{\vc{\Te_1}{\Te_s}}$ di **centroidi** che definiscono la soluzione attuale, il **cluster di appartenenza** sia $C_i$.

I **centroidi** si calcolano come **media pesata** rispetto alle probabilità di appartenenza:
$$
\te_i = \frac{\sum_{j = \vc{1}{n}}{\ba{C_i}{x_j, \Te}} \cdot x_j}{\sum_{j = \vc{1}{n}}{\ba{C_i}{x_j, \Te}}}
$$

Le **probabilità di appartenenza** si calcolano come:
$$
\ba{C_i}{x_j, \Te} = \frac{1}{\sum_{k = \vc{1}{s}}{\pt{\frac{\nm{x_j - \te_i}}{\nm{x_j - \te_k}}}^{\frac{2}{m-1}}}}
$$
> [!note] La probabilità di appartenenza è *inversamente proporzionale* alla distanza dal *centro del cluster* (centroide)

> [!tip] $m$ è un parametro che definisce quanto l'appartenenza ai diversi cluster debba essere *sfumata*

> [!warning] Rispetto al [[Centroid Based Clustering#K-Means|K-Means]]
> Questa variante fornisce **a volte** una [[Fondamenti#Convergenza|Convergenza]] più robusta verso la soluzione finale.
> 
> D'altro canto, uno svantaggio è legato al fatto che l'**appartenenza** di un [[Fondamenti#Pattern|Pattern]] a un cluster dipende implicitamente dal numero di cluster, e se questo è specificato in modo incorretto si possono ottenere cattive soluzioni.

# Expectation Maximization
Si ipotizza che i [[Fondamenti#Pattern|Pattern]] siano stati generati da un **mix di** [[Fondamenti#Distribuzione Multinormale|Distribuzioni Gaussiane o Multi-Dimensionali]].
Al termine della **generalizzazione** i [[Fondamenti#Pattern|Pattern]] appaiono come prodotti da un'unica **distribuzione multi-modale**.
> [!warning] Ogni [[Fondamenti#^6hd444|Classe]] ha generato i dati in accordo con una *specifica distribuzione*

> [!note] Obiettivo
> L'obiettivo è **risalire**, a partire dai [[Fondamenti#Pattern|Pattern]] del [[Fondamenti#^kbet23|Training Set]], ai **parametri delle singole [[Fondamenti#Distribuzione Multinormale|Distribuzioni]]** che li hanno generati.
> > [!tip] Si ipotizza nota la forma delle distribuzioni e si assume che siano **tutte dello stesso tipo**
> 

Il caso più frequente è quello di $s$ [[Fondamenti#Distribuzione Multinormale|Distribuzioni Multinormali]] di cui si vogliono stimare i parametri di definizione:
- $s$ **vettori medi**
- $s$ **matrici di covarianza**
- $s$ **coefficienti** $\al$
$$
p\pt{x | \Te} = \sum_{i = \vc{1}{s}}{\al_i \cdot p_i\pt{x|\te_i}}
$$
> [!note] Generato da una singola [[Fondamenti#Distribuzione Multinormale|Gaussiana Multinormale]]

dove $\Te = \pg{\al_1,\,\al_2,\,\dots,\,\al_s,\,\te_1,\,\te_2,\,\dots,\,\te_s}$ è il **vettore di parametri** che definisce il **mix di distribuzioni**, $p_i\pg{\cdot\,|\,\te_i}$ è una [[Fondamenti#Distribuzione Multinormale|Multinormale]] con **parametri** $\te_i$.

## Idea alla Base
La stima dei parametri avviene secondi il criterio generale del **maximum likelihood** (massima verosimiglianza).

> [!definition] Likelihood ^dpf2kx
> Il **likelihood** $\mathcal{L}$ dei parametri $\Te$, dati i [[Fondamenti#Pattern|Pattern]] $\mathcal X$, corrisponde alla **probabilità** di aver ottenuto i [[Fondamenti#Pattern|Pattern]] dati i parametri:
> $$
> \mathcal{L}\pt{\Te\,|\,\mathcal X} = \dba{\mathcal X}{\Te}
> $$

> [!tip] Per semplicità
> Si massimizza il **logaritmo** del [[#^dpf2kx|Likelihood]].

Considerando i [[Fondamenti#Pattern|Pattern]] indipendenti, la probabilità di aver ottenuto i [[Fondamenti#Pattern|Pattern]] del [[Fondamenti#^kbet23|Training Set]] è il **prodotto delle probabilità** delle singole generazioni:
$$
\log{\dba{\mathcal X}{\Te}} = \log{\prod_{j = \vc{1}{n}}{\dba{x_j}{\Te}}} = \sum_{j = \vc{1}{n}}{\log{\pt{\sum_{i = \vc{1}{s}}{\al_i \cdot p_i\pt{x_j\,|\,\te_i}}}}}
$$
> [!warning] Questa massimizzazione è *difficile* a causa della sommatoria nel logaritmo.
> Per eliminare la sommatoria è necessario conoscere di ogni [[Fondamenti#Pattern|Pattern]] $x_j$ del [[Fondamenti#^kbet23|Training Set]] da quale componente $p_i(\cdot)$ della **mixture** è stato generato.

A tal fine si utilizza **EM**: un *approccio iterativo* nato per il calcolo del **maximum [[#^dpf2kx|Likelihood]]** nel caso in cui i dati a disposizione siano incompleti per mancanza di alcuni valori ($\mathcal y$).
Ogni [[Fondamenti#Pattern|Pattern]] **completo** $z_j = \ps{x_j,\,y_j},\, j = \vc{1}{n}$ è costituito da due parti di cui **solo la prima è nota**.

> [!note] L'algoritmo è simile a [[Centroid Based Clustering#Fuzzy K-Means|Fuzzy K-Means]] ma, oltre ai centroidi, si hanno maggiori gradi di libertà nella forma dei cluster che possono essere *ellissoidali*.
> 1. Si calcolano le **expectations**: $\ba{C_k}{x_j,\,\Te[g]}$
> 2. Si calcola la **maximization**: $\al[g+1]_k$, $\mu_k^{g+1}$ e $\Si[g+1]_k$

> [!warning] Le matrici di covarianza *devono* essere *simmetriche* e *definite positive*
> > [!tip] Si utilizzano matrici diagonali

