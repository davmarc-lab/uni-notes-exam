# 2017
## Definire se un linguaggio è Regolare o Libero
> [!note] Si consideri il linguaggio delle stringhe su alfabeto {0,1,2} del tipo 𝑥2𝑦2𝑧 dove: 𝑥,𝑦 e 𝑧 sono stringhe su {0,1} tali che 𝑧 è il reverse di 𝑥 oppure di 𝑦. Ad esempio 01122110, 112101121101 appartengono al linguaggio mentre 020021 non vi appartiene. Classificare il linguaggio dicendo se è un linguaggio regolare, libero, ricorsivo, ricorsivamente enumerabile, o nemmeno ricorsivamente enumerabile. Giustificare la risposta.

Il linguaggio $L$ è un **linguaggio libero dal contesto (CFL)** (Tipo 2 nella gerarchia di Chomsky). Di conseguenza, nella classificazione richiesta:
- **Non è regolare**;
- **È libero dal contesto**;
- **È ricorsivo** (e quindi anche **ricorsivamente enumerabile**), poiché per ogni linguaggio libero dal contesto è possibile decidere algoritmicamente l'appartenenza di una stringa

> [!warning] Dimostrare che $L$ è Libero dal Contesto (CFL)

Possiamo riscrivere il linguaggio $L$ come unione di due linguaggi: $$L = L_1 \cup L_2$$ dove:

- $L_1 = \{ x2y2x^R \mid x, y \in \{0, 1\}^* \}$ (i casi in cui $z = x^R$);
- $L_2 = \{ x2y2y^R \mid x, y \in \{0, 1\}^* \}$ (i casi in cui $z = y^R$).

Entrambi i linguaggi sono liberi dal contesto perché è possibile definirli tramite una **Grammatica Libera dal Contesto (CFG)** (e, equivalentemente, riconoscerli tramite un Automa a Pila):

- **Grammatica** $G_1$ **per** $L_1$: 
  $$
  S_1 \to 0 S_1 0 \mid 1 S_1 1 \mid 2 Y 2 \\
  Y \to 0 Y \mid 1 Y \mid \epsilon
$$
La variabile $S_1$ genera in modo speculare $x$ e $x^R$ attorno al blocco centrale $2y2$, mentre $Y$ genera una qualsiasi stringa $y \in \{0,1\}^*$.
- **Grammatica** $G_2$ **per** $L_2$: 
  $$
  S_2 \to X 2 R \\
  X \to 0 X \mid 1 X \mid \epsilon \\
  R \to 0 R 0 \mid 1 R 1 \mid 2
$$
  La variabile $X$ genera una qualsiasi stringa $x \in \{0,1\}^*$, mentre $R$ genera $y2y^R$ (struttura analoga a quella del linguaggio $L_{wcwr}$ con separatore $2$).

Poiché i linguaggi liberi dal contesto sono **chiusi rispetto all'unione**, anche $L = L_1 \cup L_2$ è un linguaggio libero dal contesto (generato semplicemente dalla CFG ottenuta unendo le produzioni con un nuovo simbolo iniziale $S \to S_1 \mid S_2$).

> [!warning] È un Linguaggio Regolare?

Un Automa a Stati Finiti Deterministico (DFA) $A = (Q, \Sigma, \delta, q_0, F)$ possiede un insieme **finito** di stati $Q$. Poiché l'automa non dispone di memoria esterna (a differenza, ad esempio, dell'automa a pila che usa uno stack), tutta la sua "memoria" è rappresentata dallo stato corrente: un DFA può quindi ricordare solo una quantità **finita** di informazioni, legata al numero $n = |Q|$ dei suoi stati. 

Per riconoscere $L = \{ x2y2z \mid x, y, z \in \{0,1\}^*, \; z = x^R \text{ o } z = y^R \}$, l'automa dovrebbe memorizzare interamente $x$ (o $y$) — che possono essere arbitrariamente lunghe — per poterle confrontare al contrario con $z$. Una memoria finita non può farlo.

## PDA equivalente da CFG

> [!note] Descrivere come si può ottenere un PDA equivalente ad una data CFG

Per ottenere un **Automa a Pila (PDA)** equivalente a una data **Grammatica Libera dal Contesto (CFG)** $G$, si costruisce un automa che accetta il linguaggio $L(G)$ per **stack vuoto** simulando la sequenza di **forme sentenziali sinistre** generate dalla grammatica per derivare una stringa terminale $w$.

Il PDA utilizza **un solo stato** $q$. Durante l'elaborazione della stringa di input $w = xy$, una forma sentenziale sinistra $xA\alpha$ viene rappresentata mantenendo $x$ come porzione di input già consumata e memorizzando la coda $A\alpha$ sullo stack, con la variabile più a sinistra $A$ in cima.
> [!warning] 

Il comportamento dell'automa si articola in due fasi:
1. **Espansione delle variabili:** l'automa sceglie arbitrariamente una produzione $A \to \beta$ della grammatica e sostituisce la variabile $A$ in cima allo stack con $\beta$, passando alla descrizione istantanea $(q, y, \beta\alpha)$ senza consumare simboli di input.
2. **Confronto dei terminali:** la descrizione istantanea $(q, y, \beta\alpha)$ potrebbe non rappresentare immediatamente la successiva forma sentenziale sinistra, poiché $\beta$ (o eventualmente $\alpha$, qualora $\beta$ non contenga variabili) può iniziare con un prefisso di simboli terminali. Per esporre in cima allo stack la prossima variabile, il PDA rimuove tali terminali confrontandoli con i successivi simboli dell'input: se il simbolo in cima allo stack coincide con il simbolo di input corrente, entrambi vengono consumati; in caso contrario, quella diramazione di calcolo muore.

Se in questo modo viene individuata una derivazione a sinistra di $w$, al termine del processo si raggiunge la forma sentenziale sinistra $w$: ogni variabile sullo stack è stata espansa e ogni terminale è stato abbinato all'input, lasciando lo **stack vuoto** e determinando l'accettazione della stringa.

> [!tip] Costruzione Formale
> Sia $G$ una Grammatica Libera dal Contesto con insieme delle variabili $V$, insieme dei terminali $T$ e simbolo iniziale $S$. Il PDA $P$ che accetta $L(G)$ per stack vuoto è definito dalla sestupla2: $$P = (\{q\}, T, V \cup T, \delta, q, S)$$
> 
> dove la funzione di transizione $\delta$ è definita dalle seguenti due regole:
> 
> - **Per ogni variabile** $A \in V$**:** $$\delta(q, \epsilon, A) = \{(q, \beta) \mid A \to \beta \text{ è una produzione di } G\}$$
> - **Per ogni simbolo terminale** $a \in T$**:** $$\delta(q, a, a) = \{(q, \epsilon)\}$$
> 
> Qualora fosse richiesto un PDA che accetta per **stato finale**, è sempre possibile convertire l'automa a stack vuoto ottenuto in un automa equivalente per stato finale introducendo un nuovo stato iniziale, un nuovo stato accettante e un marcatore di fondo dello stack 

## CFG equivalente da PDA

>[!note] Descrivere come si può ottenere una CFG equivalente ad un dato PDA

La trasformazione si fonda sull'osservazione che l'evento cruciale nell'elaborazione di un input da parte di un PDA è l'**eliminazione netta di un simbolo dallo stack**, conseguente alla lettura di una porzione di input.
Nel rimuovere un simbolo dalla pila, l'automa può cambiare stato: è quindi necessario tenere traccia dello stato in cui il PDA si viene a trovare ogni volta che scende di un livello nello stack.

Per modellare questo comportamento, la grammatica equivalente impiega variabili della forma $[pXq]$, ciascuna delle quali rappresenta un "evento" caratterizzato da due componenti:
1. l'**eliminazione effettiva** di un simbolo $X$ dallo stack;
2. la **transizione dallo stato** $p$ **allo stato** $q$ al termine delle mosse che portano alla sostituzione di $X$ con $\epsilon$ sullo stack (ovvero dopo aver consumato la porzione di input necessaria a rimuovere $X$);

> [!warning] 

A partire dalle transizioni del PDA $P = (Q, \Sigma, \Gamma, \delta, q_0, Z_0)$, le produzioni della grammatica si ottengono analizzando il numero $k$ di simboli che sostituiscono il simbolo in cima allo stack:

- **Caso generale (**$k \ge 1$**):** Supponiamo che l'automa disponga di una transizione dallo stato $q$ allo stato $P_0$ che, leggendo $a \in \Sigma \cup \{\epsilon\}$, sostituisce il simbolo $Y$ in cima allo stack con la sequenza $Y_1 Y_2 \dots Y_k$. Si introducono allora tutte le produzioni della forma: $$[q Y P_k] \to a [P_0 Y_1 P_1] [P_1 Y_2 P_2] \dots [P_{k-1} Y_k P_k]$$ calcolate per **tutte le possibili combinazioni** di stati $P_1, P_2, \dots, P_k \in Q$. _Interpretazione:_ partendo dallo stato $q$, per raggiungere lo stato $P_k$ eliminando $Y$ dalla pila, il PDA legge $a$ (portandosi in $P_0$), consuma una prima parte di input per eliminare $Y_1$ raggiungendo $P_1$, quindi una successiva parte di input per eliminare $Y_2$ raggiungendo $P_2$, e così via fino a eliminare $Y_k$ giungendo nello stato $P_k$. 
  *Nel caso particolare* $k = 1$: una transizione come $\delta(q, 0, X) = \{(p, X)\}$ genera produzioni della forma_ $[q X P_1] \to 0 [p X P_1]$ per ogni $P_1 \in Q$.
- **Caso di rimozione diretta (**$k = 0$**):** Se una transizione sostituisce il simbolo in cima allo stack direttamente con $\epsilon$, non vi sono sotto-eventi intermedi da espandere. Ad esempio:
	- una transizione $\delta(q, \epsilon, X) = \{(q, \epsilon)\}$ produce la regola $[q X q] \to \epsilon$;
	- una transizione $\delta(p, 1, X) = \{(p, \epsilon)\}$ produce la regola $[p X p] \to 1$.
## DFA equivalente da NFA

> [!note] Descrivere formalmente come si ottiene un DFA equivalente a partire da un e-NFA

Per costruire una **Grammatica Libera dal Contesto (CFG)** equivalente a un dato **Automa a Pila (PDA)**, il procedimento si basa sull'assunzione che il PDA accetti per **pila vuota**.
Qualora l'automa di partenza accetti per **stato finale** ($P_F$), è preliminarmente possibile trasformarlo in un PDA equivalente $P_N$ che accetta per pila vuota, introducendo un nuovo stato iniziale $p_0$, un nuovo stato $p$ dedicato allo svuotamento dello stack e un marcatore di fondo $X_0$.

La trasformazione si fonda sull'osservazione che l'evento cruciale nell'elaborazione di un input da parte di un PDA è l'**eliminazione netta di un simbolo dallo stack**, conseguente alla lettura di una porzione di input.
Nel rimuovere un simbolo dalla pila, l'automa può cambiare stato: è quindi necessario tenere traccia dello stato in cui il PDA si viene a trovare ogni volta che scende di un livello nello stack.

Per modellare questo comportamento, la grammatica equivalente impiega variabili della forma $[pXq]$, ciascuna delle quali rappresenta un "evento" caratterizzato da due componenti:
1. l'**eliminazione effettiva** di un simbolo $X$ dallo stack;
2. la **transizione dallo stato** $p$ **allo stato** $q$ al termine delle mosse che portano alla sostituzione di $X$ con $\epsilon$ sullo stack (ovvero dopo aver consumato la porzione di input necessaria a rimuovere $X$);
 > [!warning] 
 
 A partire dalle transizioni del PDA $P = (Q, \Sigma, \Gamma, \delta, q_0, Z_0)$, le produzioni della grammatica si ottengono analizzando il numero $k$ di simboli che sostituiscono il simbolo in cima allo stack:
 - **Caso generale (**$k \ge 1$**):** Supponiamo che l'automa disponga di una transizione dallo stato $q$ allo stato $P_0$ che, leggendo $a \in \Sigma \cup \{\epsilon\}$, sostituisce il simbolo $Y$ in cima allo stack con la sequenza $Y_1 Y_2 \dots Y_k$. Si introducono allora tutte le produzioni della forma: $$[q Y P_k] \to a [P_0 Y_1 P_1] [P_1 Y_2 P_2] \dots [P_{k-1} Y_k P_k]$$ calcolate per **tutte le possibili combinazioni** di stati $P_1, P_2, \dots, P_k \in Q$.
*Interpretazione*: partendo dallo stato $q$, per raggiungere lo stato $P_k$ eliminando $Y$ dalla pila, il PDA legge $a$ (portandosi in $P_0$), consuma una prima parte di input per eliminare $Y_1$ raggiungendo $P_1$, quindi una successiva parte di input per eliminare $Y_2$ raggiungendo $P_2$, e così via fino a eliminare $Y_k$ giungendo nello stato $P_k$.
Nel caso particolare $k = 1$, una transizione come $\delta(q, 0, X) = \{(p, X)\}$ genera produzioni della forma $[q X P_1] \to 0 [p X P_1]$ per ogni $P_1 \in Q$.
- **Caso di rimozione diretta (**$k = 0$**):** Se una transizione sostituisce il simbolo in cima allo stack direttamente con $\epsilon$, non vi sono sotto-eventi intermedi da espandere. Ad esempio:
	- una transizione $\delta(q, \epsilon, X) = \{(q, \epsilon)\}$ produce la regola $[q X q] \to \epsilon$;
	- una transizione $\delta(p, 1, X) = \{(p, \epsilon)\}$ produce la regola $[p X p] \to 1$.
## Descrivere CYK (anche a cosa serve e come lo si può applicare ad una qualsiasi CFG)

> [!note] Descrivere in dettaglio l'algoritmo CYK dopo aver spiegato a cosa serve e come lo si può applicare ad una qualsiasi CFG

L’**algoritmo CYK** (_Cocke-Younger-Kasami_) è un algoritmo basato sulla **programmazione dinamica** utilizzato per risolvere in modo efficiente il **problema di decisione dell'appartenenza** a un Linguaggio Libero dal Contesto (CFL): data una Grammatica Libera dal Contesto (CFG) $G$ e una stringa $w = a_1 a_2 \dots a_n \in T^*$, l'algoritmo stabilisce se $w \in L(G)$.

L'algoritmo CYK **non è direttamente applicabile** a una CFG arbitraria, poiché richiede che la grammatica $G = (V, T, P, S)$ sia espressa in **Forma Normale di Chomsky (CNF)**, ossia che tutte le sue produzioni siano esclusivamente della forma:
- $A \to BC$, con $A, B, C \in V$;
- $A \to a$, con $A \in V$ e $a \in T$

L'algoritmo costruisce una **tabella triangolare** il cui asse orizzontale corrisponde alle posizioni $1, 2, \dots, n$ dei simboli di $w$. Ogni cella $X_{ij}$ (con $1 \le i \le j \le n$) contiene l'insieme delle variabili $A \in V$ capaci di derivare la sottostringa compresa tra la posizione $i$ e la posizione $j$:
$$
X_{ij} = \{ A \in V \mid A \Rightarrow^* a_i a_{i+1} \dots a_j \}
$$
La tabella viene riempita dal **basso verso l'alto**, riga per riga, in ordine crescente di lunghezza delle sottostringhe: la riga più bassa riguarda le sottostringhe di lunghezza $1$, la seconda dal basso quelle di lunghezza $2$, fino alla cella apicale $X_{1n}$ che rappresenta l'intera stringa $w$ di lunghezza $n$.

> [!warning] 

**Passo Base**
La sottostringa compresa tra la posizione $i$ e la posizione $i$ è il singolo terminale $a_i$. Poiché la grammatica è in CNF, l'unico modo per derivare $a_i$ è mediante una produzione diretta $A \to a_i$.
Pertanto: $$X_{ii} = \{ A \in V \mid (A \to a_i) \in P \}$$

**Passo Induttivo**
Per calcolare $X_{ij}$ (situato sulla riga $j - i + 1$), tutte le celle nelle righe sottostanti — relative a ogni prefisso proprio e suffisso proprio di $a_i \dots a_j$ — sono già state calcolate.
Poiché $G$ è in CNF e $i < j$, ogni derivazione $A \Rightarrow^* a_i a_{i+1} \dots a_j$ deve iniziare con una produzione binaria $A \to BC$, dove $B$ deriva un prefisso $a_i \dots a_k$ e $C$ deriva il restante suffisso $a_{k+1} \dots a_j$ per qualche indice di separazione $k$.

Di conseguenza, una variabile $A$ viene inserita in $X_{ij}$ se e solo se esistono due variabili $B, C \in V$ e un intero $k$ tali che:

- $i \le k < j$;
- $B \in X_{ik}$;
- $C \in X_{k+1, j}$;
- $(A \to BC) \in P$.

Per valutare tutte le possibili partizioni in due sottostringhe non vuote, si confrontano al più $n$ coppie di insiemi già calcolati: $$(X_{i,i}, X_{i+1,j}), \; (X_{i,i+1}, X_{i+2,j}), \; \dots, \; (X_{i,j-1}, X_{j,j})$$
## Descrivere Eliminazione degli Stati per trovare ER da DFA

> [!note] Descrivere in dettaglio il metodo di eliminazione degli stati per trasformare un DFA in un espressione regolare

L'idea di fondo consiste nel sostituire progressivamente le etichette degli archi del diagramma di transizione con espressioni regolari che descrivono insiemi di stringhe, riducendo il numero di stati fino a ottenere una configurazione elementare.

Per ricavare l'espressione regolare complessiva si procede come segue:
1. **Eliminazione degli stati non accettanti:** si inizia eliminando dall'automa tutti gli stati che **non** sono di accettazione (eccezion fatta per lo stato iniziale $q_0$).
2. **Isolamento di ciascuno stato accettante:** una volta rimasti soltanto lo stato iniziale e gli stati finali, si fissa **un singolo stato accettante** $q \in F$ **alla volta** e si eliminano tutti gli altri stati finali (eccetto $q_0$ e $q$ stesso).
3. **Unione finale:** l'espressione regolare equivalente all'automa di partenza è data dall'**unione (somma** $+$**)** delle espressioni regolari ottenute isolando ciascuno stato accettante.

Sia $s$ lo stato scelto per l'eliminazione. Si individuano tutti i suoi **stati predecessori** $q_1, \dots, q_k$ (gli stati da cui parte un arco diretto verso $s$, etichettato rispettivamente con $Q_1, \dots, Q_k$), tutti i suoi **stati successori** $p_1, \dots, p_m$ (gli stati raggiunti da un arco uscente da $s$, etichettato rispettivamente con $P_1, \dots, P_m$) e l'eventuale **autociclo** su $s$ etichettato con $S$.
- Se non sono presenti coppie predecessore-successore, lo stato $s$ viene semplicemente eliminato.
- Altrimenti, per ogni coppia ordinata $(q_i, p_j)$ costituita da un predecessore $q_i$ e un successore $p_j$, si analizzano tutti i possibili cammini da $q_i$ a $p_j$ che attraversano $s$ e li si unisce all'eventuale arco diretto $R_{ij}$ già esistente tra $q_i$ e $p_j$. La nuova etichetta dell'arco diretto $q_i \to p_j$ diventa: 
  $$R_{ij} + Q_i S^* P_j$$
  Qualora non esista alcun arco diretto da $q_i$ a $p_j$, si pone $R_{ij} = \emptyset$; analogamente, in assenza di autociclo su $s$, si pone $S = \emptyset$ (da cui $\emptyset^* = \epsilon$).
Una volta aggiornati gli archi per tutte le coppie predecessore-successore, si rimuove lo stato $s$ insieme a tutte le transizioni entranti e uscenti ad esso incidenti.

Al termine dell'eliminazione degli stati per un singolo stato accettante fissato $q$, l'automa si riduce necessariamente a una delle due seguenti configurazioni canoniche:
- **Caso A — Stato accettante diverso dallo stato iniziale (**$q \neq q_0$**):** rimangono esattamente due stati, lo stato iniziale $q_0$ (con eventuale autociclo $R$) e lo stato accettante $q_1$ (con eventuale autociclo $U$), collegati da un arco $q_0 \to q_1$ etichettato $S$ e da un arco di ritorno $q_1 \to q_0$ etichettato $T$. L'espressione regolare equivalente è: $$(R + S U^* T)^* S U^*$$
- **Caso B — Stato iniziale coincidente con lo stato accettante (**$q = q_0$**):** eliminando tutti gli altri stati, rimane un unico stato $q_0$ dotato di un autociclo etichettato da un'espressione regolare $R$. L'espressione regolare equivalente è: $$R^*$$
## Minimizzazione DFA tramite riempi-tabella
> [!note] Descrivere  in  dettaglio  il  metodo  di  minimizzazione  di  DFA  tramite  algoritmo riempi-tabella

