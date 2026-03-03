# Test Routes — Gestion Étudiants

## Objectif
Confirmer toutes les routes déclarées dans `AppFactory.php`.

---

## Routes à tester

| Méthode | URL                        | Contrôleur                    | Comportement attendu                        |
|---------|----------------------------|-------------------------------|---------------------------------------------|
| GET     | `/`                        | —                             | Redirige vers `/etudiants`                  |
| GET     | `/etudiants`               | `EtudiantController@index`    | Affiche la liste paginée des étudiants      |
| GET     | `/etudiants/create`        | `EtudiantController@create`   | Affiche le formulaire de création           |
| POST    | `/etudiants/store`         | `EtudiantController@store`    | Enregistre le nouvel étudiant               |
| GET     | `/etudiants/{id}`          | `EtudiantController@show`     | Affiche le détail d'un étudiant             |
| GET     | `/etudiants/{id}/edit`     | `EtudiantController@edit`     | Affiche le formulaire d'édition             |
| POST    | `/etudiants/{id}/update`   | `EtudiantController@update`   | Met à jour l'étudiant                       |
| POST    | `/etudiants/{id}/delete`   | `EtudiantController@delete`   | Supprime l'étudiant                         |
| GET     | `/api/etudiants?page=1`    | `EtudiantController@apiList`  | Retourne la liste en JSON                   |

---

## Explication du Router

Le `Router` gère les paramètres dynamiques comme `{id}` via des **expressions régulières nommées** :

```php
// {id} est converti en regex nommée, ex:
~^/etudiants/(?P<id>\d+)$~
```

Cela permet d'extraire automatiquement `$id` et de le passer au contrôleur.

---

## Validation — Checklist

Tester chaque URL dans le navigateur ou via un outil comme **Postman** :

- [ ] `GET /` → redirige bien vers `/etudiants`
- [ ] `GET /etudiants` → liste s'affiche avec pagination
- [ ] `GET /etudiants/create` → formulaire vide s'affiche
- [ ] `POST /etudiants/store` → étudiant créé, redirige vers la liste
- [ ] `GET /etudiants/1` → détail de l'étudiant ID=1 s'affiche
- [ ] `GET /etudiants/1/edit` → formulaire pré-rempli s'affiche
- [ ] `POST /etudiants/1/update` → modifications enregistrées
- [ ] `POST /etudiants/1/delete` → étudiant supprimé, redirige vers la liste
- [ ] `GET /api/etudiants?page=1` → réponse JSON valide

---

## Astuces

- Conserver la cohérence **REST-like** :
  - `GET` → lecture uniquement (affichage)
  - `POST` → mutations (création, modification, suppression)
- Tester avec un `id` inexistant (ex: `/etudiants/9999`) → doit retourner une erreur 404 propre.
- Tester la pagination : `/etudiants?page=2&size=10`

---

## Erreurs fréquentes

| Erreur                              | Conséquence                                              |
|-------------------------------------|----------------------------------------------------------|
| Utiliser `GET` pour update/delete   | Un simple lien ou bot peut déclencher une suppression    |
| Oublier la validation du `{id}`     | Injection SQL possible si `{id}` n'est pas casté en int  |
| Mauvais ordre des routes            | `/etudiants/create` matché avant `/etudiants/{id}`       |
| Pas de token CSRF sur les POST      | Vulnérabilité CSRF sur les formulaires de mutation       |
