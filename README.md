# Voce in Testo — CIGO STUDIO

Web app multilingue per dettare, scrivere, correggere e ascoltare testi. L’interfaccia accompagna l’utente con passaggi brevi, comandi grandi, caratteri regolabili e una grafica gentile ispirata alla danza.

## Repository GitHub

**Nome:** `voce-in-testo-cigo-studio`

**Descrizione:** Web app multilingue per dettare, modificare, ascoltare ed esportare testi in Word o PDF. Interfaccia semplice, caratteri grandi regolabili e grafica ispirata alla danza. Creato con il supporto di AI · Prof. Marco Cigolotti · CIGO STUDIO.

## Funzioni

- Messaggio vocale iniziale: «Ciao Sara, oggi che lingua vuoi utilizzare?» e selezione della lingua.
- Dettatura con scelta manuale della lingua: italiano, inglese (USA e Regno Unito), francese, spagnolo, tedesco, portoghese, arabo, cinese, giapponese e russo.
- Testo modificabile e formattabile con grassetto, corsivo, sottolineato, titolo, dimensione e colore.
- Caratteri grandi: 30 px all’apertura, regolabili da 24 a 48 px.
- Lettura ad alta voce nella lingua scelta, con velocità lenta, tranquilla o normale e comandi di pausa, ripresa e arresto.
- Esportazione in Word (`.docx`) con formattazione e stampa o salvataggio in PDF.
- Schermata guidata con istruzioni brevi, pulsanti grandi e conferme testuali dopo le azioni principali.
- Impaginazione adattabile a computer, tablet e telefono.

## Pubblicazione su GitHub Pages

1. Apri **Settings → Pages**.
2. In **Build and deployment**, seleziona la pubblicazione dal branch `main` e dalla cartella `/ (root)`, poi salva.
3. Apri il link GitHub Pages generato e consenti l’accesso al microfono quando il browser lo richiede.

## Note d’uso

- Il browser può bloccare la riproduzione audio automatica finché l’utente non tocca la pagina. Per questo la domanda iniziale parte dal pulsante **“Ascolta e scegli la lingua”**.
- La dettatura è fornita dal browser e il supporto varia in base al browser e al dispositivo. La lingua va scelta manualmente prima di parlare.
- La dettatura richiede il permesso di accesso al microfono e una pagina servita in HTTPS; GitHub Pages fornisce HTTPS.
- La disponibilità delle voci per la lettura dipende dal browser e dal dispositivo.
- Per creare il file Word viene caricata la libreria `docx` da esm.sh, quindi serve una connessione internet. Per il PDF si apre la finestra di stampa del browser: scegli **Salva come PDF**.
- L’app non salva automaticamente i testi. Il trattamento dell’audio durante la dettatura dipende dal browser e dal relativo servizio di riconoscimento vocale.

---

**Creato con il supporto di AI**  
**Prof. Marco Cigolotti · CIGO STUDIO**
