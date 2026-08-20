# Matrice de conformité RGPD — V6

Application web statique prête pour GitHub Pages, avec backend Supabase pour les fonctions connectées.

## Parcours

- Diagnostic express : 10 contrôles essentiels, accessible librement.
- Auto-évaluation complète : 28 contrôles, parcours client.
- Audit professionnel : 40 contrôles, réservé à l’auditeur authentifié ; le visiteur public peut uniquement demander un audit.
- Analyse personnalisée, demande d’audit, licence / marque blanche et prise de rendez-vous.

## Intégrations conservées

- Supabase : prospects, évaluations, demandes commerciales et authentification de l’auditeur.
- Cal.com : réservation directe d’un créneau.
- GitHub Pages : hébergement de l’interface publique.
- Stripe : page de retour de paiement et compatibilité avec des Payment Links à renseigner lorsque disponibles.

## Fonctions conservées

- interface français / anglais ;
- thèmes clair / sombre ;
- tailles A− / A / A+ ;
- rapport PDF professionnel en deux parties ;
- réponses détaillées, observations et plan d’action ;
- responsive smartphone, tablette et ordinateur ;
- mentions légales et politique de confidentialité.

## Sécurité V6

Les contrôles réservés à l’audit ne sont pas inclus dans le JavaScript public. Ils sont délivrés par la fonction Supabase uniquement après vérification du JWT utilisateur et de l’adresse e-mail de l’auditeur autorisé. L’enregistrement d’une évaluation en mode `audit` est protégé par la même vérification côté serveur.

## Déploiement GitHub Pages

Placez les fichiers de ce dossier à la racine du dépôt GitHub Pages. Dans **Settings > Pages**, sélectionnez **Deploy from a branch**, branche **main**, dossier **/(root)**.

La fonction Edge Supabase V6 est fournie séparément et ne doit pas être publiée dans le dépôt GitHub Pages, car elle contient le référentiel réservé à l’audit professionnel.
