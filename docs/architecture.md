# Architecture

Vue de très haut niveau, telle que la vit le client. Le détail de fonctionnement reste privé.

```mermaid
flowchart LR
    A["Veille<br/>les appels d'offres<br/>de votre métier"] --> B["Votre espace<br/>dossiers et pièces"]
    B --> C["Analyse<br/>ce que l'acheteur attend"]
    C --> D["Rédaction<br/>votre mémoire technique"]
    D --> E["Vérification<br/>avant toute remise"]
    E --> F["Remise<br/>mémoire et dépôt préparé"]
```

| Brique | Ce qu'elle apporte au client |
|---|---|
| **Veille** | Les appels d'offres ouverts de son métier, dans son rayon d'action. Assurée par [SignalAO](https://github.com/ThomasBabin/signalao), l'application sœur. |
| **Espace client** | Un dossier par appel d'offres ; ses pièces générales déposées une seule fois et réutilisées. |
| **Analyse** | Ce que l'acheteur exige, comment il note, ce qu'il faut fournir. |
| **Rédaction** | Un mémoire écrit avec ses documents et ses mots, qui répond à ce que l'acheteur a demandé. |
| **Vérification** | Aucun mémoire non validé ne lui est remis ; à défaut, Thomas reprend le dossier. |
| **Remise** | Le mémoire au format Word, les passages à relire, les pièces manquantes, l'offre et la candidature rassemblées. |

## Données des clients

- L'IA que nous employons ne s'entraîne pas sur vos données.
- Les données de l'application sont hébergées en Europe.
- Sur demande, les pièces d'un client sont supprimées passé un délai convenu avec lui.
