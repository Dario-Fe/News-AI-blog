---
tags: ["Generative AI", "Training", "Applications"]
date: 2026-12-14
author: "Dario Ferrero"
youtube_url: "https://youtu.be/HaDt0446XO4?si=TBZByU_wGKqAzcX3"
spotify_url: "https://open.spotify.com/episode/5wJ1uUbeUW45BHOZyqoRqY?si=bsJXDkurSPyOSdyO5gPg-w"
---

# Qwen4-35B-A3B in locale: bene non benissimo
![qwen4-35b-a3b.jpg](qwen4-35b-a3b.jpg)

*Alibaba ha il vizio di battezzare i suoi modelli con sigle che sembrano targhe automobilistiche, e Qwen4-35B-A3B non fa eccezione. Dietro quei caratteri c'è però una promessa precisa: un modello scaricabile e gratuito che, con soli tre miliardi di parametri attivi per ogni parola generata, punta a diventare l'assistente tuttofare di chi non possiede un datacenter. Rilasciato all'inizio di dicembre 2026 con licenza Apache 2.0, quindi libero anche per uso commerciale, [la scheda ufficiale su Hugging Face](https://huggingface.co/Qwen/Qwen4-35B-A3B) lo presenta come il primo modello aperto della nuova famiglia Qwen4.*

Nasce dalla stessa architettura di Qwen4-Max, il fratello maggiore che Alibaba tiene invece sotto chiave. Offre un contesto nativo da un milione di token, legge immagini e video, e ha una vocazione dichiarata per i compiti agentici, quelli in cui il modello non si limita a rispondere ma usa strumenti, modifica file, lancia comandi e corregge la rotta quando qualcosa va storto.

A completare il quadro ci ha pensato Artificial Analysis, la società che misura i modelli con un proprio indice indipendente. Secondo quanto [riportato da Trending Topics](https://www.trendingtopics.eu/qwen4-35b-alibaba-open-weight-artificial-analysis-en/), con 25 punti Qwen4-35B-A3B è il modello più intelligente sotto i 150 miliardi di parametri, cinque lunghezze davanti a [Inkling 2 Mini](https://aitalk.it/it/inkling-2-mini), la proposta con cui Thinking Machines aveva mostrato che un modello serio può girare su un portatile. Titoli di questo genere fanno rumore, ma restano numeri raccolti da altri, su macchine che non sono la mia.

Mi interessa un'altra domanda, più terrena: che cosa resta di una promessa del genere quando il modello si siede su un PC di fascia media e gli si chiede di lavorare? Il metodo è quello della [prima puntata della serie](https://aitalk.it/it/qwen3.5-locale-puntata1.html): un test personale, non scientifico, con prompt miei e voti miei, il giudizio di un utente esigente più che la sentenza di un benchmark.

## Il banco prova

Il laboratorio è lo stesso di sempre, e per i dettagli rimando alla puntata inaugurale: un AMD Ryzen 7700, 32 GB di RAM DDR5 e una Radeon RX 9060 XT con 16 GB di memoria video. Una configurazione che molti appassionati riconosceranno come propria, lontana dall'hardware da laboratorio e vicina a quello che si trova nelle case. Per le prove in chat ho usato LM Studio, con contesto a 25.000 token, tutti e 41 i livelli del modello sulla GPU, otto thread e batch 2048/512. Per il test pratico con gli strumenti ho usato invece llama.cpp, con contesto portato a 200.192 token e l'opzione che abilita i modelli di chat per il tool calling, ancora con tutti i livelli sulla scheda video. Pi Agent faceva da regista della sessione.

La scelta della quantizzazione merita una spiegazione. Quantizzare significa comprimere i pesi del modello usando meno bit per ciascuno, come salvare una fotografia in JPEG a qualità più bassa: il file diventa maneggevole, qualche dettaglio si perde. Ho usato la Q4_K_S, 34,8 GB, la più compressa della serie Q4, perché era quella che mi permetteva di avere velocità da uso quotidiano. È quindi un test di sopravvivenza sul mio setup, non una misura del potenziale massimo del modello. Non escludo che con Q5_K_M o Q6_K alcuni difetti che vedremo si attenuino, ma non ho potuto verificarlo.

## Piccolo fuori, enorme dentro

La sigla va decifrata. Quel 35B sono i miliardi di parametri del cuore del modello, quell'A3B ricorda che ne lavorano solo tre alla volta. Si tratta di un'architettura Mixture of Experts, che immagino come il cast di voci interiori di *Disco Elysium*, il videogioco in cui ogni abilità del protagonista prende la parola con la sua personalità. Qui i personaggi sono 256 esperti, e per ogni singola parola ne vengono interpellati otto più uno condiviso, mentre gli altri restano zitti. Il modello sa moltissimo, ma ne mette in campo una frazione, e questo spiega perché una creatura da 35 miliardi riesca a produrre testo a una velocità che un modello denso di pari taglia si sogna.

C'è poi la questione dell'attenzione, il meccanismo con cui un modello decide a quali parti del testo prestare ascolto. Quella classica diventa onerosa quando il testo si allunga, e per questo Qwen4 alterna due strategie: tre blocchi di attenzione lineare, che tiene un riassunto sempre aggiornato di ciò che è stato letto, e uno di attenzione sparsa, che consulta solo i passaggi più rilevanti. È come leggere un romanzo tenendo un taccuino di appunti e, ogni tanto, andando a sfogliare le pagine segnate. Il risultato dichiarato è una memoria di lavoro molto più leggera, che rende realistico quel milione di token di contesto, 1.048.576 per la precisione.

Il dettaglio più curioso è però nascosto nella scheda tecnica. Il modello pesa circa 57 miliardi di parametri totali, perché ai 35 del nucleo si sommano 20 miliardi di una gigantesca tabella di embedding, una sorta di dizionario di coppie e triple di token da dieci milioni di voci, e 2 miliardi dedicati a predire più parole in anticipo. Una biblioteca che ricorda quella di Borges, ma ordinata, con ogni sequenza al suo scaffale. Secondo Trending Topics questa tabella non deve stare tutta in memoria e può essere letta dal disco, ed è il motivo per cui la versione a 4 bit gira persino su un Mac da 32 GB. Per me spiega anche perché 34,8 GB di file riescano a convivere con 32 GB di RAM e 16 di VRAM.

Sul fronte della visione, la scheda descrive un modello con codificatore visivo integrato. Nella versione GGUF che ho usato serve però anche il file mmproj, la componente aggiuntiva che permette a llama.cpp e LM Studio di guardare le immagini. Nulla di drammatico, ma chi si aspetta un unico file da caricare farebbe bene a controllare. Quanto alla licenza, Apache 2.0 vuol dire che aziende e sviluppatori possono scaricare, modificare e rivendere il lavoro senza chiedere permesso.

Sui benchmark dichiarati preferisco essere prudente. Il punteggio di 25 di Artificial Analysis è confermato dalla fonte indipendente, mentre sul Terminal-Bench, che misura il lavoro da riga di comando, il modello risolve il 21,2 per cento dei compiti contro il 47,5 del fratello maggiore Qwen4-Max, che nell'indice generale arriva a 43. I confronti con Qwen3.8-27B e con il più grande Qwen3.8-Flash-Next, citati nelle comunicazioni ufficiali, vengono dagli stessi autori: vanno letti come dichiarazioni d'intenti, non come verità definitive.

## Dodici prove sul campo

La batteria è composta da dodici prove. Le prime dieci sono quelle standard della serie, già usate per tutti gli altri modelli testati qui su AiTalk. Ne ho aggiunte due per l'occasione, il tool calling pratico con Pi Agent e un esercizio di programmazione avanzata, più una variante di autocorrezione guidata sul codice che il modello aveva scritto.

### Scienza e occhi

Il primo ostacolo è sempre lo stesso: spiegare il meccanismo di Higgs, la rottura della simmetria elettrodebole, il modo in cui W e Z acquistano massa mentre il fotone resta leggero. Qwen4 ha risposto con una spiegazione tecnicamente impeccabile, formule scritte senza sbavature, gruppo di gauge corretto, valore di aspettazione di 246 GeV, bosoni di Goldstone inclusi, conteggio dei gradi di libertà esatto. Un po' prolissa, ma la prolissità aveva una funzione. **Voto: 5/5**, 17,3 token al secondo.

Il secondo test è la lettura di un'immagine di bassa qualità con una tabella Excel di vendite. Il modello ha estratto la struttura, i valori esatti (fatturato di 1.796.342 euro, 310 ordini, un dicembre 2018 in calo di 51.931 euro, pari al meno 31 per cento) e ha letto le tendenze: stagionalità, volatilità, relazione inversa tra numero di ordini e valore medio. Ha anche notato, onestamente, la discrepanza tra gli indicatori e il cumulato. Risposta lunghissima, ma lettura precisa anche su un'immagine pessima. **Voto: 5/5**, 17,44 token al secondo.

### Codice e autocorrezione

Il banco di prova classico: trovare in Python il ciclo di lunghezza massima in un grafo non orientato, spiegando la complessità. Qwen4 ha prodotto una soluzione ambiziosa, con decomposizione in componenti biconnesse, potatura basata sul diametro e sei casi di prova. È anche, purtroppo, il punto in cui il modello scivola. La funzione che dovrebbe calcolare il diametro non lo fa, l'ordinamento greedy e la memoizzazione sono descritti nei commenti ma non implementati, e la potatura è matematicamente sbagliata al punto da poter scartare la soluzione ottima. Un codice sofisticato nell'aspetto e fragile nella sostanza, con una documentazione che promette più di quanto il codice mantenga. **Voto: 4/5**, 17,20 token al secondo.

Ho allora chiesto di rileggere il proprio lavoro con occhio critico. Il modello ha individuato i cinque problemi che avevo notato io, ne ha scovati altri quattro che mi erano sfuggiti, tra cui la gestione delle componenti con un solo vertice, e li ha corretti uno per uno con spiegazioni dettagliate. Un'ottima capacità di revisione, ma sollecitata: da solo, quegli errori non li aveva visti. **Voto: 4,5/5**, 17,2 token al secondo.

### Lingue e stanze

Il quarto test chiedeva un viaggio di cinque giorni in Giappone per un cliente francese, itinerario in francese e sezione in italiano. Qui Qwen4 ha mostrato il suo lato più fragile e più divertente. L'itinerario è ricchissimo, con Senso-ji, Kinkaku-ji, Fushimi Inari, il mercato di Nishiki, Gion, e una carrellata di cibi di strada dal taiyaki al takoyaki. La sezione italiana è la migliore della serie, con consigli sugli ingredienti giapponesi e paralleli con la cucina nostrana. Il francese, però, è punteggiato di parole inglesi che si infilano tra le righe, un "many market stalls" e un "ce itinerary" che stridono come una stonatura. **Voto: 4/5**, 16,99 token al secondo.

Il sesto test, con la fotografia di una stanza disordinata da descrivere e riordinare, ha confermato la tendenza. La descrizione è fluida e la strategia (vestiti, letto, scrivania, cavi) è logica e motivata, ma l'italiano si macchia di "objects sparsi ovunque" e di un "immediately" fuori posto, mentre mancano alcuni dettagli come la moquette e le forbici. Un modello capace di vedere bene e di organizzare bene, ma che nel passaggio alla parola scritta si lascia scappare l'inglese, come un interprete stanco a fine giornata. **Voto: 4/5**, 17,47 token al secondo.

### Contesto lungo e memoria

Con la prova del PDF da 240 pagine la quantizzazione e i 25.000 token di contesto in LM Studio hanno dato buona prova di sé, con la stessa impostazione usata con tutti gli altri modelli della serie. Alla richiesta di localizzare le informazioni sulla crescita della generazione video, Qwen4 ha indicato le pagine 126 e 127, la sezione "The Rise of Video Generation", il capitolo sulle prestazioni tecniche, le figure 2.3.11 e 2.3.12 e i modelli principali, da Google Veo a Sora, passando per Runway, Luma e Kuaishou. **Voto: 5/5**, 17,06 token al secondo.

### Pianificare

Nei test di pianificazione il modello dà il meglio. Per la web app di spese familiari ha costruito un monorepo con tutte le cartelle e i file giusti, proposto stack con alternative motivate, disegnato uno schema Prisma completo con cinque modelli, e distribuito il lavoro in sette sprint con consegne e criticità: i formati CSV all'italiana, la gestione di Puppeteer, la deliverability delle email. **Voto: 5/5**, 17,09 token al secondo.

Nella conversazione lunga in quattro turni su un'app di gestione compiti ha mantenuto memoria e coerenza perfette. Ha scelto con decisione i WebSocket, ha giustificato la scelta con un'analisi quantitativa, ha disegnato uno schema database con sei tabelle e tredici indici e ha ragionato sulla scalabilità a diecimila utenti, indicando con intelligenza anche "cosa non serve": niente microservizi, niente Kubernetes, niente Kafka. **Voto: 5/5**, circa 17,2 token al secondo.

Nel piano strategico triennale da CEO di una startup con 10 milioni di finanziamento ha prodotto sei semestri con budget, metriche (churn sotto il 2 per cento, rapporto tra valore e costo del cliente sopra 4 a 1) e stime di organico da 30 a 70-75 persone. Qualche scivolone linguistico ("inability to convertire", "OSSessione") abbassa la qualità di un piano altrimenti eccellente. **Voto: 5/5**, 17,25 token al secondo.

Il test sul paradosso Blorpi, Zippy e Quark, tre affermazioni apparentemente contraddittorie, ha ottenuto una formalizzazione rigorosa in logica dei predicati, una tabella con tre opzioni di correzione e una scelta ben motivata. **Voto: 5/5**, 17,52 token al secondo.

### Mani sulla tastiera

La prova che conta davvero è quella agentica. In una sessione con Pi Agent e llama.cpp ho chiesto di portare requests all'ultima versione in requirements.txt, verificare il file ed eseguire l'installazione. Qwen4 ha usato gli strumenti nell'ordine giusto, leggendo, eseguendo comandi e modificando il file, passando da requests 2.25.0 alla 2.34.2. Quando pip install si è bloccato su pandas 1.3.0, il modello ha fatto una diagnosi impeccabile: Python 3.14 contro librerie del 2021, effetti a catena su flask, sqlalchemy e numpy, e tre soluzioni concrete (aggiornare i pin, creare un ambiente virtuale con Python 3.12, allentare le versioni). È la capacità che un agente deve avere: non sapere tutto, ma sapere che cosa fare quando le cose non vanno. E con llama.cpp e 200.000 token di contesto la velocità è salita a circa 22,3 token al secondo. **Voto: 5/5.**

L'ultimo esercizio, un codice Python da analizzare, correggere e rifattorizzare con le list comprehension, ha confermato la solidità. Qwen4 ha riconosciuto che non c'erano bug logici, ha segnalato lo stile poco pitonico, ha proposto un refactoring corretto con documentazione e ha scritto sei test significativi, compreso il caso dei numeri negativi. **Voto: 5/5**, 17,43 token al secondo.

## Il quadro d'insieme
![tabella1.jpg](tabella1.jpg)

La media complessiva è di 4,73 su 5. In LM Studio con contesto a 25.000 token la velocità si è assestata su circa 17,2 token al secondo, mentre llama.cpp con 200.000 token è arrivato a circa 22,3.

## Hype, realtà e limiti

Il confronto tra la promessa e la pratica produce un bilancio con più sfumature di un titolo. La parte vera è che l'agentic coding è il punto di forza: la sessione con Pi Agent ha mostrato un modello capace di orchestrare strumenti, gestire dipendenze e diagnosticare errori reali, e lo ha fatto meglio di come ha scritto il codice teorico del ciclo massimo. Vera è anche la multimodalità, con una lettura di immagini precisa persino su materiale scadente, e vera è la pianificazione, più dettagliata e strategica di quella di altri modelli provati nella serie.

Gli ingredienti dell'hype sono invece tre. Il primo è l'idea che il modello competa con i più grandi: succede sul lavoro agentico e sulla visione, molto meno nelle lingue, dove gli scivoloni in inglese sono sistematici, e sul codice teorico, dove i bug sono stati gravi. Il secondo è la formula "gira sul tuo laptop", vera ma con tante condizioni: con 32 GB di RAM e una GPU da 16 GB la Q4_K_S è già al limite, e senza quella scheda si diventa lenti. Il terzo è il milione di token di contesto: esiste sulla carta, ma per sfruttarlo serve una memoria che il mio PC non ha, ed è per questo che ho lavorato a 25.000 token in LM Studio e a 200.000 in llama.cpp.

A tenere lo sguardo critico aiutano anche le voci di chi misura da fuori. Artificial Analysis stessa, nel dare al modello il primato della sua classe, lo descrive come lento per compito e molto prolisso: 14,3 minuti medi per ogni compito del suo indice contro una mediana di 5,3, e circa 175 milioni di token prodotti per completare l'intera batteria, quasi il doppio del normale. È una misura diversa dalla velocità di una chat, perché riguarda lunghe sessioni agentiche, ma racconta lo stesso carattere che ho visto io: un modello che scrive tanto. Il team di Qwen ammette del resto che abbassare lo sforzo di ragionamento non garantisce di finire prima, perché un'analisi insufficiente può portare a più tentativi e a più errori.

Chi vince e chi perde da questo rilascio dipende dalla prospettiva. Vince Alibaba, che con un modello piccolo e aperto si guadagna la simpatia della comunità e alimenta un ecosistema attorno alla sua architettura mentre tiene chiuso il flagship. Vincono gli sviluppatori e le piccole aziende che vogliono un assistente agentico senza mandare i propri dati a un fornitore, a patto di avere l'hardware. Perdono, almeno nel breve, i fornitori di modelli compatti a pagamento, il cui vantaggio stava nella comodità e nel prezzo: quando un'alternativa scaricabile gratuitamente si avvicina alle loro prestazioni, giustificare un abbonamento diventa più faticoso. Perde anche chi ha un PC modesto e sperava nel salto di qualità, perché i modelli migliori continuano a chiedere una memoria che non tutti possiedono. Per chi invece fa i conti, l'API di Alibaba costa 0,06 dollari per milione di token in ingresso e 0,36 in uscita, cifre che mettono in discussione la convenienza economica del locale quando l'unico vantaggio è il prezzo. A quel punto la scelta non è più economica ma di principio: privacy, controllo, indipendenza.

Restano domande aperte che i test di un singolo utente non possono chiudere. Quanto di quei difetti linguistici dipende dalla compressione e quanto dal modello? Quanto durerà la generosità di Alibaba nel rilasciare pesi, se il flagship rimane chiuso? E quale sarà il giudizio della comunità quando arriveranno i test indipendenti sulle versioni a più alta precisione? Secondo la newsletter AlphaSignal, citata da Trending Topics, Alibaba avrebbe già presentato in anteprima anche un Qwen4-27B denso: segno che il cantiere è ancora aperto.
![tabella2.jpg](tabella2.jpg)

## Per chi è davvero

Qwen4-35B-A3B non è un assistente generalista. Non è un piccolo GPT tascabile, e non è il modello da affidare a chi vuole un italiano impeccabile o un codice teorico privo di errori. Va usato per quello che è: uno specialista potente, innovativo e prolisso, con un debole per le sessioni lunghe e per il lavoro con gli strumenti.

Ne trarrà vantaggio soprattutto chi sviluppa e cerca un agente locale capace di usare strumenti e correggersi, magari su una macchina simile alla mia, con una GPU da 16 GB o più. Ne trarrà vantaggio chi vuole la visione in un modello solo e apprezza risposte dettagliate e strutturate su pianificazione, schemi di database o analisi logica. Faranno bene a guardare altrove, invece, quelli che hanno meno di 16 GB di VRAM, chi cerca un italiano privo di sbavature e chi ama la concisione, perché Qwen4 è un modello che ama parlare.

La metafora che mi resta in mente è quella di un'auto sportiva con un motore potente e un cambio un po' ruvido: veloce, sofisticata nell'architettura, con qualche impuntamento. Nel lavoro agentico dà il meglio, mentre nella scrittura in italiano il cambio si sente. Chi ha più VRAM del mio PC farà bene a provare le versioni Q5_K_M o Q6_K per capire quanto di quei difetti sia colpa della compressione. Chi cerca un alleato per l'agentic coding su hardware domestico, con llama.cpp e un contesto adeguato, troverà in Qwen4 un compagno di lavoro capace, a patto di non chiedergli di scrivere la lettera di auguri alla nonna.

---

*Nota tecnica: i test sono personali e non scientifici, condotti con il metodo della prima puntata. I dati sui benchmark ufficiali provengono dalla scheda del modello e dalle fonti citate; i risultati con altre quantizzazioni e altro hardware possono differire.*