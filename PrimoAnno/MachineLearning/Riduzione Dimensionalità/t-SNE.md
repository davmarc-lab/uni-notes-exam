> [!note] $t$-distributed Stochastic Neighbor Embedding

Specificatamente ideata per ridurre dimensionalità a $2$ o $3$ dimensioni per poter **visualizzare** dati multidimensionali.

È una tecnica **non lineare** e [[Fondamenti#^xri2zl|Non Supervisionata]] per la riduzione di dimensionalità, rappresenta, insieme a [[t-SNE#UMAP|UMAP]], lo stato dell'arte per la **visualizzazione 2D o 3D** di dati **multidimensionali**.
> [!note] Anche [[PCA]] con $k = 2$ o $k = 3$ può essere utilizzata per tale scopo
> Ma dati con **distribuzioni** spiccatamente **non [[Fondamenti#Distribuzione Multinormale|Multinormali]]** non possono essere *efficacemente* ridotti attraverso un **mapping lineare**.

# UMAP
È una tecnica **non lineare e [[Fondamenti#^xri2zl|Non Supervisionata]]** simile a **t-SNE**. Come per t-SNE, UMAP preserva le distanze locali ed è in grado di individuare **cluster** di dati **localmente connessi**.

> [!note] Ha maggiore capacità di preservare la struttura globale dei vluster
> - **t-SNE** può visualizzare cluster vicini o lontani indipendentemente dalla loro similarità nello spazio originale
> - **UMAP** *preserva meglio* anche le **distanze inter-cluster**
> ![[t-SNE-1797282158246.webp|535x317]]
