# Voce in Testo — CIGO STUDIO

Web app multilingue per dettare, scrivere, correggere e ascoltare testi. L’interfaccia accompagna l’utente con passaggi brevi, comandi grandi, caratteri regolabili e una grafica gentile ispirata a uno studio di danza, con nastri, luci morbide e dettagli rosa, lilla e oro.

## Repository GitHub

**Nome:** `voce-in-testo-cigo-studio`

**Descrizione:** Web app per dettare, formattare, ascoltare ed esportare testi in italiano, inglese e francese. Caratteri grandi, scelta vocale e grafica ispirata alla danza. Creato con il supporto di AI · Prof. Marco Cigolotti · CIGO STUDIO.

## Funzioni

- Messaggio vocale iniziale: «Ciao Sara, oggi che lingua vuoi utilizzare?»
- Scelta tra italiano, inglese (Regno Unito) e francese, dal menu o pronunciando la lingua.
- Scelta e anteprima delle voci disponibili sul dispositivo; l’app preferisce una voce femminile quando riesce a identificarla.
- Testo modificabile e formattabile: grassetto, corsivo, sottolineato, titolo, dimensione, colore e allineamento a sinistra, centrato, a destra o giustificato.
- Caratteri grandi: 30 px all’apertura, regolabili da 24 a 48 px. Anche menu, istruzioni, pulsanti e messaggi sono ingranditi per facilitare la lettura.
- Layout responsive: la larghezza e la disposizione dei comandi si adattano a computer, tablet, iPad e telefono.
- Tre pulsanti grandi per scegliere rapidamente Italiano, English (UK) o Français, anche quando il riconoscimento vocale del telefono non è disponibile.
- Dizionario mirato di città e Paesi italiani e stranieri, usato per correggere alcune trascrizioni della dettatura.
- Punteggiatura parlata: «punto», «virgola», «punto esclamativo», «punto interrogativo», «due punti» e «a capo», con comandi equivalenti in inglese e francese.
- Lettura ad alta voce nella lingua scelta, con velocità lenta, tranquilla o normale e comandi di pausa, ripresa e arresto.
- Esportazione in Word (`.docx`) con formattazione e stampa o salvataggio in PDF.
- Galleria di tre opere di Edgar Degas con didascalie e crediti delle immagini.
- Crediti e stemma di Prof. Marco Cigolotti · CIGO STUDIO nella testata e nei documenti.

## Pubblicazione su GitHub Pages

1. Apri **Settings → Pages**.
2. In **Build and deployment**, seleziona la pubblicazione dal branch `main` e dalla cartella `/ (root)`, poi salva.
3. Apri il link GitHub Pages generato e consenti l’accesso al microfono quando il browser lo richiede.

## Note d’uso

- La domanda iniziale parte dal pulsante **“Ascolta la domanda”**; poi, per scegliere parlando, premi **“Rispondi a voce”** e dì “Italiano”, “Inglese” o “Francese”. Rimane sempre disponibile il menu da toccare.
- La dettatura è fornita dal browser e il supporto varia in base al browser e al dispositivo. Il browser può elaborare l’audio tramite il proprio servizio di riconoscimento.
- La voce da leggere è scelta tra quelle esposte dal dispositivo. La disponibilità, il genere percepito e la naturalezza dipendono dalle voci installate; la scelta “femminile” viene proposta in base al nome della voce quando riconoscibile.
- Per creare il file Word viene caricata la libreria `docx` da esm.sh, quindi serve una connessione internet. Per il PDF si apre la finestra di stampa del browser: scegli **Salva come PDF**.
- L’app non salva automaticamente i testi.

---

**Creato con il supporto di AI**  
**Prof. Marco Cigolotti · CIGO STUDIO**
