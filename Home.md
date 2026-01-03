Welcome to the nautica-quiz wiki!

# 🗺️ Roadmap di Sviluppo - Patente Nautica App Pro

Questa pagina traccia l'evoluzione del simulatore, dalle prime versioni alpha fino all'attuale versione stabile con intelligenza artificiale.

## ✅ Stato Attuale (Completato)

### Fase 1: Core & Interfaccia
- [x] **v1.0 - Motore Quiz:** Lettura dinamica dei file Excel (Base, Vela, Carteggio).
- [x] **v2.0 - UI Responsiva:** Ottimizzazione interfaccia per Tablet Android/iPad (bottoni grandi, layout pulito).
- [x] **v2.5 - Gestione Immagini & Link:** Integrazione immagini nautiche e link di approfondimento a Google.

### Fase 2: Memoria & Logica
- [x] **v3.0 - Persistenza Locale:** Integrazione libreria `streamlit-local-storage` per salvare i dati nel browser.
- [x] **v3.5 - Auto-Sync & Separazione:** Risoluzione conflitti di sincronizzazione e separazione degli errori per materia.
- [x] **v3.8 - Callback System:** Navigazione fluida senza "doppio click" tra le modalità.

### Fase 3: Algoritmo Avanzato (Current)
- [x] **v4.0 - Spaced Repetition (SRS):**
  - Implementazione algoritmo a pesi variabili.
  - *Errore:* Priorità massima (10x).
  - *Corretta:* Frequenza decrescente in base alle ripetizioni.
- [x] **v4.1 - Analytics & Debug:** Pannello di controllo per visualizzare lo stato della memoria e i pesi in tempo reale.

---

## 🚧 In Corso (Testing & Refinement)
- [ ] **Stress Test:** Verifica della persistenza dati su lunghi periodi.
- [ ] **Feedback Utente:** Raccolta segnalazioni su eventuali discrepanze nei quiz Excel.

---

## 🔮 Sviluppi Futuri (Idee)
- [ ] **Cloud Sync:** (Opzionale) Integrazione Database remoto per sincronizzare i progressi tra PC e Tablet.
- [ ] **Multi-User:** Gestione di più studenti sullo stesso dispositivo.
- [ ] **Gamification:** Aggiunta di badge o livelli in base al numero di domande "Masterizzate".
