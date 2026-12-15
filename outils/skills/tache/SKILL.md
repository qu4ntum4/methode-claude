---
name: tache
description: Cadrer une tâche nouvelle avant de la lancer — la comprendre, lui donner un « fini quand », poser les questions que l'état ne tranche pas, puis la lancer avec l'accord de l'utilisateur, là où elle doit tourner. Sans description, propose la tâche suivante.
disable-model-invocation: true
argument-hint: "[description de la tâche, ou rien pour la suivante]"
---

Tâche demandée : $ARGUMENTS

Pour **continuer** le chantier en cours en début de session, c'est `/reprendre`, pas ceci.
Version du 15/12/2026.

1. **Sans description : proposer la suivante.** `ETAT.md` (déjà injecté) et le sommaire de
   `TODO.md` : la prochaine action de l'état d'abord ; sinon la première tâche ouverte d'un
   chantier de priorité 1, les marques `[P1]` en tête ; sinon priorité 2. Proposer **une** tâche,
   dire pourquoi celle-là, et continuer une fois que l'utilisateur l'a retenue ou en a nommé une
   autre.
2. **Comprendre.** La tâche en deux lignes, et **« fini quand : … »** — un critère vérifiable.
   Si la tâche n'est pas claire, c'est ici qu'on le dit, avant tout le reste.
3. **Les questions que l'état ne tranche pas**, seulement celles-là, par `AskUserQuestion`, à
   cocher : touche-t-elle les mêmes fichiers que le chantier en cours ? A-t-elle besoin de ce qui
   a été dit ici, ou repart-elle des fichiers ? Se livre-t-elle par un commit, sans arbitrage en
   route ? A-t-elle besoin de fichiers non commités ou ignorés par git ?
4. **Dire où elle tourne, et pourquoi, en trois lignes**, puis demander l'accord. Le choix suit
   les consignes de l'application (ici, une autre session, un sous-agent) ; ce que la méthode y
   ajoute :
   - **Ici**, si elle prolonge le chantier en cours : enchaîner sans s'arrêter.
   - **Une nouvelle session pour un chantier nouveau** passe d'abord par le point d'étape :
     `/checkpoint` sur le oui, la tâche et son « fini quand » en prochaine action d'`ETAT.md`,
     puis l'utilisateur fait `/clear` et `/reprendre`.
   - **Une session annexe** travaille dans une copie de travail neuve : elle ne voit ni les
     fichiers non commités ni les fichiers ignorés par git — pour ceux-là, un sous-agent ici.
     Elle se lance par l'outil de l'application (`start_session`) ; sans lui, l'utilisateur
     ouvre la session et y colle la consigne. Rien ne part sans son accord.
   - **Un sous-agent** ne consigne rien : ce qu'il trouve et qui compte, cette session l'écrit
     au bon endroit.
5. **La consigne d'une session annexe** dit : la tâche et son « fini quand » ; **où elle rend**
   (un commit sur la branche de sa copie, et le registre si quelque chose est tranché) ; **ce
   qu'elle ne touche pas** (`ETAT.md`, la branche principale, les fichiers du chantier en
   cours) ; **son état** (le bloc « Où en est la session » en tête de son chantier, réécrit à
   chaque point d'étape) ; **qui prévenir** (le nom de cette session, lu par `ListAgents`), par
   une ligne complète « livré : commit X sur Y, prochaine action : … ». Une ligne s'ajoute sous
   « Des sessions » d'`ETAT.md` au prochain point d'étape.
6. **Rendre compte en quatre lignes** : la tâche, où elle tourne, ce qui a été lancé, ce qui
   attend.
