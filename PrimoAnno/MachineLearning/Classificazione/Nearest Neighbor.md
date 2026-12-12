Data una metrica $dist(\cdot)$ nello spazio multidimensionale, come la [[Fondamenti#Distanza Euclidea|Distanza Euclidea]], il classificatore **Nearest Neighbor**, letteralmente *il più vicino tra i vicini*, classifica un [[Fondamenti#Pattern|Pattern]] $x$ con la stessa [[Fondamenti#^6hd444|Classe]] dell'elemento $x'$ ad esso più vicini nel [[Fondamenti#^kbet23|Training Set]]:
$$
dist(x,\,x') = \min_{x_i\in TS}\pg{dist(x,\,x_i)}
$$
> [!note] 
> Invece di derivare dai dati le [[Classificazione#^qd7q3i|Distribuzioni Condizionali]] delle [[Fondamenti#^6hd444|Classi]] per poi fa uso della [[Bayes|Regola di Bayes]] per la classificazione, questo classificatore cerca in modo **pragmatico** di massimizzare direttamente la [[Classificazione#^pgqrz3|Probabilità a Posteriori]]; infatti se $x'$ è molto vicino a $x$ è lecito supporre che:
> $$
> \dba{w_i}{x} \approx \dba{w_i}{x'}
> $$
> > [!tip] 
> > Si può dimostrare che la probabilità di errore $P$ della regola sopra, non è mai peggiore del doppio del **minimo errore possibile** $P^*$ (quello [[Bayes|Bayesiano]]).
> > > [!warning] Nella pratica
> > > Questo non significa però che l'[[Bayes|Approccio Bayesiano]] fornisca sempre risultati migliori di nearest neighbor: se la stima delle **densità condizionali** è poco accurata i risultati del [[Bayes|Classificatore Bayesiano]] possono essere peggiori.

# K-Nearest Neighbor ($k$-NN)
La regola $k$-Nearest Neighbor determina i $k$ elementi più vicini al [[Fondamenti#Pattern|Pattern]] $x$ da classificare, $k$ è un [[Fondamenti#^ilmvgm|Iperparametro]], ogni [[Fondamenti#Pattern|Pattern]] tra i $k$ vicini **vota** per la [[Fondamenti#^6hd444|Classe]] cui esso stesso appartiene.
Il [[Fondamenti#Pattern|Pattern]] $x$ viene assegnato alla [[Fondamenti#^6hd444|Classe]] che ha ottenuto il **maggior numero di voti**.
![[Pasted image 20261210184544.png|300]]

>[!quote] 
> Nella figura il classificatore $5$-NN, assegna $x$ alla classe nera in quanto ha ricevuto $3$ voti su $5$.
> > [!tip] Nel caso di $2$ classi è bene scegliere $k$ dispari per evitare pareggi

Per [[Fondamenti#^kbet23|Training Set]] infiniti la regola di classificazione $k$-NN si **dimostra migliore** di $1$-NN e all'aumentare di $k$ l'errore $P$ [[Fondamenti#Convergenza|Converge]] all'errore [[Classificazione#Classificatore di Bayes|Bayesiano]].
> [!warning] Nella pratica
> Avendo [[Fondamenti#^kbet23|Training Set]] limitati, aumentare $k$ significa estendere l'ipersfera di ricerca andando a sondare la [[#^pgqrz3|Probabilità a Posteriori]] **lontano dal punto di interesse**.
> > [!tip] Il valore di $k$, solitamente $< 10$, deve essere determinato su un [[Fondamenti#^9i1szx|Validation Set]] separato.

## K-NN e Confidenza di Classificazione
Da un [[Classificazione#K-Nearest Neighbor ($k$-NN)|Classificatore K-NN]] risulta piuttosto semplice estrarre una **confidenza** probabilistica circa la classificazione eseguita.
Siano:
$$
\ps{\vc{v_1}{v_s}},\qquad \sum_{i=1}^sv_i = k
$$
i **voti** ottenuto dal [[Fondamenti#Pattern|Pattern]] $x$, allora le **confidenze** possono essere semplicemente ottenute dividendo per i $k$ voti ottenuti:
$$
\ps{\vc{\frac{v_1}{k}}{\frac{v_s}{k}}}
$$
# NN e Complessità Computazionale
L'utilizzo di un classificatore [[Nearest Neighbor|NN]] o [[#K-Nearest Neighbor ($k$-NN)|K-NN]] nel caso di [[Fondamenti#^kbet23|Training Set]] di **elevate dimensioni** può diventare problematico:
- è necessario **memorizzare** tutti i [[Fondamenti#Pattern|Pattern]] del [[Fondamenti#^kbet23|Training Set]]
- per ogni classificazione è necessario **calcolare la distanza** del [[Fondamenti#Pattern|Pattern]] da classificare da tutti i [[Fondamenti#Pattern|Pattern]] del [[Fondamenti#^kbet23|Training Set]] e ordinare, parzialmente, le distanze per ottenere le più piccole

> [!tip] Le tecniche di editing/condensing possono alleviare questo problema
> Ma quando l'efficienza è importante è consigliabile indicizzare i dati attraverso **strutture spaziali** (come **kd-tree**) che consentono di individuare i vicini senza effettuare una scansione esaustiva.

# NN e Prototipi di Classi
Talvolta nella [[Nearest Neighbor|NN]], invece di **mantenere tutti i [[Fondamenti#Pattern|Pattern]]** del [[Fondamenti#^kbet23|Training Set]] e calcolare la distanza da ciascuno di essi, si preferisce selezionare/derivare da essi uno o più **prototipi** per ciascuna classe e utilizzare questi ultimi per la classificazione come se fossero i soli elementi del [[Fondamenti#^kbet23|Training Set]].

Queste tecniche prendono il nome di:
> [!definition] Editing
> Quando si cancellano solo [[Fondamenti#Pattern|Pattern]] dal [[Fondamenti#^kbet23|Training Set]], senza derivarne di nuovi

> [!definition] Condensing
> Se i prototipi non appartenevano al [[Fondamenti#^kbet23|Training Set]] e sono stati derivati

> [!note] Vantaggi
> - non è necessario calcolare un elevato *numero di distanze*
> - i prototipi sono spesso più **affidabili e robusti** di [[Fondamenti#Pattern|Singoli Pattern]]

Un singolo prototipo di classe può essere **derivato** come **vettore medio** dei vettori di quella [[Fondamenti#^6hd444|Classe]] nel [[Fondamenti#^kbet23|Training Set]].
> [!tip] Processi di vector quantization o [[Fondamenti#^m0d08z|Clustering]] consentono di ottenere più prototipi per ogni [[Fondamenti#^6hd444|Classe]]

# NN e Metriche
> [!note] Il comportamento di [[#K-Nearest Neighbor ($k$-NN)|K-NN]] è strettamente legato alla funzione distanza adottata

La [[Fondamenti#Distanza euclidea|Distanza Euclidea]] è sicuramente la metrica più spesso utilizzata.

> [!note] Nella pratica
> Prima di adottare la [[Fondamenti#Distanza Euclidea|Distanza Euclidea]] è bene valutare lo spazio di variazione delle componenti, o **feature**, e la presenza di eventuali **forti correlazioni** tra le stesse