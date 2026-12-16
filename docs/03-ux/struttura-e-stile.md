# Tappy: struttura e regole di stile

Versione del 16 dicembre 2026. Descrive com'è fatta l'interfaccia, non come dovrebbe diventare.

## Per chi è

Una persona che si allena in casa sul tapis roulant, con il telefono appoggiato sulla console. Mentre corre guarda lo schermo per un secondo alla volta e non può toccare con precisione. Fuori dall'allenamento vuole capire se sta migliorando.

## Struttura

Tre sezioni nella barra in basso (a sinistra su schermi larghi), al massimo due livelli.

| Sezione | Cosa contiene | Pagine che apre |
|---|---|---|
| Allenati | I tre modi di partire: Programma, Percorso, Libero | Dettagli del percorso, Registra all'aperto |
| Progressi | Numeri del periodo, grafico, obiettivi, record, sessioni | Coach (piano della settimana, analisi, domande, stato di forma, infortuni e pause) |
| Profilo | Sei righe | Dati personali, Dispositivi, Aspetto, Google Maps, Backup, Guida |

Sopra tutto, a schermo intero: **In corsa** (programma e corsa libera), **Replay** (percorso), **Prima di partire**, **Risultato**.

## Flussi principali

1. **Programma**: Allenati, scegli il programma (già pronto l'ultimo usato), Avvia. Un tocco se non cambi niente.
2. **Percorso**: Allenati, Percorso, tocca un percorso, Avvia. Riscaldamento e settori usano l'ultima scelta fatta; "Modifica" li cambia.
3. **Libero**: con il tapis collegato non si tocca niente, parte e si salva col nastro. Un programma già avviato ha la precedenza.
4. **Rivedere una sessione**: Progressi, tocca la sessione: numeri, voto, condivisione, eliminazione (con "Annulla").
5. **Seguire il piano**: Progressi, Coach, Prepara sulla seduta del giorno: programma e durata sono pronti in Allenati, basta Avvia.

## Coach

Nessun servizio esterno: tutto è calcolato sul telefono, e gli stessi dati danno sempre lo stesso risultato.

- **Piano della settimana**: uscite a settimana dalla media delle ultime 4 settimane (2-5, o l'obiettivo di frequenza); chilometri al massimo +10% sulla media; settimana di scarico (-20%, niente qualità) se il voto medio delle ultime 5 sessioni è sotto 2,2; solo uscite facili e brevi con una pausa o un infortunio in corso. Il piano si calcola dai dati fino a lunedì, così resta lo stesso tutta la settimana.
- **Analisi**: chilometri e costanza a confronto con le 4 settimane prima, andamento della velocità sulle ultime 10 sessioni, voti, stato di ogni obiettivo al ritmo attuale.
- **Domande**: sei domande pronte con risposte calcolate (proiezione dei km a fine anno, miglioramento, obiettivi, settimana migliore, passo abituale, riposo).
- **Risultato di una sfida** e **stato di forma**: commento costruito da regole (andatura nei tre terzi del percorso, componente più debole del punteggio).

## Regole di stile

Ogni colore ha un ruolo, definito una volta sola come variabile CSS all'inizio dello stile.

| Ruolo | Variabile | Chiaro | Scuro |
|---|---|---|---|
| Sfondo | `--app` | `#ffffff` | `#0f1318` |
| Riquadri | `--card` | `#f1f4f7` | `#1a2028` |
| Testo | `--ink` | `#12161c` | `#eef1f4` |
| Testo secondario | `--ink-2` | `#4a5563` | `#9aa5b1` |
| Bordi dei controlli | `--edge` | `#7c8796` | `#6b7785` |
| Partire, riuscito | `--go` | `#15803d` | `#3ccb74` |
| Fermarsi, eliminare | `--stop` | `#b42318` | `#ff7a70` |
| Velocità, collegamenti | `--speed` | `#0b63c4` | `#5bb6ff` |
| Pendenza, voto | `--incline` | `#b54a06` | `#ff9d4d` |

Verde, rosso, blu e arancione vengono dalla console del tapis: verde Start, rosso Stop, blu velocità, arancione pendenza. Non si usano per decorare.

- **Caratteri**: Inter per il testo, Space Grotesk per titoli e numeri (cifre allineate).
- **Spaziature**: multipli di 4. Riquadri con raggio 16, controlli 12.
- **Una sola azione principale per schermata**: il pulsante verde grande. Le altre azioni sono a contorno o a testo blu.
- **Aree da toccare**: almeno 40 px, 44 per i pulsanti, 56-60 per Avvia, Pausa e Fine.
- **Testi**: verbi sui pulsanti ("Avvia sfida", "Salva i dati"), niente simboli al posto delle parole.

## Accessibilità (WCAG 2.2 AA), contrasti calcolati

| Coppia | Chiaro | Scuro | Soglia |
|---|---|---|---|
| Testo su sfondo | 18,2 | 16,4 | 4,5 |
| Testo secondario su riquadro | 6,9 | 6,6 | 4,5 |
| Scritta sul pulsante verde | 5,0 | 7,9 | 4,5 |
| Blu su riquadro | 5,3 | 7,5 | 4,5 |
| Arancione su riquadro | 4,8 | 8,0 | 4,5 |
| Rosso su sfondo | 6,6 | 7,3 | 4,5 |
| Bordo dei controlli su riquadro | 3,3 | 3,6 | 3,0 |

Tutti i controlli sono pulsanti veri, raggiungibili da tastiera, con il fuoco visibile. Stato e colore vanno sempre insieme a una parola ("Voce Sì", "Tapis collegato"). Le colonne dei grafici hanno il valore scritto sopra.

## Da provare con persone vere

Non ancora fatto. Compiti proposti: avviare P12 da 20 minuti; mettere in pausa e riprendere a metà corsa; trovare la sessione di ieri e darle un voto; collegare il tapis; rigiocare un percorso cambiando il riscaldamento.
