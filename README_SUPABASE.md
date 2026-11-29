# RestoGab — espace Super Admin connecté à Supabase

## Projet relié
- Projet Supabase : `BANAKISSA-Restaurant`
- URL : `https://thkriznjcpypbhypoeno.supabase.co`
- Clé navigateur : clé publishable Supabase (publique et prévue pour le client web). Aucune clé `service_role` n'est incluse.

## Créer le compte Super Admin (sans email)
1. Ouvrir `super-admin.html`, saisir email, mot de passe (8+ caractères) et le **code d'installation** (usage unique), puis **Créer mon compte**.
2. Le compte est confirmé automatiquement et l'espace Super Admin s'ouvre tout de suite. Le code est alors consommé.

Les comptes sont confirmés automatiquement (aucun email envoyé). Pour exiger une vérification d'email plus tard, configurez un SMTP dans Supabase et supprimez le trigger `restogab_auto_confirm_user`.

## Ce qui est maintenant relié
- Authentification via Supabase Auth.
- Vérification du rôle dans `public.super_admins`.
- Liste et statuts des restaurants depuis `public.restaurants`.
- Activation/suspension des restaurants avec les règles RLS.
- Paramètres Premium enregistrés dans `public.platform_settings`.

## Limite fonctionnelle connue
Les commandes de ce prototype ouvrent WhatsApp et ne sont pas enregistrées comme commandes confirmées dans Supabase. Le tableau de bord affiche donc `—` pour les commandes et le chiffre d’affaires au lieu de fabriquer des chiffres. Le suivi des commandes et le calcul de commissions de 300 FCFA nécessitent de créer le vrai parcours de commande et de confirmation dans le backend.

Les migrations `rest/supabase/SCHEMA_ALREADY_APPLIED.sql` ont déjà été appliquées au projet Supabase indiqué. Ne les exécutez pas une deuxième fois sans vérifier les politiques existantes.

## Connexion des restaurateurs et domaine suggéré
- La page d’accueil propose désormais un accès « Connexion restaurateur ». La connexion utilise Supabase Auth (email + mot de passe) et recherche le restaurant lié dans `public.restaurant_members`.
- Le compte doit déjà exister dans Supabase Auth et être associé à un restaurant via `restaurant_members`. Les données de menu de l’interface `admin.html` restent encore celles du prototype local : la connexion identifie le restaurant, mais la migration complète du menu et des médias vers Supabase est une étape séparée.
- Le formulaire d’inscription suggère automatiquement un sous-domaine à partir du nom saisi, sous la forme `nom-du-restaurant.restogab.com`. Le domaine racine `restogab.com` est un exemple provisoire dans `js/restaurateur.js` : remplacez `RESTOGAB_DOMAIN_BASE` par le vrai domaine acquis/configuré. La suggestion ne garantit pas l’achat, la disponibilité ni le DNS. Pour des sous-domaines fonctionnels, configurez le DNS wildcard et le routage HTTPS de l’hébergement.
- Les comptes existants créés uniquement dans l’ancien stockage local du navigateur ne peuvent pas être authentifiés avec Supabase tant qu’ils n’ont pas été créés dans Supabase Auth et associés à `restaurant_members`.

## Mise à jour : tout est relié
- Inscription restaurateur : compte Supabase + restaurant (statut « pending ») + domaine proposé, via `register_restaurant_for_current_user`. Le Super Admin active le restaurant.
- Connexion restaurateur et `admin.html` : session Supabase obligatoire, menu (plats) et photos de plats dans `restaurant_dishes` + Storage `restaurant-media`.
- Site public : `restaurant.html?r=<slug>` charge le menu depuis Supabase.
- Sécurité : un restaurateur ne peut pas modifier `status` ni `created_by` (trigger), chaque restaurant ne voit que ses données, le Super Admin gère tout.
- Personnalisation (logo, couverture, présentation, 3 photos de galerie) : stockée dans Supabase (Storage + `restaurant_photos`) et appliquée sur le site public.
- Réservations : enregistrées dans `restaurant_reservations` à l'envoi du formulaire (en plus de WhatsApp) et affichées dans l'admin (actualisation toutes les 30 s).
- Commandes et frais de service (300 FCFA, payés à l'avance) : le client clique sur « Commander », reçoit une référence `RG-XXXXXX` et paie les frais par Airtel/Moov Money. Le Super Admin clique sur « Frais reçus » : la commande est alors transmise au restaurant (qui ne la voit pas avant). Les frais restent acquis si le client annule ; remboursement possible uniquement avec un motif parmi : refus du restaurant, pas de réponse sous 15 min, erreur technique, double paiement, fraude/abus.
- Numéros de paiement : à saisir dans le panneau « Frais de service » du Super Admin (stockés dans `platform_settings`, clé `payment`). Montant des frais : clé `commission`, `{"perOrder": 300}`.
- Limite : le paiement est confirmé manuellement ; un service de paiement mobile (API) permettrait de l'automatiser.

## Domaines automatiques par restaurant
- À l'inscription, le domaine est proposé automatiquement (`www.nom-du-restaurant.ga` ou `.com`, au choix), la disponibilité est vérifiée en direct et le nom est réservé dans `restaurant_domains` (sans « www. », qui est un alias).
- Le restaurateur voit son adresse et son statut dans `admin.html` (carte « Mon adresse web »), avec un lien direct utilisable tout de suite.
- Quand un client ouvre le domaine d'un restaurant actif, `le routeur de domaine de `index.html`` l'envoie directement sur `restaurant.html?r=<slug>`, sans passer par l'accueil RestoGab.
- Le Super Admin clique sur « Activer » (panneau Domaines) une fois le domaine acheté et pointé. Conditions techniques (hors code) : acheter le domaine (.ga via un registrar agréé, .com chez un registrar), ajouter `www.` et le domaine nu comme domaines du même hébergement du dossier `rest`, et renseigner les domaines de la plateforme dans `RESTOGAB_PLATFORM_HOSTS` (`js/supabase-config.js`).

## Mot de passe oublié
- Boutons « Mot de passe oublié ? » sur la connexion restaurateur et sur le Super Admin ; la page `reinitialiser-mot-de-passe.html` permet de choisir un nouveau mot de passe.
- Dans Supabase : Authentication > URL Configuration > Redirect URLs, ajouter l'URL de `reinitialiser-mot-de-passe.html` de votre site (ex. `http://localhost:3000/reinitialiser-mot-de-passe.html` et celle de production).
- Les emails de réinitialisation passent par le service d'email de Supabase, très limité sans SMTP personnalisé : configurez un SMTP (Authentication > SMTP) pour une livraison fiable.
