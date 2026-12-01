# RestoGab — fonctionnement réel (version du 29/11/2026)

Site statique (HTML/CSS/JS, chaque page est autonome) + Supabase (Auth, PostgreSQL, Storage). Projet Supabase : `BANAKISSA-Restaurant`.

## Ce qui est réellement enregistré dans Supabase
- **Comptes** : Supabase Auth (e-mail + mot de passe). Les comptes sont confirmés automatiquement (aucun e-mail de vérification) — à changer dès qu'un SMTP est configuré.
- **Restaurants, plats, photos, domaines, réservations, commandes** : tables `restaurants`, `restaurant_dishes`, `restaurant_photos`, `restaurant_domains`, `restaurant_reservations`, `restaurant_orders`. Aucune donnée métier n'est stockée dans le navigateur (seule exception : la liste « Mes commandes » du client mémorise les identifiants de ses commandes).
- **Images** : Storage `restaurant-media` (JPEG/PNG/WebP, 5 Mo max).

## Comptes
Chaque rôle utilise son propre compte Supabase Auth (une adresse e-mail = un compte) ; ne pas utiliser la même adresse pour le restaurateur et le Super Admin. Les sessions sont séparées dans le navigateur (`restogab-owner-auth`, `restogab-super-admin-auth`).

## Rôles
- **Client** (sans compte) : voit les restaurants actifs, crée des réservations et commandes via des fonctions contrôlées (`create_order`, `cancel_order`, `get_order_status`).
- **Restaurateur** : gère SON restaurant uniquement (plats, images, statut des commandes dont les frais sont reçus, réservations).
- **Super Admin** : valide les restaurants, confirme les frais reçus, rembourse (motif obligatoire), voit les statistiques.
Ces règles sont appliquées par la base (RLS + fonctions), pas seulement par l'interface. Détails et audit : `SECURITY.md`.

## Parcours d'une commande (paiement MANUEL)
1. Le client clique sur « Commander » : il voit le prix du plat, les frais de service (300 FCFA par défaut, clé `commission` de `platform_settings`) et le total. Une référence `RG-XXXXXX` est créée (statut « en attente de paiement »).
2. Il envoie les frais par Airtel Money ou Moov Money (numéros saisis par le Super Admin) avec la référence.
3. Le Super Admin vérifie le transfert et clique sur « Frais reçus » : la commande est alors transmise au restaurant (qui ne la voit pas avant).
4. Le restaurant l'accepte ou la refuse ; le client peut l'annuler tant qu'elle n'est pas confirmée (frais conservés s'ils sont déjà payés).
5. Remboursement des frais : uniquement avec un motif (refus du restaurant, pas de réponse sous 15 min, erreur technique, double paiement, fraude/abus). Le virement réel au client reste à faire manuellement.
**Aucune API de paiement n'est connectée** : toute confirmation de paiement est manuelle.

## Domaines des restaurants
Un nom `nom-du-restaurant.ga` / `.com` est proposé à l'inscription et réservé en base. Le domaine ne fonctionne qu'après achat, configuration DNS/hébergement et clic sur « Activer » dans le Super Admin. Le routage lit `restaurant_domains` (`index.html`). Remplacer `RESTOGAB_PLATFORM_HOSTS` (config) par le vrai domaine de la plateforme.

## Configuration manuelle requise (non faisable depuis le code)
- Supabase > Authentication > URL Configuration : Site URL et Redirect URLs (dont `reinitialiser-mot-de-passe.html`).
- Supabase > Authentication > Attack Protection : CAPTCHA, protection des mots de passe compromis ; mot de passe minimum 10 caractères ; SMTP personnalisé (sinon les e-mails de réinitialisation peuvent ne pas arriver).
- Hébergement (Cloudflare Pages) : `index.html` à la racine du dépôt ; le fichier `_headers` applique les en-têtes de sécurité.
- Super Admin : saisir les numéros Airtel Money / Moov Money (panneau « Frais de service »).
- Créer le premier Super Admin avec un code d'installation à usage unique (valable 24 h), voir `supabase/BOOTSTRAP_SUPER_ADMIN.sql`.

## Limites connues
- Une commande = un plat en un exemplaire (pas de panier multi-plats).
- La sauvegarde du menu enchaîne plusieurs requêtes (non transactionnelle) : script de correction prévu dans `supabase/lot_B/` (en attente de validation).
- Les commandes non payées ne sont pas expirées automatiquement (script prévu).
- Les statistiques Super Admin ne détaillent pas encore commandes confirmées / annulées (script prévu).

## SQL
- `supabase/SCHEMA_ALREADY_APPLIED.sql` : journal des migrations déjà appliquées (ne pas rejouer).
- `supabase/lot_B/` : scripts proposés, NON exécutés.
