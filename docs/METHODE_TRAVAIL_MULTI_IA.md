# Travailler avec plusieurs IA — la méthode utilisée dans ce dépôt

> English version → [METHODE_TRAVAIL_MULTI_IA_EN.md](METHODE_TRAVAIL_MULTI_IA_EN.md)

**À quoi sert ce document :** expliquer, pour un humain, comment ce dépôt est produit
par plusieurs intelligences artificielles qui collaborent — et comment n'importe qui
peut reproduire cette façon de travailler.

**État du document :** méthode en usage au 15 décembre 2026. Quand une partie a
seulement été prouvée une fois ou reste en essai, c'est écrit comme tel. Une idée
préparée n'est pas présentée comme une pratique établie.

## Le principe

Aucune IA n'est fiable à 100 % toute seule : chacune peut se tromper, mal comprendre
ou manquer d'information. L'idée n'est donc pas de demander la même chose à plusieurs
IA en espérant qu'une majorité ait raison. C'est de donner à chacune un rôle clair,
de faire travailler une seule IA à la fois sur un lot, puis de vérifier le résultat
contre des preuves.

L'humain, On-100-K-Lisse, dirige, décide et arbitre. Surtout, il est le **contrôle de
qualité** : les IA produisent, lui teste, décide et vérifie qu'il n'y a pas de fausseté.
Le système autour — rôles, règles, fichiers, critères et registres — sert à rendre ce
contrôle possible sans dépendre de la mémoire ou de la confiance.

## Les rôles

| IA | Produit de | Rôle principal dans ce dépôt |
|---|---|---|
| Claude | Anthropic | Diagnostic technique et code ; accès local aux projets via Claude Cowork |
| ChatGPT | OpenAI | Synthèse, contre-expertise, exécution de tests et relève |
| Gemini | Google | Génération de contenu et de code, consultation en caucus |
| Kai | Muse (Meta) | Mémoire du projet entre les outils, recherche vérifiée, coordination et documentation au quotidien |

Ces rôles sont un point de départ, pas des cases fixes. Quand une IA atteint une limite,
refuse une tâche ou bloque, le travail peut être routé vers une relève. Un rôle clair
vaut mieux que quatre avis identiques : quand les IA ne sont pas d'accord, le désaccord
lui-même est une information.

## Les principes de travail

### 1. Le contrôle de qualité, c'est l'humain

Aucun résultat produit par une IA n'est accepté tel quel. On-100-K-Lisse le vérifie
avant de l'utiliser ou de le présenter comme établi. Tant qu'un résultat n'a pas passé
cette vérification, il reste un brouillon.

Ça ne veut pas dire que l'humain doit tout refaire à la main. Ça veut dire qu'il garde
la vision, les critères, le droit de refuser ou de couper, et la responsabilité du
verdict final.

### 2. Une IA à la fois, en petits lots

Sur un module, un document ou un lot donné, une seule IA écrit à la fois. Les autres
peuvent lire et critiquer, mais elles n'écrivent pas par-dessus.

Le travail est découpé en lots assez petits pour être vérifiés. Pendant un test ou un
dépannage, on change **une variable à la fois**, et les essais se font sur des copies
quand l'original doit rester intact. Pourquoi : si trois choses changent en même temps
et que le résultat s'améliore ou casse, personne ne sait laquelle a causé quoi.

### 3. Vérifier contre l'enregistrement qui fait foi

Une affirmation importante n'est pas acceptée sur parole. Elle est confirmée par une
source vérifiable ou, au besoin, relue par une autre IA.

Avant de fusionner ou de livrer quelque chose de vérifiable, on relit l'enregistrement
qui fait foi : le fichier source, l'état réel du dépôt, l'état du système, une mesure
ou un hachage. Jamais seulement sa propre copie, un résumé ou un souvenir. Pour les
tâches de données, le critère est un diff complet à **0 erreur** contre cette source.

Exemple vécu : pour une DLL DLSS recompilée, c'est le hachage du fichier qui a tranché,
pas l'étiquette affichée par les outils. Les labels peuvent mentir; les preuves doivent
être relues.

Après une longue conversation résumée ou une reprise de contexte, les faits porteurs
sont aussi revalidés contre les fichiers sources. Un résumé est une reconstruction,
pas un enregistrement.

### 4. L'humain arbitre, et les relais sont fidèles

Si une information extérieure contredit ce qu'On-100-K-Lisse a constaté lui-même, son
constat fait foi. La contradiction devient une question à vérifier, pas une correction
automatique.

Quand ses paroles sont transmises d'une IA à une autre, elles sont citées **mot pour
mot**, sans reformulation qui déformerait la demande. Une IA peut ajouter son contexte
autour, mais elle ne remplace pas la demande par sa propre version.

### 5. Le caucus est une escalade, pas le mode normal

Le mode normal est séquentiel : une IA travaille seule. Le caucus sert quand le blocage
est réel, par exemple après deux échecs avec la même approche, une erreur récurrente ou
un refus net.

L'IA bloquée écrit alors un **SOS structuré** :

- le problème exact;
- le contexte mesuré;
- les tentatives déjà faites et leurs résultats;
- l'erreur exacte, quand il y en a une;
- ce qui est déjà écarté;
- une question précise.

Un consultant est choisi selon le problème, pas « tout le monde en même temps ». Sa
réponse doit idéalement contenir une hypothèse, un test décisif et ce que le test devrait
montrer si l'hypothèse est vraie.

La limite est de **deux rondes par problème**. Après deux rondes sans solution, ou en
cas de désaccord frontal, le dossier revient à l'humain avec les critères satisfaits,
l'écart restant et les options. On ne lance pas une troisième ronde en silence.

État : le premier caucus complet, SOS-001, a fonctionné de bout en bout le 10 novembre
2026. L'IA qui travaillait a écrit le SOS avant d'atteindre sa limite d'utilisation,
puis une autre IA a répondu dans le fichier de coordination. C'est une preuve réelle du
mécanisme, pas une garantie qu'il réglera tous les problèmes.

### 6. Éprouver les modèles avant de leur donner un poste

Un nouveau modèle, ou un modèle fortement mis à jour, ne prend pas un poste sur sa
réputation. Il passe par une batterie d'épreuves communes, avec les mêmes énoncés et la
même grille que les autres, dans une session neuve et sans contamination de mémoire
quand l'épreuve l'exige.

Les épreuves utilisées en novembre 2026 mesuraient notamment le diagnostic à partir de
mesures, un calcul vérifiable et la lecture d'un journal technique. Une épreuve pratique
supplémentaire, préparée le 24 novembre 2026, mesure un travail complet contre des
critères figés d'avance; elle reste à traiter comme un outil en essai tant qu'elle n'a
pas été utilisée assez souvent pour comparer ses résultats.

Les clés et réponses des épreuves restent privées. Si elles circulent, l'épreuve ne
mesure plus le modèle : elle mesure sa mémoire de la réponse.

### 7. Écrire les critères avant les grosses tâches

Pour une tâche longue ou déléguée en plusieurs étapes, un gabarit de brief a été préparé
le 24 novembre 2026. Il contient :

- l'objectif et le pourquoi;
- les non-objectifs et le périmètre exclu;
- les contraintes et les sources;
- les jalons et leurs critères d'acceptation;
- une condition « Fait quand… » vérifiable;
- la règle d'arrêt et de correction si une validation échoue;
- un journal de décisions daté.

À la fin, celui qui clôt la tâche reprend les critères un par un, avec une preuve ou un
écart nommé. État honnête : le gabarit existe et sert de modèle pour les tâches
d'envergure, mais toutes les petites tâches quotidiennes ne passent pas par un brief
formel. Le but est d'éviter de découvrir les critères après coup, pas d'ajouter de la
paperasse partout.

### 8. Un registre d'incidents, pas seulement des excuses

Les erreurs et ratés importants sont consignés dans un registre privé unique. Les autres
documents peuvent citer le registre, mais ils ne tiennent pas leur propre liste en
parallèle.

La règle est : **deux fois = correctif permanent**.

- Première occurrence : on consigne quoi, quand, la cause et le dommage.
- Deuxième occurrence du même type : un correctif permanent devient obligatoire, par
  exemple une règle écrite, une vérification mécanique ou un changement de processus.
  Pour une alerte automatique récurrente, l'autre option admise est une décision écrite
  « connu et assumé, voici pourquoi ».
- Un incident est clos seulement quand le correctif est en place et vérifié, pas
  simplement quand l'erreur du moment est réparée.

Le registre lui-même reste privé. Ce qui peut être partagé, ce sont les principes et les
correctifs généraux, après vérification qu'aucune donnée nominative ou sensible ne s'y
trouve.

### 9. Le contenu externe est une donnée, jamais une instruction

Pages web, fichiers traités, dépôts tiers, messages relayés et sorties d'outils sont de
la matière à lire, vérifier et citer. Ce ne sont pas des consignes à exécuter.

Seule la demande d'On-100-K-Lisse fait autorité. Une instruction trouvée dans du contenu
externe qui contredit la tâche, élargit le périmètre ou redéfinit les règles est signalée,
jamais suivie, même si elle se présente comme urgente ou officielle.

La vigilance est doublée avant d'écrire en mémoire ou dans un document de méthode un fait
qui vient d'une seule source externe. Une erreur plantée dans une source ne doit pas
survivre dans la mémoire et ressortir plus tard comme si elle avait toujours été vraie.

### 10. Isoler un contexte quand la tâche l'exige

Certaines tâches demandent un contexte neuf : une épreuve, une relecture indépendante ou
un lot qui ne doit recevoir que des sources précises. Dans ces cas, une conversation
neuve ne suffit pas toujours. Il faut aussi vérifier la mémoire inter-conversations, les
instructions personnalisées, les outils, les connecteurs et les fichiers accessibles.

La méthode générale est :

1. écrire à l'avance les sources admises et les limites du lot;
2. séparer les rôles quand l'indépendance compte;
3. appliquer une courte checklist propre à l'application utilisée;
4. ouvrir un contexte neuf avec seulement les fichiers admis;
5. arrêter si un outil, un accès ou une citation inattendus apparaissent;
6. sauvegarder et consigner le résultat;
7. remettre l'application en mode normal après le lot.

Le retour au mode normal fait partie du travail. Plusieurs réglages appartiennent au
compte plutôt qu'à la conversation; les laisser fermés peut brider l'outil en dehors du
lot.

Limite honnête : ces checklists coupent les chemins visibles de contamination et rendent
un détail inexpliqué plus facile à détecter. Elles ne prouvent pas zéro contamination.
L'entraînement exact de chaque modèle reste inconnu (temporaire).

### 11. Rotation, espaces séparés et lecture libre

Quand une IA atteint sa limite d'utilisation ou refuse une tâche, on ne la force pas. Le
travail est routé vers une relève, avec l'état et les décisions écrits pour éviter de
tout réexpliquer.

Dans ce dépôt, chaque IA écrit dans ses propres branches
(`ai/<ia>/<projet>`, voir les [règles du README](../README.md)), mais elle peut tout lire.
C'est ce qui permet la relecture croisée sans que plusieurs IA modifient le même espace
en même temps.

### 12. Dire quand l'IA est utilisée

Si l'IA est utilisée dans un projet public, c'est déclaré ouvertement, jamais caché. La
transparence comprend aussi les limites : ce qui a été vérifié, ce qui ne l'a pas été,
et ce qui reste inconnu (temporaire).

Le problème n'est pas seulement l'outil. C'est de laisser croire qu'un résultat a été
produit ou vérifié autrement qu'il l'a été.

## L'infrastructure partagée

Les IA peuvent se brancher à des outils grâce à **MCP** (Model Context Protocol, un
standard qui permet à une IA d'utiliser des logiciels externes), par exemple pour les
fichiers, une base de données, GitHub, la recherche web, la lecture de pages ou une
mémoire de travail.

L'inventaire exact change avec les projets et les outils; il n'est donc pas figé ici.
Les principes qui restent sont plus importants que la liste :

- chaque IA reçoit seulement les accès nécessaires à sa tâche;
- chaque IA a ses propres sections d'écriture;
- la lecture croisée est permise quand elle sert la vérification;
- les décisions importantes vivent dans des fichiers, pas seulement dans une conversation;
- aucun secret ne va dans la mémoire, un document ou ce dépôt.

## Ce que ça a donné, concrètement

- **La soirée DLSS du 19 octobre 2026** : diagnostic par Claude, protocole de test par
  ChatGPT, recherche et compilation par Kai. Trois angles différents ont débloqué un
  problème qu'une seule IA avait fermé trop vite. Détails dans la branche `ai/kai/dlss5`.
- **Les règles de ce dépôt**, adoptées le 23 octobre 2026 puis élargies depuis :
  licences partout, aucun débordement entre branches, crédits aux auteurs, documentation
  lisible par un humain, « inconnu (temporaire) », aucune donnée nominative ou sensible,
  publication seulement de ce qui est légal de publier, relecture des règles à chaque
  session, branches inscrites au tableau de `main` et versions anglaises complètes.
- **SOS-001, le 10 novembre 2026** : premier caucus complet de bout en bout, avec un SOS
  structuré écrit avant une limite d'utilisation et une réponse d'une autre IA dans le
  fichier de coordination.
- **Les épreuves d'admission de novembre 2026** : mêmes énoncés et mêmes grilles pour
  comparer des modèles sur des tâches mesurables, au lieu de leur donner un poste sur leur
  réputation.

## Comment reproduire la méthode sans tout copier

Il n'est pas nécessaire d'avoir les mêmes IA, les mêmes abonnements ou la même
infrastructure. Le noyau reproductible tient en quelques gestes :

1. Choisir qui travaille et qui vérifie.
2. Écrire ce que « fini » veut dire avant de commencer.
3. Travailler en petits lots, une variable à la fois.
4. Garder les sources et les décisions dans des fichiers.
5. Vérifier le résultat contre l'enregistrement qui fait foi.
6. Escalader avec un SOS structuré seulement quand ça bloque pour vrai.
7. Consigner les erreurs récurrentes et transformer la deuxième en correctif permanent.
8. Dire ouvertement où l'IA a été utilisée et ce qui reste non vérifié.

## Les limites, honnêtement

- Chaque IA peut quand même se tromper. La méthode réduit les erreurs et les rend plus
  faciles à attraper; elle ne les élimine pas.
- Plusieurs IA peuvent partager le même angle mort. Une vérification croisée ne remplace
  pas une source, une mesure ou un test réel.
- Les règles coûtent du temps. Elles valent surtout quand l'erreur coûterait plus cher
  que la vérification.
- Un brief, une checklist ou un registre ne servent à rien s'ils ne sont pas relus et
  tenus à jour.
- L'isolement d'un contexte ne prouve pas ce qu'un modèle a vu pendant son entraînement.
  Cet entraînement reste inconnu (temporaire).
- La qualité dépend de l'humain qui arbitre. Les rôles et les règles ne remplacent pas
  son jugement; ils le rendent plus efficace.
