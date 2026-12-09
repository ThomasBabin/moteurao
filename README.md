# MoteurAO

**Pour les entreprises du BTP qui répondent aux appels d'offres publics : nous lisons le dossier de consultation, nous écrivons le mémoire technique sur la grille de l'acheteur, avec vos documents. Vous chiffrez, vous relisez, vous signez.**

> Ce dépôt est une vitrine. Le code source de l'application est privé et n'y figure pas.
> Tous droits réservés.

Je suis **Thomas Babin**, ingénieur de formation, entrepreneur et manager ; j'ai conçu MoteurAO et je le pilote.

> « J'interviens à l'intersection de la stratégie, des opérations et de la technologie pour structurer les organisations, améliorer leur performance et accompagner leur changement d'échelle. »

MoteurAO est un exemple concret de cette façon de travailler : un problème métier compris de près, une offre et un dispositif d'exploitation qui la tiennent, et la technologie qui les porte.

---

## En deux minutes, si vous dirigez une entreprise du BTP

Vous répondez à des appels d'offres publics, ou vous aimeriez en gagner davantage. Le chiffrage, c'est votre métier. Le mémoire technique, beaucoup de dirigeants le vivent comme un mal nécessaire, écrit entre deux chantiers, sur un dossier de plusieurs dizaines de pièces. Et c'est là que se perdent des points : un critère oublié, une pièce manquante, un plan qui ne suit pas celui que l'acheteur attendait.

MoteurAO prend en charge ce qui entoure votre chiffrage :

| Étape | Ce que vous recevez |
|---|---|
| **Veille** | Les appels d'offres ouverts de votre métier, dans votre rayon d'action ([SignalAO](https://github.com/ThomasBabin/signalao)). |
| **Analyse du dossier** | Ce que l'acheteur exige, comment il note, les pièces à fournir, les points de vigilance. |
| **Mémoire technique** | Un mémoire écrit avec vos documents (références, moyens, méthodes, CV) et avec vos mots, qui répond à ce que l'acheteur a demandé, là où il l'attend. |
| **Préparation du dépôt** | Les passages à relire et les pièces manquantes signalés, l'offre et la candidature rassemblées. |

Vous gardez la main sur ce qui vous appartient : le prix, la relecture, la signature. Deux façons de travailler : nous écrivons pour vous, ou votre équipe utilise l'application elle-même, ce qui convient aux bureaux d'études et aux entreprises qui répondent beaucoup.

Contact : thomas.babin@jbtengineering.fr · [LinkedIn](https://www.linkedin.com/in/thomasbabin/)

![Dossier d'une consultation dans MoteurAO](images/moteurao-dossier-consultation-demo.png)
*Le dossier d'un appel d'offres (données de démonstration) : les fichiers remis par l'acheteur, ceux de l'entreprise et le dépôt du mémoire final ; nom de l'acheteur et commune masqués.*

## Repères

| Date | Ce que l'application sait faire |
|---|---|
| Mars 2025 | Premiers pas de MoteurAO |
| Février 2026 | Mise en service de la solution actuelle |
| Juin 2026 | Offre dédiée aux petites entreprises |
| Été 2026 | Atelier de développement, équipe d'agents, journal des décisions et des incidents |
| Septembre 2026 | Dossier complet, mémoire et pièces administratives, préparé et déposé pour une entreprise de travaux |
| Novembre 2026 | Contrôle qualité bloquant : aucun mémoire non validé ne part chez le client |
| 9 décembre 2026 | 155 mémoires produits ([les chiffres](#les-chiffres)) |

## Le problème

Pour une PME du bâtiment, la commande publique est une source d'activité régulière. Mais répondre coûte cher :

- **le dossier est long** : règlement de consultation, cahier des clauses techniques, cahier des clauses administratives, bordereau de prix, plans, annexes. Les exigences sont dispersées entre les pièces ;
- **le mémoire technique pèse lourd dans la note** (60 % contre 40 % pour le prix, sur certains dossiers), et l'acheteur le note critère par critère, dans l'ordre qu'il a fixé ;
- **le temps manque** : dans une petite entreprise, c'est souvent le dirigeant qui répond lui-même, entre deux chantiers. Dans une plus grande, un bureau d'études ou un chiffreur répond beaucoup pour gagner une partie seulement : chaque mémoire perdu est du temps perdu.

Un modèle de mémoire réutilisé d'un dossier à l'autre ne règle rien : il ne suit ni le plan, ni les critères, ni le vocabulaire de l'acheteur. La bonne question est :

**« Qu'attend cet acheteur, pour ce lot, et comment cette entreprise y répond-elle avec ce qu'elle a réellement fait ? »**

## Ce que vit le client

1. **Il dépose** le dossier de l'appel d'offres et ses propres pièces (références, moyens, qualifications, CV). Ses pièces générales ne se déposent qu'une fois.
2. **Il voit ce que l'acheteur attend** : les critères de notation, les exigences, les pièces à fournir.
3. **Il reçoit son mémoire technique**, au format Word pour le reprendre, écrit avec ses documents et ses mots. Il est relu contre ses pièces ; ce qu'aucune pièce ne donne lui est signalé, à compléter.
4. **Il ne reçoit qu'un mémoire vérifié** : si la vérification n'est pas concluante, je reprends le dossier et le client est prévenu du délai.
5. **Il prépare son dépôt** : passages à relire, pièces manquantes, offre et candidature rassemblées. Il relit, il signe, il dépose.

Vue d'ensemble : [docs/architecture.md](docs/architecture.md).

![Sommaire d'un pré-mémoire technique](images/moteurao-prememoire-sommaire-demo.png)
*Un pré-mémoire technique (données de démonstration) : les pièces du dossier sur lesquelles il s'appuie, puis son sommaire par parties, contenu et pages ; nom de l'acheteur masqué.*

## Les chiffres

Mesurés le **9 décembre 2026**, hors comptes d'essai et de démonstration sauf mention contraire.

| | |
|---|---|
| Mémoires produits | 155 |
| Documents déposés par les entreprises | 3 004 |
| Mémoires produits depuis la mise en place du contrôle bloquant, le 14 novembre 2026 (essais compris) | 22, dont 21 remis après vérification et 1 retenu |

![Synthèse d'un pré-mémoire technique](images/moteurao-prememoire-synthese-demo.png)
*La synthèse d'un pré-mémoire (données de démonstration) : parti du groupement, lecture du besoin, hypothèses critiques et décision associée ; acheteur, référence, montant et un nom masqués.*

## Ce que ce projet démontre

**Stratégie : partir de l'usage du client.** Les cibles sont fixées par l'usage : le dirigeant qui répond lui-même, et l'entreprise dotée d'un bureau d'études qui répond beaucoup. Pour le premier, l'enjeu est la note et le temps pris au chantier ; pour le second, le temps passé par marché gagné. Une entreprise qui gagne déjà des marchés reste une cible : un bureau d'études qui en gagne un sur dix, comme l'a dit l'un d'eux, écrit neuf mémoires sur dix pour rien. L'offre se décide sur ce que le client reçoit, un mémoire prêt à signer, et non sur l'outil.

**Opérations : une qualité tenue par des règles écrites, pas par la bonne volonté.** Rien de non validé ne part chez le client. Les données des clients ne servent à entraîner aucune IA. Chaque décision et chaque incident sont consignés avec leur motif ([décisions](docs/decisions.md)).

**Technologie : construire, et faire construire.** L'application est développée par des agents d'IA que je pilote, selon la même organisation et la même méthode que [SignalAO](https://github.com/ThomasBabin/signalao) ([organisation : diriger une équipe d'agents](https://github.com/ThomasBabin/signalao/blob/main/docs/organisation.md), [méthode](docs/methode.md)).

![Page d'accueil de MoteurAO](images/moteurao-accueil-pieges-dce.png)
*La page d'accueil publique de MoteurAO : les pièges d'un dossier de consultation, et un test en 5 questions pour évaluer son risque.*

## Pour aller plus loin

- [Architecture](docs/architecture.md) : les grandes briques, vues du client.
- [Décisions](docs/decisions.md) : cinq choix et leur motif.
- [Méthode](docs/methode.md) : ce qui est propre à MoteurAO ; le reste est commun avec SignalAO.
- **[Organisation : diriger une équipe d'agents](https://github.com/ThomasBabin/signalao/blob/main/docs/organisation.md)**, sur la vitrine SignalAO.

## À propos

Je préside JBT Engineering, l'entreprise que j'ai fondée, qui développe des solutions d'IA et d'automatisation appliquées aux processus métiers.

MoteurAO est une activité de JBT Engineering. Ses clients sont les entreprises du bâtiment et les bureaux d'études qui répondent aux appels d'offres publics. [SignalAO](https://github.com/ThomasBabin/signalao) en est le canal de prospection et la veille : il repère, pour chaque entreprise, les appels d'offres ouverts qui correspondent à son métier.

Contact : thomas.babin@jbtengineering.fr · [LinkedIn](https://www.linkedin.com/in/thomasbabin/)

---

© 2026 Thomas Babin, JBT Engineering. Tous droits réservés. Aucune licence n'est accordée sur le contenu de ce dépôt.
