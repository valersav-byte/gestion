# VAL'AIR Connecté — base connectée Supabase

Deux interfaces web partagent le projet Supabase VAL'AIR :
- `index.html` : espace gérant ;
- `tech.html` : espace technicien, installable comme application web (PWA).

## Configuration déjà renseignée
L'URL du projet Supabase et la clé publique `publishable` communiquée ont été renseignées dans `app.js`. Une clé publishable est destinée au navigateur ; la sécurité repose sur les politiques RLS et les protections SQL, jamais sur le secret de la clé.

## Étapes obligatoires dans Supabase
1. Ouvrir le projet `trmxapgyiicuxzpoyutl` dans Supabase.
2. Ouvrir **SQL Editor** et exécuter tout le fichier `supabase.sql`. Cela crée les tables, les règles RLS et la protection des comptes rendus.
3. Dans **Authentication > Users**, créer le compte du gérant et les comptes techniciens avec email/mot de passe. Désactiver l'inscription publique.
4. Copier l'UUID de chaque utilisateur puis exécuter une insertion de profil dans SQL Editor, en remplaçant les valeurs :
   ```sql
   insert into public.profiles(id,full_name,role)
   values ('UUID_AUTH_USER','Nom du gérant','manager');
   ```
   Pour les techniciens, utiliser `role='technician'`.
5. Publier le dossier sur un hébergement HTTPS (GitHub Pages convient aux fichiers statiques). Les deux pages doivent être publiées à la même adresse.
6. Tester avec au moins deux comptes techniciens : chacun ne doit voir que les interventions qui lui sont attribuées.

## Fonctionnalités présentes dans cette base
- Connexion email/mot de passe Supabase.
- Espace gérant et espace technicien distincts.
- Création et attribution d'interventions.
- Liste personnelle du technicien filtrée par son identifiant.
- Compte rendu texte : travaux, mesures, pièces et observations.
- Synchronisation Realtime des interventions.
- Verrouillage des interventions terminées côté base ; réouverture réservée au gérant.
- Règles RLS et protection SQL des champs modifiables par les techniciens.

## Limites à ce stade
Cette version est une première base technique, pas encore un CRM complet prêt pour la production. Les fiches clients et équipements détaillées, contrats, photos, signatures, PDF, notifications, mode hors-ligne et tests de sécurité approfondis restent à développer. La synchronisation réelle ne commencera qu'après exécution du SQL et création des comptes/profils.
