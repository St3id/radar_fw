# Guide du dépôt — où trouver quoi

Carte du dépôt `radar_fw`, à ouvrir quand on cherche un fichier.

> **Règle qui garde ce guide vrai :** il ne contient **aucun chiffre
> d'avancement** (nombre de tests, de checks SPARK, de paquets). Ces chiffres
> vivent dans le `README.md`, à un seul endroit. Ce guide ne devient donc
> faux **que si un fichier bouge**.

---

## 1. Je cherche… (l'entrée rapide)

| Ma question | Où aller |
| ----------- | -------- |
| C'est quoi ce projet, où en est-il ? | `README.md` (racine) |
| Pourquoi le code fait-il ça comme ça ? | `documentation/public/ARCHITECTURE.md` §1 (réalisme radar) |
| Comment le matériel est-il agencé ? | `documentation/public/ARCHITECTURE.md` §2 |
| Quel format ont les trames carte → PC ? | `documentation/public/ARCHITECTURE.md` §2.7 |
| Où est tel fichier ? | ce guide, sections 2 et 3 |
| Comment on compile, teste et prouve ? | ce guide, section 5 |
| Sous quelle licence puis-je le réutiliser ? | `LICENSE` (racine) : MIT |

---

## 2. La racine

| Élément | Quoi | Versionné |
| ------- | ---- | --------- |
| `README.md` | la présentation du projet et son état d'avancement | oui |
| `LICENSE` | la licence MIT du dépôt | oui |
| `documentation/public/` | la documentation technique | oui |
| `src/` | le code Ada, rangé par domaine | oui |
| `tests/` | les suites de tests AUnit | oui |
| `docs/` | **le site publié** sur GitHub Pages (`docs/index.html`), et `docs/README.md` qui dit comment le régénérer | oui |
| `alire.toml` | le manifeste Alire (dépendances, exécutable) | oui |
| `radar_fw.gpr` et les 4 autres `.gpr` | les projets de compilation (voir §4) | oui |
| `ravenscar.adc` | impose `pragma Profile (Ravenscar)` et `No_Allocators` à la compilation de la démo | oui |
| `core_restrictions.adc` | restrictions du cœur embarquable (`No_Allocators`, `No_Exceptions`, pas de `Ada.Text_IO` ni `Ada.Calendar`), branchées par `radar_core.gpr` | oui |
| `.github/workflows/ci.yml` | l'intégration continue | oui |
| `scripts/verifier.sh` | la vérification complète en une commande : `obj/` neuf, étapes en série, totaux comparés aux valeurs attendues | oui |
| `.gitattributes` | impose les fins de ligne LF, y compris sous Windows | oui |
| `.gitignore`, `.markdownlint.json`, `.vscode/settings.json` | configuration | oui |
| `out/` | **généré** : les visualiseurs HTML des modes `map` et `track`, les journaux de `scripts/verifier.sh` (`out/verifier/`), la console empaquetée (`out/radar_console/`) | non |
| `obj/` `bin/` `alire/` `config/` `share/` | **généré** : sortie de build Alire/GNAT | non |

**Les deux dossiers qui se ressemblent :**

- `documentation/public/` = la documentation technique du projet.
- `docs/` = la copie du visualiseur publiée sur le web. Ce nom est **imposé
  par GitHub Pages**, on ne peut pas le changer.

---

## 3. Le code (`src/`), rangé par domaine

Les sous-dossiers ne sont pas décoratifs : ils correspondent à ce que chaque
projet de compilation embarque (§4).

### `src/core/` — le cœur embarquable

Le seul code qui part sur le microcontrôleur. Interdit d'y mettre du
`Ada.Text_IO` ou du `Ada.Calendar` (règle R7).
C'est exactement le contenu que compile `radar_core.gpr` pour la cible ARM
(§4) : le dossier porte le nom du projet qui le vérifie.

| Fichier | Paquet | Rôle | SPARK |
| ------- | ------ | ---- | ----- |
| `radar_sweep.ads/.adb` | `Radar_Sweep` | types bornés, seuil, pic, distance, multi-cibles, CFAR | oui |
| `radar_clutter.ads/.adb` | `Radar_Clutter` | carte de clutter MTI adaptative | pas encore |
| `radar_ld2450.ads/.adb` | `Radar_Ld2450` | format des trames du LD2450 : codage à bit de signe, encodeur | oui |
| `radar_ld2450_stream.ads/.adb` | `Radar_Ld2450_Stream` | parseur de flux : fenêtre glissante, resynchronisation, compteurs | oui |
| `radar_ld2450_plausibility.ads/.adb` | `Radar_Ld2450_Plausibility` | plausibilité des cibles : seuils nommés (hypothèses), compteur par motif | oui |
| `radar_dwell.ads/.adb` | `Radar_Dwell` | plan de balayage adaptatif : temps de passe réparti à parts égales entre les cibles | oui |

Les unités en `SPARK_Mode => On` du dépôt sont `Radar_Sweep`,
`Radar_Ld2450`, `Radar_Ld2450_Stream`, `Radar_Ld2450_Plausibility`,
`Radar_Dwell` et `Radar_Buffer` (`src/tasking/`). Vérifiable d'une commande :
`grep -rn "SPARK_Mode" src/`

### `src/perception/` — voir et suivre : des données brutes aux pistes

Deux étages successifs : d'abord d'où viennent les mesures (les contrats de
source et le simulateur qui les remplit), ensuite ce qu'on en tire (détections
3D, regroupement, pistage). À part, l'imagerie par synthèse d'ouverture, pour
l'instant simulée (ARCHITECTURE §2.9).

| Fichier | Paquet | Rôle |
| ------- | ------ | ---- |
| `radar_source.ads` | `Radar_Source` | le contrat des profils de distance (simulation puis source matérielle) |
| `radar_target_source.ads` | `Radar_Target_Source` | le contrat pour les frames de détections déjà calculées en 3D |
| `radar_planar_source.ads` | `Radar_Planar_Source` | le contrat pour les rapports planaires (x, y sans altitude) d'un capteur comme le LD2450 |
| `radar_ld2450_sim.ads/.adb` | `Radar_Ld2450_Sim` | l'émulateur du LD2450 vu de sa liaison série : octets, imperfections, défauts de liaison |
| `radar_ld2450_sim_source.ads/.adb` | `Radar_Ld2450_Sim_Source` | l'émulateur branché en direct par le parseur et le filtre, enregistrement marqué émulé |
| `radar_track_2d.ads/.adb` | `Radar_Track_2D` | le pistage dans le plan du capteur, sans altitude inventée |
| `radar_ld2450_log.ads/.adb` | `Radar_Ld2450_Log` | le format de fichier d'un flux série enregistré : heure de réception + octets |
| `radar_ld2450_replay.ads/.adb` | `Radar_Ld2450_Replay` | source planaire qui relit ce fichier par le parseur et le filtre de plausibilité |
| `radar_sim_source.ads/.adb` | `Radar_Sim_Source` | la source simulée (bruit, fading simplifié, fantômes), en grille régulière ou selon un plan de balayage |
| `radar_turret_sim.ads/.adb` | `Radar_Turret_Sim` | le modèle du moteur : ce que les rampes font d'un plan de `Radar_Dwell` |
| `radar_world.ads/.adb` | `Radar_World` | la vérité terrain : objets mobiles, murs |
| `radar_detect.ads/.adb` | `Radar_Detect` | détections 3D d'un tour + regroupement spatial |
| `radar_track.ads/.adb` | `Radar_Track` | le pistage : association, alpha-beta, M-sur-N, fusion |
| `radar_sar.ads/.adb` | `Radar_Sar` | synthèse d'ouverture en arc : rétroprojection, mesure du pic |
| `radar_sar_sim.ads/.adb` | `Radar_Sar_Sim` | échos complexes d'un capteur décentré, erreurs mécaniques |

### `src/geometry/` — les maths

| Fichier | Paquet | Rôle |
| ------- | ------ | ---- |
| `radar_geometry.ads/.adb` | `Radar_Geometry` | polaire ↔ cartésien |
| `radar_cloud.ads/.adb` | `Radar_Cloud` | le nuage de points |

### `src/tasking/` — la concurrence Ravenscar

| Fichier | Paquet | Rôle |
| ------- | ------ | ---- |
| `radar_buffer.ads/.adb` | `Radar_Buffer` | l'objet protégé `Mailbox` (entry à barrière) |
| `radar_tasks.ads/.adb` | `Radar_Tasks` | tâche cyclique + tâche sporadique |

### `src/app/` — les modes et la sortie

| Fichier | Rôle |
| ------- | ---- |
| `radar_fw.adb` | le point d'entrée : aiguille vers `track`, `map`, `live`, `scan`, `sar` |
| `radar_run_tracking.adb` | mode `track` — génère `out/radar_tracking_3d.html` |
| `radar_run_mapping.adb` | mode `map` — génère `out/radar_3d.html` |
| `radar_run_live.adb` | mode `live` — serveur temps réel |
| `radar_run_scan.adb` | mode `scan` — serveur, cartographie progressive |
| `radar_run_sar.adb` | mode `sar` — synthèse d'ouverture simulée, résultats en texte |
| `radar_engine.ads/.adb` | `Radar_Engine` : avance une source planaire à l'heure de ses trames et tient son pistage 2D, sans fenêtre ni socket |
| `radar_modes.ads/.adb` | `Radar_Modes` : combinaisons source / activité permises, et ce que l'écran peut affirmer de l'origine des données |
| `radar_settings.ads/.adb` | `Radar_Settings` : réglages bornés de la console, fichier clé=valeur |
| `radar_view.ads/.adb` | `Radar_View` : projection à l'écran, plan et 3D, sélection au clic |
| `radar_map_engine.ads/.adb` | `Radar_Map_Engine` : cartographie progressive, une colonne par pas |
| `radar_watch_3d.ads/.adb` | `Radar_Watch_3D` : veille sur profils simulés, découpée en petits pas, recalibration |
| `radar_http.ads/.adb` | `Radar_Http` : le serveur HTTP en Ada, partagé par `live` et `scan` |
| `radar_html.ads/.adb` | `Radar_Html` : helpers de sérialisation |

### `src/tools/` — l'enregistreur, hors de l'application

Propre à Windows x86_64. Sur un vrai LD2450, il n'a lu qu'**une seule trame**,
jamais un flux continu. Rien d'autre dans le dépôt n'en dépend.

| Fichier | Rôle |
| ------- | ---- |
| `radar_ld2450_record.adb` | l'outil : copie un port série vers un fichier de capture |
| `radar_serial_win32.ads/.adb` | `Radar_Serial_Win32` : lecture du port à 256 000 bauds par l'API Windows |

### `console/` — l'application native GtkAda

Une crate Alire à part : GTK n'entre ni dans `radar_fw.gpr`, ni dans le cœur, ni dans la
CI Ubuntu. La fenêtre affiche et transmet ; les décisions restent dans `src/`.

| Fichier | Rôle |
| ------- | ---- |
| `alire.toml`, `radar_console.gpr` | la crate et son projet, `radar_fw` en dépendance locale |
| `src/radar_console.adb` | le point d'entrée de la console (le main de la crate) |
| `src/console_ui.ads/.adb` | la fenêtre : bandeau, vues, parcours source / activité, dessin Cairo |
| `src/console_serial.ads/.adb` | le LD2450 en direct : tâche de lecture, tampon borné. **Non validé sur matériel** |
| `src/console_sar.ads/.adb` | l'analyse SAR en tâche de fond, texte capturé |
| `empaqueter.sh` | fabrique `out/radar_console/`, lançable sans Alire ni MSYS2 |

### `src/demo/`

| Fichier | Rôle |
| ------- | ---- |
| `radar_demo.adb` | le main de la démonstration Ravenscar |

### `tests/`

| Fichier | Rôle |
| ------- | ---- |
| `run_tests.adb` | le lanceur (produit `bin/run_tests`) |
| `radar_sweep_tests.ads/.adb` | suite 1 : traitement du balayage |
| `radar_pipeline_tests.ads/.adb` | suite 2 : géométrie, regroupement, pistage, clutter, CFAR |
| `radar_sar_tests.ads/.adb` | suite 3 : synthèse d'ouverture en arc (finesse, tolérances, repliement) |
| `radar_ld2450_tests.ads/.adb` | suite 4 : module LD2450 (trames du manuel octet pour octet, codage, émulateur) |
| `radar_ld2450_stream_tests.ads/.adb` | suite 5 : flux LD2450 (parseur sur flux abîmés, plausibilité, fichier de capture et rejeu) |
| `radar_dwell_tests.ads/.adb` | suite 6 : balayage adaptatif (parts égales, rampes, gain en mesures et en échos) |
| `radar_engine_tests.ads/.adb` | suite 7 : moteur de la console (heure des trames, silences, fin), sans fenêtre |
| `radar_console_tests.ads/.adb` | suite 8 : ce qui sert la console sans GTK (origine des captures, pistage 2D, réglages, vues) |
| `radar_target_source_tests.ads/.adb` | suite 9 : source de détections 3D factice lue par l'interface `Radar_Target_Source` |
| `radar_ld2450_faults.ads/.adb` | les trames du manuel et le générateur de flux abîmés, côté tests seulement |

---

## 4. Les cinq projets de compilation

Il y en a cinq, et ce n'est pas un accident : chacun compile un
sous-ensemble différent, pour une raison différente.

| Projet | Compile | Pourquoi il existe |
| ------ | ------- | ------------------ |
| `radar_fw.gpr` | `app` + `geometry` + `core` + `perception` | l'application PC |
| `radar_demo.gpr` | `demo` + `tasking` + `core`, sous `ravenscar.adc` | imposer le profil Ravenscar (il n'importe **pas** la config AUnit, qui violerait `No_Calendar`) |
| `radar_core.gpr` | `core` seul, pour `arm-eabi` | le garde-fou embarqué : si le cœur cesse d'être portable, ça casse ici (R7) |
| `radar_fw_tests.gpr` | `tests` + `radar_fw.gpr` | les tests AUnit |
| `radar_ld2450_record.gpr` | `tools` + `core` + `perception` | l'enregistreur du flux série : le port reste hors de l'application et du cœur |

Ils restent à la racine : c'est la convention Alire, `alr` s'attend à trouver
`radar_fw.gpr` là. La console a son propre projet, `console/radar_console.gpr`, hors de
ces cinq : voir §3.

---

## 5. Les commandes

    bash scripts/verifier.sh           # tout verifier, depuis un obj/ neuf

    alr build                          # compiler l'application
    alr run                            # mode track  -> out/radar_tracking_3d.html
    alr exec -- ./bin/radar_fw map     # mode map    -> out/radar_3d.html
    alr exec -- ./bin/radar_fw live    # mode live   -> http://localhost:8080
    alr exec -- ./bin/radar_fw scan    # mode scan   -> http://localhost:8080
    alr exec -- ./bin/radar_fw scan --dwell  # idem, balayage adaptatif
    alr exec -- ./bin/radar_fw sar     # mode sar    -> resultats dans le terminal

    alr exec -- gprbuild -p -P radar_fw_tests.gpr   # compiler les tests
    alr exec -- ./bin/run_tests                     # les lancer

    alr exec -- gnatprove -P radar_fw.gpr   --report=all --checks-as-errors=on
    alr exec -- gnatprove -P radar_fw.gpr -u radar_ld2450.adb --report=all --checks-as-errors=on
    alr exec -- gnatprove -P radar_fw.gpr -u radar_ld2450_stream.adb radar_ld2450_plausibility.adb --report=all --checks-as-errors=on
    alr exec -- gnatprove -P radar_demo.gpr --report=all --checks-as-errors=on

    alr exec -- gprbuild -p -P radar_demo.gpr   # la demo Ravenscar
    alr exec -- gprbuild -p -P radar_core.gpr   # le garde-fou ARM

    alr exec -- gprbuild -p -P radar_ld2450_record.gpr      # l'enregistreur (Windows)
    alr exec -- ./bin/radar_ld2450_record COM3 out/capture.ld2450 60

    cd console && alr run              # la console GtkAda
    bash console/empaqueter.sh         # out/radar_console/radar_console.exe

Pour `map` et `track`, ouvrir ensuite le fichier généré dans `out/`. Pour
`live` et `scan`, ouvrir l'URL pendant que le programme tourne. `sar`
n'écrit rien : il affiche ses mesures dans le terminal.

---

## 6. Quand mettre ce guide à jour

Dès qu'un **fichier ou un dossier bouge, naît ou disparaît** : nouveau paquet,
nouveau mode, nouveau projet `.gpr`, dossier renommé. Pas besoin d'y toucher
quand un compteur change — il n'y en a pas ici, c'est voulu.
