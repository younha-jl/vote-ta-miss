# Vote pour ta miss

Application web mobile pour suivre l’élection Miss France 2027 entre amies : noter les passages, voter pour les candidates, saisir les résultats annoncés et comparer les pronostics pendant une soirée partagée.

**Application en ligne :** https://vote-ta-miss.vercel.app  
**État décrit dans Claude :** dernière version publiée et vérifiée le 9 décembre 2026.

## Fonctionnalités

- Application web progressive installable sur téléphone (PWA), avec navigation en cinq onglets.
- 31 candidates décrites par leur titre régional. Les fiches affichent l’âge, la ville et le métier lorsque ces informations sont disponibles.
- Notes par passage : costumes régionaux, tenues de créateurs, maillot de bain, robe de soirée et prise de parole.
- Pronostics pour les 12 demi-finalistes, les 5 finalistes et le podium dans l’ordre.
- Création ou rejoint d’une soirée avec un code, synchronisation des votes et classement entre participantes.
- Fermeture des votes par l’organisatrice au moment de l’annonce des résultats.
- Espace Papotage privé à la soirée, avec réactions rapides et messages texte.
- Interface rose, thèmes clair et sombre, commandes adaptées au tactile et respect des zones sûres iPhone.

## Règles de points

Les règles actuellement inscrites dans l’application sont celles proposées pendant la conversation :

- 10 points par demi-finaliste trouvée parmi les 12 pronostiquées.
- 20 points par finaliste trouvée parmi les 5 pronostiquées.
- Top 3 : 30 points pour une candidate à la bonne place, 10 points si elle est dans le podium mais à une autre place.
- Un podium exact gagne la soirée ; sinon, le meilleur total l’emporte.
- Les notes des passages servent au classement personnel et ne donnent pas de points.

Le nombre de demi-finalistes en 2027 était inconnu au moment de la conversation ; le choix de 12 était une hypothèse basée sur l’édition précédente.

## Candidates et sources

La conversation Claude indique que les informations des 31 candidates ont été recoupées à partir de ces sources :

- [Pronomiss — candidates Miss France 2027](https://pronomiss.com/candidates-miss-france-2027/)
- [Physique de Rêve — candidates Miss France 2027](https://physiquedereve.fr/miss-france-2027-candidates/) (source utilisée pour les métiers)
- [Orange / Purepeople — portraits des candidates](https://divertissements.orange.fr/tv/actu-people/miss-france-2027-photos-et-portraits-des-candidates-en-lice-pour-succeder-a-hinaupoko-deveze-CNT000002rMLHl.html)
- [Galerie des photos officielles](https://www.ozap.com/diapo/miss-france-2027-decouvrez-les-photos-officielles-des-31-candidates/658086)

Les noms sont retirés des fiches à la demande de la propriétaire du projet : les candidates sont présentées par leur titre régional. Aucune photo n’est incluse ou publiée, faute de licence de réutilisation confirmée. Les cartes renvoient à la galerie officielle. La conversation signalait deux villes laissées vides à cause de sources contradictoires (Miss Midi-Pyrénées et Miss Tahiti) et une variation « Clara/Carla Rachail » pour Miss Midi-Pyrénées.

## Architecture

- `index.html` : interface, données de présentation des candidates et logique du jeu.
- `manifest.webmanifest` : métadonnées d’installation de la PWA.
- `sw.js` : service worker.
- `icons/` : icônes de l’application.
- `vercel.json` : en-têtes HTTP de cache.
- Supabase : stockage et fonctions serveur utilisés par les soirées, les votes et Papotage. Le code client utilise une clé publique `anon`; les secrets serveur et migrations Supabase ne sont pas présents dans ce dossier.

Le client interroge Supabase via les fonctions RPC. La conversation rapporte que Papotage a été vérifié avec un test temporaire ensuite supprimé : réception des messages par une autre participante, limitation à un message toutes les deux secondes, validation des messages vides ou de plus de 300 caractères, contrôle de l’identité de l’expéditrice et suppression réservée à l’organisatrice. La conversation a aussi signalé un risque de fonctions serveur en double après une opération interrompue ; l’état actuel de la base n’a pas été vérifié dans ce dépôt.

## Mise en route

Le projet est une page statique sans étape de compilation.

```sh
python3 -m http.server 8000
```

Ouvrir ensuite http://localhost:8000. Les fonctionnalités partagées nécessitent une connexion au projet Supabase configuré.

## Déploiement

Le site est servi par Vercel. Le dossier `.vercel/` contient des identifiants de liaison au projet et reste exclu du dépôt par `.gitignore`. Le dépôt source est [younha-jl/vote-ta-miss](https://github.com/younha-jl/vote-ta-miss) sur GitHub, en privé. La branche principale est `main`.

## Historique des dernières modifications rapportées

Le 9 décembre 2026, la version publiée comprenait les réactions rapides de Papotage, les commandes de passage du Défilé fixées en haut et des textes simplifiés. Une correction publiée ensuite a réduit l’espace sous la bannière rose, compacté les boutons de passage, supprimé les barres de défilement visibles et conservé les commandes sous la barre d’état de l’iPhone. Aucune photo n’a été publiée et le logo est resté inchangé.

## Utilisation des images

Les portraits officiels sont indiqués comme tous droits réservés dans la conversation Claude. Ne pas copier une photo simplement parce qu’elle est visible publiquement. Obtenir une autorisation écrite ou faire examiner l’intégration des publications sociales avant d’ajouter des portraits.
