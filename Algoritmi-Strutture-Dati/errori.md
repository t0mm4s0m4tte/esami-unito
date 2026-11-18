# Registro Errori di Allenamento - Algoritmi e Strutture Dati

Registro operativo degli errori concettuali, sviste implementative in C e assunzioni fallaci riscontrate durante le sessioni di allenamento a mano (`esercizi-sessione/`). Compilato rigorosamente secondo lo standard di `.claude/agents/allenatore-asd.md`.

---

<!-- FORMATO VOCE:
### [AAAA-MM-GG] - <Argomento / Tipo Errore>
- **Contesto**: <Esercizio o traccia specifica>
- **Errore commesso**: <Descrizione puntuale del bug o del fraintendimento concettuale>
- **Causa radice**: <Mancato controllo NULL / confusione notazione / assunzione non valida>
- **Rimedio operativo**: <Regola pratica mnemonica per evitare l'errore in sede d'esame>
-->

### [2026-11-18] - Esempio Guida: Liste Collegate / Perdita Puntatore Next
- **Contesto**: Esercizio di inversione in-place di una lista collegata semplice (`list reverse(list L)`).
- **Errore commesso**: Assegnazione prematura `curr->next = prev;` senza aver salvato in una variabile temporanea il puntatore al nodo successivo (`curr->next`), causando la perdita irreversibile del resto della lista.
- **Causa radice**: Mancata memorizzazione preventiva dell'indirizzo del successore prima di sovrascrivere il campo puntatore.
- **Rimedio operativo**: In qualsiasi manipolazione di puntatori in-place, dichiarare sempre in testa al ciclo `list next_node = curr->next;` prima di toccare qualsiasi freccia del nodo corrente.

### [2026-11-18] - Esempio Guida: Alberi BST / Verifica Proprietà con Sola Relazione Locale
- **Contesto**: Esercizio `isBST(root)`.
- **Errore commesso**: Verifica che `root->left->key < root->key` e `root->right->key > root->key` applicata ricorsivamente sui soli figli immediati. L'albero `[10, left: 5, right: 15, right.left: 6]` viene erroneamente classificato come BST valido sebbene 6 sia minore di 10.
- **Causa radice**: Confusione tra proprietà locale del singolo nodo e proprietà globale del sottoalbero BST.
- **Rimedio operativo**: Per verificare un BST non confrontare mai solo i figli immediati: propagare sempre un intervallo ammissibile `(minVal, maxVal)` attraverso la ricorsione, aggiornandolo con `(minVal, root->key)` a sinistra e `(root->key, maxVal)` a destra.
