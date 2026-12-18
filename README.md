# Vote pour ta miss
 
Application web mobile pour suivre l’élection Miss France 2027 entre amies : noter les passages, voter pour les candidates, saisir les résultats annoncés et comparer les pronostics pendant une soirée partagée.
 
**Application en ligne :** https://vote-ta-miss.vercel.app  
**État :** dernière version publiée et vérifiée le 9 décembre 2026.
 
## Projet et rôle
 
Projet personnel de Younha Jean-Louis : idée, règles du jeu, choix produit et UX, pilotage du développement avec un assistant IA de code, mise en ligne.
 
Choix UX principaux :
 
- **Friction minimale** : un prénom suffit pour créer une soirée et partager un code. Pas de compte, pas d’app à télécharger.
- **Calé sur le direct** : chaque étape du jeu suit un moment de l’émission ; l’organisatrice saisit les annonces, ce qui ferme les votes.
- **Respect des candidates** : présentées par leur titre régional, sans aucune photo.
 
## Fonctionnalités
 
- Application web progressive installable sur téléphone (PWA), avec navigation en cinq onglets.
- 31 candidates présentées par leur titre régional. Les fiches affichent l’âge, la ville et le métier lorsque ces informations sont disponibles.
- Notes par passage : costumes régionaux, tenues de créateurs, maillot de bain, robe de soirée et prise de parole.
- Pronostics pour les 12 demi-finalistes, les 5 finalistes et le podium dans l’ordre.
- Création d’une soirée, ou accès à une soirée existante avec un code ; synchronisation des votes et classement entre participantes.
- Fermeture des votes par l’organisatrice au moment de l’annonce des résultats.
- Espace Papotage privé à la soirée, avec réactions rapides et messages texte.
- Interface rose, thèmes clair et sombre, commandes adaptées au tactile et respect des zones sûres de l’iPhone.
 
## Règles de points
 
- 10 points par demi-finaliste trouvée parmi les 12 pronostiquées.
- 20 points par finaliste trouvée parmi les 5 pronostiquées.
- Top 3 : 30 points pour une candidate à la bonne place, 10 points si elle est dans le podium mais à une autre place.
- Un podium exact gagne la soirée ; sinon, le meilleur total l’emporte.
- Les notes des passages servent au classement personnel et ne donnent pas de points.
 
## Candidates et sources
 
Les informations des 31 candidates ont été recoupées à partir de ces sources :
 
- [Pronomiss — candidates Miss France 2027](https://pronomiss.com/candidates-miss-france-2027/)
- [Physique de Rêve — candidates Miss France 2027](https://physiquedereve.fr/miss-france-2027-candidates/) (source utilisée pour les métiers)
- [Orange / Purepeople — portraits des candidates](https://divertissements.orange.fr/tv/actu-people/miss-france-2027-photos-et-portraits-des-candidates-en-lice-pour-succeder-a-hinaupoko-deveze-CNT000002rMLHl.html)
- [Galerie des photos officielles](https://www.ozap.com/diapo/miss-france-2027-decouvrez-les-photos-officielles-des-31-candidates/658086)
## Utilisation des images
 
Aucune photo n’est incluse ou publiée, faute de licence de réutilisation confirmée.
 
## Architecture
 
- `index.html` : interface, données de présentation des candidates et logique du jeu.
- `manifest.webmanifest` : métadonnées d’installation de la PWA.
- `sw.js` : service worker.
- `icons/` : icônes de l’application.
- `vercel.json` : en-têtes HTTP de cache.
- Supabase : stockage et fonctions serveur utilisés par les soirées, les votes et Papotage. Le code client utilise une clé publique `anon` ; les secrets serveur et les migrations Supabase ne sont pas présents dans ce dépôt.
 
## Déploiement
 
Le site est servi par Vercel.
 
