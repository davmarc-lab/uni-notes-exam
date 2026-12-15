> [!note] Principal Component Analysis

> [!note] Obiettivo
> [[#^xef765|Proiettare]] i dati in uno spazio ridotto **preservando al massimo** l'informazione, ovvero **preservando al massimo** la **varianza globale** individuando come nuovi assi gli **autovettori** della matrice di covarianza associati ai $k$ autovalori più grandi



Esegue un **mapping** lineare con l'obiettivo di **preservare** al massimo l'informazione dei [[Fondamenti#Pattern|Pattern]].

Dato un [[Fondamenti#^kbet23|Training Set]] $TS = \pg{x_i \in \Re^d,\,i = \vc{1}{n}}$, siano:
$$
\begin{align}
&\bar x = \frac{1}{n}\sum_{i = \vc{1}{n}}x_i \\
&\Si = \frac{1}{n-1}\sum_{i = \vc{1}{n}}\pt{x_i-\bar x}\cdot\pt{x_i-\bar x}^t
\end{align}
$$

 il **vettore medio** $\bar x \in \Re^d$ e la **matrice di covarianza** $\Si \in \Re^{d\times d}$.

Lo spazio $k$ dimensionale $S_{\bar x,\,\Phi_k}$ è **univocamente definito** dal **vettore medio** e dalla **matrice di proiezione** $\Phi_k\in \Re^{d\times k}$, le cui *colonne* sono costituite dagli **autovettori** di $\Si$ corrispondenti ai $k$ più grandi **autovalori**:
$$
\Phi_k = \ps{\vc{\vphi_{i1}}{\vphi_{ik}}} \qquad \text{con } \lb_{i1} \ge \lb_{i2} \ge \cdots \ge \lb_{ik} \ge \cdots \ge \lb_{id}
$$
con $\vphi[r]_i$ *autovettore* di $\Si$ corrispondente all'*autovalore* $\lb_{ir}$, $r = \vc{1}{d}$.

> [!note] $\vphi_{i1}$ indica la *direzione* di maggior varianza nel [[Fondamenti#^kbet23|Training Set]]
> > [!definition] Componenti Principali ^zuqzkv
> > I primi $k$ **autovettori** sono detti **componenti principali**.


> [!definition] Proiezione ^xef765
> La **proiezione** di un [[Fondamenti#Pattern|Pattern]] sullo spazio PCA determinato, è la **proiezione geometrica** di un vettore sull'[[SVM#^y6s7p7|Iperpiano]] che definisce lo spazio.
> > [!note] La vera proiezione geometrica è un vettore che ha la stessa dimensionalità del vettore originale
> > Mentre in questo contesto si indica con **proiezione** il vettore ridotto nello spazio PCA.
> 
> Matematicamente ottenuta come **prodotto** della **matrice di proiezione trasposta** per il [[Fondamenti#Pattern|Pattern]] al quale è preventivamente **sottratta la media**.
> ![[PCA-1797279609185.webp|369x164]]

> [!definition] Retro-proiezione
> Dato un vettore nello spazio PCA, la sua **retro-proiezione** verso lo spazio originale si ottiene **moltiplicando** il **vettore** per la **matrice di proiezione** e sommando il **vettore medio**.
> > [!note] Questa trasformazione *non sposta* spazialmente il vettore
> > Esegue un cambiamento di coordinate che ne permette la codifica in termini delle $d$ componenti dello spazio originale

# Scelta di $k$
Quando l'obiettivo è quello di **scartare** informazioni inutili e dati correlati, *mantenendo gran parte del contesto informativo* si può scegliere $k$ nel seguente modo: fissata una percentuale $t$ del contenuto informativo che si vuole preservare, si sceglie il **minimo** valore di $k$ per cui la somma dei più [[#^zuqzkv|Grandi k Autovalori]], rispetto alla somma di tutti gli **autovalori**, è maggiore o uguale a $t$.

Considerando gli **autovalori** ordinati in ordine decrescente:
$$
k = \argmin_z{\pg{\frac{\sum_{i = \vc{1}{z}}\lb_i}{\sum_{i = \vc{1}{d}}\lb_i}} \ge t}
$$

> [!tip] Gli autovalori denotano la varianza lungo i diversi assi
> Il rapporto indica la varianza **conservata** rispetto alla **varianza totale**.


> [!note] BASTA??
> Manca calcolo PCA in Pratica
# Whitening
È una tecnica di [[Classificazione#Normalizzazione|Pre-Normalizzazione]] dei dati che:
- **rimuove** le correlazioni tra le dimensioni, ruotando la nuvola di punti per allineare gli **assi di variazione** principale degli autovettori agli assi cartesiani
  ![[PCA-1797280946986.webp|340x104]]
- **sfericizza** l'ellissoide, uniformando le varianze a $1$ lungo tutti gli assi
  ![[PCA-1797280971448.webp|340x104]]
Dopo aver [[#^xef765|Proiettato]] i [[Fondamenti#Pattern|Pattern]] sullo spazio **PCA**, definito dalle [[#^zuqzkv|Componenti Principali]], è sufficiente **dividere ogni dimensione** per la **radice quadrata dell'autovalore** corrispondente (**deviazione standard**).