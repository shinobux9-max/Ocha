# Étape 2 · A2-05 · Volet 3 · G6 — tranche G6-T06 : examen linguistique (T3, T4, T6), arbitré

**Date** : examen et arbitrage le 2026-11-21.

**Statut** : **arbitré, inscrit par la consignation de G6-T06** (bilan du volet 2, §8.138) ; rapport de tranche de G6, à reprendre dans le rapport G6 final (G6-Q5). 24 fiches examinées sur 24. Résultat arbitré : **24 fiches examinées, 24 conformes, 0 écart, aucune nouvelle correction**.
- **G6-T06-Q1 est tranchée par l'option (a)** : `v_134` 本 est conforme, `suffix: false` maintenu, aucune correction (§3). La décision est ciblée sur 本 et ne crée aucune règle générale sur les compteurs.
- **Les 23 autres verdicts conformes sont confirmés.**
- **Rien n'est modifié** : aucune correction n'est retenue ni appliquée, aucun identifiant n'est attribué ; aucune donnée, aucune décision ni aucune norme.

**Autorisations exécutées** :
- examen : « J'autorise explicitement l'examen linguistique de G6-T06 uniquement, sur ces 24 ENTRY. » ;
- version arbitrée : « J'autorise uniquement la préparation documentaire de la version arbitrée de G6-T06, sans inscription. »

**Arbitrage reçu** (relayé par l'utilisateur, après la relecture favorable de ChatGPT) :
- « J'accepte la relecture favorable de ChatGPT concernant l'examen linguistique G6-T06. » ;
- « G6-T06-Q1 — v_134 本 : option (a) retenue. » ; « Je confirme le verdict « conforme », avec `suffix: false` maintenu et aucune correction. » ;
- « Motivation : D0448 a exclu de l'ENTRY « livre » l'emploi de 本 comme compteur, et D0500 distingue le statut de compteur de la propriété `suffix`. Activer `suffix: true` réintroduirait indirectement cet emploi exclu. » ;
- « Cette décision est ciblée sur 本 et ne crée aucune règle générale sur les compteurs. » ;
- « Je confirme les 23 autres verdicts conformes. »

**Non autorisés lors de la préparation de cette version** (l'inscription documentaire a été faite ensuite, sur autorisation distincte, par la consignation de G6-T06) :
- l'inscription documentaire ;
- toute nouvelle décision dans le journal ;
- la modification des données lexicales ;
- `git add`, le commit et le push ;
- G6-T07, G4 et les autres contrôles du volet 3.

**Référence** :
- `HEAD`, `origin/ocha-v2` et le distant sont à `911b1ca`.
- `data/`, `tools/`, `reconstruction/`, `tests/` et `docs/` sont sans modification locale (contrôle d'examen, §6).
- Les 207 corrections retenues dans 180 ENTRY ne sont pas appliquées, et l'étape 2 reste ouverte.

**Pièces examinées**, inchangées depuis la préparation relue et acceptée (empreintes vérifiées, §6) :
- **le dossier** `dossier-G6-T06.md` (`93af8c21…`) : les 24 fiches sources figées intégrales, les données publiées, les 33 décisions validées citées et les lignes de grille. Aucune fiche absorbée ;
- **la sortie de l'aide de lecture** `sortie-aide-lecture-G6-T06.txt` (`ea3b3cc5…`) ;
- **la grille** `grille-relecture-G6-T06.md` (`8a93cb87…`), qui reste intacte. La grille complétée est un fichier distinct (`examen/grille-G6-T06-examinee.md`).

**Emplacement des pièces** (adaptation d'inscription) : les chemins relatifs de ce rapport (`dossier-G6-T06.md`, `grille-relecture-G6-T06.md`, `sortie-aide-lecture-G6-T06.txt`, `examen/…`, `arbitrage/…`) partent de `a2-05-travail/volet3-cadrage/G6/tranches/G6-T06/` ; l'aide de lecture `aide-lecture-tranche.mjs` est dans `a2-05-travail/volet3-cadrage/G6/tranches/`. La version arbitrée relue y est conservée : `arbitrage/rapport-G6-T06-arbitre.md`.

## 1. Méthode

La méthode est celle de G6-T01 à G6-T05, telle qu'elle a été arbitrée (`docs/rapports/etape2-A2-05-volet3-G6-T01.md` à `…-G6-T05.md`, §1), sans changement.

- **Lecture.** Pour chaque ENTRY, j'ai lu la fiche entière :
  - `word`, `word_furigana` et `reading` ;
  - les traductions (`meanings`) et la `nuance` ;
  - l'exemple japonais, son romaji et sa traduction.

  Je l'ai ensuite confrontée aux données publiées et aux décisions validées que cite le dossier. Les 24 identifiants sont contigus, sans fusion ni fiche absorbée.
- **Critères** (dossier de tranche, « Références normatives ») :
  - **T3** : une graphie publiée doit être documentée par la fiche de l'entrée, et la fiche ne doit documenter aucune graphie qui ne soit pas publiée. Règle du lot 20 : « une graphie s'ajoute si la fiche de l'entrée la documente […], non si une autre fiche la cite » (D1342, D1308). Schéma A2-01 et invariant I5 ;
  - **T4**, pour les 18 ENTRY du groupe « nom » : `true` seulement si la fiche établit la formation Nする ; `false` veut dire « non établi » ;
  - **T6** : `suffix` reflète ce que la fiche dit du mot lui-même. Précédents : D0907 (半, `true`, « Nom suffixe ou nominal »), D1356 (辺, `true`, « nom / suffixe »), D1026 (色, `false`, « utilisé en suffixe/composé ») ; arbitrage ciblé G6-T01-Q1 (先生, `false`, « ne constitue pas une nouvelle règle générale ») ; application de D1026 à 肉 (G6-T05, sans règle générale).
- **Ce qui n'est pas une graphie** (G6-T01 à G6-T05, §1) : un autre mot que la fiche cite pour l'opposer ou y renvoyer ; une forme fléchie ; un composant nommé ; un mot de l'exemple ; le champ `reading` seul, ou des furigana `<rt>` ; une forme qu'une autre fiche écrit. **Ce qui en est une** : une autre écriture du même mot, de même lecture, que la fiche présente comme telle (« s'écrit aussi », « souvent écrit en »), en kanji, en hiragana ou en katakana (D0397, D0733, D0754, D0764, D1294, G6-T03-Q1, G6-T05-Q1 et Q2).
- **T4 dans les exemples.** J'ai rattaché chaque suite en し / します des fiches à ce qu'elle régit. Le relevé par script (lecture seule, texte sans `<rt>`) ne trouve qu'une occurrence, « 仕事 を します » (`n5_v_141`), examinée au §2.
- **Indices et limite L4.**
  - Les indices de la grille G6 et de l'aide de lecture n'ont fait qu'orienter la lecture : aucun verdict n'en découle.
  - **L4 (G6-T03-Q2, option (a))** : les graphies uniquement en kana peuvent échapper aux indices automatiques. J'ai donc relevé à la lecture, dans chaque fiche, toute forme en kana du mot, puis vérifié par script la présence de la lecture, en hiragana ou en katakana, dans le texte de la fiche sans balises `<rt>` (`word_furigana`, traductions, nuance, exemple japonais et français).
  - **Résultat** : **aucune** des 24 fiches n'écrit sa propre forme en kana hors `reading` et `<rt>`. Pour les trois mots en katakana, demandés en particulier : ノート (のーと seulement en `reading` et dans le `<rt>` de l'exemple), タクシー (たくしー seulement en `reading`), バス (ばす seulement en `reading`).
- **Aucune connaissance externe.** Je n'ajoute aucune graphie, lecture, signification ni propriété.
- **Verdict global d'une ENTRY** : le plus défavorable de ses contrôles applicables.

## 2. Verdicts, ENTRY par ENTRY

Les citations sont celles des fiches sources figées, balises ruby retirées. Aucune ENTRY de la tranche ne publie de graphie, aucune ne porte `suru_compatible: true` ni `suffix: true` ; aucune décision validée de la tranche ne porte sur `writings` ni sur `suffix` ; une seule porte sur `suru_compatible` (D1253, 仕事).

### `v_125` ノート (`n5_v_125`, lot 06) — **conforme** (L4 examinée)

- **T3 · conforme.** Aucune graphie publiée. La fiche ne donne que ノート : « Mot en katakana issu de l'anglais 'notebook' ». のーと n'apparaît qu'en `reading` et dans le `<rt>` de l'exemple (« ノート[のーと] に 書きます »), ce qui n'est pas une graphie (§1). L'indice « écrit » de l'aide vient de la traduction de l'exemple (« J'écris ») : faux positif.
- **T4 · conforme.** `false`. « ノート に 書きます ». Aucune formation avec する.
- **T6 · conforme.** Aucune mention de suffixe.

### `v_126` 大学 (`n5_v_126`, lot 06) — **conforme**

- **T3 · conforme.** La fiche ne donne que 大学 ; 大 (dai) et 学 (gaku) sont nommés comme composants. 毎日, 電車 et 行 appartiennent à l'exemple.
- **T4 · conforme.** `false`. « 大学 へ 行きます ». Aucune formation avec する.
- **T6 · conforme.** Aucune mention de suffixe.

### `v_127` 学校 (`n5_v_127`, lot 06) — **conforme**

- **T3 · conforme.** La fiche ne donne que 学校 (nuance « 学校 - gakkou ») ; 学 et 校 sont des composants. 子供, 朝, 歩 et 行 appartiennent à l'exemple.
- **T4 · conforme.** `false`. « 学校 へ 歩いて 行きます ». Aucune formation avec する.
- **T6 · conforme.** Aucune mention de suffixe.

### `v_128` 川 (`n5_v_128`, lot 07) — **conforme**

- **T3 · conforme.** La fiche ne donne que 川. 公園, 近, 綺麗 appartiennent à l'exemple.
- **T4 · conforme.** `false`. « 綺麗 な 川 が あります ». Aucune formation avec する.
- **T6 · conforme.** Aucune mention de suffixe.
- *Hors périmètre* : la nuance contient une note de classement (« classé ici dans la transition vers l'environnement… ») ; la nuance publiée relève déjà de la correction V2-9, retenue, non appliquée (§5).

### `v_129` 幼稚園 (`n5_v_129`, lot 06) — **conforme**

- **T3 · conforme.** La fiche ne donne que 幼稚園 ; 幼, 稚 et 園 sont des composants. 子供 et 通 appartiennent à l'exemple.
- **T4 · conforme.** `false`. « 幼稚園 へ 通っています ». Aucune formation avec する.
- **T6 · conforme.** Aucune mention de suffixe.

### `v_130` 引く (`n5_v_130`, lot 18) — **conforme** (décisions D1209 à D1213 respectées)

- **T3 · conforme.** Aucune graphie publiée. La fiche n'écrit le mot que 引く (`word` ; nuance « 辞書を引く(jisho o hiku) » ; exemple « 引きます »).
  - 辞書を引く est une expression, non une graphie.
  - **La fiche n'écrit pas 弾く.** Elle attribue à 引く l'emploi « jouer d'un instrument à cordes ou du piano » ; **D1210** (validée) l'a écarté comme confusion de la source avec 弾く (`n5_v_192`, lot 09), avec un renvoi en nuance. Ce n'est pas une graphie de 引く, et G6 ne rouvre pas cette décision.
- **T4 · sans objet** (groupe « u »).
- **T6 · conforme.** Aucune mention de suffixe.
- **Décisions validées, respectées, non rouvertes** : D1209 (deux sens : tirer ; chercher dans un dictionnaire), D1210 et D1211 (`abandon`), D1212 (`categorie-nulle`, sens 1), D1213 (catégorie du sens 2). Aucune ne porte sur `writings` ni `suffix`.

### `v_131` 授業 (`n5_v_131`, lot 06) — **conforme**

- **T3 · conforme.** La fiche ne donne que 授業. 午後 et 始 appartiennent à l'exemple.
- **T4 · conforme.** `false`. « 授業 が 始まります » ; la nuance (« une leçon ou un cours dispensé par un professeur ») ne mentionne pas する.
- **T6 · conforme.** Aucune mention de suffixe.

### `v_132` 教える (`n5_v_132`, lot 06) — **conforme**

- **T3 · conforme.** La fiche ne donne que 教える ; 教えます est une forme fléchie. 先生, 学生 et 日本語 appartiennent à l'exemple.
- **T4 · sans objet** (groupe « ru »).
- **T6 · conforme.** Aucune mention de suffixe.

### `v_133` 教室 (`n5_v_133`, lot 06) — **conforme**

- **T3 · conforme.** La fiche ne donne que 教室 ; 教 (kyou) et 室 (shitsu) sont des composants. 生徒, 本 et 読 appartiennent à l'exemple.
- **T4 · conforme.** `false`. « 教室 で 本 を 読んでいます ». Aucune formation avec する.
- **T6 · conforme.** Aucune mention de suffixe.

### `v_134` 本 (`n5_v_134`, lot 06) — **conforme** (T6 ; arbitré : G6-T06-Q1, option (a))

- **T3 · conforme.** Aucune graphie publiée. La fiche n'écrit le mot que 本. 冊 (satsu) est un autre mot, présenté comme « le suffixe spécifique » pour compter les livres. 部屋, 読, 好き appartiennent à l'exemple.
- **T4 · conforme.** `false`. « 本 を 読む の が 好き です ». Aucune formation avec する.
- **T6 · conforme** (arbitré le 2026-11-21, G6-T06-Q1, option (a) ; §3). L'analyse ci-dessous est celle de la proposition, conservée telle quelle ; l'arbitrage la complète au dernier point. `suffix: false`, sans décision sur `suffix`.
  - **Ce que dit la fiche** : « Nom désignant un livre. Attention à deux particularités : 1) Pour compter des livres, on doit utiliser le suffixe spécifique 冊 (satsu). 2) **Ce mot sert lui-même de suffixe de comptage (compteur) pour les objets longs et cylindriques (crayons, bouteilles...).** » Le type donné est « nom ». L'aide relève la chaîne « suffix… ».
  - **La différence avec les cas précédents.** La fiche ne parle pas d'un emploi en composé (色, D1026 ; 肉, G6-T05), ni d'un emploi postposé non qualifié (先生, G6-T01-Q1) : elle dit, du mot lui-même, qu'il « sert de suffixe », ce qui rapproche son texte de 辺 (D1356, « nom / suffixe »). Prise isolément, la phrase pourrait fonder `true`.
  - **Mais une décision validée porte sur cet emploi précis. D0448** (`senses`, validée) : « L'emploi de 本 comme compteur (〜本, objets longs), documenté par la source, n'est pas un sens de cette ENTRY : il relève du registre des compteurs. » La nuance publiée le dit : « Se compte avec 冊. Ne pas confondre avec le compteur 〜本 des objets longs. » L'emploi suffixé que décrit la fiche est **exactement** cet emploi de compteur : D0448 l'a placé hors de l'ENTRY « livre ».
  - **Le corpus ne porte pas le statut de compteur par `suffix`.** D0500 (validée, 匹) : « 匹 est lui-même un compteur […] aucune classe ni fonction linguistique « compteur », ce statut étant porté par counter » ; 匹 (`v_648`) est publié avec `counter` renseigné et `suffix: false`. Les deux seules ENTRY à `suffix: true` (半, 辺) ne sont pas des compteurs.
  - **D'où la recommandation (a), conforme** : porter `suffix: true` sur l'ENTRY « livre » reviendrait à y réintroduire, par un autre champ, l'emploi de compteur que D0448 en a exclu. Ce serait rouvrir D0448 indirectement, ce que G6 ne fait pas.
  - **Pourquoi une question, et non un verdict direct** (comme pour 肉) : aucune décision validée ne porte sur `suffix` pour 本, ni sur la relation entre un emploi de compteur et `suffix` ; le texte de la fiche est le plus explicite rencontré depuis 辺. Le choix revient à l'arbitrage (§3).
  - *Indice d'une autre fiche, non retenu* : la fiche de 鉛筆 (`n5_v_140`) appelle aussi 本 « le suffixe de comptage ». Selon la règle du lot 20, seule la fiche de l'entrée décide ; ce constat ne modifie pas l'analyse.
  - **Arbitrage (G6-T06-Q1, option (a))** : verdict « conforme » confirmé ; **`suffix: false` est maintenu, aucune correction.** D0448 a exclu de l'ENTRY « livre » l'emploi de 本 comme compteur, et D0500 distingue le statut de compteur de la propriété `suffix` : activer `suffix: true` réintroduirait indirectement cet emploi exclu. **La décision est ciblée sur 本 et ne crée aucune règle générale sur les compteurs.** D0448 et D0500 ne sont pas rouvertes ; aucune décision de journal n'est créée.
- *Hors périmètre* : `counter: null` sur `v_134` suit D0448 ; `counter` ne relève ni de T3, ni de T4, ni de T6.

### `v_135` 知る (`n5_v_135`, lot 06) — **conforme**

- **T3 · conforme.** La fiche ne donne que 知る. 知っている (shitte iru) et 知らない (shiranai) sont des formes fléchies ; 漢字 et 意味 appartiennent à l'exemple.
- **T4 · sans objet** (groupe « u »).
- **T6 · conforme.** Aucune mention de suffixe.

### `v_136` 英語 (`n5_v_136`, lot 06) — **conforme** (mention « suffixe » examinée)

- **T3 · conforme.** La fiche ne donne que 英語. 英 est nommé comme composant (« abréviation pour l'Angleterre ») ; フランス語 et 日本語 sont d'autres mots, cités comme exemples de formation.
- **T4 · conforme.** `false`. « 英語 の 授業 が あります ». Aucune formation avec する.
- **T6 · conforme.** `suffix: false`.
  - **Ce que dit la fiche** : « Il est composé de 英 (abréviation pour l'Angleterre) et **du suffixe universel 語 (go)** qui signifie 'langue'. On retrouve ce suffixe pour former d'autres langues ».
  - Le suffixe nommé est **語**, un composant, et non le mot 英語 ; la fiche décrit 英語 comme « Nom désignant la langue anglaise ». La fiche ne dit pas que 英語 sert de suffixe. Aucune ambiguïté : je ne pose pas de question.

### `v_137` 覚える (`n5_v_137`, lot 06) — **conforme**

- **T3 · conforme.** La fiche ne donne que 覚える ; 覚えている (oboete iru) et 覚えます sont des formes fléchies. 毎日, 新, 単語 appartiennent à l'exemple.
- **T4 · sans objet** (groupe « ru »).
- **T6 · conforme.** Aucune mention de suffixe.

### `v_138` 言葉 (`n5_v_138`, lot 06) — **conforme**

- **T3 · conforme.** La fiche ne donne que 言葉 ; 言 (dire/parole) et 葉 (feuille) sont des composants. 辞書, 新, 調 appartiennent à l'exemple.
- **T4 · conforme.** `false`. « 新しい 言葉 を 調べます ». Aucune formation avec する.
- **T6 · conforme.** Aucune mention de suffixe.

### `v_139` 辞書 (`n5_v_139`, lot 06) — **conforme**

- **T3 · conforme.** La fiche ne donne que 辞書 ; 辞 et 書 sont des composants ; 辞書を引く est une expression figée ; 冊 est un autre mot (« le compteur des livres »). L'indice « écrit » vient du composant (« sho, livre/écrit ») : faux positif.
- **T4 · conforme.** `false`. « 辞書 が 大切 です ». Aucune formation avec する.
- **T6 · conforme.** Aucune mention de suffixe à propos du mot ; le compteur cité est 冊.

### `v_140` 鉛筆 (`n5_v_140`, lot 06) — **conforme** (mention « suffixe » examinée)

- **T3 · conforme.** La fiche ne donne que 鉛筆 (aussi dans « 鉛筆を1本買う ») ; 鉛 (en) et 筆 (hitsu) sont des composants. ボールペン et テスト appartiennent à l'exemple. L'indice « écrit » vient du composant (« pinceau/style d'écriture ») : faux positif.
- **T4 · conforme.** `false`. « 鉛筆 を 使います ». Aucune formation avec する.
- **T6 · conforme.** `suffix: false`. « on utilise obligatoirement **le suffixe de comptage 本 (hon)** pour le dénombrer » : le suffixe nommé est 本, un autre mot. La fiche ne dit pas que 鉛筆 sert de suffixe.

### `v_141` 仕事 (`n5_v_141`, lot 19) — **conforme** (D1253 respectée)

- **T3 · conforme.** La fiche ne donne que 仕事 ; 仕 (shi) et 事 (goto) sont des composants. 父, 毎日, 朝, 晩 appartiennent à l'exemple.
- **T4 · conforme.** `false`.
  - **Ce que dit la fiche** : la nuance ne mentionne pas する ; l'exemple est « 父 は 毎日 朝 から 晩 まで 仕事 を します », traduit « Mon père **travaille** ».
  - **D1253** (validée, `suru_compatible`) : « La fiche ne dit rien de する ; son exemple est 仕事をします, avec を, ce qui n'établit pas la formation 仕事する. false veut dire « non établi », jamais « incompatible ». »
  - Ma lecture de la fiche est la même : 仕事 を します est un nom objet de する, marqué par を, et non la formation Nする. D1253 est respectée et n'est pas rouverte.
- **T6 · conforme.** Aucune mention de suffixe.
- *Décisions citées* : D1254 et D1255 (`abandon`, glose et part de nuance) ; hors T3, T4, T6.

### `v_142` 会社 (`n5_v_142`, lot 19) — **conforme**

- **T3 · conforme.** La fiche ne donne que 会社 ; 会 et 社 sont des composants. 兄, 東京, 働 appartiennent à l'exemple.
- **T4 · conforme.** `false`. « 会社 で 働いています ». Aucune formation avec する.
- **T6 · conforme.** Aucune mention de suffixe.

### `v_143` 勤める (`n5_v_143`, lot 19) — **conforme**

- **T3 · conforme.** La fiche ne donne que 勤める ; 勤めて est une forme fléchie. 銀行 appartient à l'exemple.
- **T4 · sans objet** (groupe « ru »).
- **T6 · conforme.** Aucune mention de suffixe.

### `v_144` 忙しい (`n5_v_144`, lot 16) — **conforme**

- **T3 · conforme.** La fiche ne donne que 忙しい ; 忙 (lu ぼう dans la nuance), 心 et 亡 sont des kanji nommés comme composants. 今週 et 仕事 appartiennent à l'exemple ; おおく y est un autre mot.
- **T4 · sans objet** (groupe « i »).
- **T6 · conforme.** Aucune mention de suffixe.

### `v_145` 机 (`n5_v_145`, lot 03) — **conforme**

- **T3 · conforme.** La fiche ne donne que 机 ; テーブル (tēburu) est un autre mot, opposé (« sert plutôt pour les repas ») ; 台 (dai) est un compteur. 上, パソコン et 本 appartiennent à l'exemple.
- **T4 · conforme.** `false`. « 机 の 上 に […] あります ». Aucune formation avec する.
- **T6 · conforme.** Aucune mention de suffixe.

### `v_146` 郵便局 (`n5_v_146`, lot 04) — **conforme**

- **T3 · conforme.** La fiche ne donne que 郵便局 ; 郵便 (yuubin) et 局 (kyoku) sont des composants. **〒** est présenté comme un symbole (« reconnaissables à leur couleur rouge vif et au symbole 〒 ») des bureaux de poste et des boîtes aux lettres, non comme une écriture du mot. 小包, 送, 行 appartiennent à l'exemple.
- **T4 · conforme.** `false`. « 郵便局 へ 行きます ». Aucune formation avec する.
- **T6 · conforme.** Aucune mention de suffixe.

### `v_147` タクシー (`n5_v_147`, lot 04) — **conforme** (L4 examinée)

- **T3 · conforme.** La fiche ne donne que タクシー : « Emprunt à l'anglais 'taxi' écrit en katakana ». たくしー n'apparaît qu'en `reading` ; aucune autre écriture, en hiragana ou en kanji. 台 est un compteur ; 雨, 降, 駅, 乗 appartiennent à l'exemple. L'indice « écrit » vient de « écrit en katakana » : la phrase dit l'écriture du mot, sans en donner une autre.
- **T4 · conforme.** `false`. « タクシー に 乗ります ». Aucune formation avec する.
- **T6 · conforme.** Aucune mention de suffixe.

### `v_148` バス (`n5_v_148`, lot 04) — **conforme** (L4 examinée)

- **T3 · conforme.** La fiche ne donne que バス : « Emprunt à l'anglais 'bus' écrit en katakana ». ばす n'apparaît qu'en `reading` ; le `<rt>` ばすてい est celui de バス停, un autre mot (« un arrêt de bus se dit バス停 »). 乗る est un verbe ; 台 un compteur ; 毎朝, 会社, 通 appartiennent à l'exemple.
- **T4 · conforme.** `false`. « バス で 通っています » ; « basu ni noru » est une construction avec 乗る. Aucune formation avec する.
- **T6 · conforme.** Aucune mention de suffixe.

## 3. Question arbitrée

**G6-T06-Q1 · `v_134` 本, T6 (`suffix`).** **Arbitrée le 2026-11-21 : option (a), conforme ; `suffix: false` maintenu, aucune correction.**
- **Arbitrage rendu** (relayé par l'utilisateur, après la relecture favorable de ChatGPT) : « G6-T06-Q1 — v_134 本 : option (a) retenue. » ; « Je confirme le verdict « conforme », avec `suffix: false` maintenu et aucune correction. »
- **Motivation** : « D0448 a exclu de l'ENTRY « livre » l'emploi de 本 comme compteur, et D0500 distingue le statut de compteur de la propriété `suffix`. Activer `suffix: true` réintroduirait indirectement cet emploi exclu. »
- **Portée** : « Cette décision est ciblée sur 本 et ne crée aucune règle générale sur les compteurs. » Une fiche des tranches suivantes qui dirait d'un mot qu'il sert de compteur sera examinée sur sa propre fiche et ses propres décisions.
- **Effet** : T6 et le statut global de `v_134` deviennent « conforme ». L'option (b) n'est pas retenue. D0448 et D0500 ne sont pas rouvertes ; `counter` (`null`) reste hors de G6.

**Les 23 autres verdicts conformes** sont confirmés, sans changement de leurs justifications.

**Aucune correction retenue.** La liste des corrections retenues est inchangée : **207 dans 180 ENTRY, aucune appliquée** (`calculerEtat`, contrôle d'arbitrage, §6). Aucun identifiant n'est attribué ni réservé ; aucune décision de journal n'est créée.

**Décomptes** : la proposition de mise à jour, non appliquée, est dans `arbitrage/proposition-decomptes-G6-T06.md`. Elle vérifie les chiffres demandés :
- **G6** : 144 fiches examinées sur 684, dont 141 conformes et 3 écarts (120 + 24 ; 117 + 24 ; 3 + 0) ;
- **corrections** : 207 dans 180 ENTRY, inchangées, aucune appliquée.

La question et ses options sont conservées ci-dessous, telles qu'elles ont été proposées le 2026-11-21.

**Points d'attention** :
- **`v_134` 本** : T6 à arbitrer, question G6-T06-Q1 ; [R] conforme.
- **`v_136` 英語** : « le suffixe universel 語 » qualifie un composant. **Conforme**, sans question.
- **`v_140` 鉛筆** : « le suffixe de comptage 本 » qualifie un autre mot. **Conforme**, sans question.
- **`v_141` 仕事** : T4 `false` ; D1253 respectée, non rouverte. **Conforme.**
- **`v_130` 引く** : T3 et T6 conformes, T4 sans objet ; D1209 à D1213 respectées, non rouvertes ; 弾く n'est pas une graphie. **Conforme.**
- **ノート, タクシー, バス** : aucune écriture en kana autre que `reading` et `<rt>` (relevé à la lecture et par script). **Conformes.**

**Vérification de non-doublon** (contrôle d'examen, §6, en lecture seule) : les corrections retenues portant sur des ENTRY de la tranche sont V2-9 (`v_128`), V2-86 (`v_131`), V2-87 (`v_133`), V2-88 (`v_135`), V2-89 et V2-90 (`v_138`), toutes sur `nuance` ; aucune ne porte sur `v_134` ni sur `writings`, `suru_compatible` ou `suffix`.

**Essai à blanc du validateur** : non fait. La recommandation (a) ne propose aucune correction ; un essai serait préparé si l'option (b) était retenue, sur autorisation.

### G6-T06-Q1 · `v_134` 本, T6 (`suffix`)

- **Constat** : la fiche dit du mot qu'il « sert lui-même de suffixe de comptage (compteur) pour les objets longs et cylindriques » ; `suffix: false` est publié, sans décision sur `suffix` ; D0448 (validée) a exclu de l'ENTRY l'emploi de 本 comme compteur, « qui relève du registre des compteurs » (§2, `v_134`).
- **Options** :
  - **(a) [R] conforme**, `suffix: false` maintenu, sans correction :
    - l'emploi suffixé que décrit la fiche est l'emploi de compteur 〜本, que D0448 a placé hors de l'ENTRY « livre » ; la nuance publiée l'en distingue (« Ne pas confondre avec le compteur 〜本 ») ;
    - le corpus porte le statut de compteur par `counter`, non par `suffix` (D0500, 匹 : `suffix: false`) ;
    - `true` réintroduirait dans l'ENTRY, par un autre champ, ce que D0448 en a exclu ;
    - comme G6-T01-Q1, l'arbitrage serait ciblé sur 本 et ne vaudrait pas règle générale.
  - **(b) écart**, `suffix: true` :
    - on lirait « ce mot sert lui-même de suffixe » comme une description de classe, à la manière de D1356 (辺) ;
    - la correction serait nouvelle (aucune correction retenue ne porte sur `v_134`), suivrait la procédure du volet 2, avec une décision nouvelle de journal, et rejoindrait la liste : 208 corrections dans 181 ENTRY ;
    - il faudrait dire comment elle s'articule avec D0448, qui exclut cet emploi de l'ENTRY : ce serait, au moins en partie, une réouverture, qui demanderait une décision explicite ;
    - la lecture devrait ensuite s'appliquer uniformément à toute fiche des tranches suivantes qui dit d'un mot qu'il sert de compteur.
  - Non proposé : renseigner `counter` sur `v_134`. Ce champ est hors de T3, T4 et T6, et D0448 renvoie cet emploi au registre des compteurs.
- **Effet du choix** : le verdict global de `v_134` devient « conforme » avec (a), « écart » avec (b). Aucun autre verdict n'en dépend.

**Décomptes** (non écrits dans les fichiers de pilotage) :
- avec (a) : G6-T06, 24 conformes ; cumul G6, 144 fiches examinées sur 684 (141 conformes, 3 écarts) ; corrections retenues inchangées, 207 dans 180 ENTRY ;
- avec (b) : G6-T06, 23 conformes et 1 écart ; cumul, 144 sur 684 (140 conformes, 4 écarts) ; 208 corrections dans 181 ENTRY. **Aucun identifiant n'est attribué ni réservé** : un identifiant V3-n le serait à l'inscription, selon I-1, option (b).

## 4. Limites et constats de méthode

- **L1 · Indices de grille** (G6-T01, M1, M2) : ils comparent le texte balisé et ne lisent que la fiche de l'entrée. Dans cette tranche, ils relèvent des kanji d'exemples et de composants, sans graphie.
- **L2 · Motif « Nする fléchi »** : aucun indice. Le seul する des fiches est « 仕事 を します » (`v_141`).
- **L3 · Champs lus par l'aide** : `word`, `word_furigana`, traductions, `nuance` et exemple ; non `reading`. Les chaînes « écrit » de `v_125`, `v_139`, `v_140`, `v_147` et `v_148` sont des faux positifs (traduction de l'exemple, composants, « écrit en katakana »). Les chaînes « suffix… » de `v_134`, `v_136` et `v_140` ont été lues en contexte (§2).
- **L4 · Indices limités aux kanji** (G6-T03-Q2, option (a)) : **les graphies uniquement en kana peuvent échapper aux indices automatiques ; la lecture intégrale de chaque fiche reste obligatoire.** L'aide est restée inchangée (`ea04bd6e…`). Le relevé par script confirme qu'aucune fiche de la tranche n'écrit sa propre forme en kana hors `reading` et `<rt>`.
- **M1 · Portée.** Ces verdicts portent sur T3, T4 et T6 seuls. Ne sont pas réexaminés : les catégories, types, sens, nuances et tags (volet 1) ; les lectures et furigana (T1 et T2) ; les kanji (G5) ; `counter`.
- **M2 · Autres mots cités par les fiches**, lus comme tels, non comme des graphies : 弾く, absent de la fiche mais objet de D1210 (`v_130`) ; 冊 (`v_134`, `v_139`) ; フランス語, 日本語 (`v_136`) ; 本 (`v_140`) ; テーブル, 台 (`v_145`) ; 台 (`v_147`, `v_148`) ; バス停, 乗る (`v_148`) ; 〒, un symbole (`v_146`).
- **M3 · Défauts de texte des fiches sources**, signalés sans correction (sources figées intactes ; aucun n'est une graphie ni une donnée publiée) :
  - `n5_v_147` : romaji de l'exemple « ekiまで takushii », kana dans le romaji ;
  - `n5_v_128` : note de classement dans la nuance (« *(Note : classé ici dans la transition…)* ») ;
  - `n5_v_140` : traduction « un stylo à Bille », majuscule ;
  - `n5_v_134` : ruby couvrant l'okurigana (« 好き[すき] ») dans l'exemple ;
  - `n5_v_143` : particules « に, を » alors que la nuance et l'exemple ne montrent que に ;
  - `n5_v_130` : exemple « 辞書 で 引きます », particule déjà relevée par D1209.

## 5. Observations hors périmètre, sans verdict

- **Corrections déjà retenues sur des ENTRY de la tranche, non appliquées** (parmi les 207) : nuances V2-9 (`v_128`), V2-86 (`v_131`), V2-87 (`v_133`), V2-88 (`v_135`), V2-89 et V2-90 (`v_138`, sens 1 et 2). G6 ne les reprend pas, et aucune constatation nouvelle n'en naît.
- **`counter` de `v_134`** : `null`, conformément à D0448 ; hors de G6.
- **Mentions Git périmées** depuis le push de `911b1ca` : signalées à la préparation (`ETAT-ACTUEL.md`, l. 101–102 et 1404 ; `ROADMAP.md`, l. 693–694 ; bilan §8.137). Elles n'étaient pas modifiées lors de la préparation de cette version ; l'inscription actualise le paragraphe Git d'`ETAT-ACTUEL.md` et de `ROADMAP.md` (bilan du volet 2, §8.138). La ligne datée du 2026-11-19 consacrée à G6-T05 et le §8.137 ne sont pas réécrits.

## 6. Contrôles et aide de lecture (lecture seule)

- **Aide de lecture** : `aide-lecture-tranche.mjs`, sortie `sortie-aide-lecture-G6-T06.txt` (`ea3b3cc5…`), produite et relue à la préparation, reprise telle quelle.
- **Contrôle d'arbitrage** : `arbitrage/controle-arbitrage-G6-T06.mjs`, sortie `arbitrage/sortie-controle-arbitrage-G6-T06.txt`. Dérivé de `controle-arbitrage-G6-T05.mjs`, il vérifie, en lecture seule :
  - les pièces de préparation et d'examen, inchangées (empreintes) ;
  - la grille arbitrée contre la grille examinée : seule la ligne de `v_134` diffère (T6 et statut global passent de « à arbitrer » à « conforme », justification complétée) ;
  - les décomptes 24 / 0 / 0 ;
  - le rapport arbitré : sections, sections de §2 inchangées hors `v_134`, arbitrage de Q1, absence de correction et d'identifiant ;
  - la non-modification de `v_134` et des décisions D0448 et D0500, l'absence de `v_134` dans la liste des corrections, les décomptes actuels par `calculerEtat`, inchangés, et le cumul G6 proposé ;
  - les zones suivies et l'index.
- **Contrôle d'examen** : `examen/controle-examen-G6-T06.mjs`, sortie `examen/sortie-controle-examen-G6-T06.txt`. Dérivé de `controle-examen-G6-T05.mjs` : en sont adaptés les noms, les empreintes, les décomptes (18 T4 applicables ; 23 conformes, 0 écart, 1 à arbitrer) et la question (G6-T06-Q1 seule) ; les vérifications factuelles des points d'attention de G6-T05 sont remplacées par celles de G6-T06. Diff joint.
- **Ce qu'il vérifie** :
  - que les pièces relues de la préparation sont inchangées (empreintes) ;
  - que la grille examinée a les mêmes 24 ENTRY, dans le même ordre, que la grille de préparation ;
  - que chaque ligne porte un statut admis, que T4 est « sans objet » exactement hors « nom », et que le statut global est le plus défavorable ;
  - les décomptes : 18 T4 applicables ; 23 conformes, 0 écart, 1 à arbitrer (`v_134`, T6 seul) ;
  - que le rapport a une section par ENTRY, avec le même statut global, et pose exactement G6-T06-Q1 ;
  - les citations et décisions des points d'attention : nuances de `n5_v_134`, `n5_v_136`, `n5_v_140` ; exemple de `n5_v_141` ; D0448, D0500, D0907, D1356, D1026, D1253, D1209 à D1213 ; nuance publiée de `v_134` ; `suffix` et `counter` de `v_648` ; l'absence de décision sur `suffix` pour `n5_v_134` ; l'absence de forme en kana hors `reading` et `<rt>` pour les 24 fiches ; les valeurs publiées de T3, T4 et T6 pour les 24 ; la non-duplication avec la liste des corrections retenues ;
  - qu'aucune zone protégée n'est modifiée.

## 7. Ce qui n'est pas fait

- Aucune modification de `data/`, des lots, du journal, des sources, des références normatives, des outils ni des tests.
- Aucune décision de journal. L'arbitrage ne retient aucune correction ; aucun identifiant n'est attribué ni réservé.
- Aucune inscription lors de la préparation de cette version ; l'inscription est faite ensuite par la consignation de G6-T06 (bilan du volet 2, §8.138), qui actualise aussi l'avancement de G6 et la phrase Git d'`ETAT-ACTUEL.md` et de `ROADMAP.md`. Le relais n'est pas modifié. Le rapport G6 final n'est pas écrit.
- G6-T07 à G6-T29, G4, G7 et les autres contrôles ne sont pas commencés.
- Rien n'était indexé, committé ni poussé lors de la préparation de cette version.
