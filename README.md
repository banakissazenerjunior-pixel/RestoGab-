# RestoGab

Plateforme multi-restaurants (site statique + Supabase). Chaque page est autonome (style et scripts intégrés).

- `index.html` : accueil RestoGab, liste des restaurants validés (lue depuis Supabase).
- `restaurant.html?r=<slug>` : site public d'un restaurant (menu, réservation, commande).
- `plat.html` : fiche d'un plat.
- `restaurateur.html` / `restaurateur-login.html` / `admin.html` : inscription, connexion et espace du restaurateur.
- `super-admin.html` : espace Super Admin.
- `reinitialiser-mot-de-passe.html` : nouveau mot de passe.

Voir `README_SUPABASE.md` pour la base de données, la sécurité et les domaines.
