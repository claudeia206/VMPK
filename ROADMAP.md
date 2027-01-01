# Feuille de route VMPK

> Plan de développement du dépôt [claudeia206/VMPK](https://github.com/claudeia206/VMPK), miroir de [pedrolcl/VMPK](https://github.com/pedrolcl/VMPK). Cette feuille de route est pilotée par les risques : fiabilité de compilation d'abord, documentation et tests ensuite, fonctionnalités enfin.

## Vision et objectifs

- Maintenir un VMPK fiable sur Linux, Windows et macOS.
- Préserver le comportement MIDI, les mappings clavier et la compatibilité avec l'amont.
- Rendre les builds et les paquets reproductibles, sans dépendance à des artefacts non maîtrisés.
- Faire évoluer le projet par changements petits, testables et réversibles.
- Conserver les licences, crédits, traductions et conventions du projet upstream.

## Règles de pilotage

1. Suivre les phases dans l'ordre ci-dessous ; ne pas démarrer une fonctionnalité P2 tant qu'un blocage P0/P1 empêche de construire ou tester correctement.
2. Une tâche n'est cochée qu'après preuve vérifiable (CI verte, test reproductible, documentation relue ou PR fusionnée).
3. Travailler dans une branche dédiée et une PR ciblée ; ne pas pousser directement sur `master` ou `devel`.
4. Ne jamais fusionner une PR si un job requis est en attente, en cours, échoué ou annulé.
5. Pour la PR #1, exiger explicitement Linux x86_64 (runner Linux Mint self-hosted) **et** Linux ARM64 verts avant toute fusion. Les autres plateformes doivent aussi être examinées.
6. Ne pas contourner un échec en masquant le test, en neutralisant une étape ou en élargissant les permissions sans justification.
7. Préférer les versions stables et épinglées des dépendances ; documenter les contournements temporaires et leur condition de retrait.
8. À chaque étape : lire le code et les issues existantes, vérifier l'amont, limiter le diff, lancer les contrôles pertinents, relire le résultat et mettre à jour cette roadmap.
9. Les notifications de workflows par e-mail restent désactivées ; utiliser les rapports ChatGPT pour le suivi.
10. En cas de blocage nécessitant une action locale (runner hors ligne, matériel MIDI absent, permission manquante), fournir la commande ou l'action exacte et poursuivre les tâches indépendantes.

## Tableau de bord

| Domaine | Priorité | État | Condition de sortie |
|---|---:|---|---|
| Stabilisation de la PR #1 et CI multiplateforme | P0 | PR #1 fusionnée ; suivi des correctifs CI ultérieurs en cours | PR #1 validée sur Linux x86_64/ARM64, Windows MSVC, MSYS2 et macOS ; chaque PR corrective reste évaluée sur son propre head |
| Cohérence des workflows et dépendances | P0 | En cours | Téléchargements, versions, permissions et packaging reproductibles |
| Documentation d'installation et dépannage | P1 | À faire | Procédure testée sur les plateformes prises en charge |
| Tests de non-régression | P1 | À faire | Tests automatisés utiles + scénarios manuels documentés |
| Bugs et fonctionnalités demandées | P2 | À planifier | Priorité confirmée par issues et faisabilité |
| UX, clavier et traductions | P2/P3 | À planifier | Changements vérifiés sans régression MIDI |
| Releases et maintenance | P3 | À planifier | Checklist et procédure de publication reproductibles |

## Phase 0 — Stabilisation et état des lieux (P0)

- [x] Établir une roadmap en phases avec critères de sortie.
- [x] Finaliser la PR #1 : construction locale de Drumstick sur Linux et correction des téléchargements Windows/macOS — fusionnée le 07/11/2026 (`295fd10`).
- [x] Obtenir un résultat terminal **success** pour Linux x86_64 sur le runner Linux Mint self-hosted pour le head de PR #1 (`128301115613`, run `42338619625`).
- [x] Vérifier Linux ARM64 pour le head de PR #1 (`128301115414`, run `42338619625`).
- [x] Vérifier Windows MSVC, Windows MSYS2 et macOS pour le head de PR #1 : tous les workflows terminés en `success` (runs `42338619573`, `42338619619`, `42338619626`).
- [ ] Examiner les logs de chaque job échoué ; distinguer problème de runner, téléchargement, dépendance, configuration, compilation et packaging.
- [ ] Vérifier les artefacts réellement produits et leur contenu ; ne pas considérer un simple upload comme preuve d'installation fonctionnelle.
- [ ] Comparer le diff de la PR avec `devel`, vérifier qu'il reste limité au problème CI et relire les workflows modifiés.

**Critères de sortie :** satisfaits pour la PR #1, fusionnée après validation de Linux x86_64 et ARM64 ainsi que des plateformes Windows/macOS (head `b70b9ab3d710c4e8f7269fa8c0ba0bda68ab25e2`, merge `295fd10`). Les PR correctives restent suivies séparément.

Dernière campagne disponible sur le head de PR #10 `4065496133a0e7d3ca544a089e333a8a5553a61e` (runs du 20/12/2026) :
- Linux ARM64 : `success`, job `156137269025` ; compilation Drumstick/VMPK, installation, AppDir et AppImage, uploads terminés.
- Linux x86_64 : `cancelled`, job `156137269279` ; aucune étape exécutée et aucun runner attribué dans les données du job. Les logs sont indisponibles (`404 BlobNotFound`) ; aucune cause de compilation ne peut être affirmée.
- Windows MSVC x64/ARM64 : `success`, jobs `156137269103` et `156137269446`.
- Windows MSYS2 ucrt64/clang64/clangarm64 : `success`, jobs `156137269380`, `156137269305`, `156137269030`.
- macOS x86_64/ARM64 : `success`, jobs `156137268838` et `156137269066`.

Runs : [Linux](https://github.com/claudeia206/VMPK/actions/runs/50601502406), [Windows MSVC](https://github.com/claudeia206/VMPK/actions/runs/50601502402), [Windows MSYS2](https://github.com/claudeia206/VMPK/actions/runs/50601502388), [macOS](https://github.com/claudeia206/VMPK/actions/runs/50601502389). Artefacts Linux ARM64 non expirés au contrôle du 29/12/2026 : AppImage `17356860835` (SHA-256 `23f408872a0417b7b377c8a9f41402f011a9780ac1221649daf8e9707f791648`) et AppDir `17356039896` (SHA-256 `dafe4649085aec5fc74fc7df04f5ac08c354403075d043e726878c2248616cc7`), expiration le 20/03/2027. Les artefacts Windows/macOS sont listés dans le run correspondant ; aucun artefact MSYS2 n'est prévu. Cette campagne ne valide pas Linux x86_64.

Le job de contrôle de branche `pull_request_target` du run `50601501423` est en `startup_failure` ; les jobs retournés ne comportent aucune étape exploitable. Il est distinct des builds applicatifs et doit être diagnostiqué séparément. Aucune fusion automatique.


Dernière campagne disponible sur le head documentaire `65241239752f568bdc7a7519b479020fcb6796ed` (runs déclenchés le 29/12/2026, terminés le 30/12/2026) :
- Linux ARM64 : workflow `success`, job `162366695121` ; toutes les étapes de compilation, installation, AppDir et AppImage sont terminées en succès.
- Linux x86_64 : workflow `cancelled`, job `162366694661` ; `runner_name` vide, label `self-hosted`, aucune étape exécutée. Le job est resté sans runner attribué jusqu'à son annulation le 30/12/2026. Aucune cause de compilation n'est démontrée.
- Windows MSVC x64/ARM64 : workflow `success` ; jobs terminés en succès.
- Windows MSYS2 ucrt64/clang64/clangarm64 : workflow `success` ; les trois jobs terminés en succès.
- macOS : workflow `failure`, mais les jobs ARM64 `162366694686` et x86_64 `162366695331` sont chacun `cancelled`, sans runner attribué et sans étape exécutée. Les logs individuels ne sont pas disponibles ; la cause du statut global `failure` reste indéterminée et ne peut pas être qualifiée d'échec de compilation.
- Contrôle `pull_request_target` : run `52484409566` en `startup_failure`; aucun job exploitable n'est retourné. Ce contrôle est distinct des builds applicatifs.

Runs : [Linux](https://github.com/claudeia206/VMPK/actions/runs/52484412793), [Windows MSVC](https://github.com/claudeia206/VMPK/actions/runs/52484412679), [Windows MSYS2](https://github.com/claudeia206/VMPK/actions/runs/52484412674), [macOS](https://github.com/claudeia206/VMPK/actions/runs/52484412695), [contrôle de branche](https://github.com/claudeia206/VMPK/actions/runs/52484409566).

Artefacts non expirés de cette campagne : AppImage ARM64 `18130007671` (49 359 368 octets) et AppDir ARM64 `18130256446` (53 507 091 octets), expiration annoncée le 29/03/2027 ; Windows x64 `18128997889`, Windows ARM64 `18129068045`, installations MSVC x64 `18129655955` et ARM64 `18128803822`. Aucun artefact macOS n'est présent dans cette campagne. La présence d'un artefact ne prouve pas à elle seule son installation fonctionnelle. Les résultats du 29/12 ne lèvent donc ni le blocage Linux x86_64 ni le diagnostic macOS.


## Phase 1 — CI, compilation et packaging (P0)

- [ ] Vérifier les workflows déclenchés sur PR, push, tags et branches ; contrôler les permissions minimales.
- [ ] Vérifier les versions de Qt, CMake, compilateurs et Drumstick sur chaque plateforme.
- [ ] Vérifier la construction de Drumstick depuis une source/version déterministe sur Linux.
- [ ] Vérifier que les workflows Windows et macOS téléchargent le bon artefact upstream et disposent d'un fallback de jeton limité.
- [ ] Vérifier les chemins d'installation, les bibliothèques partagées, plugins Qt et dépendances MIDI au runtime.
- [ ] Tester l'installation/lancement des paquets produits, pas seulement leur génération.
- [ ] Réduire les duplications YAML et ajouter des timeouts/cache seulement si cela améliore fiabilité ou durée sans masquer les erreurs.
- [ ] Documenter tout épinglage temporaire (ex. Qt 6.11.1) avec cause, date de réévaluation et condition de retrait.

**Critères de sortie :** builds reproductibles et artefacts vérifiés sur les plateformes annoncées ; aucun secret requis inutilement ; permissions minimales.

## Phase 2 — Documentation et installation (P1)

- [ ] Aligner README, CMake, workflows et dépendances sur les versions effectivement supportées.
- [ ] Documenter les prérequis et commandes de build Qt 6 ; préciser le statut de Qt 5 et de `USE_QT5`.
- [ ] Écrire des procédures distinctes Linux, Windows et macOS, avec versions testées.
- [ ] Documenter la configuration MIDI : ALSA, ports virtuels, périphériques, permissions, backend et MIDI thru.
- [ ] Ajouter un guide de dépannage : périphérique absent, droits d'accès, bibliothèques partagées, plugins Qt, problèmes audio/MIDI.
- [ ] Décrire la compilation depuis un clone propre et les commandes de vérification.
- [ ] Vérifier les liens, captures et instructions du README depuis un environnement vierge.

**Critères de sortie :** un contributeur peut installer les prérequis, compiler, lancer et diagnostiquer VMPK sans information implicite.

## Phase 3 — Tests et qualité (P1)

- [ ] Inventorier les tests, composants testables et zones sans couverture.
- [ ] Définir une matrice de tests Linux/Windows/macOS et Qt supportés.
- [ ] Ajouter des tests unitaires aux fonctions isolables : mapping clavier, transposition, paramètres et conversions.
- [ ] Tester la persistance des préférences, mappings et connexions MIDI.
- [ ] Couvrir MIDI thru, contrôleurs et changements de périphérique lorsque l'architecture le permet.
- [ ] Documenter les tests manuels nécessitant un clavier/périphérique MIDI physique ou un port virtuel.
- [ ] Activer des contrôles statiques/formatage uniquement s'ils sont compatibles avec le style existant et ne génèrent pas de bruit.
- [ ] Corriger les warnings pertinents par petites PR, sans changement fonctionnel involontaire.

**Critères de sortie :** les régressions courantes sont détectées automatiquement et les tests matériels sont reproductibles avec une procédure claire.

## Phase 4 — Bugs et fonctionnalités (P2)

Aucune fonctionnalité ne démarre avant vérification des issues, discussions et TODO upstream. Prioriser selon l'impact utilisateur, la demande réelle, le coût et les risques MIDI.

Ordre de présélection (à confirmer après audit des issues) :

1. [ ] Corriger les bugs confirmés et faciles à reproduire.
2. [ ] Support cohérent des majuscules/minuscules dans les mappings clavier.
3. [ ] Séparation des canaux MIDI.
4. [ ] Séparation des points de note.
5. [ ] Génération d'accords.
6. [ ] Arpeggiator.
7. [ ] Lecture de fichiers MIDI.
8. [ ] Support des accordéons chromatiques à cinq rangées.

Pour chaque élément :
- retrouver l'issue ou confirmer qu'il s'agit toujours d'un besoin ;
- définir le comportement attendu et les cas limites ;
- vérifier l'architecture existante et les solutions upstream ;
- proposer une PR indépendante ;
- ajouter tests automatisés et/ou scénario manuel ;
- mettre à jour l'aide et les traductions concernées.

## Phase 5 — UX, clavier et traductions (P2/P3)

- [ ] Vérifier focus, navigation clavier, raccourcis et accessibilité.
- [ ] Tester AZERTY, QWERTY et autres dispositions internationales.
- [ ] Améliorer la lisibilité des touches et des états MIDI sans dégrader les performances.
- [ ] Vérifier les interactions souris/tactile et les états visuels.
- [ ] Maintenir les traductions Qt Linguist et éviter les chaînes codées en dur.
- [ ] Préserver les préférences et raccourcis existants lors des évolutions UI.

**Critères de sortie :** UX cohérente sur les plateformes, mappings fiables et traductions à jour.

## Phase 6 — Maintenance et releases (P3)

- [ ] Définir la stratégie de synchronisation avec upstream et la gestion des divergences.
- [ ] Documenter les changements propres au miroir et leurs raisons.
- [ ] Définir les versions supportées et la politique de mise à jour des dépendances.
- [ ] Préparer une checklist de release : tests, notes, licences, artefacts, sommes de contrôle et installation.
- [ ] Tester la procédure de publication sur une préversion avant release stable.
- [ ] Prévoir un plan de retour arrière et l'archivage des artefacts.

**Critères de sortie :** une release peut être reproduite, vérifiée, installée et corrigée sans improvisation.

## Procédure de suivi automatique

À chaque cycle de suivi :

1. Lire cette roadmap et relever la première tâche non terminée dont les dépendances sont satisfaites.
2. Vérifier l'état GitHub (issues, PR, commits, CI et artefacts) avant d'agir.
3. Si un job est en cours ou en attente, surveiller et diagnostiquer ; ne pas créer de commits inutiles qui relancent la CI.
4. Si une correction autonome et sûre est possible, la préparer dans une branche/PR dédiée avec tests. Ne jamais fusionner automatiquement.
5. Si une action locale, une permission ou un périphérique physique est requis, signaler le blocage précisément et poursuivre les tâches indépendantes.
6. Après chaque résultat vérifié, mettre à jour les cases et le tableau de bord avec la preuve (PR, commit, run ou procédure).
7. Rapporter en français : terminé, en cours, bloqué, prochaine tâche et lien direct.

## Critères communs d'acceptation d'une PR

- Objectif, périmètre et risque clairement décrits.
- Diff minimal, relu et sans fichier généré inutile.
- Tests pertinents exécutés ; limites des tests matériels explicites.
- CI vérifiée sur toutes les cibles concernées ; un statut en attente n'est jamais assimilé à un succès.
- Documentation et traductions mises à jour si nécessaire.
- Compatibilité upstream, licence et attribution contrôlées.
- Aucune fusion avant validation complète et revue.

---

Cette roadmap est un plan évolutif. Les cases ne sont cochées qu'après validation factuelle ; les priorités peuvent changer si un bug bloquant ou une demande upstream importante apparaît.

### Campagne du 31/12/2026 — head documentaire `0a9eabf74ec9ea3daff123a7a609409051a4a02a`

Runs déclenchés le 31/12/2026 :
- Linux : [run 52930651496](https://github.com/claudeia206/VMPK/actions/runs/52930651496), conclusion `cancelled`. Linux ARM64 (job `163872357274`) a terminé en `success` : installation des dépendances, CMake, vcpkg, Qt, construction et vérification Drumstick local, configuration/compilation/installation VMPK, archivage et uploads AppDir/AppImage. Linux x86_64 (job `163872356952`) est `cancelled`, sans étape exécutée ; les logs sont indisponibles (`404 BlobNotFound`). L'absence de runner attribué n'est pas explicitement exposée dans la réponse du job de cette campagne ; ne pas en déduire une cause.
- Windows MSVC : [run 52930651504](https://github.com/claudeia206/VMPK/actions/runs/52930651504), `success` pour x64 (job `163872357337`) et ARM64 (job `163872356894`) ; compilation, packaging, installation et uploads terminés.
- Windows MSYS2 : [run 52930651514](https://github.com/claudeia206/VMPK/actions/runs/52930651514), `success` pour clang64 (`163872356789`), ucrt64 (`163872357214`) et clangarm64 (`163872357244`). Les étapes de configuration et compilation sont terminées.
- macOS : [run 52930651564](https://github.com/claudeia206/VMPK/actions/runs/52930651564), conclusion `failure`, mais les jobs x86_64 (`163872357582`) et ARM64 (`163872358225`) sont chacun `cancelled`, sans étape exécutée ; les logs individuels sont indisponibles (`404 BlobNotFound`). La cause du statut global `failure` reste indéterminée et ne peut pas être qualifiée d'échec de compilation.
- Contrôle `pull_request_target` : [run 52930648316](https://github.com/claudeia206/VMPK/actions/runs/52930648316), `startup_failure`. Aucun job exploitable n'est retourné ; ce contrôle est distinct des builds applicatifs et demande un diagnostic séparé.

Artefacts non expirés de cette campagne : AppImage ARM64 (49 359 368 octets) et AppDir ARM64 (53 507 769 octets), expiration annoncée le 31/03/2027 ; Windows x64 (25 378 912 octets) et ARM64 (20 383 866 octets), avec leurs archives d'installation MSVC. Aucun artefact MSYS2 ni macOS n'est retourné. Leur présence ne prouve pas à elle seule une installation fonctionnelle. Linux x86_64 reste non validé sur ce head.
