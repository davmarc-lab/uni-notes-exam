Nei problemi di [[Classificazione]] [[Fondamenti#^p7uys8|Supervisionata]] ad ogni [[Fondamenti#Pattern|Pattern]] $x_i$ del [[Fondamenti#^kbet23|Training Set]] è associata un etichetta $y_i$; l'obiettivo del training è l'**apprendimento di un mapping** dallo spazio dei [[Fondamenti#Pattern|Pattern]] a quello discreto delle etichette.

Nella **regressione** i valori $y_i$ sono [[Fondamenti#^ed2rux|Numerici]] e continui in $\Re$, e l'obiettivo del training è l'apprendimento di una funzione $f(x) \to y$, dove $f$ è controllata da un insieme di parametri: se la **dipendenza** dei parametri è *lineare* la regressione si definisce [[Lineare]], mentre se la dipendenza *non è lineare* si definisce [[Non Lineare]].

> [!definition] Variabile Indipendente ^le3hoi
> Nella **regressione** la variabile $x$ viene chiamata **variabile indipendente**.
> > [!note] Si assume sia *esatta*

> [!definition] Variabile Dipendente ^zrorl0
> Nella **regressione** la variabile $y$ viene chiamata **variabile dipendente**
> > [!note] Si assume sia *affetta da errore*

# Riassunto Finale
Per i problemi di [[Fondamenti#^9xduv1|Regressione]] di piccole-medie dimensioni:
- il modello [[Lineare]], rispetto ai parametri, risolto tramite **least square**, con fattorizzazione **SVD**, è l'approccio più semplice che costituisce una sorta di **baseline**
- un modello [[Non Lineare]] **rispetto alla variabile indipendente**, ma lineare rispetto ai parametro, può essere un'ottima seconda scelta perché coniuga semplicità e flessibilità
- quando necessari, [[Non Lineare#Support Vector Regressor|SVR]], [[Non Lineare#Random Forest Regressor|Random Forest Regressor]] e [[Non Lineare#Gradient Boosting Regressor Tree|Gradient Boosting Regressor Tree]] sono valide alternative.
  > [!note] I metodi *basati su alberi* sono la prima scelta per *dati tabellari* eterogenei, mentre [[Non Lineare#Support Vector Regressor|SVR]] meglio per modelli fenomeni fisici continui

- se la dipendenza tra [[#^zrorl0|Variabile Dipendente]] e [[#^le3hoi|Indipendente]] è nota, ma **non lineare** rispetto ai parametri, l'ottimizzazione numerica con **Gauss-Newton** è la prima scelta

> [!warning] Per problemi di grandi dimensioni
> L'approccio **iterativo Gradient Descent** utilizzato in combinazione con [[Reti Neurali]] è spesso preferibile per motivi di trattabilità numerica e complessità computazionale.
> 

> [!note] Nell'ambito del [[Deep Learning]]
> Reti Neurali addestrate con **gradient descent** sono state utilizzate con successo per risolvere problemi di [[Fondamenti#^9xduv1|Regressione]] di enormi dimensioni come la stima della posizione di un oggetto in un'immagine:
> - la [[#^le3hoi|Variabile Indipendente]] è un'immagine
> - la [[#^zrorl0|Variabile Dipendente]] la **bounding box** dell'oggetto

