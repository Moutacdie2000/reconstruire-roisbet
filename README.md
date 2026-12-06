# Reconstruire RoisBet

**La refonte d'une plateforme de paris sportifs en production (2026) : interfaces, architecture, DevOps.**

RoisBet est une plateforme de paris sportifs pour le Cameroun, reconstruite depuis janvier 2026 et en production aujourd'hui. Elle vend en boutique, au guichet, sur des bornes en libre-service et en ligne, avec un seul portefeuille et des cotes qui bougent en continu.

Ce dépôt est une vitrine : il présente la partie visible du projet (interfaces, schémas d'architecture, récit de la série « Reconstruire RoisBet » en 21 épisodes). Le code source est privé et propriétaire ; il n'est pas publié ici.

## Mon rôle

**Jordan NOUMABEU MOUTACDIE, Ingénieur DevOps et Développeur Full-stack.**

- DevOps et production : j'ai mené l'infrastructure de Docker Compose à Kubernetes, j'ai écrit le chart Helm et je déploie et exploite la plateforme en production sur Amazon EKS.
- Développement full-stack : j'ai contribué aux services back-end et aux interfaces du produit.
- Le produit est construit en équipe.

## Architecture (vue d'ensemble)

- 12 services back-end Node.js / NestJS, découpés par domaine : authentification, portefeuille, tickets, cotes, pare-feu des paris, promotions, support, etc.
- 8 interfaces Next.js : back-office, caisse (POS), bornes, écran TV de salle, site joueur, espace partenaires, console de support, codes de réservation.
- Une base PostgreSQL par service, RabbitMQ pour les événements, Redis pour le cache, Socket.IO pour le temps réel, gRPC vers le pare-feu des paris.
- Docker Compose et Traefik au départ, puis un chart Helm unique sur Amazon EKS ; pipelines GitHub Actions pour l'intégration et le déploiement continus.

```mermaid
flowchart LR
    subgraph Interfaces["Interfaces Next.js"]
        BO["Back-office"]
        POS["Caisse POS"]
        KIO["Bornes"]
        TV["Écran TV de salle"]
        WEB["Site joueur"]
        PAR["Espace partenaires"]
        SUP["Console support"]
    end
    EDGE["Traefik, derrière Cloudflare"]
    subgraph Services["Services NestJS par domaine"]
        AUTH["Authentification"]
        WAL["Portefeuille"]
        TIC["Tickets"]
        ODD["Cotes"]
        FW["Pare-feu des paris"]
        PRO["Promotions"]
        SPT["Support"]
    end
    MQ[("RabbitMQ")]
    RD[("Redis")]
    PG[("PostgreSQL, une base par service")]
    WS["Socket.IO, temps réel"]
    Interfaces --> EDGE --> Services
    Services --> MQ
    Services --> RD
    Services --> PG
    TIC -- gRPC --> FW
    WS --> Interfaces
    Services --> WS
    subgraph Livraison["Livraison"]
        GHA["GitHub Actions"]
        HELM["Chart Helm"]
        EKS["Amazon EKS"]
    end
    GHA --> HELM --> EKS
```

Le détail de cette trajectoire (de Compose à Kubernetes) est dans l'[épisode 1](episodes/ep01.md).

## Les épisodes

La série raconte le chantier après coup, épisode par épisode. Chaque épisode a sa page avec le post et le média.

| N° | Aperçu | Titre | Période | Média |
|---|---|---|---|---|
| 0 | <a href="episodes/ep00.md"><img src="media/posters/ep00.jpg" width="90" alt="Épisode 0"></a> | [Bande-annonce](episodes/ep00.md) | Janvier → décembre 2026 | [Vidéo (MP4)](media/video/ep00-trailer-4x5.mp4) |
| 1 | <a href="episodes/ep01.md"><img src="media/posters/ep01.jpg" width="90" alt="Épisode 1"></a> | [L'architecture](episodes/ep01.md) | Janvier → décembre 2026 | [Carrousel (PDF)](media/pdf/ep01-architecture.pdf) |
| 2 | <a href="episodes/ep02.md"><img src="media/posters/ep02.jpg" width="90" alt="Épisode 2"></a> | [Les cotes en temps réel](episodes/ep02.md) | Septembre → octobre 2026 | [Vidéo (MP4)](media/video/ep02-cotes-temps-reel-4x5.mp4) |
| 3 | <a href="episodes/ep03.md"><img src="media/posters/ep03.jpg" width="90" alt="Épisode 3"></a> | [Rôles et sécurité](episodes/ep03.md) | Septembre 2026 | [Image](media/images/ep03.webp) |
| 4 | <a href="episodes/ep04.md"><img src="media/posters/ep04.jpg" width="90" alt="Épisode 4"></a> | [Le back-office : piloter un réseau de points de vente](episodes/ep04.md) | Octobre → novembre 2026 | [Vidéo (MP4)](media/video/ep04-back-office-4x5.mp4) |
| 5 | <a href="episodes/ep05.md"><img src="media/posters/ep05.jpg" width="90" alt="Épisode 5"></a> | [Le portefeuille : « Ne jamais perdre 1 franc »](episodes/ep05.md) | Août → novembre 2026 | [Carrousel (PDF)](media/pdf/ep05-portefeuille.pdf) |
| 6 | <a href="episodes/ep06.md"><img src="media/posters/ep06.jpg" width="90" alt="Épisode 6"></a> | [Du coupon au ticket](episodes/ep06.md) | Septembre → décembre 2026 | [Vidéo (MP4)](media/video/ep06-coupon-ticket-4x5-li.mp4) |
| 7 | <a href="episodes/ep07.md"><img src="media/posters/ep07.jpg" width="90" alt="Épisode 7"></a> | [La caisse des points de vente](episodes/ep07.md) | Octobre → novembre 2026 | [Vidéo (MP4)](media/video/ep07-caisse-pos-4x5-li.mp4) |
| 8 | <a href="episodes/ep08.md"><img src="media/posters/ep08.jpg" width="90" alt="Épisode 8"></a> | [Les bornes en libre-service](episodes/ep08.md) | Juin → novembre 2026 | [Vidéo (MP4)](media/video/ep08-bornes-4x5.mp4) |
| 9 | <a href="episodes/ep09.md"><img src="media/posters/ep09.jpg" width="90" alt="Épisode 9"></a> | [Du téléphone au guichet : le code de réservation](episodes/ep09.md) | Août → décembre 2026 | [Vidéo (MP4)](media/video/ep09-code-reservation-4x5.mp4) |
| 10 | <a href="episodes/ep10.md"><img src="media/posters/ep10.jpg" width="90" alt="Épisode 10"></a> | [L'écran TV de salle](episodes/ep10.md) | Octobre 2026 | [Vidéo (MP4)](media/video/ep10-ecran-tv-4x5.mp4) |
| 11 | <a href="episodes/ep11.md"><img src="media/posters/ep11.jpg" width="90" alt="Épisode 11"></a> | [Le pare-feu des paris](episodes/ep11.md) | Octobre → décembre 2026 | [Carrousel (PDF)](media/pdf/ep11-pare-feu.pdf) |
| 12 | <a href="episodes/ep12.md"><img src="media/posters/ep12.jpg" width="90" alt="Épisode 12"></a> | [Mobile Money : dépôts et retraits](episodes/ep12.md) | Octobre → novembre 2026 | [Vidéo (MP4)](media/video/ep12-mobile-money-4x5.mp4) |
| 13 | <a href="episodes/ep13.md"><img src="media/posters/ep13.jpg" width="90" alt="Épisode 13"></a> | [Le site joueur sur mobile](episodes/ep13.md) | Octobre → décembre 2026 | [Vidéo (MP4)](media/video/ep13-site-mobile-9x16.mp4) |
| 14 | <a href="episodes/ep14.md"><img src="media/posters/ep14.jpg" width="90" alt="Épisode 14"></a> | [Fidélité, codes promo, parrainage, rechargement](episodes/ep14.md) | Novembre → décembre 2026 | [Carrousel (PDF)](media/pdf/ep14-fidelite-promo.pdf) |
| 15 | <a href="episodes/ep15.md"><img src="media/posters/ep15.jpg" width="90" alt="Épisode 15"></a> | [L'espace partenaires : chacun voit sa commission](episodes/ep15.md) | Novembre 2026 | [Image](media/images/ep15.webp) |
| 16 | <a href="episodes/ep16.md"><img src="media/posters/ep16.jpg" width="90" alt="Épisode 16"></a> | [Le support : WhatsApp, appel dans l'app, écran du joueur en direct](episodes/ep16.md) | Novembre → décembre 2026 | [Vidéo (MP4)](media/video/ep16-support-4x5.mp4) |
| 17 | <a href="episodes/ep17.md"><img src="media/posters/ep17.jpg" width="90" alt="Épisode 17"></a> | [Comment je livre et j'exploite](episodes/ep17.md) | Janvier → décembre 2026 | [Carrousel (PDF)](media/pdf/ep17-mise-en-prod.pdf) |
| 18 | <a href="episodes/ep18.md"><img src="media/posters/ep18.jpg" width="90" alt="Épisode 18"></a> | [Le bug du fuseau horaire caché dans cinq services](episodes/ep18.md) | Septembre 2026 | [Image](media/images/ep18.webp) |
| 19 | <a href="episodes/ep19.md"><img src="media/posters/ep19.jpg" width="90" alt="Épisode 19"></a> | [Bilan](episodes/ep19.md) | Janvier → décembre 2026 | [Vidéo (MP4)](media/video/ep19-bilan-4x5-v2.mp4) |
| 20 | <a href="episodes/ep20.md"><img src="media/posters/ep20.jpg" width="90" alt="Épisode 20"></a> | [Piloter le chantier avec des agents IA](episodes/ep20.md) | Mai → décembre 2026 | [Vidéo (MP4)](media/video/ep20-agents-ia-4x5.mp4) |

## Preuves

### Contributions dans les dépôts privés

La page Contributeurs de GitHub de chaque dépôt, en entier, nommée par sa fonction : l'historique des commits du dépôt et ma carte (commits, lignes, rang) ; les autres contributeurs sont floutés. La page Contributeurs de GitHub ne compte que les commits de la branche principale de chaque dépôt (travail fusionné, commits de fusion exclus) : ces chiffres sont donc inférieurs à mon total global de plus de 5 300 commits sur l'ensemble des branches.

**24 dépôts, 3 487 commits sur les branches principales, n°1 sur 11.**

| Élément | Type | Commits | Rang |
|---|---|---:|---:|
| Back-office | Interface | 1 219 | n°1 |
| Caisse POS | Interface | 356 | n°1 |
| Tickets et paris | Service | 336 | n°1 |
| Cotes (fournisseurs) | Service | 324 | n°3 |
| Portefeuille | Service | 303 | n°1 |
| Authentification et droits | Service | 201 | n°1 |
| Site joueur | Interface | 196 | n°2 |
| Poste parieur et codes de réservation | Interface | 123 | n°1 |
| Promotions et fidélité | Service | 71 | n°1 |
| Pare-feu des paris | Service | 57 | n°2 |
| Bibliothèques partagées | Outillage | 49 | n°2 |
| Espace partenaires | Interface | 35 | n°1 |
| Bornes et terminal | Interface | 35 | n°3 |
| Support (service) | Service | 34 | n°2 |
| Contenu | Service | 33 | n°1 |
| Diffusion | Service | 25 | n°1 |
| Audit | Service | 24 | n°1 |
| Console support | Interface | 23 | n°2 |
| Infrastructure et déploiement | Outillage | 18 | n°3 |
| Écran TV de salle | Interface | 9 | n°3 |
| Scripts d’exploitation | Outillage | 9 | n°5 |
| Espace de travail de la plateforme | Outillage | 3 | n°2 |
| Kiosque | Interface | 2 | n°4 |
| Terminal (ancienne version) | Interface | 2 | n°5 |

<table>
<tr>
<td align="center" width="50%"><a href="media/github/pages/back-office.webp"><img src="media/github/pages/back-office.webp" width="420" alt="Page Contributeurs GitHub, Back-office : 1 219 commits, n°1"></a><br><b>Back-office</b><br>Interface · 1 219 commits · n°1</td>
<td align="center" width="50%"><a href="media/github/pages/caisse-pos.webp"><img src="media/github/pages/caisse-pos.webp" width="420" alt="Page Contributeurs GitHub, Caisse POS : 356 commits, n°1"></a><br><b>Caisse POS</b><br>Interface · 356 commits · n°1</td>
</tr>
<tr>
<td align="center" width="50%"><a href="media/github/pages/tickets-paris.webp"><img src="media/github/pages/tickets-paris.webp" width="420" alt="Page Contributeurs GitHub, Tickets et paris : 336 commits, n°1"></a><br><b>Tickets et paris</b><br>Service · 336 commits · n°1</td>
<td align="center" width="50%"><a href="media/github/pages/cotes.webp"><img src="media/github/pages/cotes.webp" width="420" alt="Page Contributeurs GitHub, Cotes (fournisseurs) : 324 commits, n°3"></a><br><b>Cotes (fournisseurs)</b><br>Service · 324 commits · n°3</td>
</tr>
<tr>
<td align="center" width="50%"><a href="media/github/pages/portefeuille.webp"><img src="media/github/pages/portefeuille.webp" width="420" alt="Page Contributeurs GitHub, Portefeuille : 303 commits, n°1"></a><br><b>Portefeuille</b><br>Service · 303 commits · n°1</td>
<td align="center" width="50%"><a href="media/github/pages/authentification.webp"><img src="media/github/pages/authentification.webp" width="420" alt="Page Contributeurs GitHub, Authentification et droits : 201 commits, n°1"></a><br><b>Authentification et droits</b><br>Service · 201 commits · n°1</td>
</tr>
<tr>
<td align="center" width="50%"><a href="media/github/pages/site-joueur.webp"><img src="media/github/pages/site-joueur.webp" width="420" alt="Page Contributeurs GitHub, Site joueur : 196 commits, n°2"></a><br><b>Site joueur</b><br>Interface · 196 commits · n°2</td>
<td align="center" width="50%"><a href="media/github/pages/poste-parieur.webp"><img src="media/github/pages/poste-parieur.webp" width="420" alt="Page Contributeurs GitHub, Poste parieur et codes de réservation : 123 commits, n°1"></a><br><b>Poste parieur et codes de réservation</b><br>Interface · 123 commits · n°1</td>
</tr>
<tr>
<td align="center" width="50%"><a href="media/github/pages/promotions.webp"><img src="media/github/pages/promotions.webp" width="420" alt="Page Contributeurs GitHub, Promotions et fidélité : 71 commits, n°1"></a><br><b>Promotions et fidélité</b><br>Service · 71 commits · n°1</td>
<td align="center" width="50%"><a href="media/github/pages/pare-feu.webp"><img src="media/github/pages/pare-feu.webp" width="420" alt="Page Contributeurs GitHub, Pare-feu des paris : 57 commits, n°2"></a><br><b>Pare-feu des paris</b><br>Service · 57 commits · n°2</td>
</tr>
<tr>
<td align="center" width="50%"><a href="media/github/pages/bibliotheques.webp"><img src="media/github/pages/bibliotheques.webp" width="420" alt="Page Contributeurs GitHub, Bibliothèques partagées : 49 commits, n°2"></a><br><b>Bibliothèques partagées</b><br>Outillage · 49 commits · n°2</td>
<td align="center" width="50%"><a href="media/github/pages/espace-partenaires.webp"><img src="media/github/pages/espace-partenaires.webp" width="420" alt="Page Contributeurs GitHub, Espace partenaires : 35 commits, n°1"></a><br><b>Espace partenaires</b><br>Interface · 35 commits · n°1</td>
</tr>
<tr>
<td align="center" width="50%"><a href="media/github/pages/bornes.webp"><img src="media/github/pages/bornes.webp" width="420" alt="Page Contributeurs GitHub, Bornes et terminal : 35 commits, n°3"></a><br><b>Bornes et terminal</b><br>Interface · 35 commits · n°3</td>
<td align="center" width="50%"><a href="media/github/pages/support-service.webp"><img src="media/github/pages/support-service.webp" width="420" alt="Page Contributeurs GitHub, Support (service) : 34 commits, n°2"></a><br><b>Support (service)</b><br>Service · 34 commits · n°2</td>
</tr>
<tr>
<td align="center" width="50%"><a href="media/github/pages/contenu.webp"><img src="media/github/pages/contenu.webp" width="420" alt="Page Contributeurs GitHub, Contenu : 33 commits, n°1"></a><br><b>Contenu</b><br>Service · 33 commits · n°1</td>
<td align="center" width="50%"><a href="media/github/pages/diffusion.webp"><img src="media/github/pages/diffusion.webp" width="420" alt="Page Contributeurs GitHub, Diffusion : 25 commits, n°1"></a><br><b>Diffusion</b><br>Service · 25 commits · n°1</td>
</tr>
<tr>
<td align="center" width="50%"><a href="media/github/pages/audit.webp"><img src="media/github/pages/audit.webp" width="420" alt="Page Contributeurs GitHub, Audit : 24 commits, n°1"></a><br><b>Audit</b><br>Service · 24 commits · n°1</td>
<td align="center" width="50%"><a href="media/github/pages/console-support.webp"><img src="media/github/pages/console-support.webp" width="420" alt="Page Contributeurs GitHub, Console support : 23 commits, n°2"></a><br><b>Console support</b><br>Interface · 23 commits · n°2</td>
</tr>
<tr>
<td align="center" width="50%"><a href="media/github/pages/infrastructure.webp"><img src="media/github/pages/infrastructure.webp" width="420" alt="Page Contributeurs GitHub, Infrastructure et déploiement : 18 commits, n°3"></a><br><b>Infrastructure et déploiement</b><br>Outillage · 18 commits · n°3</td>
<td align="center" width="50%"><a href="media/github/pages/ecran-tv.webp"><img src="media/github/pages/ecran-tv.webp" width="420" alt="Page Contributeurs GitHub, Écran TV de salle : 9 commits, n°3"></a><br><b>Écran TV de salle</b><br>Interface · 9 commits · n°3</td>
</tr>
<tr>
<td align="center" width="50%"><a href="media/github/pages/scripts.webp"><img src="media/github/pages/scripts.webp" width="420" alt="Page Contributeurs GitHub, Scripts d’exploitation : 9 commits, n°5"></a><br><b>Scripts d’exploitation</b><br>Outillage · 9 commits · n°5</td>
<td align="center" width="50%"><a href="media/github/pages/workspace.webp"><img src="media/github/pages/workspace.webp" width="420" alt="Page Contributeurs GitHub, Espace de travail de la plateforme : 3 commits, n°2"></a><br><b>Espace de travail de la plateforme</b><br>Outillage · 3 commits · n°2</td>
</tr>
<tr>
<td align="center" width="50%"><a href="media/github/pages/kiosque.webp"><img src="media/github/pages/kiosque.webp" width="420" alt="Page Contributeurs GitHub, Kiosque : 2 commits, n°4"></a><br><b>Kiosque</b><br>Interface · 2 commits · n°4</td>
<td align="center" width="50%"><a href="media/github/pages/terminal-ancien.webp"><img src="media/github/pages/terminal-ancien.webp" width="420" alt="Page Contributeurs GitHub, Terminal (ancienne version) : 2 commits, n°5"></a><br><b>Terminal (ancienne version)</b><br>Interface · 2 commits · n°5</td>
</tr>
</table>

### Graphe de contributions 2026

Chiffres relevés via l'API GitHub au 06/12/2026 : **10 565 contributions en 2026, dont 10 250 dans des dépôts privés**. Le code étant privé, ces captures sont la trace publique de l'activité.

![Contributions 2026](media/github/02-contributions-2026.png)

![Activité par mois](media/github/03-activite-par-mois.png)

Version en ligne, avec les vidéos intégrées : [moutacdie2000.github.io/roisbet.html](https://moutacdie2000.github.io/roisbet.html).

## Contact

- Portfolio : [moutacdie2000.github.io](https://moutacdie2000.github.io/)
- GitHub : [Moutacdie2000](https://github.com/Moutacdie2000)
- LinkedIn : [jordan-noumabeu-moutacdie](https://www.linkedin.com/in/jordan-noumabeu-moutacdie)
- E-mail : [jordannoumabeu1@gmail.com](mailto:jordannoumabeu1@gmail.com)

## Licence

Tous droits réservés sur les médias et les textes, voir [LICENSE](LICENSE).

## In English

**Rebuilding RoisBet** is a showcase of the visible parts of a sports betting platform for Cameroon, rebuilt since January 2026 and live in production. Jordan Noumabeu Moutacdie, DevOps Engineer and Full-stack Developer, ran the DevOps side and operates the production on Amazon EKS; the product itself was built as a team. The platform runs 12 NestJS back-end services and 8 Next.js interfaces (back office, point-of-sale till, kiosks, in-venue TV screen, player site, partner area, support console), on RabbitMQ, Redis, one PostgreSQL database per service, Socket.IO and gRPC to the betting firewall, delivered with GitHub Actions and a single Helm chart. The source code is private; this repository contains the 21-episode series (texts in French), media and architecture overview. Live version: https://moutacdie2000.github.io/roisbet.html
