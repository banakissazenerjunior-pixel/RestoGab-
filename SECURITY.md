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
