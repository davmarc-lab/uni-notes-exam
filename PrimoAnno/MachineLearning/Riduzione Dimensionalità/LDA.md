> [!note] Linear Discriminant Analysis

> [!note] Obiettivo
> [[#^xef765|Proiettare]] i dati massimizzando la **separabilità delle classi**, minimizzando la **dispersione interna** a ciascuna classe e massimizzando la **separazione** tra i centroidi delle classi.
> 


Mentre [[PCA]] privilegia le dimensioni che **rappresentano al meglio** un [[Fondamenti#Pattern|Pattern]], **LDA** privilegia le dimensioni che **discriminano** al meglio i [[Fondamenti#Pattern|Pattern]] del [[Fondamenti#^kbet23|Training Set]].

Riduzione di dimensionalità **lineare** e [[Fondamenti#^p7uys8|Supervisionata]] il cui **obiettivo** è quello di **massimizzare** la *separazione tra le classi*.
> [!warning] Al fine della *discriminazione* la soluzione ottimale può essere molto diversa da [[PCA]]
> ![[LDA-1797281184883.webp|231x171]]

Per definire il **criterio di ottimizzazione** di massima separazione tra le classi, sono definite le seguenti **matrici di scattering**:
- **within-class** $S_w$: indica come **i vettori sono sparsi** rispetto al centro delle classi, rispetto alla propria [[Fondamenti#^6hd444|Classe]].
  $$
  S_w = \sum_{s = \vc{1}{n}}{S_i},\qquad S_i = \sum_{x_j | y_j = i}{\pt{x_j - \bar{x_i}}\pt{x_j-\bar{x_i}}^t}
  $$
- **between-class** $S_b$: indica come **i centri delle classi** sono sparsi rispetto al **centro generale** della distribuzione, ovvero **quanto le classi sono sparse**.
  $$
  S_b = \sum_{i = \vc{1}{s}}{n_i \cdot \pt{\bar{x_i} - \bar{x_0}}\pt{\bar{x_i} - \bar{x_0}}^t},\qquad \bar{x_0} = \frac{1}{n}\sum_{i = \vc{1}{s}}{n_i \cdot \bar{x_i}}
  $$


> [!note] Una matrice di scatter si calcola come una *matrice di covarianza* senza normalizzare il numero di [[Fondamenti#Pattern|Pattern]]

Tra i diversi **criteri di ottimizzazione** possibili quello più utilizzato è la **massimizzazione** della quantità:
$$
J_1 = tr\pt{\inv{S_w} S_b} = \sum_{i = \vc{1}{d}}\lb_i
$$
dove $tr$ è la **traccia** (somma degli autovalori) della matrice.

> [!note] Si dimostra che
> Per la **massimizzazione** di $J_1$, lo spazio **LDA** è definito dagli **autovalori** relativi ai primi $k\ \pt{k < n,\, k < s,\, k < d}$ autovalori della matrice $S_w^{-1}S_b$
> > [!warning] Massimo valore di $k$ è $s-1$



