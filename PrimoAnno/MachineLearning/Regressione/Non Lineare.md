Nel caso di **dipendenza non lineare**, oppure **dipendenza nota**, del modello dai parametri non esiste soluzione **least square** in forma chiusa.


> [!warning] Dipendenza Nota
> Se la **dipendenza** è **nota** si possono applicare tecniche iterative di **ottimizzazione numerica**:
> - **Gradient Descent**, metodo del primo ordine che esegue i passi in direzione del **gradiente**
> - **Gauss-Newton**, metodo del secondo ordine che richiede la **stima Hessiana**

> [!warning] Dipendenza Non Nota
> Quando la **dipendenza** tra la [[Regressione#^le3hoi|Variabile Indipendente]] e [[Regressione#^zrorl0|Dipendente]] **non è nota** il problema può essere approcciato provando e validando sia il **modello lineare**, sia modelli **non lineari** via via più complessi.
> 
> Per alcune tecniche di [[Classificazione]] esiste una variante per problemi di [[Regressione]]:
> - **Support Vector Regressor**
> - **Random Forest Regressor**
> - **Gradient Boosting Regressor Trees**

> [!note] Vantaggi modelli non lineari
> - maggiore **flessibilità**, più grandi libertà del modello
> - controllo della **complessità della soluzione**
> - possibilità di utilizzare **loss alternative** rispetto a MSE, tipo [[Lineare#^09nxm9|MAE]], [[Lineare#^zdq712|MAPE]]

# Support Vector Regressor
Rispetto alla [[SVM|Classificazione]], dove si volevano spingere i [[Fondamenti#Pattern|Pattern]] delle due classi oltre al [[SVM#^w9qwt3|Margine]], qui si **inverte** la logica: nella **fascia media** del [[SVM#^w9qwt3|Margine]] deve ricadere il maggior numero di [[Fondamenti#Pattern|Pattern]] del [[Fondamenti#^kbet23|Training Set]].
![[Non Lineare-1797259855280.webp|460x196]]

> [!note] 
> L'approssimazione può essere **lineare** o non.
> 
> L'[[Fondamenti#^ilmvgm|Iperparametro]] $C$ e i regolarizzatori del **kernel** usato permettono il controllo dell'[[Fondamenti#Overfitting|Overfitting]], e di mantenere il regressore sufficientemente **smoothed**.

# Random Forest Regressor
Stessa logica di [[Multiclassificatori#Random Forest|Creazione della Foresta]] con **doppio [[Fondamenti#^xyutfg|Bagging]]** su **feature** e [[Fondamenti#Pattern|Pattern]], ma con [[Multiclassificatori#Apprendimento di un Albero CART|Alberi CART]] usati come **regressori**.

In questo caso ogni nodo predice un valore pari alla media delle $y$ dei [[Fondamenti#Pattern|Pattern]] ad esso appartenenti, e la regola di suddivisione indotta dalla coppia (feature, soglia) minimizza l'MSE delle $y$ nei due modi figli.
![[Non Lineare-1797260107678.webp|459x161]]
> [!note] Produce un'approssimazione costante a tratti
> L'[[Fondamenti#^ilmvgm|Iperparametro]], **massima profondità** degli alberi, è il principale regolarizzante dell'[[Fondamenti#Overfitting|Overfitting]].

# Gradient Boosting Regressor Tree
È tecnica di [[Fondamenti#^8aqvl1|Boosting]] che aggiunge iterativamente nuovi **regression trees** addestrati sui **residuali**, ovvero le differenze tra le $y$ e le **predizioni prodotte dai predecessori**. Il [[Multiclassificatori|Multiclassificatore]] si ottiene sommando i contributi dei singoli regressori.
![[Non Lineare-1797261958823.webp|421x427]]
> [!warning] Ogni volta fitto i residuali di errore, ovvero i punti non ancora gestiti correttamente

> [!note] I residuali corrispondono ai *gradienti* dei dati

> [!tip] I modelli sono dei **regressori** e soltanto alla fine si applica una **funzione** che mappa il **valore continuo** ottenuto in una [[Fondamenti#^6hd444|Classe]]


