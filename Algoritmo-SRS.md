# 🧠 Come funziona l'Algoritmo Intelligente (SRS)

Questa app non pesca le domande a caso. Utilizza un sistema di **Ripetizione Spaziata (Spaced Repetition System)** che si adatta al tuo livello di preparazione.

## 1. Come decide quale domanda farti?
Ogni domanda ha un "Peso" (probabilità di uscita) che cambia in base alla tua memoria:

| Stato della Domanda | Peso (Probabilità) | Significato |
| :--- | :--- | :--- |
| **🔴 ERRORE** | **10.0** | **Massima Priorità.** L'app ti chiederà questa domanda spessissimo finché non la impari. |
| **🆕 NUOVA** | **1.0** | **Priorità Normale.** Domande mai viste prima. |
| **🟢 LIVELLO 1** | **0.5** | Risposta corretta 1 volta. La frequenza si dimezza. |
| **🟢 LIVELLO 2** | **0.3** | Risposta corretta 2 volte. La frequenza diventa un terzo. |
| **🟢 LIVELLO 3+** | **< 0.2** | Risposta corretta più volte. La domanda esce molto raramente (solo per ripasso). |

## 2. Il Ciclo di Apprendimento
1.  Tutte le domande partono come **Nuove**.
2.  Se **Sbagli**, la domanda viene marchiata come **Errore (-1)** e ti verrà riproposta quasi subito.
3.  Se usi il tasto **"Ripassa Errori"** e indovini, la domanda torna "pulita" ma con frequenza alta (Livello 1).
4.  Più volte rispondi correttamente in modalità "Simulazione", meno spesso vedrai quella domanda, lasciando spazio a quelle che ancora non sai.

## 3. Tecnologia
L'app utilizza il `Local Storage` del browser per salvare i tuoi progressi. Questo significa che i dati rimangono sul tuo dispositivo (Tablet/PC) e non vengono persi se chiudi la pagina, a patto di non cancellare la cronologia del browser.