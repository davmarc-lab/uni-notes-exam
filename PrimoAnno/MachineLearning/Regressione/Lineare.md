Nella [[Regressione]] se la **dipendenza** dei parametri è **lineare** si parla di **regressione lineare**.
# Simple Linear Regression
> [!note] 
> La [[Regressione]] lineare minimizza le **distanze verticali** dall'[[SVM#^y6s7p7|Iperpiano]] e non le [[Fondamenti#Distanza Euclidea|Distanze Euclidee]], come in [[Riduzione Dimensionalità#PCA|PCA]].
> 
> Ciò è conseguenza del fatto che le [[Regressione#^le3hoi|Variabili Indipendenti]] e [[Regressione#^zrorl0|Dipendenti]] non hanno uno **ruolo simmetrico**.
> > [!warning] Nel caso di *nuvole di punti geometrici* le coordinate hanno lo stesso ruolo e [[Riduzione Dimensionalità#PCA|PCA fitting]] è preferibile

Dato un [[Fondamenti#^kbet23|Training Set]] contenente $n$ [[Fondamenti#Pattern|Pattern]] $\vc{\pt{x_1,\,y_1}}{\pt{x_n,\,y_n}}$, e la seguente dipendenza tra [[Regressione#^le3hoi|Variabile Indipendente]] e [[Regressione#^zrorl0|Dipendente]]:
$$
y_i = \al + \bt\cdot x_i+\veps_i
$$
dove:
- $\veps_i$ è l'**errore** di misura incognito del [[Fondamenti#Pattern|Pattern]] $x_i$
- $\al,\,\bt$ sono **parametri** da determinare
la soluzione ai **minimi quadrati (Least Square)** del problema consiste nel determinare l'**equazione della retta**:
$$
f(x) = y = \al +\bt\cdot x
$$
che **minimizza** la somma dei quadrati dei **residui**:
$$
\al[*],\,\bt[*] = \argmin_{\al,\,\bt}\sum_{i = \vc{1}{n}}\pt{f(x) - y_i}^2 = \sum_{i = \vc{1}{n}}{\veps_i}^2
$$

Il problema può essere risolto uguagliando a zero le **derivate parziali** della [[Fondamenti#^haqy47|Funzione Obiettivo]] rispetto ai parametri $\al,\,\bt$ ottenendo le cosiddette **equazioni normali**.
$$
\bt[*] = \frac{\sum_{i = \vc{1}{n}}\pt{x_i-\bar x}\pt{y_i-\bar y}}{\sum_{i = \vc{1}{n}}\pt{x_i-\bar x}^2} \\
\al[*] = \bar y - \bt[*]\bar x
$$
dove $\bar x$ e $\bar y$ sono la **media** degli $x_i$ e $y_i$ rispettivamente.
> [!warning] Necessari almeno due punti, con $x_i$ diverso, altrimenti il *denominatore* si annulla
# Multiple Linear Regression
Generalizzando per [[SVM#^y6s7p7|Iperpiani]], $x\in\Re^d$, per semplicità di trattazione sia $X$ la matrice rettangolare, di dimensione $n\times \pt{d+1}$, ottenuta inserendo sulle righe gli $n$ [[Fondamenti#Pattern|Pattern]] del [[Fondamenti#^kbet23|Training Set]], e avendo cura di inserire a destra una colonna con tutti valori $1$.
$$
X = \begin{bmatrix}
x_{11} & \dots & x_{1d} & 1 \\
x_{21} & \dots & x_{2d} & 1 \\
\dots & \ddots & \vdots & 1 \\
x_{n1} & \dots & x_{nd} & 1 \\
\end{bmatrix}
$$
> [!note] Ogni [[Fondamenti#Pattern|Pattern]] viene rappresentato in riga, seguito da un $1$ per gestire il termine noto del sistema

Siano:
$$
y = \begin{bmatrix}
y_1 \\
\vdots \\
y_n
\end{bmatrix} \qquad \bt = \begin{bmatrix}
\bt_1 \\
\vdots \\
\bt_{d+1}
\end{bmatrix}
$$
i vettori costruiti a partire dai valori della [[Regressione#^le3hoi|Variabile Indipendente]], **uno per ogni [[Fondamenti#Pattern|Pattern]]**, e dai $d+1$ parametri da determinare.

Le relazioni tra [[Regressione#^le3hoi|Variabili Indipendenti]] e [[Regressione#^zrorl0|Dipendenti]] possono essere scritte attraverso l'equazione:
$$
y_i = \sum_{j = \vc{1}{d+1}}x_{ij}\cdot \bt_j \qquad \text{per } i = \vc{1}{n}
$$
> [!note] Forma matriciale
> $$
> y = X\bt
> $$
> > [!warning] Per $n > (d+1)$ sistema di equazioni sovradeterminato

La [[Fondamenti#^haqy47|Funzione Obiettivo]] da minimizzare può essere scritta come:
$$
\nm{y-X\bt}^2
$$

Le **equazioni normali** possono essere ottenute derivando rispetto ai parametri:
$$
\pt{X^tX}\bt[*] = X^ty \Longrightarrow \bt[*] = \pt{X^tX}^{-1}X^ty
$$

> [!warning] 
> Se $n = d+1$ allora la matrice $X$ è quadrata e l'**iperpiano** di regressione **tocca tutti i punti** (**interpolazione**).
> 
> Se $n > d+1$ allora il numero di equazioni è superiore al numero di *incognite*, **sistema sovradeterminato**, e l'**iperpiano approssima i punti**.

# Accuratezza di Predizione
> [!definition] RMSE
> È la radice quadrata del criterio **MSE**, Mean Square Error:
> $$
> RMSE = \sqrt{\frac{1}{N}\sum_{i = \vc{1}{N}}\pt{pred_i - true_i}^2}
> $$
> > [!note] Implicito nell'ottimizzazione **least square** del [[Lineare#Simple Linear Regression|Modello Lineare]].

> [!definition] MAE ^09nxm9
> Il **Mean Absolute Error** è più robusto di MSE rispetto ad **outliers** (dati non affidabili con ampi scostamenti), mantenendo l'unità di misura.
> $$
> MAE = \frac{1}{N}\sum_{i = \vc{1}{N}}\ab{pred_i - true_i}
> $$
> > [!note] 

> [!definition] MAPE ^zdq712
> Il **Mean Absolute Precentage Error** è una variante del [[#^09nxm9|MAE]] dove la penalizzazione dipende dallo scostamento percentuale rispetto alla grandezza dei [[Fondamenti#Pattern|Pattern]].
> $$
> MAPE = \frac{1}{N}\sum_{i = \vc{1}{N}}\ab{\frac{pred_i - true_i}{true_i}}
> $$
> > [!note] Variazione relativa

> [!definition] R2
> **R Squared** o **coefficiente di determinazione** è un indicatore statistico, con valori tra $0$ e $1$, che indica quanto il **modello lineare** *fitta* i dati: spiega la varianza della [[Regressione#^zrorl0|Variabile Dipendente]].
> $$
> R^2 = 1 - \frac{SS_{res}}{SS_{tot}}
> $$
> > [!warning] Poco utilizzato
> > Vale soltanto per [[Lineare|Regressione Lineare]]

# Variabile Indipendente Non Lineare
È possibile utilizzare la [[Lineare|Regressione Lineare]] per **approssimare** i dati con curve e superfici (funzioni non lineari).
> [!note] L'importate è che la *funzione di regressione* sia *lineare* rispetto ai *parametri*

> [!example] Una matrice contenente elementi non lineari ma è possibile usare metodi lineari per trovarli, oppure sono presenti variabili già precalcolate

