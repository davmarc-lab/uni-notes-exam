# Softmax
Se nel livello di output si utilizza come [[Reti Neurali#^yiv4w3|Funzione di Attivazione]]:
- [[Reti Neurali#^jwk5kw|Tanh]] i valori di uscita sono nell'intervallo $\ps{-1\,\dots\, 1}$, e quindi non sono **probabilità**
- [[Reti Neurali#^mv1d8v|Sigmoide]] i valori di uscita sono compresi nell'intervallo $\ps{0\,\dots\, 1}$, ma non abbiamo nessuna garanzia che la somma sui [[Reti Neurali#^yx8m9l|Neuroni]] di uscita sia $1$.
  $$
  \sum_{i = \vc{1}{s}}z_i \ne 1
  $$

Quando una [[Reti Neurali#^c9wi6e|Rete Neurale]] è utilizzata come [[Multiclassificatori|Classificatore Multiclasse]], l'impiego della [[Reti Neurali#^yiv4w3|Funzione di Attivazione]] **softmax** consente di trasformare i valori di $net$ prodotti dall'ultimo livello della rete in probabilità delle classi.
Il livello di attivazione $net_k$ dei singoli neuroni dell'ultimo livello si calcola nel modo consueto, ma come [[Reti Neurali#^yiv4w3|Funzione di Attivazione]] per il neurone $k$-esimo si utilizza:
$$
z_k = f(net_k) = \frac{e^{net_k}}{\sum_{i = \vc{1}{s}} e^{net_i}}
$$

> [!note] I valori $z_k$ prodotti possono essere interpretati come probabilità delle classi
> L'esponenziale, utile nella combinazione con [[Approfondimenti#Cross Entropy Loss|Cross Entropy Loss]], interpreta i valori $net$ come **unnormalized log probabilities** delle classi

# Cross Entropy Loss
Per un problema di [[Multiclassificatori|Classificazione Multiclasse]] si utilizza la **Cross Entropy** come **loss function**.
Ha due distribuzioni discrete $p$ e $q$ ed è definita da:
$$
H\pt{p,\,q} = -\sum_v{p\pt v \cdot \log{\pt{q\pt v}}}
$$
dove:
- $p$ è il vettore **target**
- $q$ p il vettore di **output** della rete

> [!warning] Il valore minimo di $H$ si ha quando il vettore target coincide con l'output
> Inoltre gli output forniti da [[Approfondimenti#Softmax|Softmax]] e [[Reti Neurali#^mv1d8v|Sigmoide]] non valgono mai $0$

## One Hot Target
Quando il vettore target per $x$ assume la forma **one-hot**, tutti $0$ tranne un $1$ per la classe corretta $g$:
$$
t = \ps{\vc{0}{1},\,\dots}
$$

allora:
$$
J\pt{w,\,x} \equiv H\pt{t,\,z} = -\log{\pt{z_g}}
$$

> [!note] 
> Se $z_g$ è ottenuta con [[Reti Neurali#^yiv4w3|Funzione di Attivazione]] [[Approfondimenti#Softmax|Softmax]], allora:
> $$
> J\pt{w,\,x} = -\log{\pt{\frac{e^{net_g}}{\sum_{c = \vc{1}{s}}{e^{net_c}}}} = -net^g + \log{\sum_{c = \vc{1}{s}}e^{net_c}}}
> $$

## Loss Function per [[Classificazione]]
> [!note] [[Multiclassificatori|Classificazione Multiclasse]]
> Utilizzare la [[Reti Neurali#^yiv4w3|Funzione di Attivazione]] [[Approfondimenti#Softmax|Softmax]] nel livello finale e [[Approfondimenti#Cross Entropy Loss|Cross Entropy]] come loss. Se i target vector $t$ **non** assumono la forma [[Approfondimenti#One Hot Target|One Hot]], come in casi di incertezza sulla classe corretta, è possibile utilizzare **soft target**, con singoli valori tra $0$ e $1$ e **somma** a $1$.


> [!note] [[Classificazione|Classificazione Binaria]]
> È possibile ricadere nel caso [[Approfondimenti#One Hot Target|One Hot]], ma risulta preferibile **utilizzare un solo neurone di uscita** che codifica la probabilità della sola **prima classe**. A tal fine si utilizza la [[Reti Neurali#^yiv4w3|Funzione di Attivazione]] [[SVM#Sigmoid|Sigmoid]] che produce valori in $\ps{0\,\dots\,1}$ per il primo neurone.
> 
> La [[Classificazione#Normalizzazione|Normalizzazione]] a $1$ della probabilità delle due classi è implicita nella semplificazione della [[Approfondimenti#Cross Entropy Loss|Cross Entropy]] adottata.
> > [!warning] Con un solo neurone $t$, $z$ sono valori scalari in $\ps{0\,\dots\,1}$
> > $$
> > H(t,\,z) = -\pt{t\log\pt{z} ì \pt{1-t}\log\pt{1-z}}
> > $$

Un caso particolare è la [[Classificazione]] **multi-label** dove un [[Fondamenti#Pattern|Pattern]] può appartenere a più [[Fondamenti#^6hd444|Classi]]. In questo caso ogni uscita è in $\ps{0\,\dots\,1}$ ma deve **essere rilassato** il vincolo di somma a $1$ per gli output.
> [!tip] Si può ottenere come estensione della [[Classificazione|Classificazione Binaria]] utilizzando [[Reti Neurali#^yiv4w3|Attivazioni]] [[SVM#Sigmoid|Sigmoid]] e sommando $(t,\,z)$ su più neuroni

## Loss Function per [[Regressione]]
Si considera un problema di [[Regressione]] dove le variabili [[Regressione#^le3hoi|Indipendenti]] e [[Regressione#^zrorl0|Dipendente]] sono vettori, si affronta un problema di [[Lineare#Multiple Linear Regression|Multivariate Multiple Regression]].
La [[Reti Neurali#^c9wi6e|Rete Neurale]] è in grado di trovare un **mapping** [[Lineare#Variabile Indipendente Non Lineare|Non Lineare]] tra input e output, pertanto il termine [[Lineare#Simple Linear Regression|Linear]] non si applica.

> [!warning] Se l'output assume valori reali non limitati si consiglia di **non utilizzare [[Reti Neurali#^yiv4w3|Funzione di Attivazione]]** nel livello finale

> [!tip] Come *loss function* possiamo usare una qualsiasi tra: *MSE*, [[Lineare#^09nxm9|MAE]], [[Lineare#^zdq712|MAPE]]
# Inizializzazione dei Pesi

# Regolarizzazione

# Momentum

# Learning Rate Adattivo
