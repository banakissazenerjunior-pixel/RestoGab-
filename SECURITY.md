# Audit de sécurité RestoGab — 29/11/2026

## Failles trouvées et corrigées
| Gravité | Problème | Correction |
|---|---|---|
| Élevée | Un restaurateur pouvait s'auto-activer (statut `active`) | Trigger `guard_restaurant_update` : seul un admin change le statut |
| Élevée | E-mail et nom du propriétaire de chaque restaurant lisibles par n'importe quel visiteur (API publique) | Droits par colonne ; données privées via `get_my_restaurant()` et `admin_list_restaurants()` |
| Élevée | `anon` et `authenticated` avaient TOUS les droits sur toutes les tables (dont TRUNCATE) | Moindre privilège table par table et colonne par colonne |
| Moyenne | Deux systèmes d'admin (`super_admins` / `platform_admins`) | `is_platform_admin()` unifié |
| Moyenne | Jeton de vérification de domaine lisible par les autres utilisateurs | Colonne retirée des droits |
| Moyenne | Liste publique de tous les fichiers du stockage | Politique de listing supprimée (les URL publiques marchent toujours) |
| Moyenne | Spam possible : réservations, commandes, domaines | Limites : 3 demandes/10 min par téléphone, 300 réservations et 150 commandes en attente max, 3 domaines par restaurant |
| Moyenne | Code d'installation Super Admin sans expiration | Expire après 24 h, usage unique |
| Faible | Absence de limites de longueur (notes, descriptions, prix, domaines) | Contraintes CHECK |
| Faible | Autres sessions restaient ouvertes après changement de mot de passe | Déconnexion globale |
| Faible | Aucun en-tête de sécurité | `_headers` + CSP : anti-clickjacking, nosniff, HSTS, scripts limités à jsDelivr, connexions limitées à Supabase |

## Points déjà sains
- RLS actif sur toutes les tables ; prix des commandes et commission calculés par la base ; clé « publishable » seule dans le code ; contenu affiché échappé (pas de XSS repéré) ; fonctions SECURITY DEFINER avec `search_path` fixé.

## À faire dans le tableau de bord Supabase (non modifiable depuis le code)
1. **Authentication > Attack Protection** : activer CAPTCHA (Cloudflare Turnstile) et « Leaked password protection ».
2. **Authentication > Providers > Email** : mot de passe minimum 10 caractères.
3. **Authentication > URL Configuration** : Site URL = `https://restogab.pages.dev` ; Redirect URLs sans `localhost` en production.
4. **Authentication > SMTP** : configurer un SMTP personnalisé, puis réactiver la vérification des e-mails (les comptes sont aujourd'hui confirmés automatiquement).
5. Activer l'authentification à deux facteurs (MFA) pour le compte Super Admin.

## Limites connues
- Les scripts étant intégrés aux pages, la CSP doit autoriser `'unsafe-inline'`.
- La bibliothèque Supabase est chargée depuis jsDelivr sans empreinte (SRI) : l'épingler sur une version précise avec son hash.
- Un client non identifié peut créer des commandes (plafonnées) ; la commission dépend de la confirmation du restaurant.

## Annulation par le client (ajout)
- `cancel_order` : possible uniquement tant que la commande est « en attente » ; elle est définitive (le restaurant ne peut pas la réactiver pour toucher la commission).
- Le client identifie sa commande par son identifiant aléatoire, mémorisé dans son navigateur ; aucune donnée personnelle n'est exposée.

## Frais de service payés à l'avance (ajout)
- Le restaurant ne voit ni ne peut confirmer une commande tant que les frais ne sont pas reçus (RLS + trigger).
- Seul le Super Admin peut marquer les frais reçus ou rembourser (fonctions vérifiant le rôle) ; remboursement avec motif obligatoire contrôlé en base.
- Le restaurateur ne peut modifier ni le statut des frais ni la commission.

## Test d'accès du 29/11/2026 (base réelle, transactions annulées)
22 scénarios interdits testés — tous bloqués : un restaurateur ne peut ni modifier/supprimer/lire les données d'un autre restaurant (restaurant, plats, commandes, réservations, e-mail du propriétaire), ni s'ajouter Super Admin ou membre d'un autre restaurant, ni appeler les fonctions d'administration, ni changer les frais, son statut ou `created_by`, ni marquer ses propres frais comme payés ; un visiteur anonyme ne lit pas les commandes et ne peut ni modifier les restaurants ni insérer une commande directement. Aucune donnée de test n'a été conservée.
Limites : pas de test de charge, pas de test sur un second restaurateur réel, pas de test du stockage (upload) avec un vrai navigateur.

## Réinitialisation du mot de passe : défaut corrigé (01/12/2026)
- Défaut : la page de réinitialisation affichait le formulaire dès qu'une session existait dans le navigateur (même sans lien valide) et toutes les pages partageaient la même session ; un Super Admin connecté pouvait ainsi voir son mot de passe modifié via un lien de réinitialisation restaurateur invalide ou expiré.
- Correction : la page exige un lien de réinitialisation valide, utilise un stockage de session dédié et affiche le compte concerné ; les sessions Super Admin (`restogab-super-admin-auth`) et restaurateur (`restogab-owner-auth`) sont désormais séparées. Après mise à jour, chacun doit se reconnecter une fois.

## Mise à jour du 4 décembre 2026

Base de données (déjà appliqué, voir `supabase/lot_C/`) :
- Limite par IP sur `create_order` (60/heure, 25/jour par restaurant) et sur les réservations (12/heure, 8/jour par restaurant). Sans IP lisible, aucune limite par IP n'est appliquée.
- `restaurant_photos.uploaded_by` n'est plus lisible par les visiteurs.

Pages et en-têtes :
- `supabase-js` est épinglé à la version 2.119.0 et la CSP n'autorise plus que ce fichier sur jsDelivr.
- `img-src` est limité à `'self'`, `data:` et le projet Supabase ; les URL d'images externes ne sont plus acceptées pour les plats.
- Mot de passe : 10 caractères minimum à l'inscription et à la réinitialisation (à régler aussi dans Authentication > Providers > Email du tableau de bord).
- Le formulaire de création du Super Admin et le code d'installation ont été retirés de `super-admin.html`.
- Message d'inscription neutre (ne confirme plus qu'un e-mail existe).

Reste à faire dans le tableau de bord Supabase : CAPTCHA, protection contre les mots de passe compromis, SMTP personnalisé, vérification des e-mails, Site URL, MFA du Super Admin.

## Mise à jour du 5 décembre 2026
- Frais de service client : 100 F par commande ; la commission est figée au paiement.
- Forfaits restaurateurs (gratuit, standard, business, premium) : colonnes `plan` et `plan_expires_at` non accessibles aux restaurateurs, modifiables uniquement par `admin_set_plan` (Super Admin). Détails dans `supabase/lot_C/03_frais_100f_et_forfaits.md`.
- Choix du forfait par le restaurateur : la table `plan_requests` est fermée à l'API ; tout passe par `request_plan` (responsable du restaurant uniquement), `admin_list_plan_requests` et `admin_confirm_plan_request` (Super Admin).

## Alertes de commandes (5 décembre 2026)
- `admin.html` : barre d'alerte (sonnerie répétée toutes les 6 s, vibration, titre clignotant, notification du navigateur quand l'onglet est caché) jusqu'à ce que le restaurateur touche « Voir ». Le son demande un toucher par session (règle des navigateurs). L'écran est maintenu allumé quand c'est possible.
- Les commandes et réservations sont relues toutes les 15 secondes ; les commandes déjà en attente au chargement de la page sont signalées.
- Limite : si la page est fermée ou le téléphone verrouillé, aucune alerte n'est émise (il faudrait des notifications push ou WhatsApp automatique).

## Mode démo / pré-inscription (5 décembre 2026)
- Le Super Admin crée la vitrine d'un restaurant sans e-mail du gérant (`admin_create_demo_restaurant`) : identifiant interne `resto_N@restogab.ga` (simple libellé, aucun compte de connexion créé), restaurant actif mais marqué `is_demo`. Le Super Admin en est membre (propriétaire) le temps de préparer le menu via `admin.html?r=<id>`.
- Tant que la vitrine n'est pas revendiquée : visible publiquement, mais `create_order` et les réservations sont refusés.
- Lien de revendication (`admin_create_claim_link`) : jeton aléatoire de 64 caractères hexadécimaux, stocké haché (SHA-256), valable 14 jours, usage unique ; un nouveau lien annule le précédent. Le gérant ouvre `revendiquer.html`, crée son compte (ou se connecte) et `claim_restaurant` lui transfère la propriété : l'administrateur est retiré des membres, l'e-mail de contact devient celui du gérant, et le mois pilote démarre à ce moment.
- Les tables `restaurant_claims` et la séquence des identifiants sont fermées à l'API.
- À savoir : toute personne qui détient le lien peut revendiquer la vitrine tant qu'il est valide ; il faut l'envoyer uniquement au gérant.
