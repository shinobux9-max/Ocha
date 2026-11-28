# Étape 2 · A2-05 · Volet 3 · G6 — tranche G6-T07 : examen linguistique (T3, T4, T6), arbitré

**Date** : examen et arbitrage le 2026-11-28.

**Statut** : **arbitré, inscrit par la consignation de G6-T07** (bilan du volet 2, §8.139) ; rapport de tranche de G6, à reprendre dans le rapport G6 final (G6-Q5). 24 fiches examinées sur 24.
- **Résultat arbitré** : **24 fiches examinées, 24 conformes, 0 écart, aucune nouvelle correction.**
- **Aucune question** n'a été posée, et l'arbitrage n'en ajoute aucune ; aucune question n'est à trancher lors de l'inscription. Les points d'attention sont confirmés (§3).
- **Rien n'est modifié** : aucune correction n'est proposée, retenue ni appliquée, aucun identifiant n'est attribué ; aucune donnée, aucune décision ni aucune norme.

**Autorisations exécutées** :
- examen : « J'autorise explicitement l'examen linguistique de G6-T07 uniquement. » ;
- version arbitrée : « J'autorise uniquement la préparation documentaire de la version arbitrée de G6-T07, sans inscription. »

**Arbitrage reçu** (relayé par l'utilisateur, après la relecture favorable de ChatGPT) :
- « J'accepte la relecture favorable de ChatGPT concernant l'examen linguistique de G6-T07. » ;
- « Je confirme les 24 verdicts conformes, 0 écart et 0 question d'arbitrage. » ;
- « Pour `v_158` 車, je confirme `writings: []` : クルマ est cité dans la fiche de 自動車, mais pas dans celle de 車. La règle validée du lot 20 et D1308 s'appliquent. V2-28 ne crée pas de graphie sur 車. » ;
- « Je confirme également les verdicts concernant かかる, 撮る, 飛ぶ, かける, 呼ぶ, 字 et les huit mentions de suffixes. »

**Non autorisés lors de la préparation de cette version** (l'inscription documentaire a été faite ensuite, sur autorisation distincte, par la consignation de G6-T07) :
- l'inscription documentaire ;
- toute nouvelle décision dans le journal ;
- la modification des données lexicales ;
- `git add`, le commit et le push ;
- G6-T08, G4 et les autres contrôles du volet 3.

**Référence** :
- `HEAD`, `origin/ocha-v2` et le distant sont à `45f130a`.
- `data/`, `tools/`, `reconstruction/`, `tests/` et `docs/` sont sans modification locale (contrôle d'examen, §6).
- Les 207 corrections retenues dans 180 ENTRY ne sont pas appliquées, et l'étape 2 reste ouverte.

**Pièces examinées**, inchangées depuis la préparation relue et acceptée (empreintes vérifiées, §6) :
- **le dossier** `dossier-G6-T07.md` (`f7dd4713…`) : les 24 fiches sources figées intégrales, les données publiées, les 28 décisions validées citées et les lignes de grille. Aucune fiche absorbée ;
- **le complément** `complement-G6-T07.md` (`0a6638e9…`) : les 28 sens ; les décisions historiques de 撮る (D1201, et D1200 à D1203 sous 取る) et de かかる (D1342 à D1345) ; le contexte intégral des huit indices « suffix… » ;
- **la sortie de l'aide de lecture** `sortie-aide-lecture-G6-T07.txt` (`9153f5db…`) ;
- **la grille** `grille-relecture-G6-T07.md` (`2641c6a2…`), qui reste intacte. La grille complétée est un fichier distinct (`examen/grille-G6-T07-examinee.md`).

**Emplacement des pièces** (adaptation d'inscription) : les chemins relatifs de ce rapport (`dossier-G6-T07.md`, `complement-G6-T07.md`, `grille-relecture-G6-T07.md`, `sortie-aide-lecture-G6-T07.txt`, `examen/…`, `arbitrage/…`) partent de `a2-05-travail/volet3-cadrage/G6/tranches/G6-T07/` ; l'aide de lecture `aide-lecture-tranche.mjs` est dans `a2-05-travail/volet3-cadrage/G6/tranches/`. La version arbitrée relue y est conservée : `arbitrage/rapport-G6-T07-arbitre.md`.

## 1. Méthode

La méthode est celle de G6-T01 à G6-T06, telle qu'elle a été arbitrée (`docs/rapports/etape2-A2-05-volet3-G6-T01.md` à `…-G6-T06.md`, §1), sans changement.

- **Lecture.** Pour chaque ENTRY, j'ai lu la fiche entière :
  - `word`, `word_furigana` et `reading` ;
  - les traductions (`meanings`) et la `nuance` ;
  - l'exemple japonais, son romaji et sa traduction.

  Je l'ai ensuite confrontée aux données publiées et aux décisions validées que citent le dossier et le complément. Les 24 identifiants sont contigus, sans fusion ni fiche absorbée.
- **Critères** (dossier de tranche, « Références normatives ») :
  - **T3** : une graphie publiée doit être documentée par la fiche de l'entrée, et la fiche ne doit documenter aucune graphie qui ne soit pas publiée. Règle du lot 20 : « une graphie s'ajoute si la fiche de l'entrée la documente (掛かる pour かかる, en bloc), non si une autre fiche la cite (いる pour 居る) » (D1342, D1308). Schéma A2-01 et invariant I5 ;
  - **T4**, pour les 13 ENTRY du groupe « nom » : `true` seulement si la fiche établit la formation Nする ; `false` veut dire « non établi » ;
  - **T6** : `suffix` reflète ce que la fiche dit du mot lui-même. Précédents : D0907 (半, `true`), D1356 (辺, `true`, « nom / suffixe »), D1026 (色, `false`, « utilisé en suffixe/composé ») ; G6-T01-Q1 (先生, ciblé) ; G6-T06 : « le suffixe de comptage 本 » dans la fiche de 鉛筆 qualifie un autre mot (conforme) ; G6-T06-Q1 (本, option (a), ciblé).
- **Ce qui n'est pas une graphie** (G6-T01 à G6-T06, §1) : un autre mot que la fiche cite pour l'opposer ou y renvoyer ; une forme fléchie ; un composant nommé ; un mot de l'exemple ; le champ `reading` seul, ou des furigana `<rt>` ; une lecture du kanji ; une forme qu'une autre fiche écrit. **Ce qui en est une** : une autre écriture du même mot, de même lecture, que la fiche présente comme telle (« s'écrit aussi », « issu du kanji », « souvent écrit en »), en kanji, en hiragana ou en katakana (D0397, D0733, D0754, D0764, D1294, D1342, G6-T03-Q1, G6-T05-Q1 et Q2).
- **Distinction demandée entre les graphies de l'ENTRY et celles d'autres mots.** Les fiches de la tranche citent de nombreux autres mots, dans la nuance ou l'exemple : 降りる, 出る, クルマ, 自動車, 跳ぶ (absent des fiches, mais objet de D0354), 取る, 映画, 文字, 漢字, ainsi que les compteurs 台, 枚, 部. Chacun est rattaché, au §2, à ce qu'il est : un autre mot, un compteur, un composant ou un mot de l'exemple. Aucun n'est une écriture du mot de la fiche.
- **T4 dans les exemples.** J'ai rattaché chaque suite en し / します / した des fiches à ce qu'elle régit. Le relevé par script (lecture seule, texte sans `<rt>`) ne trouve que des terminaisons de verbes fléchis (« 生まれました », « 買いました ») et un fragment de romaji : **aucune occurrence de する** dans les 24 fiches.
- **Indices et limite L4.**
  - Les indices de la grille G6 et de l'aide de lecture n'ont fait qu'orienter la lecture : aucun verdict n'en découle. Les huit indices « suffix… » ont été lus en contexte, à partir du complément, §3 (champ `nuance` entier).
  - **L4 (G6-T03-Q2, option (a))** : les graphies uniquement en kana peuvent échapper aux indices automatiques. J'ai donc relevé à la lecture, dans chaque fiche, toute forme en kana du mot, puis vérifié par script la présence de la lecture, en hiragana ou en katakana, dans le texte de la fiche sans balises `<rt>` (`word_furigana`, traductions, nuance, exemple japonais et français).
  - **Résultat** : **aucune** des 24 fiches n'écrit sa propre forme en kana hors `reading` et `<rt>`. Pour les trois mots en katakana : カメラ (かめら seulement en `reading`), ニュース (にゅーす seulement en `reading`), フィルム (ふぃるむ seulement en `reading`). Pour les deux mots en hiragana, かかる et かける, la recherche porte sur une forme en kanji ou en katakana : seule 掛かる est écrite (fiche de かかる).
  - **Relevé croisé, au-delà de L4** : j'ai aussi cherché la lecture de chaque ENTRY de la tranche dans les fiches des 23 autres. Une seule occurrence est significative : **クルマ**, lecture de 車 en katakana, écrite par la fiche de **自動車** (`n5_v_154`), et seulement par elle dans tout le corpus des sources. Les autres sont des inclusions de chaînes sans portée (クル dans クルマ ; かける dans 出かける ; カメラ dans l'exemple de フィルム). Voir `v_158` et §3.
- **Aucune connaissance externe.** Je n'ajoute aucune graphie, lecture, signification ni propriété.
- **Verdict global d'une ENTRY** : le plus défavorable de ses contrôles applicables.

## 2. Verdicts, ENTRY par ENTRY

Les citations sont celles des fiches sources figées, balises ruby retirées. Une seule ENTRY de la tranche publie une graphie (かかる : 掛かる) ; aucune ne porte `suru_compatible: true` ni `suffix: true`. Une seule décision validée de la tranche porte sur `writings` (D1342) ; aucune ne porte sur `suru_compatible` ni sur `suffix`.

### `v_149` 乗る (`n5_v_149`, lot 04) — **conforme**

- **T3 · conforme.** La fiche ne donne que 乗る ; 乗ります est une forme fléchie. **降りる** est un autre mot, cité comme opposé (« Son opposé exact est 降りる (oriru, descendre d'un véhicule) »). 明日, 朝, 新幹線 appartiennent à l'exemple.
- **T4 · sans objet** (groupe « u »).
- **T6 · conforme.** Aucune mention de suffixe.

### `v_150` 出かける (`n5_v_150`, lot 04) — **conforme**

- **T3 · conforme.** La fiche ne donne que 出かける ; 出かけます est une forme fléchie. **出る** est un autre mot (« Contrairement au verbe simple 出る (deru, sortir d'une pièce ou d'un lieu) »). 週末, 友達, 買い物 appartiennent à l'exemple. La fiche n'écrit aucune autre forme du mot.
- **T4 · sans objet** (groupe « ru »).
- **T6 · conforme.** Aucune mention de suffixe.

### `v_151` 地下鉄 (`n5_v_151`, lot 04) — **conforme** (mention « suffixe » examinée)

- **T3 · conforme.** La fiche ne donne que 地下鉄 ; 鉄 (tetsu), 下 (ka) et 地 (chi) sont nommés comme composants (« Son étymologie littérale »). 東京, 便利 appartiennent à l'exemple ; 台 est un compteur.
- **T4 · conforme.** `false`. « 東京 の 地下鉄 は とても 便利 です ». Aucune formation avec する.
- **T6 · conforme.** `suffix: false`. « on utilise **le suffixe de comptage 台 (dai)** pour dénombrer ses rames » : le suffixe nommé est 台, un autre mot. La fiche décrit 地下鉄 comme « Nom désignant le métro souterrain » et ne dit pas qu'il sert de suffixe. Même lecture que pour 鉛筆 (G6-T06).

### `v_152` 来る (`n5_v_152`, lot 04) — **conforme**

- **T3 · conforme.** La fiche ne donne que 来る ; 来ます est une forme fléchie. « il se lit 'ku' à la forme d'origine, 'ki' à la forme polie, et 'ko' à la forme négative » : ce sont des lectures du kanji selon la conjugaison, non des graphies. 明日, 私, 家, 友達 appartiennent à l'exemple.
- **T4 · sans objet** (groupe « irrégulier »).
- **T6 · conforme.** Aucune mention de suffixe.
- *Décision citée* : D0333 (`abandon`, traductions) ; hors T3, T4, T6.

### `v_153` 生まれる (`n5_v_153`, lot 19) — **conforme**

- **T3 · conforme.** La fiche ne donne que 生まれる ; 生まれました est une forme fléchie. わたし et 東京 appartiennent à l'exemple.
- **T4 · sans objet** (groupe « ru »).
- **T6 · conforme.** Aucune mention de suffixe.
- *Décision citée* : D1285 (type du sens) ; hors T3, T4, T6.

### `v_154` 自動車 (`n5_v_154`, lot 04) — **conforme**

- **T3 · conforme.** La fiche ne donne que 自動車. 自 (ji), 動 (dou) et 車 (sha) sont nommés comme composants. **クルマ** est un autre mot : « plus formel que **le mot en katakana クルマ (kuruma)** ». La fiche l'oppose à 自動車, lui donne une autre lecture (kuruma, contre じどうしゃ) et l'appelle « le mot » : ce n'est pas une écriture de 自動車. 父, 新しい, 買 appartiennent à l'exemple.
- **T4 · conforme.** `false`. « 父 は 新しい 自動車 を 買いました ». Aucune formation avec する.
- **T6 · conforme.** Aucune mention de suffixe.
- *Décisions citées* : D0326 (tags), D0327 (`abandon`) ; hors T3, T4, T6. La correction retenue V2-28 porte sur la nuance de cette ENTRY (« dans la conversation : クルマ », « graphie de la source, et non 車 ») ; elle n'est pas reprise ici (§5).

### `v_155` 自転車 (`n5_v_155`, lot 04) — **conforme**

- **T3 · conforme.** La fiche ne donne que 自転車 ; 自 (ji), 転 (ten) et 車 (sha) sont des composants. 毎日, 学校, 行 appartiennent à l'exemple.
- **T4 · conforme.** `false`. « 毎日 自転車 で 学校 へ 行きます ». Aucune formation avec する.
- **T6 · conforme.** Aucune mention de suffixe.
- *Décision citée* : D0328 (tags) ; hors T3, T4, T6.

### `v_156` 行く (`n5_v_156`, lot 04) — **conforme**

- **T3 · conforme.** La fiche ne donne que 行く ; 行きます est une forme fléchie ; に, へ, まで sont des particules. 来週, 京都 appartiennent à l'exemple.
- **T4 · sans objet** (groupe « u »).
- **T6 · conforme.** Aucune mention de suffixe.
- *Décision citée* : D0332 (`abandon`) ; hors T3, T4, T6.

### `v_157` 走る (`n5_v_157`, lot 04) — **conforme**

- **T3 · conforme.** La fiche ne donne que 走る ; 走ります est une forme fléchie, citée comme telle (« Sa forme polie est donc 走ります (hashirimasu) ») ; 五段 est un terme de grammaire. 朝, 公園 appartiennent à l'exemple.
- **T4 · sans objet** (groupe « u »).
- **T6 · conforme.** Aucune mention de suffixe.
- *Décisions citées* : D0343, D0344 (sens) ; hors T3, T4, T6.

### `v_158` 車 (`n5_v_158`, lot 04) — **conforme** (mention « suffixe » et クルマ examinées)

- **T3 · conforme.** Aucune graphie publiée. La fiche n'écrit le mot que 車 (`word`, exemple « 車 で 旅行 に 出かけます »). **自動車** est un autre mot (« à privilégier à l'oral face au terme plus formel 自動車 (jidōsha) »).
  - **La fiche de 車 n'écrit pas クルマ** ; elle ne donne la lecture qu'en `reading` (くるま) et dans le `<rt>`. La forme en katakana クルマ n'apparaît, dans tout le corpus des sources, que dans la fiche de **自動車** (`n5_v_154`), relevé croisé du §1.
  - **Règle appliquée** : une graphie s'ajoute « si la fiche de l'entrée la documente […], non si une autre fiche la cite (いる pour 居る) ». **D1308** (validée, 居る) : « elle n'est citée que par la fiche de 要る […] ce qui ne suffit pas à créer une graphie sur une autre ENTRY ». Le cas est le même : クルマ est citée par la fiche de 自動車, non par celle de 車. Aucune graphie n'est à publier sur `v_158`, et G6 n'en crée pas.
  - 旅行, 出かけます appartiennent à l'exemple ; 台 est un compteur.
- **T4 · conforme.** `false`. « 車 で 旅行 に 出かけます ». Aucune formation avec する.
- **T6 · conforme.** `suffix: false`. « on utilise obligatoirement **le suffixe de comptage 台 (dai)** pour la dénombrer » : le suffixe nommé est 台, non 車.
- *Décisions citées* : D0324 (tags), D0325 (`abandon` : « roue », sens étymologique du kanji, non repris) ; hors T3, T4, T6.

### `v_159` 電車 (`n5_v_159`, lot 04) — **conforme** (mention « suffixe » examinée)

- **T3 · conforme.** La fiche ne donne que 電車 ; 車 (sha) et 電 (den) sont nommés comme composants (« Son étymologie littérale »). 会社, 行 appartiennent à l'exemple ; まいにち y est un autre mot.
- **T4 · conforme.** `false`. « まいにち 電車 で 会社 へ 行きます ». Aucune formation avec する.
- **T6 · conforme.** `suffix: false`. « on utilise **le suffixe de comptage 台 (dai)** pour dénombrer ses rames » : 台, un autre mot.
- *Décision citée* : D0321 (`abandon`) ; hors T3, T4, T6.

### `v_160` 飛ぶ (`n5_v_160`, lot 04) — **conforme** (D0353 et D0354 respectées)

- **T3 · conforme.** Aucune graphie publiée. La fiche n'écrit le mot que 飛ぶ (`word` ; exemple « 飛んで います », forme fléchie). 空, 鳥 appartiennent à l'exemple.
  - **La fiche n'écrit pas 跳ぶ.** Elle donne « Sauter », « Bondir » en traductions secondaires et « ou de sauter/bondir » en nuance. **D0354** (validée, `senses`, `correction`) a écarté cet emploi : « Confusion de la source : « sauter, bondir » est le sens de 跳ぶ, même lecture (とぶ) mais autre graphie et autre sens. Ce n'est pas un sens de 飛ぶ ; non repris ici. » D0353 (validée) : « Un seul sens pour 飛ぶ : voler dans les airs. »
  - L'emploi écarté porte sur les sens, non sur les graphies : 跳ぶ, qui n'est écrit nulle part dans la fiche, n'est pas une graphie de 飛ぶ, et G6 ne rouvre pas D0354.
- **T4 · sans objet** (groupe « u »).
- **T6 · conforme.** Aucune mention de suffixe.

### `v_161` 飛行機 (`n5_v_161`, lot 04) — **conforme** (mention « suffixe » examinée)

- **T3 · conforme.** La fiche ne donne que 飛行機 ; 機 (ki), 行 (kō) et 飛 (hi) sont des composants. フランス, 行 appartiennent à l'exemple ; らいしゅう y est un autre mot.
- **T4 · conforme.** `false`. « 飛行機 で フランス へ 行きます ». Aucune formation avec する.
- **T6 · conforme.** `suffix: false`. « on utilise **le suffixe de comptage 台 (dai)** pour le dénombrer » : 台, un autre mot.
- *Décisions citées* : D0329 (tags), D0330 (`abandon`) ; hors T3, T4, T6.

### `v_162` 駅 (`n5_v_162`, lot 04) — **conforme**

- **T3 · conforme.** La fiche ne donne que 駅. « Le kanji actuel 駅 (eki) est une simplification de sa forme ancienne qui comprenait la clé du cheval » : la fiche **évoque** une forme ancienne **sans l'écrire**. Aucune graphie n'est documentée ; en déduire une demanderait une connaissance externe. 毎朝, 自転車 appartiennent à l'exemple.
- **T4 · conforme.** `false`. « 自転車 で 駅 まで 行きます ». Aucune formation avec する.
- **T6 · conforme.** Aucune mention de suffixe.

### `v_163` かかる (`n5_v_163`, lot 20) — **conforme** (D1342 respectée)

- **T3 · conforme.** Graphie publiée : **掛かる** (`writings`, furigana `<ruby>掛かる<rt>かかる</rt></ruby>`).
  - **Ce que dit la fiche** : « S'écrit le plus souvent directement en hiragana au niveau N5 **bien qu'il soit issu du kanji 掛かる (kakaru)** ». L'exemple l'emploie : « うち から 会社 まで 1時間 **掛かります** ». La graphie est donc documentée par la fiche de l'entrée : c'est le cas même que la règle du lot 20 donne en exemple (« 掛かる pour かかる »).
  - **D1342** (validée, `writings`) : « 掛かる devient une autre graphie de l'ENTRY (arbitrage du périmètre du lot 20) : la fiche la documente (« bien qu'il soit issu du kanji 掛かる ») et l'emploie dans son exemple. […] La forme usuelle reste かかる, celle de la source, que la fiche dit la plus courante. » Les données publiées y sont conformes (`word` かかる, `writings` 掛かる). D1342 est respectée et n'est pas rouverte.
  - La fiche ne documente aucune autre forme (ni katakana, ni autre kanji). 会社, 時間 appartiennent à l'exemple ; うち y est un autre mot.
- **T4 · sans objet** (groupe « u »).
- **T6 · conforme.** Aucune mention de suffixe.
- *Décisions citées* : D1343 (un seul sens), D1344 (`categorie-nulle`), D1345 (`abandon`) ; hors T3, T4, T6. Aucune décision d'une autre entrée ne cite かかる (complément, §2.2).
- *Hors périmètre* : la segmentation des furigana (en bloc, reprise de la nuance de la fiche) relève de T1, T2 et A8 ; D1342 l'a décidée. Non examinée ici.

### `v_164` かける (`n5_v_164`, lot 08) — **conforme** (trois sens lus)

- **T3 · conforme.** Aucune graphie publiée.
  - **Ce que dit la fiche** : « S'écrit **majoritairement en hiragana** à ce niveau ». La phrase laisse entendre qu'une autre écriture existe, mais la fiche **n'en écrit aucune** : ni kanji, ni katakana, dans la nuance, les traductions ou l'exemple (« 母 に 電話 を かけます »). Aucune graphie n'est documentée ; en écrire une demanderait une connaissance externe.
  - **D0520** (validée, `senses`) : « Aucune graphie en kanji : la source dit qu'il s'écrit en hiragana à ce niveau. » Respectée, non rouverte.
  - **Différence avec かかる** : la fiche de かかる nomme et emploie 掛かる ; celle de かける n'écrit aucune forme. C'est ce qui sépare les deux verdicts, non la ressemblance des phrases.
  - **Les trois sens** (D0520 : passer un appel, mettre des lunettes, accrocher) sont lus dans la fiche (traductions « Téléphoner », « Passer un appel », « Mettre (des lunettes) », « Accrocher » ; nuance « l'installation de lunettes sur le visage ») : aucun ne porte d'écriture propre. 母, 電話 appartiennent à l'exemple.
- **T4 · sans objet** (groupe « ru »).
- **T6 · conforme.** Aucune mention de suffixe.
- *Décision citée* : D0521 (`categorie-nulle`, sens 3) ; hors T3, T4, T6.

### `v_165` カメラ (`n5_v_165`, lot 08) — **conforme** (L4 et mention « suffixe » examinées)

- **T3 · conforme.** La fiche ne donne que カメラ : « Emprunt à l'anglais 'camera' écrit en katakana ». かめら n'apparaît qu'en `reading` ; aucune autre écriture. 旅行, 新しい, 写真, 撮ります appartiennent à l'exemple.
- **T4 · conforme.** `false`. « 新しい カメラ で 写真 を 撮ります ». Aucune formation avec する.
- **T6 · conforme.** `suffix: false`. « on utilise obligatoirement **le suffixe de comptage 台 (dai)** pour le dénombrer » : 台, un autre mot.

### `v_166` ニュース (`n5_v_166`, lot 08) — **conforme** (L4 examinée)

- **T3 · conforme.** La fiche ne donne que ニュース : « Mot en katakana issu de l'anglais 'news' ». にゅーす n'apparaît qu'en `reading`. 毎朝, テレビ, 見 appartiennent à l'exemple.
- **T4 · conforme.** `false`. « テレビ で ニュース を 見ます ». Aucune formation avec する.
- **T6 · conforme.** Aucune mention de suffixe.
- *Décision citée* : D0529 (`abandon`) ; hors T3, T4, T6.

### `v_167` フィルム (`n5_v_167`, lot 08) — **conforme** (L4 examinée)

- **T3 · conforme.** La fiche ne donne que フィルム : « Emprunt à l'anglais 'film' écrit en katakana ». ふぃるむ n'apparaît qu'en `reading`. **映画** est un autre mot (« Pour désigner l'œuvre cinématographique […] on utilise presque toujours le mot 映画 (eiga) »). カメラ et 入れます appartiennent à l'exemple.
- **T4 · conforme.** `false`. « カメラ に フィルム を 入れます ». Aucune formation avec する.
- **T6 · conforme.** Aucune mention de suffixe.
- *Décision citée* : D0539 (`abandon` : « Film » renvoyé à 映画) ; hors T3, T4, T6.

### `v_168` 写真 (`n5_v_168`, lot 08) — **conforme** (mention « suffixe » examinée)

- **T3 · conforme.** La fiche ne donne que 写真 ; 写 (sha) et 真 (shin) sont des composants. 撮った, 友達, 見せます appartiennent à l'exemple ; 枚 est un compteur.
- **T4 · conforme.** `false`. « 撮った 写真 を 友達 に 見せます ». Aucune formation avec する ; 撮る est un autre verbe.
- **T6 · conforme.** `suffix: false`. « on utilise obligatoirement **le suffixe de comptage 枚 (mai)** pour dénombrer des tirages papier » : 枚, un autre mot.
- *Décision citée* : D0538 (`abandon`) ; hors T3, T4, T6.

### `v_169` 呼ぶ (`n5_v_169`, lot 08) — **conforme** (deux sens lus)

- **T3 · conforme.** La fiche ne donne que 呼ぶ ; 呼びます est une forme fléchie. 部屋, 中, 友達 appartiennent à l'exemple.
  - **Les deux sens** (D0513 : appeler, faire venir ou inviter ; nommer) sont lus dans la fiche (« appeler quelqu'un à voix haute, de l'inviter (à un événement, chez soi) ou de le nommer ») : aucun ne porte d'écriture propre.
- **T4 · sans objet** (groupe « u »).
- **T6 · conforme.** Aucune mention de suffixe.
- *Décisions citées* : D0513 (sens), D0514 (`abandon`) ; hors T3, T4, T6.

### `v_170` 字 (`n5_v_170`, lot 06) — **conforme** (deux sens lus ; mention « suffixe » examinée)

- **T3 · conforme.** La fiche ne donne que 字. **文字** (moji) et **漢字** sont d'autres mots : le premier nommé comme compteur, le second dans l'exemple (« この 漢字 は 字 が 大きくて 読みやすい です »). 大きくて, 読みやすい appartiennent à l'exemple.
  - **Les deux sens** (D0442 : caractère ; écriture d'une personne) sont lus dans la fiche (« un caractère écrit, une lettre de l'alphabet ou un kanji » ; « le style d'écriture ou la calligraphie d'une personne ») : aucun ne porte d'écriture propre.
- **T4 · conforme.** `false`. « 字 が 大きくて ». Aucune formation avec する.
- **T6 · conforme.** `suffix: false`. « on utilise **le suffixe de comptage 文字 (moji)** ou le compteur général pour les dénombrer » : le suffixe nommé est **文字**, un autre mot, que la fiche lit moji ; il contient 字 comme composant, mais la fiche ne dit pas que 字 lui-même sert de suffixe. La lecture est celle du compteur 本 dans la fiche de 鉛筆 (G6-T06) : le suffixe qualifié n'est pas le mot de la fiche.
- *Hors périmètre* : la correction retenue V2-91 porte sur la nuance du sens 2 (§5).

### `v_171` 撮る (`n5_v_171`, lot 08) — **conforme** (D1201 examinée, sous 取る)

- **T3 · conforme.** Aucune graphie publiée. La fiche n'écrit le mot que 撮る (`word` ; exemple « 撮ります »).
  - **取る** est un autre mot, de même lecture, cité pour l'opposer : « Bien qu'il se prononce exactement comme 取る (toru, prendre/attraper), l'usage de ce kanji spécifique 撮 (satsu) permet de cibler uniquement le domaine de la photographie ». 撮 (satsu) est une lecture du kanji, non une graphie.
  - **D1201** (validée, `abandon`, portée par 取る `n5_v_541`, lot 18) : « la fiche attribue à 取る l'emploi « prendre une photo (shashin o toru) », qui est celui de 撮る, de même lecture. 撮る (n5_v_171) est validée au lot 08 avec ce sens, et sa nuance renvoie déjà à 取る. » La décision porte sur les sens de 取る, non sur les graphies de 撮る ; elle est cohérente avec la fiche de 撮る et avec ses données publiées (sens unique « Prendre (une photo) » ; nuance « Prendre, attraper se dit 取る (même lecture) »). Elle n'est pas rouverte.
  - Aucune décision de journal à l'entrée de 撮る ; décision de lot validée (lot 08), sans journal (complément, §2.1). 公園, 花, 写真 appartiennent à l'exemple.
- **T4 · sans objet** (groupe « u »).
- **T6 · conforme.** Aucune mention de suffixe.

### `v_172` 新聞 (`n5_v_172`, lot 08) — **conforme** (mention « suffixe » examinée)

- **T3 · conforme.** La fiche ne donne que 新聞 ; 聞 (bun) et 新 (shin) sont des composants (« Son étymologie se décompose »). 朝, ごはん, 食べながら, 読 appartiennent à l'exemple ; 部 et 枚 sont des compteurs.
- **T4 · conforme.** `false`. « 新聞 を 読みます ». Aucune formation avec する.
- **T6 · conforme.** `suffix: false`. « on utilise **le suffixe de comptage 部 (bu)** pour les exemplaires ou 枚 (mai) pour les feuilles » : 部 et 枚, d'autres mots.
- *Décision citée* : D0527 (`abandon`) ; hors T3, T4, T6.

## 3. Points d'attention, arbitrés

**Arbitré le 2026-11-28 : les 24 verdicts conformes sont confirmés, avec 0 écart et 0 question d'arbitrage ; aucune nouvelle correction.** Aucune question n'avait été posée à l'examen, et l'arbitrage n'en ajoute aucune. Les verdicts de かかる, 撮る, 飛ぶ, かける, 呼ぶ, 字 et des huit mentions de suffixes sont confirmés : « Je confirme également les verdicts concernant かかる, 撮る, 飛ぶ, かける, 呼ぶ, 字 et les huit mentions de suffixes. » Le cas de 車 et クルマ est confirmé séparément, ci-dessous. Les justifications de l'examen sont conservées sans changement (§2).

**Points d'attention** :
- **かかる (`v_163`)** : 掛かる est documentée par la fiche de l'entrée (« issu du kanji 掛かる » ; exemple « 掛かります ») ; D1342 respectée, non rouverte. **Conforme.**
- **撮る (`v_171`)** : D1201, portée par 取る, écarte de 取る l'emploi photographique, qui est celui de 撮る. La décision est cohérente avec la fiche et les données de 撮る ; 取る est un autre mot, non une graphie. **Conforme**, sans réouverture.
- **飛ぶ (`v_160`)** : l'emploi « sauter, bondir » est écarté par D0354 au titre des sens ; 跳ぶ n'est pas écrit dans la fiche et n'est pas une graphie de 飛ぶ. **Conforme**, sans réouverture.
- **かける, 呼ぶ, 字** : leurs trois, deux et deux sens ont été lus dans la fiche entière ; aucun ne porte une écriture propre. かける : « majoritairement en hiragana », sans autre forme écrite (D0520). **Conformes.**
- **Les huit mentions « suffix… »** (地下鉄, 車, 電車, 飛行機, カメラ, 写真, 字, 新聞) : toutes de la forme « le suffixe de comptage X », où X est un autre mot (台 cinq fois, 枚, 部 et 枚, 文字). Aucune ne dit que le mot de la fiche sert de suffixe. **Conformes**, comme 鉛筆 (G6-T06). Le cas de 本 (G6-T06-Q1), où la fiche disait du mot lui-même qu'il « sert de suffixe », ne se présente pas ici.
- **車 et クルマ** (relevé croisé, au-delà de L4) : la fiche de 車 n'écrit pas クルマ ; seule celle de 自動車 le fait. D1308 (居る / いる) règle exactement ce cas : une autre fiche ne crée pas de graphie. **Conforme**, sans question. Ce point est signalé parce que la correction retenue V2-28 qualifie クルマ de « graphie de la source » dans la nuance de 自動車 ; cette expression désigne la manière dont la fiche de 自動車 écrit le mot qu'elle cite, et ne fonde pas de graphie sur `v_158` (§5).
  - **Confirmé par l'arbitrage** : « Pour `v_158` 車, je confirme `writings: []` : クルマ est cité dans la fiche de 自動車, mais pas dans celle de 車. La règle validée du lot 20 et D1308 s'appliquent. V2-28 ne crée pas de graphie sur 車. »
  - **Portée** : l'arbitrage applique à `v_158` la règle validée du lot 20 et D1308, telles qu'elles sont ; il ne crée aucune règle nouvelle. Le relevé croisé du §1 reste un moyen de lecture, non un critère : une forme écrite par une autre fiche sera examinée, dans les tranches suivantes, sur la fiche de l'entrée et ses propres décisions.
- **駅** : la « forme ancienne » est évoquée, non écrite. **Conforme.**
- **カメラ, ニュース, フィルム** : aucune écriture en kana autre que `reading` (relevé à la lecture et par script). **Conformes.**

**Question** : **aucune**, ni posée à l'examen ni ajoutée par l'arbitrage ; **aucune question n'est à trancher lors de l'inscription.** Chaque point d'attention est tranché par la fiche de l'entrée et par une décision validée (D0354, D0520, D1201, D1308, D1342) ou un précédent arbitré (鉛筆, G6-T06). À l'examen, 車 et クルマ avait été signalé comme le seul candidat possible à un arbitrage, sans recommandation ; l'arbitrage confirme `writings: []` sur `v_158` par la règle du lot 20 et D1308 : la réserve est close.

**Vérification de non-doublon** (contrôle d'examen, §6, en lecture seule) : les corrections retenues portant sur des ENTRY de la tranche sont V2-1 (`v_157`), V2-2 (`v_159`), V2-25 (`v_152`), V2-28 (`v_154`), V2-91 (`v_170_s2`), V2-98 à V2-100 (`v_164_s1` à `s3`), V2-103 (`v_169_s2`), toutes sur `nuance`, et V1-9 (`v_152_s1`), V1-10 (`v_156_s1`), sur `linguistic_functions.grammatical`. Aucune ne porte sur `writings`, `suru_compatible` ou `suffix`.

**Essai à blanc du validateur** : non fait. Aucune correction n'est proposée.

**Consignation** (non écrite dans les fichiers de pilotage) :
- **G6-T07** : 24 conformes, 0 écart, **aucune nouvelle correction** ;
- **G6 cumulé proposé** : **168 fiches examinées sur 684, dont 165 conformes et 3 écarts** (144 + 24 ; 141 + 24 ; 3 + 0) ;
- **corrections retenues** : **207 dans 180 ENTRY, aucune appliquée**, inchangées (`calculerEtat`, contrôle d'arbitrage, §6) ;
- **aucune question à trancher lors de l'inscription** ; aucun identifiant V1, V2 ou V3 n'est attribué ni réservé ; aucune décision de journal n'est créée.

La proposition de mise à jour des décomptes, non appliquée, est dans `arbitrage/proposition-decomptes-G6-T07.md`.

## 4. Limites et constats de méthode

- **L1 · Indices de grille** (G6-T01, M1, M2) : ils comparent le texte balisé et ne lisent que la fiche de l'entrée. Dans cette tranche, ils relèvent des kanji d'exemples et de composants, et, pour かかる, la graphie 掛かる dans la nuance.
- **L2 · Motif « Nする fléchi »** : aucun indice ; aucune occurrence de する dans les 24 fiches (§1).
- **L3 · Champs lus par l'aide** : `word`, `word_furigana`, traductions, `nuance` et exemple ; non `reading`. Les chaînes « écrit » de `v_165` (« écrit en katakana ») et `v_170` (« un caractère écrit ») sont des faux positifs. Les huit chaînes « suffix… » ont été lues en contexte (§2 et §3).
- **L4 · Indices limités aux kanji** (G6-T03-Q2, option (a)) : **les graphies uniquement en kana peuvent échapper aux indices automatiques ; la lecture intégrale de chaque fiche reste obligatoire.** L'aide est restée inchangée (`ea04bd6e…`). Le relevé par script confirme qu'aucune fiche de la tranche n'écrit sa propre forme en kana hors `reading` et `<rt>`. **Constat nouveau, au-delà de L4** : une graphie en kana d'une ENTRY peut se trouver dans la fiche d'une **autre** ENTRY (クルマ, fiche de 自動車), où ni la grille ni l'aide ne la rattachent au mot qu'elle écrit. J'ai ajouté pour cette tranche un relevé croisé, par script, en lecture seule (§1). Il ne change aucun verdict, la règle du lot 20 excluant ce cas, mais il peut servir aux tranches suivantes. Aucune modification de l'aide n'est proposée ici.
- **M1 · Portée.** Ces verdicts portent sur T3, T4 et T6 seuls. Ne sont pas réexaminés : les catégories, types, sens, nuances et tags (volet 1) ; les lectures et furigana (T1 et T2) ; les kanji (G5) ; `counter`.
- **M2 · Autres mots cités par les fiches**, lus comme tels, non comme des graphies : 降りる (`v_149`) ; 出る (`v_150`) ; クルマ (`v_154`) ; 自動車 (`v_158`) ; 跳ぶ, absent de la fiche mais objet de D0354 (`v_160`) ; 映画 (`v_167`) ; 文字, 漢字 (`v_170`) ; 取る (`v_171`) ; les compteurs 台 (`v_151`, `v_158`, `v_159`, `v_161`, `v_165`), 枚 (`v_168`, `v_172`), 部 (`v_172`), 文字 (`v_170`).
- **M3 · Défauts de texte des fiches sources**, signalés sans correction (sources figées intactes ; aucun n'est une graphie ni une donnée publiée) :
  - `n5_v_158` : romaji de l'exemple « watatachi » pour わたしたち ;
  - `n5_v_163` : romaji de l'exemple « maden » pour まで ;
  - `n5_v_169` : espace manquante après « nommer. » (« de le nommer.Son utilisation ») ;
  - `n5_v_170` : point manquant après « un kanji » (« ou un kanji Il qualifie ») ;
  - `n5_v_157` : « verbe 五段 (godan) irrégulier », alors que le groupe publié est « u » ; formulation de la source, hors T3, T4, T6.

## 5. Observations hors périmètre, sans verdict

- **Corrections déjà retenues sur des ENTRY de la tranche, non appliquées** (parmi les 207) : nuances V2-1 (`v_157`), V2-2 (`v_159`), V2-25 (`v_152`), V2-28 (`v_154`), V2-91 (`v_170_s2`), V2-98 à V2-100 (`v_164`), V2-103 (`v_169_s2`) ; fonctions V1-9 (`v_152_s1`) et V1-10 (`v_156_s1`). G6 ne les reprend pas, et aucune constatation nouvelle n'en naît.
- **V2-28 (`v_154`)** : sa formule « graphie de la source, et non 車 » concerne la manière d'écrire, dans la nuance de 自動車, le mot cité par la fiche. Elle ne crée ni ne demande de graphie sur `v_158` 車 (§3).
- **D0354 (`v_160`)** : la décision nomme 跳ぶ, que la fiche n'écrit pas. Le constat est factuel ; il relève des sens (volet 1), non de T3. La décision est validée et n'est pas rouverte.
- **`counter`** : `null` sur les 24 ENTRY ; hors de G6.
- **Mentions Git périmées** depuis le push de `45f130a` : signalées à la préparation (`ETAT-ACTUEL.md`, l. 101–102 et 1405 ; `ROADMAP.md`, l. 693–694 ; bilan §8.138). Elles n'étaient pas modifiées lors de la préparation de cette version ; l'inscription actualise le paragraphe Git d'`ETAT-ACTUEL.md` et de `ROADMAP.md` (bilan du volet 2, §8.139). La ligne datée du 2026-11-27 consacrée à G6-T06 et le §8.138 ne sont pas réécrits.

## 6. Contrôles et aide de lecture (lecture seule)

- **Aide de lecture** : `aide-lecture-tranche.mjs`, sortie `sortie-aide-lecture-G6-T07.txt` (`9153f5db…`), produite et relue à la préparation, reprise telle quelle.
- **Contrôle d'arbitrage** : `arbitrage/controle-arbitrage-G6-T07.mjs`, sortie `arbitrage/sortie-controle-arbitrage-G6-T07.txt`. Dérivé de `controle-arbitrage-G6-T06.mjs`, il vérifie, en lecture seule :
  - les pièces de préparation et d'examen, complément et aide de lecture compris, inchangées (empreintes) ;
  - la grille arbitrée contre la grille examinée : les 24 lignes identiques octet pour octet ;
  - les statuts, les décomptes 24 / 0 / 0 et les 13 T4 applicables ;
  - le rapport arbitré : 24 sections, mêmes ENTRY, ordre et statuts ; §1, §2 (les 24 sections), §4 et §5 identiques à la proposition ; points d'attention de la proposition conservés au §3 ; arbitrage, confirmations, portée sans règle nouvelle et consignation présents ; aucune question, aucun identifiant ;
  - `v_158` publiée inchangée (`writings: []`), D1308 et D1342 validées et non rouvertes, le journal à 1 613 décisions toutes validées ;
  - le non-doublon ; `calculerEtat` à 207 et 180, et le cumul 168 / 165 / 3 ;
  - les zones suivies et l'index.
- **Contrôle d'examen** (inchangé depuis la relecture) : `examen/controle-examen-G6-T07.mjs`, sortie `examen/sortie-controle-examen-G6-T07.txt`. Dérivé de `controle-examen-G6-T06.mjs` : en sont adaptés les noms, les empreintes (avec celles du complément), les décomptes (13 T4 applicables ; 24 conformes, 0 écart, 0 à arbitrer) et l'absence de question ; les vérifications factuelles des points d'attention de G6-T06 sont remplacées par celles de G6-T07. Diff joint.
- **Ce qu'il vérifie** :
  - que les pièces relues de la préparation sont inchangées (empreintes) ;
  - que la grille examinée a les mêmes 24 ENTRY, dans le même ordre, que la grille de préparation ;
  - que chaque ligne porte un statut admis, que T4 est « sans objet » exactement hors « nom », et que le statut global est le plus défavorable ;
  - les décomptes : 13 T4 applicables ; 24 conformes, 0 écart, 0 à arbitrer ;
  - que le rapport a une section par ENTRY, avec le même statut global, et ne pose aucune question G6-T07-Qn ;
  - les citations et décisions des points d'attention : nuance et exemple de `n5_v_163` (掛かる) et D1342 ; D0520 et la fiche de かける (aucun kanji) ; D1201 (portée par `n5_v_541`) et la nuance de `n5_v_171` (取る) ; D0353, D0354 et l'absence de 跳ぶ dans la fiche de 飛ぶ ; D0513 et D0442 ; D1308 ; クルマ dans la fiche de 自動車 et dans aucune autre source, absente de celle de 車 ; « forme ancienne » de 駅 sans autre kanji de la forme ; les huit nuances « le suffixe de comptage X », X autre mot ; l'absence de する ; l'absence de forme en kana hors `reading` et `<rt>` pour les 24 fiches ; les valeurs publiées de T3, T4 et T6 pour les 24 ; la non-duplication avec la liste des corrections retenues ;
  - qu'aucune zone protégée n'est modifiée.

## 7. Ce qui n'est pas fait

- Aucune modification de `data/`, des lots, du journal, des sources, des références normatives, des outils ni des tests.
- Aucune décision de journal. Aucune correction n'est proposée ni retenue ; aucun identifiant n'est attribué ni réservé.
- La version arbitrée est un jeu de copies distinct (`G6-T07/arbitrage/`) ; les pièces de préparation et d'examen restent inchangées.
- Aucune inscription lors de la préparation de cette version ; l'inscription est faite ensuite par la consignation de G6-T07 (bilan du volet 2, §8.139), qui actualise aussi l'avancement de G6 et la phrase Git d'`ETAT-ACTUEL.md` et de `ROADMAP.md`. Le relais n'est pas modifié. Le rapport G6 final n'est pas écrit.
- G6-T08 à G6-T29, G4, G7 et les autres contrôles ne sont pas commencés.
- Rien n'était indexé, committé ni poussé lors de la préparation de cette version.
