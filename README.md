# ReFresh Food – Gestione dei lotti di cibo recuperato

Programma Python per tenere traccia dei lotti di cibo recuperato da una startup che trasforma prodotti invenduti o vicini alla scadenza in piatti pronti, snack e ingredienti, e ne dona una parte.

Progetto realizzato per il modulo **Python** del Master in Data Science, Analytics e Agenti AI di start2impact.

## Il problema

ReFresh Food recupera cibo da supermercati, ristoranti e produttori. Per ogni lotto deve sapere da dove arriva, quanto pesa, perché è stato recuperato, a cosa è destinato e soprattutto **quando scade**, così da usare per primi i prodotti più urgenti.

Ogni lotto contiene: nome dell'alimento, categoria, fornitore e tipo di fornitore, quantità in kg, motivo del recupero, destinazione, data di recupero e data di scadenza.

## Cosa fa il programma

| Funzione | Descrizione |
|---|---|
| **Registrazione** | Aggiunge un lotto controllando che i dati siano validi (categorie ammesse, quantità positiva, scadenza successiva al recupero) |
| **Visualizzazione** | Mostra i lotti in tabella con lo stato della scadenza: `OK`, `IN SCADENZA` (entro 3 giorni) o `SCADUTO` |
| **Ricerca** | Cerca per uno o più attributi, senza distinguere maiuscole/minuscole e anche con parte del testo |
| **Statistiche** | Kg totali e medi, distribuzione per categoria, fornitore, motivo e destinazione, fornitore più frequente, lotti scaduti e prossimo a scadere |
| **Filtro avanzato** | Combina più condizioni (categorie, fasce di peso, giorni alla scadenza, testo libero) e ordina i risultati |
| **Menu interattivo** | Mette insieme tutte le funzioni, con controllo degli input tramite `while` e `try/except` |

Esempio di filtro: latticini, carne e pesce non scaduti che scadono entro 2 giorni, ordinati per scadenza, cioè i lotti da usare subito in cucina.

## Strumenti e concetti usati

- **Python 3** in **Jupyter Notebook**
- Strutture dati: liste e dizionari
- Funzioni con parametri opzionali e `**kwargs`
- Modulo `datetime` per date e scadenze
- Ordinamento e ricerca con `sorted`, `min`, `max` e funzioni `lambda`
- Validazione degli input e gestione degli errori con `try/except`

## Come eseguirlo

1. Apri `refresh_food.ipynb` con Jupyter Notebook o JupyterLab (ad esempio tramite Anaconda).
2. Esegui le celle in ordine: **Kernel → Restart & Run All**.
3. L'ultima cella avvia il menu interattivo; scrivi `0` per uscire.

I dati di prova sono calcolati a partire dalla data di oggi, quindi le scadenze restano realistiche ogni volta che si apre il notebook.

---

**Autore:** Alessio Lenzi · [LinkedIn](https://www.linkedin.com/in/alessio-lenzi1227)
