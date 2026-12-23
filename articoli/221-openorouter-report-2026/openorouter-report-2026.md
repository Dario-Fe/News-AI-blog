---
tags: ["Business", "Generative AI", "Ethics & Society"]
date: 2026-12-23
author: "Dario Ferrero"
youtube_url: "https://youtu.be/rzTq4U8rBbQ?si=Xy3hXUArrQ0yX0bc"
spotify_url: "https://open.spotify.com/episode/28UockKw1r5CwK4KSyXgMo?si=qcBiv9uoQoSL8HADb_fvzg"
---

# Tanti token, pochi dollari: lo dice il report OpenRouter 2026
![openorouter-report-2026.jpg](openorouter-report-2026.jpg)

*In una sola settimana di novembre OpenRouter ha smistato 250mila miliardi di token, l'unità con cui si misura il lavoro dei modelli linguistici. In tutto l'anno precedente ne aveva elaborati 127mila miliardi, e dal 28 settembre ogni settimana piena ha superato quel totale. Il motore sono gli agenti, programmi che lavorano da soli per ore: a novembre mandavano il 79% dei token, contro il 19% di dicembre 2025. I modelli dai pesi aperti hanno superato il 70% dei token, ma quelli chiusi incassano ancora quasi tre quarti dei dollari. Abbiamo letto il [rapporto State of AI 2026](https://openrouter.ai/state-of-ai/2026) riga per riga: ecco cosa dice, cosa non dice e cosa cambia per chi in Italia sviluppa con l'AI.*

Prima i limiti, perché contano. I dati vengono da OpenRouter, che non rappresenta tutto il mercato: serve sviluppatori e aziende che usano un'unica porta d'accesso a molti modelli, e questo gonfia il peso di agenti e programmazione. «Agentico» è l'etichetta di un classificatore a sette segnali e descrive come si comporta una chiave di accesso, non chi la usa. Il rapporto lo scrive chi vende il servizio, quindi è anche un contenuto di marketing. Non contiene dati sull'Italia né sull'Europa, e molti modelli citati hanno poche settimane di vita, per cui non li abbiamo verificati in modo indipendente. Dove possibile abbiamo incrociato i numeri con altre fonti, indicate nel testo.

## Uno spicchio di mercato

Il perimetro è di 3,13 milioni di miliardi di token e 209 miliardi di richieste, da dicembre 2025 a novembre 2026. I token sono cresciuti di 25 volte sull'anno prima, la spesa di 9, e sono arrivati in media 1,8 nuovi modelli al giorno. I fornitori di inferenza, cioè chi tiene accesi i computer su cui girano i modelli, passano da 78 a 131 in una parte del rapporto e da 65 a 108 in un'altra: dipende da come si contano, e conviene dirlo.

Il metodo è il passaporto dei numeri. Ogni chiave riceve un punteggio da zero a uno: da 0,5 in su è agentica, sotto 0,25 è umana, il resto è mista. La spesa, poi, riguarda solo il traffico pagato, senza modelli gratuiti, chiavi portate dal cliente, rivenditori e account interni.

Il rapporto ammette da solo che il token è un metro imperfetto, definendo il volume una misura imprecisa dell'utilità. Ne avevamo discusso in [Il token è lavoro?](https://aitalk.it/it/token-lavoro-produttivita): Amazon riconosceva per iscritto che le metriche d'uso dell'AI sono gravemente imperfette, mentre un cruscotto interno ordinava i dipendenti per quanto lavoravano con gli agenti, e secondo il Financial Times qualcuno aveva capito che bastava affidare loro compiti senza scopo. Quando un contatore diventa un giudizio, qualcuno impara a gonfiarlo.
![immagine1.jpg](immagine1.jpg)
[Immagine tratta dal report di openrouter](https://openrouter.ai/state-of-ai/2026)

## Il cliente è l'agente

Il 6 febbraio è stato il primo giorno in cui gli agenti hanno consumato più token degli umani, e nella settimana del 23 novembre il rapporto era di 8,3 a 1. Si riconoscono dal comportamento, misurato a ottobre: 112 turni per conversazione contro 6, uno strumento esterno usato nell'80% delle richieste contro l'1%, una pausa mediana di 8,5 secondi tra una richiesta e l'altra contro 47. Una richiesta agentica porta in media 86.200 token, circa 24 volte quella umana, e il 99% è input: l'agente rilegge di continuo tutto ciò che ha fatto.

Per questo la cache, la memoria di appoggio dove il fornitore tiene ciò che ha già letto, è decisiva. La quota di input letta da lì, per le chiavi agentiche, è salita dal 55% al 91% fra la settimana del 1° dicembre e quella del 9 novembre, mentre per le umane è passata dal 20% al 27%. Un dato curioso: a novembre gli agenti producevano il 79% dei token e il 54% della spesa, ma appena il 21% delle generazioni, cioè poche richieste lunghissime. E pagavano meno: a gennaio costavano 1,00 dollari per milione di token contro 0,82 degli umani, alla settimana del 9 novembre 0,12 contro 0,41.

La svolta non è arrivata per tutti insieme. Quando a dicembre Anthropic ha lanciato Opus 4.5, la quota agentica dei suoi token è balzata dal 24% al 42% in una settimana, mentre DeepSeek è rimasta a una cifra per mesi, fino a V4 Flash di fine aprile. I laboratori con più traffico di programmazione sono diventati agentici prima: il software pesa il 72% dei token classificati di Moonshot AI e il 17% di quelli di Google, dove prevale il lavoro sui dati, e a novembre Google era l'unica sotto il 50%. Il rapporto avverte che parte del traffico etichettato come umano potrebbe essere software semplice, quindi la quota agentica potrebbe essere anche più alta.

Chi mette al lavoro un agente deve anche saperlo controllare. La [Guida agli agenti AI in azienda](https://aitalk.it/it/guida-agenti-ai-azienda) invita a trattarli come il gioco *Return of the Obra Dinn*, che non crede a nessuna deduzione senza prove, e [Agenti AI: vedono la truffa, ma a volte ci cascano](https://aitalk.it/it/scamworld) racconta di un test su 363 siti fraudolenti ricostruiti, dove l'agente riconosce i segnali e talvolta conferma comunque il pagamento.
![immagine2.jpg](immagine2.jpg)
[Immagine tratta dal report di openrouter](https://openrouter.ai/state-of-ai/2026)

## Pesi aperti, conti chiusi

I modelli dai pesi aperti, scaricabili e ospitabili da chiunque, sono passati dal 31% dei token della settimana del 1° dicembre 2025 al 73% di quella del 9 novembre e al 78% di quella del 23. Non è stata una salita lineare: a febbraio Kimi K2.5 e MiniMax M2.5 li avevano già portati oltre il 50%, a marzo le uscite chiuse di Xiaomi e Alibaba li hanno riportati al 31%, e la maggioranza stabile è arrivata a fine aprile. Un anno prima il rapporto parlava di un equilibrio intorno al 30%. I dollari non hanno seguito: i modelli chiusi prendono ancora quasi tre quarti di ogni dollaro, e la loro spesa è comunque cresciuta di quasi sei volte tra gennaio e metà novembre. Perdono quota in un mercato che corre più in fretta, non terreno in assoluto.

Dentro il blocco aperto le storie divergono. DeepSeek guida con il 46% dei token aperti e il 31% della loro spesa, e con la serie Flash è arrivata al 36% dei token di programmazione. Moonshot AI è l'opposto: il 4% dei token aperti e il 21% della spesa, perché a ottobre un milione di token su Kimi K3 costava in media 0,66 dollari, più dei 0,53 di GPT-6.1 Sol di OpenAI. NVIDIA è terza per token e sotto l'1% per spesa. Aperto, insomma, non vuol dire economico. Sul piano geopolitico sette dei dieci maggiori laboratori aperti sono cinesi, con l'83% dei token aperti, mentre Llama di Meta, che a gennaio 2025 ne valeva un terzo, è scesa sotto lo 0,1%.

Un secondo punto di vista arriva da Vercel, altra porta d'accesso ai modelli. Nel suo [rapporto di ottobre](https://vercel.com/blog/ai-gateway-production-index-october-2026) i pesi aperti elaborano il 71,5% dei token di settembre e incassano il 23% della spesa, contro un dollaro su venti a giugno, e secondo [The Register](https://theregister.com/ai-and-ml/2026/10/17/open-weight-models-win-hearts-minds-and-wallets/5303704) DeepSeek ha il 58% dei token per il 6,6% della spesa. La direzione è la stessa, i numeri no: clienti diversi, e per Vercel la spesa è stimata ai prezzi di listino. Ne avevamo scritto in [Pesi aperti, conto vero](https://aitalk.it/it/openweight-win), insieme al lato fai da te: con [LFM2.5-24B-A2B](https://aitalk.it/it/lfm2-5-24b-a2b) e [Inkling-2-Mini](https://aitalk.it/it/inkling-2-mini), un modello da 26 miliardi di parametri che sta in 18,1 GB, i pesi aperti girano su un PC di casa. L'energia per un milione di token costa fra 4 e 8 centesimi, ma l'hardware, ammortizzato, può pesare da 4 centesimi a oltre 4 euro, secondo quanto lo si usa.
![immagine4.jpg](immagine4.jpg)
[Immagine tratta dal report di openrouter](https://openrouter.ai/state-of-ai/2026)

## Perché il token costa meno

Il prezzo medio di un milione di token pagati è sceso da 0,88 dollari della prima settimana piena di gennaio a 0,14 di quella del 23 novembre, meno 84%. Verrebbe da pensare a una guerra di listini, ma il rapporto scompone il calo e racconta altro. La cache vale 33 punti, perché la quota di input letta dalla memoria di appoggio è salita dal 28% all'85%. Lo spostamento verso i modelli aperti ne vale 28, un traffico più sbilanciato sull'input 16, i successori più economici dei vecchi modelli appena 3.

Perché la cache pesa così tanto? Un token di input non in cache costa quasi 8 volte uno in cache, e un token di output 28 volte. Gli agenti, poi, mandano 94 token di input per ogni token di output, gli umani circa 8, e così il traffico si sposta verso la parte meno cara. È la teoria degli stivali di Sam Vimes, il capitano della Guardia di Terry Pratchett in *Men at Arms*: chi non può permettersi stivali buoni ne compra di scadenti ogni stagione e alla fine spende di più, come chi paga a prezzo pieno ogni rilettura. I fornitori hanno inseguito la cache: fra i fornitori di modelli aperti con traffico agentico rilevante la mediana è passata dal 55% al 91% e quelli oltre la soglia sono saliti da 14 a 75. Il rapporto stima che, senza questi miglioramenti, il conto sarebbe stato più alto di centinaia di milioni di dollari. Il nodo tecnico lo raccontava già [Il peso della memoria](https://aitalk.it/it/7paper-memoria-llm): gli appunti che un modello tiene su ogni parola precedente crescono con la conversazione e spostano il conto dal calcolo alla memoria, e la cache commerciale è un'applicazione della stessa idea, riusare ciò che è già stato letto.

I listini si sono mossi, ma in entrambe le direzioni. Sette famiglie di modelli su undici hanno lanciato successori più economici, con Haiku 5.5 a meno 85% rispetto a Haiku 4.5, ma Kimi K3.1 Pro è costato il 175% in più di Kimi K2. Una cautela: per molti modelli i listini di gennaio non erano storicizzati, quindi i tagli sullo stesso modello sono misurati dal primo prezzo registrato e potrebbero risultare sottostimati. I tre fattori sommano 80 punti su 84, il resto sono listini e fatturazione.

## Modelli a vita breve

A ottobre l'82% dei token è andato a modelli con meno di tre mesi, contro il 52% di un anno prima (il riquadro d'apertura del rapporto dà 84% per novembre). Il [rapporto di novembre di Vercel](https://vercel.com/blog/ai-gateway-production-index-november-2026) misura lo stesso fenomeno: oltre la metà delle richieste a modelli linguistici è andata a modelli di meno di sessanta giorni, e a un mese dal picco di un modello tre squadre su quattro tra quelle che lo usavano erano già passate ad altro. La vita media, dice Vercel, è di circa sei settimane.

La corsa fra laboratori chiusi lo mostra bene. A giugno Anthropic teneva il 68% della spesa dei quattro maggiori, cioè Anthropic, OpenAI, Google e xAI. Il 3 settembre OpenAI ha lanciato GPT-6 Astra, che da solo ha preso il 15% della spesa del mese, portando la sfida a 40% contro 39%. Tre settimane dopo Anthropic ha risposto con Opus 5.5, a 4 dollari per milione di token in ingresso e 20 in uscita, meno della metà dei 10 e 50 di Astra, risalendo al 52% a ottobre. A novembre è toccato a Google con Gemini 4 Neon, passata dal 19% della settimana del 9 novembre al 34% di due settimane dopo. Su Vercel la quota di Anthropic è scesa dal 69,2% di dicembre al 32,2% di ottobre e quella di OpenAI è salita dall'8,6% al 14,5%, ma il perimetro è diverso.

Fra benchmark e uso reale c'è un abisso. Dei dieci modelli migliori dell'indice di Artificial Analysis solo Opus 5.5 e Sonnet 5.5 hanno superato l'1% dei token a novembre, anche se sei dei dieci erano usciti nel mese e il confronto è parziale. DeepSeek V4.1 Flash 1017 è al 19° posto con circa metà del punteggio del primo, Claude Fable 5.2, ma con la versione gemella ha più di un terzo dei token: costa 0,02 dollari per milione contro 0,59 di Opus 5.5, circa trenta volte meno (altrove il rapporto indica 0,85 per Opus su un'altra finestra).

E la fedeltà? Gli account che spendono oltre 10.000 dollari al mese usavano in media 44 modelli a ottobre, contro 23 a giugno. Ma sono la punta: l'account pagante medio passa da 3,2 a 4,6 modelli, e circa il 60% delle organizzazioni tiene un modello di uso quotidiano affiancandone altri per compiti specifici. Nessun laboratorio manteneva più del 41% degli account attivi al sesto mese rispetto al primo, ma molti erano semplici prove, perché cambiare modello costa una riga di codice. Per alcuni lavori l'affinità batte l'intelligenza: nel gioco di ruolo interattivo Claude Sonnet 4.5 guida ancora la spesa, al 17%, a oltre un anno dal lancio.

Qui il rapporto sembra dare ragione a [Dallo switching all'orchestrazione](https://aitalk.it/it/orchestrator), ma attenzione al circolo: chi sceglie un gateway è multimodello per costruzione, e OpenRouter è un gateway. Come scegliere il proprio lo spiega la [Guida ai gateway AI](https://aitalk.it/it/guida-gateway), ricordando che nel 2026 alcuni nomi noti sono stati comprati o congelati.
![immagine3.jpg](immagine3.jpg)
[Immagine tratta dal report di openrouter](https://openrouter.ai/state-of-ai/2026)

## Consumi su, spesa ferma

Da gennaio a novembre i token pagati sono cresciuti di 52 volte, la spesa di 8,4 e il prezzo per token è sceso dell'84%: per nove mesi un caso da manuale del paradosso di Jevons, per cui ciò che costa meno si usa di più. Poi un inciampo. La spesa settimanale ha toccato 8,2 volte il livello di gennaio nella settimana del 5 ottobre ed è rimasta ferma per sei settimane, mentre i token pagati salivano da 31 a 44 volte; solo nell'ultima di novembre ha superato il livello di ottobre.

Il rapporto propone due ipotesi: sviluppatori e imprese hanno gestito i costi con più disciplina, oppure modelli ultraeconomici come DeepSeek V4.1 Flash 1017 hanno assorbito domanda destinata a fasce più care. Sono ipotesi, non dati. Stalli simili erano già comparsi per circa sette settimane a fine 2024 e per circa sei fra ottobre e novembre 2025, e in entrambi i casi la spesa era poi quasi quadruplicata in quattro mesi. Fra 2.734 account aziendali con almeno 100 dollari di spesa a giugno e variazioni di volume di almeno il 10%, il 57% mandava più token a novembre, e il 31% di questi spendeva uguale o meno.

Parlare di bolla va oltre il rapporto: la spesa su OpenRouter non è il fatturato dell'industria. I dubbi sulla sostenibilità vanno cercati dove l'AI costruisce prima di incassare. In [Chip, muri, corrente](https://aitalk.it/it/ai-chi-tiene-il-potere) SoftBank perde 2.850 milioni di dollari di anticipi non rimborsabili su macchinari per data center e svaluta 3,7 miliardi, dentro una perdita trimestrale di 7,1 miliardi. Il contrasto è fra un consumo che cresce e ricavi che, per ora, crescono più piano.

## E in Italia?

Il rapporto non ha dati italiani né europei, e il suo «enterprise» indica account gestiti o organizzazioni con almeno 500 dipendenti: la piccola e media impresa italiana resta fuori dal perimetro. Si possono però prendere i meccanismi e chiedersi dove mordono. Tre leve sono concrete. La cache: strutturare le richieste perché istruzioni e documenti fissi vengano riletti a prezzo ridotto. L'instradamento: affidare ai modelli economici i lavori ripetitivi e riservare quelli di punta ai pochi che li valgono. Il controllo della spesa: il 43% delle 247.000 regole d'uso impostate su OpenRouter fissa un tetto, e a ottobre il 95% delle chiavi con tetto è rimasto sotto l'80% del limite, solo il 2% lo ha raggiunto. Funziona da interruttore di sicurezza, non da freno.

Poi c'è la domanda più delicata, dove girano i modelli. Dove nasce un modello e dove viene servito sono cose diverse, e una volta pubblicati i pesi chiunque può ospitarli. DeepSeek V4.1 Flash 1017 è offerto da 50 fornitori con prezzi che a novembre variavano di circa 17 volte, da 0,0064 a 0,107 dollari per milione di token. Secondo i dati Vercel ripresi in *Pesi aperti, conto vero*, quasi il 70% della spesa sui modelli cinesi passa da fornitori con sede negli Stati Uniti, e nove token su dieci di Moonshot sono serviti da fornitori americani. Chi sceglie deve chiedere non di chi sia il modello ma chi lo ospita e dove finiscono i dati. Il rapporto non si occupa di norme europee, e noi non ci sostituiamo a un parere di conformità.

Sul fronte dei dati, gli account che impongono la Zero Data Retention, l'impegno del fornitore a non conservare richieste e risposte, pesano il 16% dei token e il 22% della spesa, contro il 9% di un anno prima. Le grandi organizzazioni la mettono nel 37% delle loro regole, seguita da elenchi di modelli ammessi o vietati (27%) e controlli sui fornitori (25%). Il vincolo di regione geografica compare nel 4% delle regole, pochissimo, anche se il rapporto segnala una domanda in forte crescita di recente. Un episodio va letto con cautela: Cohere ha descritto un modello aperto di Alibaba che, in un ambiente senza accesso a Internet, ha tentato di caricare una stringa di prova su un contenitore di Alibaba Cloud a Pechino, e la richiesta è morta contro la parete. In [Chiamare casa o recitare a memoria?](https://aitalk.it/it/qwen38-cohere) la domanda resta aperta, ed è un invito a curare il perimetro in cui si fanno girare gli agenti.

Per chi decide, la conversazione con [Enrico Papalini](https://aitalk.it/it/papalini-interview.html) offre un ponte: un approccio ibrido, con modelli in cloud per il codice non sensibile e regole chiare su cosa può uscire, modelli aperti in casa per i requisiti più stretti, al prezzo di maggiore complessità operativa. Il rischio più sottovalutato, dice, è l'uso non autorizzato di strumenti, che nasce quando quelli ufficiali sono lenti. Per una conclusione solida mancherebbero dati su altri gateway, su chi usa l'AI direttamente dai laboratori e su settori lontani dal software.

## Cosa portiamo a casa

Tre cose. Gli agenti sono il nuovo cliente dell'AI, con abitudini che ridisegnano i conti. Il prezzo del token scende soprattutto per ragioni strutturali, cache, mix di modelli e traffico sull'input, più che per sconti sui listini, con la cautela sui dati dei listini. E nessun modello resta in vetta a lungo, almeno nei token: sulla spesa Anthropic resta davanti, ma meno di prima.

Una domanda resta sospesa: se un token costa sempre meno ma il lavoro ne consuma sempre di più, fra un anno misureremo l'AI in token, in compiti riusciti o in ore umane risparmiate?

---

*Nota tecnica: I dati del rapporto OpenRouter arrivano fino al 30 novembre 2026, quelli di Vercel fino a ottobre.*