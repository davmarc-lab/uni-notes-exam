L'obiettivo dei metodi per **ridurre la dimensionalità**, a differenza di [[SVM]] dove viene aumentata, è quello di eseguire un **mapping** dallo spazio iniziale $\Re^d$ a uno spazio di **dimensione inferiore** $\Re^k$, $k < d$.

> [!note] Può essere vista come una forma di compressione
> L'obiettivo è **scartare le informazioni non rilevanti** o **meno rilevanti** per il problema di interesse:
> - **allevia problemi** collegati alla **curse of dimensionality**, dove operare in spazi ad elevata dimensionalità, a causa del fatto che i [[Fondamenti#Pattern|Pattern]] sono molto sparsi, richiede ingenti moli di dati per l'addestramento
> - operare in spazi più piccoli **rende più semplice** addestrare algoritmi di **machine learning** 

> [!warning] Ridurre la dimensionalità non significa mantenere alcune dimensioni
> Ma **combinare** le dimensioni in modo opportuno

Le più note tecniche sono:
- [[PCA]], mapping **lineare** con trasformazione [[Fondamenti#^xri2zl|Non Supervisionata]]
- [[LDA]], mapping **lineare** con trasformazione [[Fondamenti#^p7uys8|Supervisionata]]
- [[t-SNE]], trasformazione **non lineare** [[Fondamenti#^xri2zl|Non Supervisionata]]
