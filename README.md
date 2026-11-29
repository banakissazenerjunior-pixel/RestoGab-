# RestoGab — prototype plateforme

## Accueil de la plateforme
- Ouvrir `index.html` : page d'accueil principale RestoGab (orientation clients/restaurateurs et découverte du restaurant de démonstration).
- Ouvrir `delice.html` : site public conservé du restaurant Le Délice.
- Ouvrir `restaurateur.html` : formulaire d'inscription de démonstration : après validation, le restaurant est créé comme actif et redirigé vers admin.html pour personnaliser son site.
- Ouvrir `admin.html` : administration de démonstration du restaurant Le Délice.

Le site Le Délice a été conservé et déplacé de l'entrée `index.html` vers `delice.html` afin que `index.html` soit désormais la maison mère RestoGab. Les liens depuis la page plat et l'administration ont été adaptés.

**Limite actuelle :** cette version est une maquette front-end. Le formulaire d’inscription, les comptes restaurateurs, la séparation sécurisée des restaurants, le stockage partagé des images, les domaines personnalisés et l’administration générale RestoGab ne sont pas encore connectés au backend. Ne pas publier l’administration comme outil de gestion réel sans authentification et backend.

---

# Le Délice
Site vitrine statique : ouvrir `index.html` dans un navigateur.

---------------------------------------------------------------------
## Gérer le menu avec Google Sheets (recommandé)

Une fois configuré, le restaurant change son menu en modifiant un simple
tableau, sans toucher au site ni le remettre en ligne.

### Configuration (une seule fois)
1. Ouvrir Google Sheets avec le compte du restaurant → **Fichier → Importer → Importer**,
   choisir `modele-menu.csv` → **Remplacer la feuille de calcul**.
2. **Fichier → Partager → Publier sur le web**.
   Choisir la feuille concernée et le format **Valeurs séparées par des virgules (.csv)**,
   cocher « Republier automatiquement », puis **Publier**. Copier le lien obtenu.
3. Dans `js/menu.js`, coller le lien :
   `feuilleCSV: "https://docs.google.com/spreadsheets/d/e/....../pub?output=csv",`
4. Mettre le site en ligne (cette étape ne sera plus nécessaire pour les changements de menu).

### Au quotidien
Modifier le tableau, le site se met à jour en quelques minutes (jusqu'à ~5 min).

| Colonne | Contenu |
|---|---|
| **Nom** | Nom du plat (une ligne vide = ignorée) |
| **Description** | Phrase courte (facultatif) |
| **Prix** | Nombre en FCFA, par exemple `5000` |
| **Image** | Voir ci-dessous (facultatif) |
| **Disponible** | `oui` (ou vide) pour afficher, `non` pour griser le plat avec « Indisponible » |

- **Ajouter un plat** : ajouter une ligne. **Retirer un plat** : supprimer la ligne.
- **Photos** — trois possibilités dans la colonne *Image* :
  1. un nom de fichier (`poulet.jpg`) déposé dans `assets/images/` du site ;
  2. une adresse `https://…` d'image hébergée en ligne ;
  3. un lien de partage Google Drive (fichier partagé avec « Toute personne disposant du lien »).
  Sans photo, une vignette verte s'affiche à la place.

### À savoir
- Le lien publié est **public** : n'importe qui qui l'a peut lire le tableau (pas le modifier). Ne rien y mettre de confidentiel.
- Si Google est injoignable, le site affiche le dernier menu chargé sur l'appareil, puis à défaut le menu de secours de `js/menu.js`.
- Si le tableau est vide ou mal formé (colonne « Nom » absente), le site utilise aussi le menu de secours.

---------------------------------------------------------------------
## Sans Google Sheets
Laisser `feuilleCSV: ""` dans `js/menu.js` : le menu est alors la liste `MENU` du même fichier
(un bloc `{ … }` par plat, photo à déposer dans `assets/images/`). Après chaque changement, remettre le site en ligne.

## Réservation d'une table
Le formulaire de la section « Réservation » ouvre WhatsApp avec la demande déjà rédigée
(nom, téléphone, date, heure, nombre de personnes). Le nombre maximum de personnes se règle
dans `js/menu.js` (`maxPersonnes`).

## À compléter avant la mise en ligne
- `js/menu.js` : numéro WhatsApp (`whatsapp: "241XXXXXXXX"`) et, pour Google Sheets, `feuilleCSV`.


---------------------------------------------------------------------
## Espace d'administration (prototype)
Ouvrir `admin.html` pour accéder au tableau de bord de démonstration.

Fonctionnalités disponibles :
- personnaliser la vitrine avec le logo, la photo de couverture, la photo de présentation et jusqu’à 3 photos de galerie ;
- prévisualiser les images avant de les enregistrer, retirer une image ou rétablir les images d’origine ;
- les images sélectionnées sont redimensionnées et optimisées avant enregistrement ;
- consulter le nombre de plats enregistrés et leur disponibilité ;
- ajouter, modifier et supprimer des plats ;
- activer ou désactiver un plat ;
- répercuter le menu administré sur `index.html` dans le même navigateur.

Les données du menu et les images de personnalisation sont conservées dans le stockage local du navigateur (`localStorage`).
Elles ne sont donc pas synchronisées entre plusieurs appareils ou utilisateurs. La personnalisation visuelle est appliquée à la page publique `delice.html` lorsqu’elle est ouverte sur le même navigateur et la même origine.
Le formulaire de réservation continue d'envoyer les demandes sur WhatsApp : elles ne
sont pas encore enregistrées dans l'administration.

**Sécurité :** cette administration est une maquette front-end sans authentification.
Ne la publiez pas comme outil de gestion réel avec des données sensibles. Pour un usage
en production, il faudra ajouter une authentification, une base de données et des
règles d'accès côté serveur.


Photos dans l’administration : ouvrez Gestion du menu, ajoutez/modifiez un plat puis choisissez une image depuis votre appareil. Les images sont optimisées et stockées dans le navigateur. Elles sont visibles sur le site public ouvert avec le même navigateur et la même origine. Ce prototype ne synchronise pas les photos entre appareils.
