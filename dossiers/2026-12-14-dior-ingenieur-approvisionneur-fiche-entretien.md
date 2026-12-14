# Fiche de lecture — Entretien Ingénieur Approvisionneur, Parfums Christian Dior

**Avec Nicolas Bouchet**, Industrial Supply Chain Director · Saint-Jean-de-Braye (Orléans)
**Date et heure** : pas encore dans ton suivi ni dans ton agenda. Donne-les-moi et je les ajoute.

---

## 1. Le contexte en 5 lignes

- Parfums Christian Dior, maison du groupe LVMH. Saint-Jean-de-Braye est le plus grand site de production de la Maison, avec Chartres et Pudong (Chine).
- **C'est Nicolas Bouchet qui t'a proposé ce poste** lors de votre RDV du 19/11 : un **poste opérationnel pour bien démarrer**, avec environ **60 % d'opérationnel et 40 % de développement d'outils** pour la supply chain. Il t'a aussi parlé de « beaucoup d'opportunités » dans la supply chain industrielle du site.
- **Il te connaît déjà** : il fait partie des utilisateurs de ton outil de suivi des lancements, et il est dans ta liste de références. Ce n'est pas un entretien pour te découvrir. Il veut vérifier que tu as **compris le métier d'approvisionneur**, que tu as **envie de faire de l'opérationnel** (et pas seulement des outils), et voir **comment tu te projettes**.
- Ton atout unique : tu connais déjà les sites, les données articles, SAP et une partie des équipes.
- Ton ton : celui de la suite d'une conversation. Reprends ses mots du 19/11 (« poste opérationnel pour bien démarrer », 60/40) et montre que tu y as réfléchi depuis.

## 2. Le poste en 5 points (résumé de l'offre)

1. **Portefeuille fournisseurs** : piloter un ensemble de fournisseurs d'articles de conditionnement et/ou de matières premières.
2. **Contrats logistiques** : délais, MOQ (quantités minimales de commande), multiples, conditions de livraison.
3. **Revues de performance et charge/capacité** : suivre les fournisseurs (respect des délais, qualité) et vérifier qu'ils peuvent absorber le plan.
4. **Stratégies d'approvisionnement** : quel mode de pilotage pour quel article (à la commande, sur prévision, en flux tendu, avec stock de sécurité…).
5. **Politiques de stocks** : niveaux cibles, couvertures, stocks de sécurité, réduction des excédents et des destructions.

L'offre demande au moins 3 ans d'expérience. Voir les points de vigilance (§ 9).

---

## 3. Ce que tu dois maîtriser (révision métier)

### 3.1 Le vocabulaire de base
| Terme | En une phrase |
|---|---|
| **PIC / S&OP** | Plan industriel et commercial : équilibre mensuel ventes / production / stocks, en familles de produits, à 12-18 mois. |
| **PDP (MPS)** | Plan directeur de production : quels produits finis, quand, combien. |
| **CBN (MRP)** | Calcul des besoins nets : du PDP aux besoins en composants, grâce à la nomenclature. |
| **Besoin brut / net** | Brut : ce que la production consomme. Net : brut − stock disponible − commandes en cours + stock de sécurité. |
| **Délai d'appro (lead time)** | Temps entre la commande et la réception, y compris le contrôle qualité. |
| **MOQ / multiple** | Quantité minimale imposée par le fournisseur, et pas d'arrondi (ex. : par palette, par lot de cuisson du verre). |
| **Horizon ferme / flexible** | Période où la commande ne bouge plus, puis période où elle peut varier de ± x %. |
| **Couverture** | Nombre de jours ou de semaines que le stock permet de tenir : stock / consommation moyenne. |
| **Taux de service / OTIF** | Part des livraisons à l'heure et complètes (On Time In Full). |
| **Classe ABC** | A ≈ 20 % des articles et 80 % de la valeur ou du volume ; C, la longue traîne. C'est ton outil 2. |
| **XYZ** | Régularité de la demande : X stable, Y variable, Z erratique. Le croisement ABC × XYZ donne la stratégie d'appro. |
| **Obsolescence / fin de vie** | Article qui n'a plus de produit fini actif. C'est un risque de stock dormant ou de destruction. |

### 3.2 Les formules à savoir refaire au tableau
- **Stock de sécurité** (demande variable, délai fixe) : **SS = z × σ_demande × √(délai)**
  z = 1,65 pour 95 % de taux de service ; 2,05 pour 98 % ; 2,33 pour 99 %.
  (Si le délai varie aussi : SS = z × √(L·σD² + D²·σL²).)
- **Point de commande** : **PC = consommation moyenne × délai + SS**
- **Quantité économique (Wilson)** : **Q* = √(2 × D × coût de passation / coût de possession unitaire)**. En pratique, elle est souvent écrasée par le MOQ.
- **Couverture** = stock / consommation moyenne journalière (ou hebdomadaire).
- **Rotation** = consommation annuelle / stock moyen.

### 3.3 Mini cas pratique (à savoir dérouler à voix haute)
Étui carton, consommation de 10 000 / semaine (écart-type 2 000), délai fournisseur de 6 semaines, taux de service visé 95 %, MOQ de 50 000.
- SS = 1,65 × 2 000 × √6 ≈ **8 100 étuis**
- PC = 10 000 × 6 + 8 100 ≈ **68 100 étuis** : on recommande quand le stock + les commandes en cours passent sous ce seuil.
- On commande au moins 50 000 (MOQ), soit 5 semaines de consommation. Si l'étui est propre à une édition limitée, le MOQ crée un risque de surplus en fin de vie. Il faut alors **négocier un MOQ plus bas, un échéancier ou un rachat**, ou mutualiser avec un autre produit.

CBN express : besoin brut S10 = 30 000 ; stock = 12 000 ; commande en cours = 10 000 ; SS = 5 000
→ besoin net = 30 000 − 12 000 − 10 000 + 5 000 = **13 000**. On arrondit au MOQ (50 000) ou au multiple, et on lance la commande **6 semaines avant S10**.

### 3.4 Les spécificités du parfum de luxe (à avoir en tête)
- **Articles de conditionnement** (flacons, pompes, capots, étuis, coffrets) souvent **spécifiques** à un produit ou à une édition. Ils ont des délais longs et des MOQ élevés, donc un **gros risque de surplus à la fin de vie**.
- **Lancements et saisonnalité** (Noël, fête des mères, éditions limitées) : les pics de charge chez les fournisseurs se planifient des mois à l'avance. C'est là que sert la **revue charge/capacité**.
- **Loi AGEC** : depuis 2022, la destruction des invendus non alimentaires est interdite en France. Cela renforce l'enjeu de **bien dimensionner** et de **gérer les fins de vie** (réemploi, écoulement, flux alternatifs).
- **Qualité** : un article non conforme bloque toute une ligne. La revue fournisseur inclut donc la qualité, pas seulement les délais.

### 3.5 SAP côté approvisionnement (sans prétendre être expert)
- **MM03** : fiche article (vues MRP : type de planification, taille de lot, délai, stock de sécurité, classe ABC).
- **MD04** : liste stocks/besoins d'un article. C'est la transaction reine de l'approvisionneur.
- **MD01 / MD01N** : lancement du calcul des besoins (MRP).
- **ME51N / ME21N / ME23N** : demande d'achat, création et affichage de commande.
- **ME2M / ME2L** : commandes en cours par article ou par fournisseur.
- **ME31L / ME38** : contrat-cadre et échéancier de livraison.
- **MMBE / MB52** : stocks par article ou par magasin.
→ Dis seulement ce que tu as réellement utilisé pendant ton stage, et présente le reste comme « je connais le principe ».

### 3.6 Les indicateurs d'un approvisionneur
Taux de service à la production (zéro rupture ligne), OTIF fournisseur, couverture et valeur de stock, stock dormant ou obsolète (et sa valeur), nombre de commandes urgentes, respect du MOQ, taux de non-conformité qualité à la réception.

---

## 4. Ton pitch de 60 secondes (version approvisionnement)

« Je suis ingénieur Arts et Métiers et diplômé du Master of Entrepreneurship and Innovation de l'UQ Business School. Depuis juillet, je suis en stage ici, à Saint-Jean-de-Braye, comme Supply Chain Data & Analytics Engineer. J'ai conçu seul l'outil Power BI qui suit le lancement de tous les nouveaux produits. À partir des prévisions de ventes et des données articles, il compare le plan de production au plan de besoins et donne les **besoins en articles de conditionnement et en matières premières** jusqu'à l'on-counter date, pour Chartres, Saint-Jean-de-Braye et Pudong. Plus de 50 personnes l'utilisent et il fait gagner au moins 1 h 30 par lancement. Je développe maintenant un outil qui fiabilise les fiches articles : la **classe ABC** et la cohérence des statuts avec les produits finis, pour mieux suivre les **fins de vie**. Ce poste est la suite logique : passer des besoins que je calcule aux décisions d'approvisionnement, avec les fournisseurs, tout en continuant à construire les outils dont l'équipe a besoin. »

---

## 5. Questions probables et ton histoire (STAR)

**a) « Pourquoi l'approvisionnement, et pourquoi ce poste ? »**
Tes outils produisent déjà les besoins en composants : tu veux être celui qui les transforme en commandes et en arbitrages avec les fournisseurs. Le format 60/40 proposé par Nicolas Bouchet correspond exactement à ton profil.

**b) « Parlez-moi d'un projet mené de bout en bout. »** → Outil de suivi des lancements.
S : pas d'outil commun pour suivre les besoins des nouveaux produits sur 3 sites. T : le concevoir seul. A : une quinzaine de tables de référence (jusqu'à 1 million de lignes) depuis SAP, SharePoint et Excel, une quinzaine de dashboards, un cycle Dev / Test / Prod, la gestion des accès. R : plus de 50 utilisateurs, des opérateurs à l'Industrial Supply Chain Director, et au moins 1 h 30 gagnée par lancement.

**c) « Un fournisseur annonce un retard de 3 semaines sur un composant critique. Que faites-vous ? »** (raisonnement attendu, pas une expérience)
1. Mesurer l'impact : quels produits finis, quelles OF (ordres de fabrication), quelle couverture actuelle (MD04).
2. Chercher les leviers : livraison partielle, autre site fournisseur, transfert de stock entre sites, priorisation des références A et des lancements.
3. Prévenir la planification de production et le commercial avec une date de reprise réaliste.
4. Après coup : analyser la cause, en parler en revue de performance, ajuster le délai ou le stock de sécurité dans SAP.

**d) « Comment fixeriez-vous un stock de sécurité ? »** → formule du § 3.2, puis nuance-la : classe ABC/XYZ, criticité, fiabilité du fournisseur, coût de possession, risque de fin de vie.

**e) « Que savez-vous des fins de vie ? »** → Ton outil 2. Un composant encore actif alors que son produit fini est arrêté, c'est une commande inutile ou une destruction future. Ton contrôle repère ces incohérences, et la classe ABC aide à prioriser. Ajoute la loi AGEC.

**f) « Comment gérez-vous un désaccord ? » / « Une erreur ? »** → Ce n'est pas dans ton profil : **prépare un exemple réel** (Dior, Cogeco ou Courlancy). Pistes possibles : une règle de calcul contestée par un utilisateur de ton outil, ou un écart trouvé en rapprochant l'ancien et le nouveau modèle de paie chez Courlancy.

**g) « Comment travaillez-vous avec des interlocuteurs variés ? »** → Cogeco : relation client complète (proposition, devis, planning, livraison). Babylon : responsable de section sur des événements de plus de 600 couverts, formation des nouvelles recrues.

**h) « Vous êtes un profil outils : êtes-vous prêt à faire de l'opérationnel au quotidien ? »** (sa question la plus probable)
Oui, et c'est ce que tu cherches : des outils utiles se construisent quand on vit le métier. Passer par l'opérationnel te donnera la légitimité et la connaissance terrain pour que les 40 % d'outils servent vraiment l'équipe.

**i) « Forces et axe de progrès ? »** Forces : autonomie, porter un projet de bout en bout, faire le lien entre métier et technique. Axe de progrès honnête : tu n'as pas encore d'expérience de négociation fournisseur et tu comptes apprendre auprès des acheteurs et des approvisionneurs seniors.

**j) « Qu'avez-vous retenu de notre échange du 19/11 ? »** Le format 60/40, l'idée de démarrer par l'opérationnel, les opportunités de la supply chain industrielle du site. Montre ce que tu as appris depuis : relis le § 3.

---

## 6. Questions à poser (choisis-en 3)

- Quel périmètre de fournisseurs et d'articles aurait l'approvisionneur à son arrivée (conditionnement, matières premières, nombre de références) ?
- Comment se répartissent concrètement les 40 % « outils » : quels outils ou quelles automatisations sont prioritaires pour l'équipe ?
- Sur quels indicateurs l'approvisionneur est-il évalué (OTIF, couverture, stock obsolète, destructions évitées) ?
- Comment se déroulent aujourd'hui les revues charge/capacité avec les fournisseurs, notamment avant les pics de fin d'année ?
- Comment l'équipe gère-t-elle les fins de vie et les flux alternatifs depuis l'interdiction de destruction des invendus ?
- Comment voyez-vous l'évolution du poste à 2-3 ans : vers le pilotage supply chain, les achats, les outils ?
- Avec qui serais-je en binôme pour apprendre le métier au démarrage ?
- Quelle est la prochaine étape du processus, et avec qui (RH, autres managers) ?

---

## 7. Tes preuves chiffrées (à avoir en tête)

- **Outil 1** : 50+ utilisateurs ; 3 sites (Chartres, Saint-Jean-de-Braye, Pudong) ; ~15 dashboards ; ~15 tables de référence jusqu'à 1 M de lignes ; au moins 1 h 30 gagnée par lancement ; sources SAP, SharePoint, Excel ; Dev / Test / Prod ; GCP.
- **Outil 2** : classe ABC recalculée et comparée à la classe renseignée ; cohérence des statuts composant / produit fini. *Chiffres à préciser : nombre d'articles contrôlés et d'écarts trouvés.* Si tu les as, c'est ton meilleur argument pour ce poste.
- **Cogeco** : trésorerie prévisionnelle consolidée pour une holding et 10 filiales ; mission de 13 jours vendue 2 600 € HT.
- **Courlancy** : masse salariale de 34 M€, 10 900 salariés, outil en production.

---

## 8. Révision express la veille (15 minutes)

1. Refais à la main le cas du § 3.3 (SS, PC, MOQ, CBN).
2. Récite le pitch deux fois à voix haute.
3. Ouvre MD04 sur deux de tes articles réels et regarde ce qu'un approvisionneur y lit.
4. Prépare l'exemple « désaccord » et l'exemple « erreur ».
5. Note les chiffres de l'outil 2 si tu peux les sortir.

---

## 9. Points de vigilance

- **Expérience** : l'offre demande au moins 3 ans, tu ne les as pas. Ne gonfle rien. Ton argument : tu connais déjà les flux, les données articles et les sites de la Maison, et c'est Nicolas Bouchet qui t'a proposé ce poste.
- **Pas d'expérience de négociation ni de pilotage fournisseur** : montre comment tu raisonnerais (§ 5 c, d) plutôt que de prétendre l'avoir fait.
- **Disponibilité** : début février 2027, à la fin du stage (15 janvier).
- **Prétentions** (si on te les demande) : 43 000 – 46 000 € bruts annuels.
- **Ne pas confondre** : l'entretien du 16/12 avec Julien Morel et Sylvana Grabski est un autre rendez-vous. Si ce poste y est aussi abordé, cette fiche te sert pour les deux.
- **Familiarité** : tu le connais, mais garde un ton professionnel. C'est un entretien, pas un point de stage.

---

*Questions pour toi : date et heure de l'entretien avec Nicolas Bouchet ? Le PDF de la fiche de poste n'est plus accessible dans ma nouvelle session. Si tu me le renvoies, je cale le § 2 mot pour mot sur l'offre. Envoie-moi aussi tes exemples « désaccord » et « erreur », et les chiffres de l'outil 2, pour que je les ajoute.*

---

# PARTIE 2 — Questions difficiles : banque de réponses

> Ce sont des pistes de réponse à reformuler avec tes mots, pas à réciter. Règle d'or : quand tu ne l'as pas fait, dis « je ne l'ai pas encore fait, voici comment je m'y prendrais ».

## 10. Plan de carrière à 5 ans (rappel)

« Je veux piloter une supply chain par la donnée, et on ne pilote bien que ce qu'on a vécu sur le terrain. »
- **Années 1-2** : le métier d'approvisionneur (fournisseurs, délais, MOQ, ruptures), et les 40 % d'outils pour automatiser ce qui fait perdre du temps à l'équipe.
- **Années 2-3** : la planification (politiques de stock, S&OP, pics de lancement) et un projet transverse (stocks obsolètes, paramètres SAP).
- **Années 4-5** : un rôle à responsabilité (encadrer une équipe appro/planif, ou piloter la performance et la transformation digitale de la supply chain industrielle).
Présente-le comme ton ambition, pas comme une promesse, et retourne-lui la question : « Comment voyez-vous l'évolution de ce poste ? »

## 11. Questions pièges sur le métier

**« Quelle est la différence entre un acheteur et un approvisionneur ? »**
L'acheteur choisit le fournisseur et négocie prix et conditions-cadres (le « quoi » et le « combien ça coûte »). L'approvisionneur fait vivre ce contrat au quotidien : quand commander, combien, suivre les livraisons, éviter ruptures et surstocks (le « quand » et le « combien »). Ils travaillent en binôme : l'appro remonte la performance réelle du fournisseur, l'acheteur s'en sert pour négocier.

**« Coût ou taux de service : vous privilégiez quoi ? »**
Dans le luxe, la rupture coûte plus cher que le stock : un lancement manqué ou un produit absent en boutique abîme l'image et le chiffre d'affaires. Mais l'excédent a aussi un coût réel (immobilisation, place, risque de fin de vie, interdiction de destruction). Je ne choisis pas une fois pour toutes : je segmente. Taux de service maximal sur les articles A et les lancements, couvertures resserrées sur les C et les articles spécifiques en fin de vie.

**« Un fournisseur impose un MOQ de 6 mois de consommation sur un étui d'édition limitée. Que faites-vous ? »**
1. Chiffrer le risque : quantité qui restera en fin de vie × coût unitaire.
2. Chercher des leviers : MOQ réduit contre un prix unitaire un peu plus élevé, échéancier de livraison (commande globale, livraisons fractionnées), mutualisation avec une autre référence (même format, impression différente), clause de reprise.
3. Si rien ne bouge, remonter la décision chiffrée à l'acheteur et au marketing : c'est un arbitrage business, pas seulement appro.

**« La prévision était fausse de 40 % et vous êtes en rupture. À qui la faute ? »**
Pas de recherche de coupable : d'abord sécuriser (stocks des autres sites, livraisons partielles, urgence fournisseur, priorisation des marchés). Ensuite analyser : erreur de prévision, délai mal paramétré, stock de sécurité inadapté ? Puis corriger le paramètre ou le processus, et le partager en S&OP. Le rôle de l'appro est aussi d'alerter tôt quand il voit un écart entre consommation réelle et prévision.

**« Vous gérez 300 articles. Comment priorisez-vous votre journée ? »**
Par exception, pas par liste. Le matin, les alertes (couverture sous le seuil, retards fournisseurs, réceptions bloquées en qualité), d'abord les articles A et les lancements, ensuite les commandes planifiées. C'est exactement ce qu'un bon outil doit faire remonter, et je sais le construire.

**« Votre fournisseur principal n'a plus de capacité pour Noël. »**
Je l'anticipe avec la revue charge/capacité : partager les prévisions de pic plusieurs mois avant, réserver de la capacité, constituer du stock en avance sur les articles critiques (en arbitrant le coût de stockage), et identifier une seconde source si le risque se répète. La pire option : découvrir le problème en novembre.

**« Mono-source ou double source ? »**
Double source sur les articles critiques et standardisables (réduction du risque, levier de négociation). Mono-source acceptée quand l'article est très spécifique (outillage dédié, savoir-faire rare), à condition de compenser par du stock de sécurité, un suivi rapproché et un plan de secours.

**« Un lot arrive non conforme et bloque la production. »**
Isoler le lot, mesurer l'impact sur les OF, chercher un stock alternatif (autre lot, autre site), demander une relivraison urgente, prévenir la planification. Ensuite : réclamation formelle, causes, et prise en compte dans la revue de performance du fournisseur.

**« Qu'est-ce qu'un bon niveau de stock ? »**
Ça n'existe pas dans l'absolu. C'est le niveau qui tient le taux de service visé pour chaque classe d'article, avec le moins de capital immobilisé et de risque de fin de vie. Il se calcule (stock de sécurité, couverture), puis se revoit quand la demande, les délais ou le cycle de vie changent.

**« Que fait un approvisionneur pendant un lancement ? »**
Il sécurise les articles nouveaux (premières commandes, validations qualité, délais souvent plus longs), aligne les réceptions sur le plan de production avant l'on-counter date, et surveille les risques de retard. C'est très précisément ce que suit ton outil 1 : appuie-toi dessus.

## 12. Questions pièges sur ton profil et ta carrière

**« On demande 3 ans d'expérience. Pourquoi vous plutôt qu'un approvisionneur confirmé ? »**
« Je n'ai pas ces 3 ans et je ne vais pas prétendre le contraire. Mais je connais déjà vos articles, vos sites, vos données et une partie de vos équipes : ce qu'un profil externe met six mois à apprendre. Et j'apporte ce qu'il n'aurait pas : la capacité à construire les outils de l'équipe. C'est le sens du format 60/40 que vous m'avez proposé. »

**« Vous êtes un profil data. Vous n'allez pas vous ennuyer dans l'opérationnel ? »**
« L'opérationnel, c'est là où se prennent les décisions que mes outils éclairent. Je veux comprendre de l'intérieur ce que vivent les utilisateurs de mes outils. Ce qui me motive, c'est d'être utile et de porter des sujets de bout en bout, et l'approvisionnement me donne les deux. »

**« Ingénieur Arts et Métiers et master en entrepreneuriat : vous allez partir monter votre startup ? »**
Réponse honnête : tu aimes créer et porter des projets (Gadz Cours Particuliers, Trezo), et tu as justement appris que le freelance et la création comportent une prise de risque qui ne te convient pas aujourd'hui (c'est dans ton profil). L'« esprit entrepreneur », tu veux l'exercer en interne : lancer des outils, améliorer des processus.

**« Vous faites aussi du freelance (Cogeco). Vous continuerez ? »**
La mission se termine en décembre 2026. Ce que tu en retiens : la relation client de bout en bout (devis, planning, livraison) et la prévision de trésorerie.

**« Avez-vous d'autres processus en cours ? »**
Réponds honnêtement, sans détailler ni bluffer. Par exemple : « Oui, j'ai d'autres échanges en cours, notamment en conseil, mais ce poste a un sens particulier pour moi parce que je connais déjà la Maison et que vous me l'avez proposé. » **À toi de décider** ce que tu veux dire sur tes priorités : c'est ta décision, pas la mienne.

**« Orléans, vous êtes prêt à vous y installer durablement ? »**
⚠️ Ton profil place la Suisse, puis Paris, puis Lyon en priorité, et Orléans n'y figure pas. **Prépare une réponse sincère** avant l'entretien. S'il te pose la question et que tu hésites, ça se verra.

**« Qu'attendez-vous en termes de salaire ? »**
43 000 – 46 000 € bruts annuels (fourchette de ton profil). Ajoute que tu es ouvert à en discuter selon le package et l'évolution du poste.

**« Votre plus grand défaut ? »**
Un vrai défaut relié au poste, avec ce que tu fais pour le corriger. Exemple possible si c'est vrai pour toi : tendance à vouloir tout construire toi-même, que tu corriges en impliquant tes utilisateurs plus tôt (cycle Dev / Test / Prod, retours des 50 utilisateurs). Choisis un exemple réel.

**« Racontez un échec. »** / **« Un conflit avec un collègue ou un manager. »**
Absent de ton profil : prépare deux histoires réelles (STAR, 1 minute chacune), avec ce que tu en as appris.

## 13. Questions sur tes outils (il les connaît)

**« Qui maintiendra vos outils si vous passez approvisionneur ? »**
Ils sont construits pour durer : cycle Dev / Test / Prod, accès et gouvernance gérés, données venant de SAP, SharePoint et Excel. Tu peux les documenter et former un relais. Le 60/40 te permet aussi d'en rester le référent pendant la transition. Propose-lui d'en parler concrètement.

**« Quelles sont les limites de votre outil ? »**
Honnêtement : il dépend de la qualité des données articles. Si une fiche article est fausse (classe ABC, statut), le besoin calculé l'est aussi. C'est précisément pour ça que tu as lancé l'outil 2 : une bonne réponse qui montre ta lucidité.

**« Qu'est-ce que vous construiriez en premier pour l'équipe appro ? »**
Une proposition qui découle de tes outils existants (à valider avec l'équipe, ne promets rien de figé) :
1. Un tableau de bord d'alertes : couverture sous le seuil, commandes en retard, réceptions bloquées en qualité.
2. Un suivi de la performance fournisseurs (OTIF, non-conformités), pour préparer les revues.
3. Une vue des risques de fin de vie, en croisant ton outil 2 avec les stocks et les commandes en cours.
Dis surtout : « Je commencerais par écouter l'équipe pour savoir ce qui lui fait perdre le plus de temps. »

## 14. Ta vision de la supply chain (questions ouvertes)

**« Quelle est votre vision de la supply chain de demain ? »** Choisis 2-3 idées, pas plus :
1. **La donnée fiable est la base.** L'IA et les outils de planification avancée ne valent rien si les données articles sont fausses. Ton outil 2 en est la preuve concrète.
2. **Planification collaborative avec les fournisseurs** : partager les prévisions plus tôt et plus finement, réserver la capacité, passer d'une relation transactionnelle à une relation de partenaires.
3. **Résilience** : depuis les pénuries de ces dernières années (verre, carton, composants), la supply chain arbitre plus entre efficacité et sécurité (double source, stocks stratégiques).
4. **Durabilité** : interdiction de détruire les invendus (loi AGEC), écoconception des emballages, réduction des surplus. Mieux dimensionner, c'est aussi moins gaspiller.
5. **L'IA comme assistant de l'approvisionneur** : détecter les anomalies, prioriser les alertes, préparer les revues. Tu utilises déjà MaIA, l'outil d'IA interne de LVMH, au quotidien : cite-le comme exemple concret.

**« Quelle est la spécificité de la supply chain du luxe ? »**
Le taux de service et l'image avant le coût ; beaucoup de lancements et d'éditions limitées (cycles de vie courts, composants spécifiques) ; une qualité irréprochable des articles de conditionnement ; des pics saisonniers marqués ; et une forte attention aux surplus et à leur devenir.

**« Si vous aviez une baguette magique pour améliorer notre supply chain ? »**
Reste humble et ancré dans ce que tu as vu : la fiabilité des données articles et la visibilité partagée des besoins entre sites et fournisseurs, puisque c'est ce sur quoi tu travailles. Ajoute : « Je le verrai mieux après quelques mois dans le métier. »

## 15. Ton plan pour les 90 premiers jours

- **J1-30 : apprendre.** Binôme avec un approvisionneur expérimenté, prise en main du portefeuille, rencontre des principaux fournisseurs et des interlocuteurs (planification, achats, qualité, production).
- **J30-60 : tenir le portefeuille.** Commandes et suivi en autonomie, première revue fournisseur, premiers irritants repérés.
- **J60-90 : améliorer.** Une première amélioration concrète d'outil ou de processus, validée avec l'équipe, et des objectifs fixés avec Nicolas Bouchet pour l'année.

## 16. Phrases clés à placer

- « Je calcule déjà les besoins : l'approvisionnement, c'est l'étape où ils deviennent des décisions. »
- « Des outils construits sans connaître le terrain restent des outils de bureau. »
- « Je n'ai pas encore fait X, voici comment je m'y prendrais. »
- « Dans le luxe, la rupture coûte plus cher que le stock, mais le surplus a aussi un coût, surtout en fin de vie. »
- « Je segmente : taux de service maximal sur les A et les lancements, couvertures serrées sur les C et les fins de vie. »
