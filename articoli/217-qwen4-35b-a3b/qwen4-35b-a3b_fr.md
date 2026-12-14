---
tags: ["Generative AI", "Training", "Applications"]
date: 2026-12-14
author: "Dario Ferrero"
---

# Qwen4-35B-A3B en local : bien, mais pas très bien
![qwen4-35b-a3b.jpg](qwen4-35b-a3b.jpg)

*Alibaba a la manie de baptiser ses modèles avec des sigles qui ressemblent à des plaques d'immatriculation, et Qwen4-35B-A3B ne fait pas exception. Derrière ces caractères se cache pourtant une promesse précise : un modèle téléchargeable et gratuit qui, avec seulement trois milliards de paramètres actifs par mot généré, ambitionne de devenir l'assistant à tout faire de ceux qui ne possèdent pas de centre de données. Publié début décembre 2026 sous licence Apache 2.0, donc libre même pour un usage commercial, [la fiche officielle sur Hugging Face](https://huggingface.co/Qwen/Qwen4-35B-A3B) le présente comme le premier modèle ouvert de la nouvelle famille Qwen4.*

Il naît de la même architecture que Qwen4-Max, le grand frère qu'Alibaba garde au contraire sous clé. Il offre un contexte natif d'un million de tokens, lit les images et les vidéos, et affiche une vocation déclarée pour les tâches agentiques, celles où le modèle ne se contente pas de répondre mais utilise des outils, modifie des fichiers, lance des commandes et corrige le cap quand quelque chose tourne mal.

C'est Artificial Analysis, la société qui mesure les modèles avec son propre indice indépendant, qui a complété le tableau. Selon ce que [rapporte Trending Topics](https://www.trendingtopics.eu/qwen4-35b-alibaba-open-weight-artificial-analysis-en/), avec 25 points, Qwen4-35B-A3B est le modèle le plus intelligent sous les 150 milliards de paramètres, cinq longueurs devant [Inkling 2 Mini](https://aitalk.it/it/inkling-2-mini), la proposition avec laquelle Thinking Machines avait montré qu'un modèle sérieux peut tourner sur un portable. Des titres de ce genre font du bruit, mais ils restent des chiffres recueillis par d'autres, sur des machines qui ne sont pas la mienne.

Ce qui m'intéresse est une autre question, plus terre à terre : que reste-t-il d'une telle promesse quand le modèle s'installe sur un PC de milieu de gamme et qu'on lui demande de travailler ? La méthode est celle du [premier épisode de la série](https://aitalk.it/it/qwen3.5-locale-puntata1.html) : un test personnel, non scientifique, avec mes prompts et mes notes, le jugement d'un utilisateur exigeant plutôt que la sentence d'un benchmark.

## Le banc d'essai

Le laboratoire est toujours le même, et pour les détails je renvoie à l'épisode inaugural : un AMD Ryzen 7700, 32 Go de RAM DDR5 et une Radeon RX 9060 XT avec 16 Go de mémoire vidéo. Une configuration que beaucoup de passionnés reconnaîtront comme la leur, loin du matériel de laboratoire et proche de ce que l'on trouve dans les foyers. Pour les essais en chat j'ai utilisé LM Studio, avec un contexte de 25 000 tokens, les 41 couches du modèle sur le GPU, huit threads et un batch 2048/512. Pour le test pratique avec les outils j'ai en revanche utilisé llama.cpp, avec le contexte porté à 200 192 tokens et l'option qui active les modèles de chat pour le tool calling, toujours avec toutes les couches sur la carte graphique. Pi Agent faisait office de metteur en scène de la session.

Le choix de la quantification mérite une explication. Quantifier signifie compresser les poids du modèle en utilisant moins de bits pour chacun, comme enregistrer une photographie en JPEG à une qualité plus basse : le fichier devient maniable, quelques détails se perdent. J'ai utilisé la Q4_K_S, 34,8 Go, la plus compressée de la série Q4, parce que c'était celle qui me permettait d'avoir des vitesses d'usage quotidien. C'est donc un test de survie sur ma configuration, et non une mesure du potentiel maximal du modèle. Je n'exclus pas qu'avec Q5_K_M ou Q6_K certains défauts que nous verrons s'atténuent, mais je n'ai pas pu le vérifier.

## Petit à l'extérieur, énorme à l'intérieur

Le sigle doit être déchiffré. Ce 35B, ce sont les 35 milliards de paramètres du cœur du modèle, cet A3B rappelle que seuls trois travaillent à la fois. Il s'agit d'une architecture Mixture of Experts, que j'imagine comme le casting des voix intérieures de *Disco Elysium*, le jeu vidéo où chaque compétence du protagoniste prend la parole avec sa propre personnalité. Ici les personnages sont 256 experts, et pour chaque mot huit plus un partagé sont sollicités, tandis que les autres restent muets. Le modèle sait énormément de choses, mais n'en met en jeu qu'une fraction, et cela explique pourquoi une créature de 35 milliards parvient à produire du texte à une vitesse qu'un modèle dense de même taille ne peut que rêver d'atteindre.

Il y a ensuite la question de l'attention, le mécanisme par lequel un modèle décide à quelles parties du texte prêter l'oreille. L'attention classique devient coûteuse quand le texte s'allonge, et c'est pourquoi Qwen4 alterne deux stratégies : trois blocs d'attention linéaire, qui tiennent un résumé toujours à jour de ce qui a été lu, et un bloc d'attention éparse, qui ne consulte que les passages les plus pertinents. C'est comme lire un roman en tenant un carnet de notes et, de temps en temps, en feuilletant les pages marquées. Le résultat annoncé est une mémoire de travail bien plus légère, qui rend réaliste ce million de tokens de contexte, 1 048 576 pour être précis.

Le détail le plus curieux est cependant caché dans la fiche technique. Le modèle pèse environ 57 milliards de paramètres au total, car aux 35 du noyau s'ajoutent 20 milliards d'une gigantesque table d'embeddings, une sorte de dictionnaire de paires et de triples de tokens de dix millions d'entrées, et 2 milliards dédiés à prédire plusieurs mots à l'avance. Une bibliothèque qui rappelle celle de Borges, mais ordonnée, avec chaque séquence à son rayon. Selon Trending Topics, cette table ne doit pas tenir entièrement en mémoire et peut être lue depuis le disque, et c'est la raison pour laquelle la version en 4 bits tourne même sur un Mac de 32 Go. Pour moi, cela explique aussi pourquoi 34,8 Go de fichier parviennent à coexister avec 32 Go de RAM et 16 de VRAM.

Sur le front de la vision, la fiche décrit un modèle doté d'un encodeur visuel intégré. Dans la version GGUF que j'ai utilisée, il faut cependant aussi le fichier mmproj, le composant supplémentaire qui permet à llama.cpp et à LM Studio de regarder les images. Rien de dramatique, mais ceux qui s'attendent à un seul fichier à charger feraient bien de vérifier. Quant à la licence, Apache 2.0 signifie que les entreprises et les développeurs peuvent télécharger, modifier et revendre le travail sans demander la permission.

Sur les benchmarks annoncés, je préfère être prudent. Le score de 25 d'Artificial Analysis est confirmé par la source indépendante, tandis que sur Terminal-Bench, qui mesure le travail en ligne de commande, le modèle résout 21,2 pour cent des tâches contre 47,5 pour le grand frère Qwen4-Max, qui atteint 43 dans l'indice général. Les comparaisons avec Qwen3.8-27B et avec le plus grand Qwen3.8-Flash-Next, citées dans les communications officielles, viennent des mêmes auteurs : il faut les lire comme des déclarations d'intention, non comme des vérités définitives.

## Douze épreuves sur le terrain

La batterie se compose de douze épreuves. Les dix premières sont celles, standard, de la série, déjà utilisées pour tous les autres modèles testés ici sur AiTalk. J'en ai ajouté deux pour l'occasion, le tool calling pratique avec Pi Agent et un exercice de programmation avancée, plus une variante d'autocorrection guidée sur le code que le modèle avait écrit.

### Science et yeux

Le premier obstacle est toujours le même : expliquer le mécanisme de Higgs, la brisure de la symétrie électrofaible, la manière dont W et Z acquièrent une masse tandis que le photon reste léger. Qwen4 a répondu par une explication techniquement impeccable, des formules écrites sans bavure, un groupe de jauge correct, une valeur d'espérance de 246 GeV, des bosons de Goldstone inclus, un décompte exact des degrés de liberté. Un peu prolixe, mais la prolixité avait une fonction. **Note : 5/5**, 17,3 tokens par seconde.

Le deuxième test est la lecture d'une image de basse qualité avec un tableau Excel de ventes. Le modèle a extrait la structure, les valeurs exactes (chiffre d'affaires de 1 796 342 euros, 310 commandes, un décembre 2018 en baisse de 51 931 euros, soit moins 31 pour cent) et a lu les tendances : saisonnalité, volatilité, relation inverse entre le nombre de commandes et la valeur moyenne. Il a aussi noté, honnêtement, l'écart entre les indicateurs et le cumul. Réponse très longue, mais lecture précise même sur une image épouvantable. **Note : 5/5**, 17,44 tokens par seconde.

### Code et autocorrection

Le banc d'essai classique : trouver en Python le cycle de longueur maximale dans un graphe non orienté, en expliquant la complexité. Qwen4 a produit une solution ambitieuse, avec décomposition en composantes biconnexes, élagage fondé sur le diamètre et six cas de test. C'est aussi, hélas, le point où le modèle glisse. La fonction censée calculer le diamètre ne le fait pas, le tri glouton et la mémoïsation sont décrits dans les commentaires mais non implémentés, et l'élagage est mathématiquement faux au point de pouvoir écarter la solution optimale. Un code sophistiqué en apparence et fragile sur le fond, avec une documentation qui promet plus que ce que le code tient. **Note : 4/5**, 17,20 tokens par seconde.

Je lui ai alors demandé de relire son propre travail d'un œil critique. Le modèle a identifié les cinq problèmes que j'avais remarqués, en a déniché quatre autres qui m'avaient échappé, dont la gestion des composantes à un seul sommet, et les a corrigés un par un avec des explications détaillées. Une excellente capacité de révision, mais sollicitée : tout seul, il n'avait pas vu ces erreurs. **Note : 4,5/5**, 17,2 tokens par seconde.

### Langues et chambres

Le quatrième test demandait un voyage de cinq jours au Japon pour un client français, itinéraire en français et section en italien. Ici Qwen4 a montré son côté le plus fragile et le plus amusant. L'itinéraire est très riche, avec Senso-ji, Kinkaku-ji, Fushimi Inari, le marché de Nishiki, Gion, et une kyrielle de plats de rue du taiyaki au takoyaki. La section italienne est la meilleure de la série, avec des conseils sur les ingrédients japonais et des parallèles avec notre cuisine. Le français, en revanche, est ponctué de mots anglais qui s'insèrent entre les lignes, un « many market stalls » et un « ce itinerary » qui sonnent comme une fausse note. **Note : 4/5**, 16,99 tokens par seconde.

Le sixième test, avec la photographie d'une chambre en désordre à décrire et à ranger, a confirmé la tendance. La description est fluide et la stratégie (vêtements, lit, bureau, câbles) est logique et motivée, mais l'italien se tache de « objects sparsi ovunque » et d'un « immediately » mal placé, tandis que manquent certains détails comme la moquette et les ciseaux. Un modèle capable de bien voir et de bien organiser, mais qui, au passage à l'écrit, laisse échapper l'anglais, comme un interprète fatigué en fin de journée. **Note : 4/5**, 17,47 tokens par seconde.

### Contexte long et mémoire

Avec l'épreuve du PDF de 240 pages, la quantification et les 25 000 tokens de contexte dans LM Studio ont fait bonne figure, avec les mêmes réglages que pour tous les autres modèles de la série. Prié de localiser les informations sur la croissance de la génération vidéo, Qwen4 a indiqué les pages 126 et 127, la section « The Rise of Video Generation », le chapitre sur les performances techniques, les figures 2.3.11 et 2.3.12 et les principaux modèles, de Google Veo à Sora, en passant par Runway, Luma et Kuaishou. **Note : 5/5**, 17,06 tokens par seconde.

### Planifier

Dans les tests de planification, le modèle est à son meilleur. Pour la web app de dépenses familiales, il a construit un monorepo avec tous les dossiers et fichiers adéquats, proposé une stack avec des alternatives motivées, dessiné un schéma Prisma complet avec cinq modèles, et réparti le travail en sept sprints avec livrables et points critiques : les formats CSV à l'italienne, la gestion de Puppeteer, la délivrabilité des e-mails. **Note : 5/5**, 17,09 tokens par seconde.

Dans la longue conversation en quatre tours sur une app de gestion de tâches, il a maintenu une mémoire et une cohérence parfaites. Il a choisi avec détermination les WebSocket, justifié ce choix par une analyse quantitative, dessiné un schéma de base de données avec six tables et treize index et raisonné sur la scalabilité à dix mille utilisateurs, en indiquant avec intelligence aussi « ce qui ne sert à rien » : pas de microservices, pas de Kubernetes, pas de Kafka. **Note : 5/5**, environ 17,2 tokens par seconde.

Dans le plan stratégique triennal en tant que PDG d'une startup avec 10 millions de financement, il a produit six semestres avec budget, métriques (churn sous les 2 pour cent, rapport entre valeur et coût du client supérieur à 4 pour 1) et estimations d'effectif de 30 à 70-75 personnes. Quelques faux pas linguistiques (« inability to convertire », « OSSessione ») abaissent la qualité d'un plan par ailleurs excellent. **Note : 5/5**, 17,25 tokens par seconde.

Le test sur le paradoxe de Blorpi, Zippy et Quark, trois affirmations apparemment contradictoires, a obtenu une formalisation rigoureuse en logique des prédicats, un tableau avec trois options de correction et un choix bien motivé. **Note : 5/5**, 17,52 tokens par seconde.

### Les mains sur le clavier

L'épreuve qui compte vraiment est l'agentique. Dans une session avec Pi Agent et llama.cpp, j'ai demandé de mettre requests à jour vers la dernière version dans requirements.txt, de vérifier le fichier et d'exécuter l'installation. Qwen4 a utilisé les outils dans le bon ordre, en lisant, exécutant des commandes et modifiant le fichier, passant de requests 2.25.0 à la 2.34.2. Quand pip install s'est bloqué sur pandas 1.3.0, le modèle a fait un diagnostic impeccable : Python 3.14 contre des bibliothèques de 2021, des effets en chaîne sur flask, sqlalchemy et numpy, et trois solutions concrètes (mettre à jour les pins, créer un environnement virtuel avec Python 3.12, assouplir les versions). C'est la capacité qu'un agent doit avoir : ne pas tout savoir, mais savoir quoi faire quand les choses vont mal. Et avec llama.cpp et 200 000 tokens de contexte, la vitesse est montée à environ 22,3 tokens par seconde. **Note : 5/5.**

Le dernier exercice, un code Python à analyser, corriger et refactoriser avec les list comprehensions, a confirmé la solidité. Qwen4 a reconnu qu'il n'y avait pas de bugs logiques, a signalé le style peu pythonique, a proposé un refactoring correct avec documentation et a écrit six tests significatifs, y compris le cas des nombres négatifs. **Note : 5/5**, 17,43 tokens par seconde.

## Le tableau d'ensemble
![tabella1.jpg](tabella1.jpg)

La moyenne globale est de 4,73 sur 5. Dans LM Studio avec un contexte de 25 000 tokens, la vitesse s'est stabilisée autour de 17,2 tokens par seconde, tandis que llama.cpp avec 200 000 tokens est arrivé à environ 22,3.

## Hype, réalité et limites

La comparaison entre la promesse et la pratique produit un bilan aux nuances plus nombreuses qu'un titre. La part vraie, c'est que l'agentic coding est le point fort : la session avec Pi Agent a montré un modèle capable d'orchestrer des outils, de gérer des dépendances et de diagnostiquer de vraies erreurs, et il l'a fait mieux qu'il n'a écrit le code théorique du cycle maximal. Vraie aussi est la multimodalité, avec une lecture d'images précise même sur du matériel médiocre, et vraie est la planification, plus détaillée et plus stratégique que celle d'autres modèles essayés dans la série.

Les ingrédients du hype sont en revanche au nombre de trois. Le premier est l'idée que le modèle rivalise avec les plus grands : cela se produit dans le travail agentique et dans la vision, beaucoup moins dans les langues, où les dérapages en anglais sont systématiques, et sur le code théorique, où les bugs ont été graves. Le deuxième est la formule « tourne sur votre portable », vraie mais avec beaucoup de conditions : avec 32 Go de RAM et un GPU de 16 Go, la Q4_K_S est déjà à la limite, et sans cette carte on devient lent. Le troisième est le million de tokens de contexte : il existe sur le papier, mais pour en profiter il faut une mémoire que mon PC n'a pas, et c'est pourquoi j'ai travaillé à 25 000 tokens dans LM Studio et à 200 000 dans llama.cpp.

Pour garder un regard critique, les voix de ceux qui mesurent de l'extérieur aident aussi. Artificial Analysis elle-même, en donnant au modèle la primauté de sa classe, le décrit comme lent par tâche et très prolixe : 14,3 minutes en moyenne pour chaque tâche de son indice contre une médiane de 5,3, et environ 175 millions de tokens produits pour accomplir toute la batterie, presque le double de la normale. C'est une mesure différente de la vitesse d'un chat, car elle concerne de longues sessions agentiques, mais elle raconte le même caractère que j'ai vu : un modèle qui écrit beaucoup. L'équipe de Qwen admet d'ailleurs que baisser l'effort de raisonnement ne garantit pas de finir plus tôt, car une analyse insuffisante peut mener à plus de tentatives et à plus d'erreurs.

Qui gagne et qui perd avec cette publication dépend de la perspective. Alibaba gagne : avec un modèle petit et ouvert, il s'attire la sympathie de la communauté et alimente un écosystème autour de son architecture tout en gardant le flagship fermé. Les développeurs et les petites entreprises qui veulent un assistant agentique sans envoyer leurs données à un fournisseur gagnent, à condition d'avoir le matériel. Perdent, au moins à court terme, les fournisseurs de modèles compacts payants, dont l'avantage résidait dans la commodité et le prix : quand une alternative téléchargeable gratuitement s'approche de leurs performances, justifier un abonnement devient plus laborieux. Perd aussi celui qui a un PC modeste et espérait le saut de qualité, car les meilleurs modèles continuent d'exiger une mémoire que tout le monde ne possède pas. Pour qui fait ses comptes, en revanche, l'API d'Alibaba coûte 0,06 dollar par million de tokens en entrée et 0,36 en sortie, des chiffres qui remettent en question l'intérêt économique du local quand le seul avantage est le prix. À ce stade, le choix n'est plus économique mais de principe : vie privée, contrôle, indépendance.

Il reste des questions ouvertes que les tests d'un seul utilisateur ne peuvent pas trancher. Combien de ces défauts linguistiques dépendent de la compression et combien du modèle ? Combien de temps durera la générosité d'Alibaba à publier des poids, si le flagship reste fermé ? Et quel sera le jugement de la communauté quand arriveront les tests indépendants sur les versions à plus haute précision ? Selon la newsletter AlphaSignal, citée par Trending Topics, Alibaba aurait déjà présenté en avant-première aussi un Qwen4-27B dense : signe que le chantier est encore ouvert.
![tabella2.jpg](tabella2.jpg)

## Pour qui c'est vraiment

Qwen4-35B-A3B n'est pas un assistant généraliste. Ce n'est pas un petit GPT de poche, et ce n'est pas le modèle à confier à qui veut un italien impeccable ou un code théorique exempt d'erreurs. Il faut l'utiliser pour ce qu'il est : un spécialiste puissant, innovant et prolixe, avec un faible pour les longues sessions et pour le travail avec les outils.

En tireront surtout profit ceux qui développent et cherchent un agent local capable d'utiliser des outils et de se corriger, peut-être sur une machine semblable à la mienne, avec un GPU de 16 Go ou plus. En tireront profit ceux qui veulent la vision dans un seul modèle et apprécient des réponses détaillées et structurées sur la planification, les schémas de base de données ou l'analyse logique. Feront bien de regarder ailleurs, en revanche, ceux qui ont moins de 16 Go de VRAM, qui cherchent un italien sans bavure et qui aiment la concision, car Qwen4 est un modèle qui aime parler.

La métaphore qui me reste en tête est celle d'une voiture de sport avec un moteur puissant et une boîte un peu rugueuse : rapide, sophistiquée dans son architecture, avec quelques à-coups. Dans le travail agentique, elle donne le meilleur d'elle-même, tandis que dans l'écriture en italien, la boîte se fait sentir. Ceux qui ont plus de VRAM que mon PC feront bien d'essayer les versions Q5_K_M ou Q6_K pour comprendre combien de ces défauts sont imputables à la compression. Ceux qui cherchent un allié pour l'agentic coding sur du matériel domestique, avec llama.cpp et un contexte adéquat, trouveront en Qwen4 un compagnon de travail capable, à condition de ne pas lui demander d'écrire la lettre d'anniversaire à grand-mère.

---

*Note technique : les tests sont personnels et non scientifiques, menés avec la méthode du premier épisode. Les données sur les benchmarks officiels proviennent de la fiche du modèle et des sources citées ; les résultats avec d'autres quantifications et un autre matériel peuvent différer.*
