> [!definition] Clustering ^d2hofd
> Con il termine **clustering** si denota una famiglia di metodi [[Fondamenti#^xri2zl|Non Supervisionati]] in grado di individuare **raggruppamenti intrinseci** di [[Fondamenti#Pattern|Pattern]] nello spazio multidimensionale, e di definire in corrispondenza di tali raggruppamenti le [[Fondamenti#^6hd444|Classi]].

> [!warning] Il problema è molto complesso (NP hard)
> Determinare la soluzione ottima con ricerca esaustiva è possibile solo nei casi semplici (pochi [[Fondamenti#Pattern|Pattern]]).

> [!tip] Quante soluzioni?
> Dati $n$ [[Fondamenti#Pattern|Pattern]], assumendo di conoscere $s$, il numero di soluzioni, è dell'ordine di $\frac{s^n}{s!}$ (numero di **Stirling**).
> 
> Se $s$ non è noto, il numero di soluzioni è dato dal numero di **Bell**, ottenibile sommando i casi precedenti per tutti i valori di $s$ da $1$ a $n$.

# Criteri
Un **criterio** descrive cosa si vuole ottenere specificando il grado di ottimalità di ogni soluzione ammissibile.

La maggior parte dei criteri di [[#^d2hofd|Clustering]] sono definiti sulla base di due osservazioni:
- i [[Fondamenti#Pattern|Pattern]] all'interno dello stesso **cluster** devono essere tra loro più simili rispetto a [[Fondamenti#Pattern|Pattern]] appartenenti a cluster diversi
- i cluster sono costituiti da **nuvole di punti** a densità relativamente elevata separate da zone dove la densità è più bassa

Tra i diversi criteri possibili:
- **minimizzazione distanze dei centroidi**: minimizza la somma dei **quadrati delle distanze** dei [[Fondamenti#Pattern|Pattern]] $x$ dai centroidi delle classi
  $$
  J_e = \sum_{i = \vc{1}{s}}\sum_{x\in C_i}\nm{x-\bar{x_i}}^2,\qquad \bar{x_i} = \frac{1}{n_i}\sum_{x\in C_i} x
  $$
  dove $C_i$ è l'$i$-esimo cluster, $n_i$ il numero di [[Fondamenti#Pattern|Pattern]] che contiene e $\bar{x_i}$ il suo centroide.
> [!warning] È un buon criterio per cluster a simmetria radiale
> Ma penalizza forme allungate o cluster innestati.

- **minimizzazione distanze intra-classe**:
  $$
  J_e = \sum_{i = \vc{1}{s}}n_i\cdot \bar{s_i},\qquad \bar{s_i} = \frac{1}{n_i}\sum_{x\in C_i}f_s\pt{x,\,C_i}
  $$
  dove $f_s\pt{s,\,C_i}$ è una misura di distanza tra $x$ e il **cluster** cui appartiene. Ad esempio:
  1. $f_s\pt{x,\,C_i} = \frac{1}{n_i}\sum_{x'\in C_i}\nm{x-x'}^2$
     criterio simile alla **minimizzazione delle distanze dai centroidi**.
  2. $f_s\pt{x,\,C_i} = \min_{x'\in C_i}\nm{x-x'}^2$
     **non penalizza cluster allungati**, infatti affinché assuma un valore ridotto è sufficiente un punto vicino
# Algoritmi
Gli algoritmi forniscono una **procedura algoritmica** per determinare soluzioni che lo ottimizzano.

Le principali famiglie di algoritmi sono:
- [[Clustering Gerarchico]]: attraverso operazioni tipicamente **bottom-up** che aggregano [[Fondamenti#Pattern|Pattern]] in base a una misura di distanza, si organizzano i dati in struttura ad albero
- [[Centroid Based Clustering]]: attraverso metodi iterativi si individuano cluster cercando di **minimizzare** la distanza dai [[Fondamenti#Pattern|Pattern]] dei centroidi dei cluster cui appartengono
- **criterio basato sulla densità**: i cluster individuati sono regioni connesse in aree ad elevata densità

Inoltre:
> [!note] Clustering Hard (esclusivo)
> Un [[Fondamenti#Pattern|Pattern]] è assegnato in modo esclusivo ad un solo cluster

> [!note] Clustering Soft (fuzzy)
> I [[Fondamenti#Pattern|Pattern]] appartengono ai diversi cluster con un certo grado di appartenenza.
> 
> È  più efficace nel gestire [[Fondamenti#Pattern|Pattern]] vicino al bordo di due o più clusters e outliers.
> > [!warning] L'assegnazione può diventare esclusiva scegliendo, per ogni [[Fondamenti#Pattern|Pattern]], il cluster vero cui il grado di appartenenza è massimo

