---
tags: ["Business", "Generative AI", "Applications"]
date: 2026-12-21
author: "Dario Ferrero"
youtube_url: "https://youtu.be/gcbF67nz_YU?si=Nqe76LqbFaM_PjVK"
spotify_url: "https://open.spotify.com/episode/3X8yUrhfFNoYfMhoTaRndr?si=RKryIuZaSk-6cJnGdlBMKw"
---

# Orchestrazione AI: Bending Spoons fa i conti
![bending-spoons-costo-pull-request.jpg](bending-spoons-costo-pull-request.jpg)

*Il comunicato del terzo trimestre contiene due numeri da ingegneri che dicono più di molti discorsi sull'AI: il vantaggio non sta nel modello scelto, ma nel sistema che lo governa. Ma vanno letti con attenzione, perché mostrano una direzione e non tutto il quadro.*

Quasi tutta la crescita di Bending Spoons è stata comprata, e il [comunicato sul terzo trimestre 2026](https://www.businesswire.com/news/home/20261119644909/en/Bending-Spoons-Announces-Q3-2026-Results) lo ammette senza giri di parole. I ricavi salgono a 780 milioni di dollari, il 125% in più dell'anno prima, ma la crescita organica si ferma al 3%. Il resto lo hanno portato le aziende acquisite negli ultimi dodici mesi: Airtable, AOL, Eventbrite, Harvest, MileIQ, Tractive e Vimeo. Più che una storia di crescita classica, è una macchina che compra attività mature e le rimette in sesto.

Nello stesso documento, però, compaiono due righe che c'entrano poco con la finanza e moltissimo con l'ingegneria: le pull request per ingegnere e il costo di inferenza per ciascuna. Sono le righe che interessano a me, perché danno numeri veri a una tesi che avevo abbozzato nei mesi scorsi. La domanda che regge queste pagine è semplice: se la crescita è comprata, da dove arriva il vantaggio? L'azienda risponde che arriva dal modo in cui usa l'AI per trasformare ciò che compra, e quel modo, almeno in parte, si può leggere nei numeri.

## Il numero che non c'era

Una pull request è la proposta formale di aggiungere, modificare o togliere codice in un archivio condiviso, l'unità di lavoro quotidiana di qualunque squadra di sviluppo. Secondo il comunicato, dall'inizio del 2026 le pull request per ingegnere software sono più che quadruplicate, mentre il costo di inferenza per pull request si è circa dimezzato, dopo essere sceso di oltre il 90% da un picco di metà anno.

Il dato sorprende perché le società quotate parlano di produttività in astratto, di efficienza e di leva operativa, e quasi mai scendono a un'unità così minuta come il costo di una singola modifica al codice. Un numero del genere parla agli ingegneri e agli investitori nello stesso momento, ed è per questo che si può smontare da entrambe le parti.

Il meccanismo dichiarato è un'infrastruttura interna, costruita su componenti open source e indipendente da qualunque fornitore, che l'azienda chiama harness. Sceglie in automatico il modello adatto a ogni compito, bilanciando efficacia e costo. Per la maggior parte del lavoro usa modelli a pesi aperti (open-weight) ospitati in casa; i modelli chiusi, più cari, intervengono per i compiti più difficili o rischiosi e per supervisionare il lavoro dei modelli meno potenti. La lezione, se esiste, non riguarda quale modello scegliere ma tutto ciò che gli sta intorno.
![grafico1.jpg](grafico1.jpg)
[Immagine tratta dal PDF ufficiale](https://storage.googleapis.com/bsp-talent-websites-bendingspoons-website-docs-public/financials/2026/bsp_ex99-1-20261119-200358.pdf)

## Dal modello al router

Il comunicato incrocia un percorso che ho fatto in tre tappe. Nella prima, [sostenevo](https://aitalk.it/it/switching-task.html) che la domanda giusta non è quale sia il modello migliore ma quale livello di capacità serva al compito che ho davanti: un modello gratuito o locale per il lavoro ripetitivo, uno di frontiera solo dove il suo vantaggio si misura. La scelta era umana, fatta a mano, in base a costo, difficoltà e sensibilità dei dati. Nella seconda, sul [sorpasso di Opus 5 su Fable 5](https://aitalk.it/it/fable5-opus5-switching-task), l'intuizione trovava conferma nel comportamento delle aziende, che davanti a un modello di punta più caro e vincolato spostavano la spesa verso alternative economiche. Nella terza, il 4 novembre su [Codemotion](https://www.codemotion.com/magazine/it/intelligenza-artificiale/dallo-switching-allorchestrazione-lai-del-futuro-non-sara-un-solo-modello/), il discorso passava dallo switching all'orchestrazione: non basta scegliere bene, serve un sistema che instradi, deleghi, verifichi e misuri il costo da un capo all'altro del processo.

Un'analogia da redazione aiuta. Il modello unico è il cronista tuttofare, l'orchestrazione è il caporedattore che sa a chi affidare il fatto di cronaca, a chi l'inchiesta e chi deve rileggere il pezzo prima che esca. Il router è il caporedattore. Il suo lavoro si scompone in tre gesti: assegnare ogni compito al modello più adatto, lasciare il grosso ai modelli piccoli e chiamare quelli grandi solo quando serve, far controllare il lavoro dei piccoli a un modello più potente. È una mia sintesi, non una classificazione ufficiale: nell'articolo per Codemotion il quadro era più articolato, con selezione, routing, cascata, delega e orchestrazione multi-agente, e la verifica compariva come problema aperto più che come livello risolto.

## Quando la tesi incontra i dati

Qui la teoria incontra una società quotata al Nasdaq che per il 2026 prevede tra 3,07 e 3,09 miliardi di dollari di ricavi. Quando un gruppo di questa scala mette il costo per pull request accanto ai propri conti, il tema smette di essere una curiosità per addetti ai lavori. I riscontri sono tre: un sistema interno che decide per ogni compito, una metrica di costo unitario scelta come vetrina, modelli costosi usati come supervisori. Una cascata vera e propria, quella in cui si prova col modello economico e si sale solo se il risultato non basta, nel comunicato non è dichiarata: si parla di scelta per compito e di supervisione, e come funzioni il dettaglio non c'è.

Non è un caso isolato. La newsletter [Pragmatic Engineer](https://blog.pragmaticengineer.com/the-pulse-tech-companies-move-to-open-ai-models/) raccoglie testimonianze simili: Uber avrebbe ridotto del 34% il costo per richiesta e del 52% quello per sessione, Pinterest parla di costi sotto l'8% rispetto ai modelli chiusi su certi usi, AT&T avrebbe tagliato del 56% la spesa con un calo di qualità attorno al 2%. Le guide di [Anthropic](https://www.anthropic.com/engineering/building-effective-agents) e di [OpenAI](https://developers.openai.com/cookbook/examples/agent_optimization/optimizing_agents_for_cost_and_quality) vanno nella stessa direzione prudente: misurare prima una base di partenza, instradare i passaggi semplici verso modelli piccoli, aggiungere complessità solo quando il guadagno si vede, perché troppo smistamento produce soltanto sovraccarico.

La conclusione onesta è che Bending Spoons conferma la direzione, non la convenienza universale. Mostra che il routing può abbattere il costo unitario; non dimostra che il risparmio resti netto una volta contati qualità, supervisione e complessità. Rispetto agli aneddoti di progetto come [Astra Flash Orchestrator](https://github.com/ethanplusai/astra-flash-orchestrator), dove si parla di riduzioni tra il 94 e il 98,9% su prove locali, almeno qui parla un gruppo soggetto a obblighi di informazione verso il mercato.

## La matematica del picco

Il passaggio più istruttivo è un esercizio di aritmetica che il comunicato lascia al lettore. Se a gennaio una pull request costava 100, oggi, con il costo dimezzato, ne costa circa 50. Dire che dal picco di metà anno il costo è sceso di oltre il 90% significa che quei 50 sono meno del 10% del picco, quindi il picco superava 500: più di cinque volte il livello di gennaio e più di dieci volte quello di oggi. Con gli arrotondamenti di quel "circa la metà" si resta tra quattro e mezzo e cinque e mezzo volte gennaio, e la cautela va dichiarata. In ogni caso, a metà anno ogni modifica al codice costava molto più di prima, e poi l'azienda ha riportato il costo sotto il livello di partenza.

Un secondo conto è speculare. Se le pull request per ingegnere sono quattro volte tante e ciascuna costa la metà, la spesa di inferenza per ingegnere è almeno doppia rispetto a gennaio. Il costo unitario scende, quello totale sale: accade quando un'attività si diffonde perché costa meno, ed è una buona notizia solo se il valore prodotto cresce quanto la spesa.

Il comunicato non spiega perché il costo sia salito. Le ipotesi tecniche non mancano: troppi compiti inviati ai modelli chiusi prima che l'instradamento imparasse a distinguerli, cicli di agenti più lunghi che rileggono lo stesso contesto e moltiplicano i token, capacità di calcolo interna acquistata prima di essere usata a pieno, un cambio nel tipo di modifiche richieste. Che le oscillazioni dipendano dalla messa a punto del router è l'ipotesi più elegante e più coerente con la tesi, ma resta un'ipotesi.

Un costo che crolla del 90% dal picco non racconta soltanto un risparmio, racconta un apprendimento, e la domanda interessante diventa quanto sia costato impararlo: quante bollette alte, quanti cicli sprecati, quanto lavoro di taratura prima di arrivare a quella curva.
![slide1.jpg](slide1.jpg)

## Ciò che manca

Bending Spoons pubblica il costo per pull request, ma non il tasso di successo delle pull request, il costo dei tentativi ripetuti, la qualità del codice prodotto, il tempo umano di revisione o la quota di errori che sfuggono ai controlli. Sono le misure che servono davvero a giudicare un flusso di lavoro orchestrato, e un costo unitario senza di esse è come il contachilometri di un'auto di cui non si sa se arrivi a destinazione. Non dichiara nemmeno se il dato sia corretto per dimensione e complessità delle modifiche, né cosa comprenda la voce inferenza: per i modelli chiusi è la fattura del fornitore, per quelli ospitati in casa sono server, energia e ammortamenti, e come li conti il comunicato non lo dice.

La metrica ha poi un difetto noto a chiunque abbia gestito una squadra: quando una misura diventa un obiettivo smette di essere una buona misura. Pull request più piccole e più frequenti fanno salire il numero anche se il valore resta uguale, e il costo per pull request soffre dello stesso male. Non c'è peraltro una guidance sul costo: è una priorità operativa, non un impegno verificabile trimestre per trimestre. AT&T, almeno stando al resoconto citato, accompagna il risparmio con una stima del calo di qualità; qui la stima manca.

Il tema della verifica merita chiarezza. Un sistema in cui un modello piccolo scrive e uno grande controlla promette di rileggere ogni passaggio. Resta da sapere quanto lavoro controlla, con quali criteri e con quale tasso di errori. Il comunicato dice che i modelli chiusi supervisionano quelli aperti; non dice su quale quota di lavoro né con quale esito. In altre parole Bending Spoons misura il costo per pull request, ma non il costo per pull request corretto per la qualità. È il primo passo, non il traguardo.

## Cosa guardare ora

Nei prossimi trimestri conviene osservare, almeno per l'aspetto ingegneristico, due cose, senza azzardare previsioni. La prima è il costo per pull request, che può continuare a scendere o stabilizzarsi, e che può diventare un obiettivo dichiarato oppure restare una vetrina. La seconda è la qualità: vedremo tassi di successo, tentativi ripetuti, errori?

Chi vince da uno scenario così? Chi sa misurare e governare il sistema, i fornitori di modelli a pesi aperti e di capacità di calcolo, e chi teme la dipendenza da un solo fornitore. Chi rischia? I venditori di modelli chiusi buoni per tutto, e le aziende senza dati né competenze per costruirsi un router proprio, perché il costo d'ingresso resta alto. Sul lungo periodo resta aperto se un vantaggio costruito su componenti ordinarie e modelli intercambiabili possa durare, visto che chiunque può copiare l'idea. A breve ci si chiede se altre aziende seguiranno l'esempio con numeri analoghi.

Bending Spoons non dimostra che l'orchestrazione sia sempre la scelta giusta. Dimostra che è diventata abbastanza matura da essere misurata, raccontata e discussa in un comunicato finanziario, ed è un passaggio di fase, non un punto d'arrivo. Ha messo sul tavolo un numero che il mercato non era abituato a vedere. Ora la domanda è se quel numero racconta tutta la storia o solo la parte più comoda.