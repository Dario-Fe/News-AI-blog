---
tags: ["Business", "Generative AI", "Ethics & Society"]
date: 2026-12-28
author: "Dario Ferrero"
---

# Qwen4-35B-A3B GSQ-RCO : pleine vitesse en local
![qwen4-ista-daslab.jpg](qwen4-ista-daslab.jpg)

*Faire tourner un modèle de 35 milliards de paramètres sur une carte de 16 Go, à une vitesse presque triple par rapport au dernier essai, c'est le genre de promesse qui mérite un second regard avant de se transformer en enthousiasme. Dans l'[article précédent](https://aitalk.it/it/qwen4-35b-a3b), nous avons testé Qwen4-35B-A3B dans la version Q4_K_S d'Unsloth, avec une note moyenne d'environ 4,7 sur 5 et environ 17 tokens par seconde dans LM Studio. D'excellentes notes, mais une expérience d'utilisation un peu lente, de celles où l'on a le temps de préparer le café pendant que le modèle termine le paragraphe.*

Voici maintenant une autre voie. [ISTA-DASLab](https://github.com/ist-daslab), le laboratoire de l'Institute of Science and Technology Austria connu pour ses travaux sur la compression des modèles, a publié une [série de quantifications GSQ-RCO de Qwen4](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) qui promet des résultats proches du modèle original avec un encombrement très réduit. Le modèle d'Alibaba est sorti il y a quelques jours et le support dans llama.cpp est encore frais, donc tout ce que vous lirez doit être pris comme une photographie de décembre 2026, et non comme un verdict.

La question est simple : si la qualité reste celle-là et que la vitesse triple, est-ce que quelque chose change vraiment ? J'ai choisi le cut IQ3_XXS, le plus équilibré des quatre disponibles, et refait la même batterie de tests d'Unsloth, avec les mêmes prompts et les mêmes réglages, pour une comparaison directe. Une précision utile immédiatement : GSQ-RCO n'existe que jusqu'à 3,50 bits par poids (IQ3_S). Il n'y a pas de cuts Q4, Q5 ni Q6, et ceux qui cherchent plus de précision doivent se tourner vers d'autres quantifications, qui n'ont pas l'optimisation par tenseur dont nous parlerons.

## Le banc d'essai

Le laboratoire est le même que toujours : Ryzen 7 7700, 32 Go de RAM DDR5 et une Radeon RX 9060 XT avec 16 Go de VRAM. Les détails sont dans le [premier épisode de la série](https://aitalk.it/it/qwen3.5-locale-puntata1). Pour les tests en chat, j'ai utilisé LM Studio, tandis que pour le test pratique avec l'agent Pi, j'ai utilisé llama.cpp.

Dans LM Studio, le contexte est de 30 945 tokens, avec les 41 niveaux tous sur le GPU, 8 threads, un batch de 2048 et 512, et 8 experts actifs sur 256. Le cache des valeurs et le niveau de raisonnement sont restés aux valeurs par défaut, identiques pour Unsloth et pour GSQ-RCO, car une comparaison honnête ne change qu'une seule chose à la fois. Dans llama.cpp, le contexte monte à 200 192 tokens, avec l'option `--jinja` pour l'appel d'outils. J'ai laissé désactivée la prédiction multi-tokens (MTP), qui fait deviner au modèle plusieurs mots à la fois puis les vérifie. Sur mon système, le coût de lecture du prompt annulait l'avantage. Le fichier a été téléchargé le 12 décembre, il contient donc déjà le niveau MTP mis à jour par les auteurs le 7.

*Note technique : le modèle se compose de deux fichiers. Le second est une table de 20 milliards de paramètres, la « n-gram », que le système consulte ligne à ligne depuis le disque sans occuper de VRAM. Elle doit être téléchargée séparément et renommée comme deuxième fichier du modèle (Qwen4-35B-A3B-GSQ-RCO-IQ3_XXS-00002-of-00002). J'ai utilisé la version Q8_0 de 21,76 Go. La fiche officielle recommande celle en BF16 de 40,96 Go, avec laquelle toutes leurs mesures sont faites, et déclare ne pas avoir essayé la première.*

## Des bits là où ils servent

Quantifier signifie réduire la précision avec laquelle les nombres qui composent un modèle sont écrits, pour qu'il tienne dans moins de mémoire. La méthode classique est uniforme : même nombre de bits pour tous, comme compresser toutes les photos d'un album à la même qualité. ISTA-DASLab a raisonné différemment, et le résultat naît de deux recherches distinctes.

La première, [GSQ](https://arxiv.org/abs/2604.18556), apprend à chaque groupe de poids quelle grille de valeurs utiliser pour perdre le moins possible. La seconde, [RCO](https://arxiv.org/abs/2605.00649), est une espèce de chef de chantier avec un budget fixe de bits à distribuer : elle décide quel type de quantification attribuer à chaque tenseur, en mesurant l'effet sur la tâche finale. Là où une structure porte le poids du modèle, elle reçoit plus de bits ; là où elle est redondante, elle en reçoit moins. Dans le cut IQ3_XXS, les 3,25 bits sont une moyenne. Les parties denses, comme l'attention, utilisent des formats de 4 à 6 bits, tandis que les 256 experts par niveau descendent beaucoup plus bas, avec une nette prédominance d'IQ3_S dans les projections de sortie. Le nom du cut est donc une étiquette de profil, pas une description.

Qwen4-35B-A3B est un mélange d'experts : 35 milliards de paramètres au total, mais seulement 3 milliards actifs pour chaque token, car chaque couche choisit 8 experts sur 256 plus un partagé. L'attention est hybride, avec 30 couches linéaires et 10 d'attention dispersée, et le contexte natif atteint un million de tokens. À ces 35 milliards s'ajoute la table de 20 milliards évoquée plus haut. Le modèle lit du texte et des images (il faut un fichier séparé de 0,90 Go, le projecteur visuel) et prend en charge l'appel d'outils avec un modèle de chat dédié.

Les chiffres déclarés par les auteurs sont remarquables, à condition de les lire avec prudence. IQ3_XXS affiche 95,00 sur AIME25 contre 95,33 pour le modèle original, 87,54 contre 88,72 sur GPQA-Diamond, 71,24 contre 70,86 sur LiveCodeBench, 62,9 contre 61,8 sur Terminal-Bench et 63,7 contre 62,8 sur DeepSWE. La moyenne des cinq tâches est de 76,08 contre 75,91, soit 100,2 %. Mais deux résultats sur cinq sont légèrement en dessous, et les mêmes auteurs admettent que les différences relèvent du bruit statistique : l'erreur standard est d'environ deux points sur AIME et GPQA, et deux essais ont été exécutés avec une seule graine. Tous les scores sont par ailleurs mesurés au niveau de raisonnement maximal. Dire qu'il « dépasse l'original » serait incorrect, tandis que « il l'égale dans la marge d'erreur » est correct, et c'est étonnamment suffisant.
![tabella2.jpg](tabella2.jpg)
[Image tirée de la fiche officielle sur huggingface](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)

## Quatorze essais, une comparaison

Pour les essais, j'ai suivi le schéma des autres épisodes, en répétant la même batterie sur les deux modèles. Les essais sont douze, plus une vérification guidée (3b) et une version pratique de l'outil (11b). La vitesse d'Unsloth est toujours d'environ 17 tokens par seconde, donc à chaque fois GSQ-RCO s'avère presque trois fois plus rapide ; je ne le répéterai pas dans chaque paragraphe.

**Raisonnement scientifique, 5/5 à 50,1 t/s.** J'ai demandé d'expliquer la rupture de la symétrie électrofaible, le rôle du champ de Higgs et pourquoi le photon reste sans masse. La réponse est techniquement impeccable : groupe de jauge correct, valeur attendue de 246 GeV, masses de W et Z, angle de Weinberg, bosons de Goldstone, comptage des degrés de liberté. Qualité identique à celle d'Unsloth.

**Multimodalité, 5/5 à 51,76 t/s.** Un tableau Excel mal photographié. Il a lu le titre, les feuilles et les colonnes, a rapporté des valeurs exactes (chiffre d'affaires de 1 796 342 euros, 310 commandes et en décembre 2018, −51 931 euros) et a identifié la saisonnalité et la relation inverse entre commandes et valeur moyenne. À la hauteur d'Unsloth.

**Code, cycle maximum dans un graphe, 4/5 à 49,78 t/s.** Solution ambitieuse mais avec des bugs : élagage erroné et fonctions incomplètes, exactement comme sa rivale.

**Autocorrection guidée, 4,5/5 à 49,14 t/s.** En relisant le code, il a reconnu les cinq problèmes et en a trouvé quatre de plus, dont une intersection inefficace et un cycle inutile. Même note qu'Unsloth, avec plus de défauts identifiés.

**Planification multilingue, 4/5 à 50,78 t/s.** Cinq jours au Japon pour un client français, avec une section en italien. Itinéraire détaillé et français correct, avec des glissades comme « mercado externo » et « spectacular ». La partie italienne est plus soignée que celle d'Unsloth.

**Contexte long, 5/5 à 49,53 t/s.** Un PDF de 240 pages et une question sur la génération vidéo. Il a indiqué les pages 126 et 127, la section 2.3, les figures 2.3.11 et 2.3.12 et les pourcentages, avec plus de détails que la concurrente à note égale.

**Raisonnement spatial, 4/5 à 52,22 t/s.** Une pièce en désordre à décrire et ranger. Plus détaillée (dais, duvet, porte ouverte), avec une stratégie motivée et sans erreurs linguistiques, contrairement à Unsloth.
![test.jpg](test.jpg)


**Agent multi-étapes, 5/5 à 49,69 t/s.** Planifier une web app pour les dépenses familiales. Huit sprints contre sept, points critiques spécifiques pour l'Italie, identifiant famille pour la gestion multi-utilisateurs, données de test pour les banques italiennes.

**Conversation longue, 4,75/5 à environ 49,5 t/s.** Quatre tours sur la stack, WebSocket contre polling, schéma de base de données et scalabilité. Mémoire parfaite et une excellente section sur ce qui ne sert pas (microservices, Kubernetes, Kafka), mais des erreurs de codage au premier tour et un choix moins net au second. Ici, il perd quelque chose face à Unsloth, qui a eu 5.

**Planificateur stratégique, 5/5 à 50,28 t/s.** Un CEO avec 10 millions de dollars contre un concurrent agressif. Budgets spécifiques, section « ce qu'il ne faut pas faire » et six semestres, mais plus de coquilles, de glissades en anglais et une erreur de codage.

**Analyste de données abstrait, 5/5 à 52,79 t/s.** Trois affirmations contradictoires sur Blorpi, Zippy et Quark. Il a formalisé avec des ensembles, identifié le paradoxe et construit un modèle concret. Deux mots anglais hors de propos.

**Appel d'outils théorique, 5/5 à 50,61 t/s.** Mettre à jour un fichier de dépendances, le vérifier et lancer l'installation en diagnostiquant les erreurs. Plus riche que celle d'Unsloth, avec diagramme des dépendances, tableau des erreurs et vérification finale.

**Appel d'outils pratique, 5/5 à environ 50 t/s.** Avec l'agent Pi et llama.cpp, la même demande en vrai. Il a lu, modifié et vérifié le fichier, et quand l'installation a échoué sur une vieille version de pandas incompatible avec Python 3.14, il a diagnostiqué le problème, restauré l'environnement et proposé deux solutions. Plus de commandes de diagnostic que sa rivale.

**Programmation avancée, 5/5 à 52,15 t/s.** Il a reconnu l'absence de bugs logiques, signalé le style non idiomatique, réécrit avec une compréhension de liste (list comprehension) et écrit six tests sensés avec tableau de vérification.

Les deux séries de notes sont pratiquement indistinguables : GSQ-RCO finit à 4,73, et sur la même échelle de notes celle d'Unsloth ne reste pas en dessous. Là où GSQ-RCO est meilleure, c'est par richesse de détails, pas par note.

*Essai supplémentaire, bilingue, 48,84 t/s.* Le même itinéraire japonais en anglais et en italien a produit 4 erreurs dans la version anglaise et 8 dans la version italienne. Les glissades ne concernent donc pas seulement l'italien. Celle d'Unsloth en avait moins, ce qui fait penser à un effet de la quantification plus poussée, mais l'hypothèse reste à confirmer.
![tabella1.jpg](tabella1.jpg)

Moyenne 4,73 sur 5. Vitesse moyenne dans LM Studio environ 50,5 t/s. Dans llama.cpp avec Pi, pour la traduction d'un long article avec un contexte de 200 000 tokens, environ 31,5 t/s. Toujours dans LM Studio environ 56 t/s avec le cache des valeurs au format q8 (un essai séparé, pas la condition des quatorze du test) et des pics à 70 t/s sur des essais isolés.

## Vitesse : à qui en revient le mérite ?

Le facteur trois est réel, mais tout attribuer à la quantification serait une erreur. Sur mon système, GSQ-RCO utilise 14,03 Go de VRAM et tient presque entièrement dans la carte. La Q4_K_S d'Unsloth a un fichier global de près de 35 Go, mais une partie est la table n-gram, qui reste sur le disque. Les poids qui finissent vraiment sur la carte sont, selon mon estimation et non une mesure, autour de 20 Go, trop pour les 16 disponibles. Pendant la génération, Windows affichait les 16 Go de mémoire dédiée pleins et 10 Go de mémoire partagée, c'est-à-dire de la RAM système atteinte via le bus PCIe, bien plus lente que la VRAM. Avec un modèle qui lit des poids à chaque token, cela suffit à expliquer une grande partie de la différence. La leçon utile, pour ceux qui ont 16 Go, est de tenir ou non dans la carte.

Il y a aussi la thèse de la « limite logicielle », que les auteurs suggèrent et qui tient en partie. Sur les cartes NVIDIA, [Strata](https://github.com/Niko1221/Strata) atteint [104 t/s sur une RTX 4070 contre les 46,5 de llama.cpp](https://pub.towardsai.net/qwen4-on-a-2014-xeon-reaches-104-tokens-per-second-strata-against-llama-cpp-ddd9c08c1a5d), et dans une [expérience sur une RTX 3090](https://01.me/en/2026/12/qwen4-rtx3090-300-tokens/) avec MTP on atteint environ 300 t/s contre les 110-134 de llama.cpp. Ce sont des chiffres obtenus avec d'autres matériels et d'autres fichiers, donc non comparables avec les miens. Strata fonctionne par ailleurs, pour la fiche officielle, sur un seul GPU NVIDIA, et le mien est AMD. Je ne peux donc pas promettre que la même voie soit ouverte à ceux qui ont une Radeon. Le débit mémoire de la carte et la maturité du backend pèsent aussi, deux facteurs qu'aucune quantification ne résout. Italo Calvino a consacré à la rapidité une de ses *Leçons américaines* et l'a accompagnée de la devise *festina lente* : se hâter lentement. Cela vaut aussi ici, car la vitesse sert peu si elle se paie en précision, et MTP reste une promesse pour plus tard.
![tabella-confronto.jpg](tabella-confronto.jpg)

## À qui cela sert vraiment

Ceux qui ont 16 Go de VRAM et veulent un assistant rapide pour programmer, planifier, analyser des documents ou des images trouveront dans cette version le choix le plus sensé aujourd'hui. Elle convainc sur les tâches avec outils, qui sont son terrain naturel, et par la richesse des réponses. Ceux qui travaillent beaucoup en italien, ou qui dépendent d'un code théorique sans défauts, devront relire avec attention : les glissades en anglais, les coquilles et les erreurs de codage sont plus fréquentes, et la verbosité peut devenir fatigante. Pour ceux qui ont moins de 16 Go, on peut essayer le déplacement des experts dans la RAM, en acceptant un ralentissement.

Certaines affirmations doivent être relativisées. « Tourne sur un portable » n'est vrai qu'en théorie : il faut une carte de 16 Go et environ 37 Go d'espace pour les fichiers du modèle, plus la table n-gram sur un disque rapide. « Des performances égales au modèle original » est vrai dans l'incertitude des mesures, pas plus. Et la recette d'Unsloth reste le meilleur choix si la précision linguistique compte plus que la vitesse.

Le point le plus intéressant, cependant, concerne l'avenir : la quantification guidée par les données, qui distribue les bits là où ils servent, semble une méthode plus solide que la compression uniforme. Il reste à comprendre si la vitesse est son mérite ou celui d'une carte qui n'a enfin plus besoin de demander de l'aide à la RAM.