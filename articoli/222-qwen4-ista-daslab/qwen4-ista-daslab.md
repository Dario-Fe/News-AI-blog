---
tags: ["Business", "Generative AI", "Ethics & Society"]
date: 2026-12-28
author: "Dario Ferrero"
youtube_url: "https://youtu.be/KJgZ1aZBuBE?si=5t5EmFbs9EjaZnJq"
spotify_url: "https://open.spotify.com/episode/6ej99NDxxbQPYjyohVZuEW?si=WxR43Ux2Sku8NVB-B4Ao7w"
---

# Qwen4-35B-A3B GSQ-RCO: in locale a tutta velocità
![qwen4-ista-daslab.jpg](qwen4-ista-daslab.jpg)

*Far girare un modello da 35 miliardi di parametri su una scheda da 16 GB, a una velocità quasi tripla rispetto all'ultima prova, è il genere di promessa che merita un secondo sguardo prima di trasformarsi in entusiasmo. Nell'[articolo precedente](https://aitalk.it/it/qwen4-35b-a3b) abbiamo messo alla prova Qwen4-35B-A3B nella versione Q4_K_S di Unsloth, ottenendo una media voto intorno a 4,7 su 5 e circa 17 token al secondo in LM Studio. Voti ottimi, ma un'esperienza d'uso un po lenta, di quelle in cui si fa in tempo a preparare il caffè mentre il modello chiude il paragrafo.*

Ora arriva un'altra strada. [ISTA-DASLab](https://github.com/ist-daslab), il laboratorio dell'Institute of Science and Technology Austria noto per i lavori sulla compressione dei modelli, ha pubblicato una [serie di quantizzazioni GSQ-RCO di Qwen4](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) che promette risultati vicini al modello originale con un ingombro molto ridotto. Il modello di Alibaba è uscito da pochi giorni e il supporto in llama.cpp è ancora fresco, quindi tutto ciò che leggerete va preso come una fotografia di dicembre 2026, non come un verdetto.

La domanda è semplice: se la qualità resta quella e la velocità triplica, cambia davvero qualcosa? Ho scelto il taglio IQ3_XXS, il più equilibrato tra i quattro disponibili, e ho rifatto la stessa batteria di prove della Unsloth, con gli stessi prompt e le stesse impostazioni, per un confronto diretto. Una precisazione che serve subito: la GSQ-RCO esiste solo fino a 3,50 bit per peso (IQ3_S). Non ci sono tagli Q4, Q5 o Q6, e chi cerca più precisione deve rivolgersi ad altre quantizzazioni, che non hanno l'ottimizzazione per singolo tensore di cui parleremo.

## Il banco di prova

Il laboratorio è quello di sempre: Ryzen 7 7700, 32 GB di RAM DDR5 e una Radeon RX 9060 XT con 16 GB di VRAM. I dettagli sono nella [prima puntata della serie](https://aitalk.it/it/qwen3.5-locale-puntata1). Per le prove in chat ho usato LM Studio, mentre per il test pratico con l'agente Pi ho usato llama.cpp.

In LM Studio il contesto è di 30.945 token, con tutti i 41 livelli sulla GPU, 8 thread, batch di 2048 e 512, e 8 esperti attivi su 256. Cache dei valori e livello di ragionamento sono rimasti ai valori predefiniti, identici per la Unsloth e per la GSQ-RCO, perché un confronto onesto cambia una cosa sola per volta. In llama.cpp il contesto sale a 200.192 token, con l'opzione `--jinja` per la chiamata di strumenti. Ho lasciato spenta la predizione multi-token (MTP), che fa indovinare al modello più parole alla volta per poi verificarle. Sul mio sistema, il costo di lettura del prompt annullava il vantaggio. Il file è stato scaricato il 12 dicembre, quindi contiene già il livello MTP aggiornato dagli autori il 7.

*Nota tecnica: il modello si compone di due file. Il secondo è una tabella da 20 miliardi di parametri, la "n-gram", che il sistema consulta una riga alla volta dal disco senza occupare VRAM. Va scaricata a parte e rinominata come secondo file del modello (Qwen4-35B-A3B-GSQ-RCO-IQ3_XXS-00002-of-00002). Io ho usato la versione Q8_0 da 21,76 GB. La scheda ufficiale consiglia quella in BF16 da 40,96 GB, con cui sono misurati tutti i loro risultati, e dichiara di non aver provato la prima.*

## Bit dove servono

Quantizzare significa ridurre la precisione con cui sono scritti i numeri che compongono un modello, per farlo stare in meno memoria. Il metodo classico è uniforme: stesso numero di bit per tutti, come comprimere tutte le foto di un album alla stessa qualità. ISTA-DASLab ha ragionato diversamente, e il risultato nasce da due ricerche distinte.

La prima, [GSQ](https://arxiv.org/abs/2604.18556), insegna a ogni gruppo di pesi quale griglia di valori usare per perdere il meno possibile. La seconda, [RCO](https://arxiv.org/abs/2605.00649), è una specie di capocantiere con un budget fisso di bit da distribuire: decide quale tipo di quantizzazione assegnare a ogni tensore, misurando l'effetto sul compito finale. Dove una struttura regge il peso del modello riceve più bit, dove è ridondante ne riceve meno. Nel taglio IQ3_XXS, i 3,25 bit sono una media. Le parti dense, come l'attenzione, usano formati da 4 a 6 bit, mentre i 256 esperti per livello scendono molto più in basso, con una netta prevalenza di IQ3_S nelle proiezioni di uscita. Il nome del taglio è dunque un'etichetta di profilo, non una descrizione.

Qwen4-35B-A3B è una miscela di esperti: 35 miliardi di parametri totali, ma solo 3 miliardi attivi per ogni token, perché ogni strato interpella 8 esperti su 256 più uno condiviso. L'attenzione è ibrida, con 30 strati lineari e 10 a attenzione sparsa, e il contesto nativo arriva a un milione di token. A questi 35 miliardi si aggiunge la tabella da 20 miliardi di cui sopra. Il modello legge testo e immagini (serve un file separato da 0,90 GB, il proiettore visivo) e supporta la chiamata di strumenti con un modello di chat dedicato.

I numeri dichiarati dagli autori sono notevoli, a patto di leggerli con prudenza. La IQ3_XXS segna 95,00 su AIME25 contro 95,33 del modello originale, 87,54 contro 88,72 su GPQA-Diamond, 71,24 contro 70,86 su LiveCodeBench, 62,9 contro 61,8 su Terminal-Bench e 63,7 contro 62,8 su DeepSWE. La media dei cinque compiti è 76,08 contro 75,91, ovvero il 100,2%. Però due risultati su cinque sono leggermente sotto, e gli stessi autori ammettono che le differenze stanno nel rumore statistico: l'errore standard è di circa due punti su AIME e GPQA, e due prove sono state eseguite con un solo seme. Tutti i punteggi sono inoltre misurati al massimo livello di ragionamento. Dire che "supera l'originale" sarebbe scorretto, mentre "lo eguaglia entro il margine di errore" è corretto e sorprendente quanto basta.
![tabella2.jpg](tabella2.jpg)
[Immagine tratta dalla scheda ufficiale su huggingface](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)

## Quattordici prove, un confronto

Per le prove ho seguito lo schema delle altre puntate, ripetendo la stessa batteria su entrambi i modelli. Le prove sono dodici, più una verifica guidata (3b) e una versione pratica dello strumento (11b). La velocità della Unsloth è sempre intorno ai 17 token al secondo, quindi ogni volta la GSQ-RCO risulta quasi tre volte più rapida e non lo ripeterò a ogni paragrafo.

**Ragionamento scientifico, 5/5 a 50,1 t/s.** Ho chiesto di spiegare la rottura della simmetria elettrodebole, il ruolo del campo di Higgs e perché il fotone resti senza massa. La risposta è tecnicamente impeccabile: gruppo di gauge corretto, valore di aspettazione di 246 GeV, masse di W e Z, angolo di Weinberg, bosoni di Goldstone, conteggio dei gradi di libertà. Qualità identica alla Unsloth.

**Multimodalità, 5/5 a 51,76 t/s.** Una tabella Excel fotografata male. Ha letto titolo, schede e colonne, ha riportato valori esatti (fatturato 1.796.342 euro, 310 ordini, dicembre 2018 a meno 51.931 euro) e ha individuato stagionalità e relazione inversa tra ordini e valore medio. Pari alla Unsloth.

**Codice, ciclo massimo in un grafo, 4/5 a 49,78 t/s.** Soluzione ambiziosa ma con bug: potatura sbagliata e funzioni incomplete, esattamente come la rivale.

**Autocorrezione guidata, 4,5/5 a 49,14 t/s.** Riletto il codice, ha riconosciuto i cinque problemi e ne ha trovati altri quattro, tra cui un'intersezione inefficiente e un ciclo inutile. Stesso voto della Unsloth, con più difetti individuati.

**Pianificazione multilingua, 4/5 a 50,78 t/s.** Cinque giorni in Giappone per un cliente francese, con una sezione in italiano. Itinerario dettagliato e francese corretto, con scivoloni come "mercado externo" e "spectacular". La parte italiana è più curata di quella della Unsloth.

**Contesto lungo, 5/5 a 49,53 t/s.** Un PDF da 240 pagine e una domanda sulla generazione video. Ha indicato le pagine 126 e 127, la sezione 2.3, le figure 2.3.11 e 2.3.12 e le percentuali, con più dettagli della concorrente a pari voto.

**Ragionamento spaziale, 4/5 a 52,22 t/s.** Una stanza disordinata da descrivere e riordinare. Più dettagliata (baldacchino, piumone, porta aperta), con una strategia motivata e senza errori linguistici, a differenza della Unsloth.
![test.jpg](test.jpg)


**Agente multi-passo, 5/5 a 49,69 t/s.** Pianificare una web app per le spese familiari. Otto sprint contro sette, criticità specifiche per l'Italia, identificativo di famiglia per il multiutente, dati di prova per le banche italiane.

**Conversazione lunga, 4,75/5 a circa 49,5 t/s.** Quattro turni su stack, WebSocket contro polling, schema del database e scalabilità. Memoria perfetta e un'ottima sezione su cosa non serve (microservizi, Kubernetes, Kafka), ma errori di codifica nel primo turno e una scelta meno netta nel secondo. Qui perde qualcosa sulla Unsloth, che ha preso 5.

**Pianificatore strategico, 5/5 a 50,28 t/s.** Un CEO con 10 milioni di dollari contro un concorrente aggressivo. Budget specifici, sezione "cosa non fare" e sei semestri, ma più refusi, scivoloni in inglese e un errore di codifica.

**Analista di dati astratto, 5/5 a 52,79 t/s.** Tre affermazioni contraddittorie su Blorpi, Zippy e Quark. Ha formalizzato con insiemi, individuato il paradosso e costruito un modello concreto. Due parole inglesi fuori posto.

**Chiamata di strumenti teorica, 5/5 a 50,61 t/s.** Aggiornare un file di dipendenze, verificarlo e lanciare l'installazione diagnosticando gli errori. Più ricca della Unsloth, con diagramma delle dipendenze, tabella degli errori e verifica finale.

**Chiamata di strumenti pratica, 5/5 a circa 50 t/s.** Con l'agente Pi e llama.cpp, la stessa richiesta sul serio. Ha letto, modificato e verificato il file, e quando l'installazione è fallita su una vecchia versione di pandas incompatibile con Python 3.14 ha diagnosticato il problema, ripristinato l'ambiente e proposto due soluzioni. Più comandi diagnostici della rivale.

**Programmazione avanzata, 5/5 a 52,15 t/s.** Ha riconosciuto l'assenza di bug logici, segnalato lo stile non idiomatico, riscritto con una comprensione di lista e scritto sei test sensati con tabella di verifica.

Le due serie di voti sono praticamente indistinguibili: la GSQ-RCO chiude a 4,73, e sugli stessi voti la Unsloth non sta sotto. Dove la GSQ-RCO è migliore lo è per ricchezza di dettagli, non per voto.

*Prova extra, bilingue, 48,84 t/s.* Lo stesso itinerario giapponese in inglese e in italiano ha prodotto 4 errori nella versione inglese e 8 in quella italiana. Gli scivoloni, quindi, non riguardano solo l'italiano. La Unsloth ne aveva meno, il che fa pensare a un effetto della quantizzazione più spinta, ma l'ipotesi resta tale.
![tabella1.jpg](tabella1.jpg)

Media 4,73 su 5. Velocità media in LM Studio circa 50,5 t/s. In llama.cpp con Pi, nella traduzione di un lungo articolo con contesto da 200.000 token, circa 31,5 t/s. Sempre in LM Studio circa 56 t/s con la cache dei valori in formato q8 (una prova separata, non la condizione delle quattordici del test) e picchi di 70 t/s in prove singole.

## Velocità: merito di chi?

Il fattore tre è reale, ma attribuirlo tutto alla quantizzazione sarebbe un errore. Sul mio sistema la GSQ-RCO usa 14,03 GB di VRAM e sta quasi tutta nella scheda. La Unsloth Q4_K_S ha un file complessivo di quasi 35 GB, ma una parte è la tabella n-gram, che resta su disco. I pesi che finiscono davvero sulla scheda sono, a stima mia e non misurata, intorno ai 20 GB, troppi per i 16 disponibili. Durante la generazione, Windows mostrava tutti i 16 GB di memoria dedicata pieni e 10 GB di memoria condivisa, cioè RAM di sistema raggiunta attraverso il bus PCIe, molto più lento della VRAM. Con un modello che legge pesi a ogni token, questo basta a spiegare gran parte della differenza. La lezione utile, per chi ha 16 GB, è che a fare la differenza è entrare o no nella scheda.

C'è poi la tesi del "limite software", che gli autori suggeriscono e che in parte regge. Su schede NVIDIA, [Strata](https://github.com/Niko1221/Strata) raggiunge [104 t/s su una RTX 4070 contro i 46,5 di llama.cpp](https://pub.towardsai.net/qwen4-on-a-2014-xeon-reaches-104-tokens-per-second-strata-against-llama-cpp-ddd9c08c1a5d), e in un [esperimento su una RTX 3090](https://01.me/en/2026/12/qwen4-rtx3090-300-tokens/) con MTP si arriva a circa 300 t/s contro i 110-134 di llama.cpp. Sono cifre ottenute con altro hardware e altri file, quindi non sovrapponibili alle mie. Strata, inoltre, per la scheda ufficiale gira su una sola GPU NVIDIA, e la mia è AMD. Non posso dunque promettere che la stessa strada sia aperta a chi ha una Radeon. Pesano anche la banda di memoria della scheda e la maturità del backend, due fattori che nessuna quantizzazione risolve. Italo Calvino dedicò alla rapidità una delle sue *Lezioni americane* e la accompagnò con il motto *festina lente*: affrettarsi con lentezza. Vale anche qui, perché la velocità serve a poco se si paga con la precisione, e l'MTP resta una promessa da rimandare.
![tabella-confronto.jpg](tabella-confronto.jpg)

## A chi serve davvero

Chi ha 16 GB di VRAM e vuole un assistente veloce per programmare, pianificare, analizzare documenti o immagini troverà in questa versione la scelta più sensata oggi. Convince nei compiti con strumenti, che sono il suo terreno naturale, e nella ricchezza delle risposte. Chi lavora molto in italiano, o chi dipende da codice teorico senza difetti, dovrà invece rileggere con attenzione: gli scivoloni in inglese, i refusi e gli errori di codifica sono più frequenti, e la verbosità può diventare stancante. Per chi ha meno di 16 GB si può provare lo spostamento degli esperti in RAM, accettando un rallentamento.

Alcune affermazioni vanno ridimensionate. "Gira sul laptop" è vero solo in teoria: servono una scheda da 16 GB e circa 37 GB di spazio per file del modello, più la tabella n-gram su un disco veloce. "Prestazioni pari al modello originale" è vero entro l'incertezza delle misure, non di più. E la ricetta della Unsloth resta la scelta migliore se la precisione linguistica conta più della velocità.

Il punto più interessante, però, riguarda il futuro: la quantizzazione guidata dai dati, che distribuisce i bit dove servono, sembra un metodo più solido della compressione uniforme. Resta da capire se la velocità sia merito suo o di una scheda che finalmente non deve chiedere aiuto alla RAM.