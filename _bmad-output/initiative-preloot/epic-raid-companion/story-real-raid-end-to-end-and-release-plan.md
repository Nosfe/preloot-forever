---
title: 'Real raid end to end and release'
type: 'feature'
ticket: '7'
created: '2026-11-02'
status: 'in-progress'
baseline_revision: '644fed7'
route: 'hitl'
route_source: 'ticket'
context: []
---

## Intent

The owner runs the whole loop once in game: workbook snapshot, companion in Gargul, awards with treatments, Gargul Custom export, End raid import. The raid's export becomes 4.9's fixture, and the release is tagged `v2.0.0`. Forever is out (2026-12) and TBC Anniversary is dropped (owner, 2026-12-11): the run is on Forever with Gargul v8.1.6, the TOC keeps only `Interface`/`Interface-Camelot: 16001`, and the workbook keeps only Forever as Version Wowhead (no TBC T4-T6 token table).

## Owner checklist (in game, one session)

**Préparation**
1. Copier le dossier `Gargul_Preloot/Gargul_Preloot` dans `Interface/AddOns` (remplace l'ancienne 1.1.0).
2. Classeur : Configuration > Rafraîchir le classeur (convertit NORMAL en ALT et les anciens emplacements d'arme en Arme / Main gauche)  ; Roster rempli, chaque nom écrit comme Gargul sur Forever, prénom et nom (`Cline Gloomhaunt`) ; Config *Version Wowhead* = `Forever` (seule valeur, vide = Forever) et *Serveur WCL* renseigné ; Configuration > Afficher le format d'export Gargul, coller la ligne dans Gargul (Export loot > Custom, décocher offspec et disenchanted).

**Chargement (5.1)**
3. L'addon apparaît et se charge avec Gargul, sans « périmé ». Une ligne `[Preloot]` résume les fonctions installées.
4. Raid > Démarrer dans le classeur, copier le Base64 ; Gargul Importer > bouton Preloot (une seule fois après réouverture) ou `/preloot import` ; le message donne le nombre de raiders.
5. Un snapshot modifié (un caractère changé) est refusé.

**Rolls et attributions (5.2, 5.5, 5.6)**
6. Un roll : colonnes Preloot après les 12 colonnes Gargul (Votes inclus depuis 8.1) ; Ratio BiS identique au Roster.
7. Objet avec Statut IMPACT pour certaines spés : Impact affiché pour ces rollers seulement, vide pour les tanks.
8. Attribuer : la fenêtre de traitement s'ouvre, préremplie depuis le Statut ; choisir IMPACT/BIS/CLASS_BOUND/ALT ; le type de roll reste enregistré.
9. Deux attributions de suite : les colonnes se mettent à jour avant le roll suivant ; la ligne de chat apparaît pour BIS et IMPACT seulement.
10. Changer le traitement, changer le gagnant, supprimer une attribution : `/preloot list` suit chaque étape.

**Export et import (5.3, 4.9)**
11. Gargul Export loot (Custom) : chaque ligne a `raidId` et `treatment` remplis ; une attribution faite avant l'import du snapshot sort avec des valeurs vides.
12. Classeur : Raid > Terminer avec le lien WCL et l'export ; la prévisualisation montre le traitement tiré des onglets Objets (valeur Gargul entre parenthèses si elle diffère) ; les loots arrivent dans Awards avec ce traitement ; le message compte les traitements corrigés.
13. Awards à la main : taper l'ID d'un objet dans un bloc raider ; le Traitement se remplit d'après les onglets Objets (CLASS_BOUND gardé si l'objet n'a pas de Statut pour la spé, sinon ALT).
14. M'envoyer : l'export Custom complet (texte) et le résultat de Terminer (message), plus tout écart constaté.

**Portail raiders**
15. Avant le raid : Mon personnage (rangs Impact, infobulle du Ratio BiS, BiS List par emplacement avec coche Looté, lien Warcraft Logs, bouton Armory) ; Classement Impact, objet choisi : le détail du calcul correspond au classeur ; infobulle Wowhead au survol d'un objet.
16. Après Terminer, recharger le portail (cache d'une minute) : les loots du raid apparaissent dans Loots et Mon personnage (coche dans la BiS List), l'objet reçu sort du Classement Impact du gagnant.

## After the owner's run

- Save the export as `tools/google_apps_script/fixtures/real-raid-export.txt` and run 4.9 on it.
- Fix any gap found, rerun `luajit tests/addon/run.lua` and the workbook pages.
- Check the root README and `Gargul.code-workspace` (dev workspace with the `../Gargul` clone; kept).
- Tag `v2.0.0` locally, push on request.

## Run log

- Raid 1 (2026-12-10, Forever, 8 loots): no snapshot imported in Gargul (owner's slip on the first raid), so the companion recorded no award: no treatment popup, empty `treatment` on every line; the owner set `raidId` to `1` by hand for Raid > Terminer. Terminer's message not recorded. Saved as `tools/google_apps_script/fixtures/real-raid-1-no-snapshot.txt` (not the 4.9 fixture: hand-edited raidId). Does not meet Verification; the loop must run again from step 4 (Démarrer + snapshot import) on the next raid.
- Learnt: the snapshot import is required from the first raid; Gargul exports `"rollType":"OS"` with `"os":0` (2 lines). Owner decision (2026-12-11): a roll of type OS is always ALT, whatever `os` says; handled in 4.9.
- Owner question answered: bench = `B` typed in the raid's Présence row after Terminer; counts as present in Présence palier; WCL import never overwrites it.

## Verification

- The real export imports in the workbook with raidId and treatment on every captured line; the tag exists.
