# Site Alumni Business School by CSND : mise en ligne

Le site est un site statique. Les contenus modifiables sont dans `contenu.json`.
L'espace administrateur `/admin/` (Decap CMS) les modifie après connexion par e-mail et mot de passe (Netlify Identity).

1. **GitHub** : créez un compte gratuit, puis un dépôt privé (ex. `site-alumni`). Glissez-y tous les fichiers de ce dossier avec « Add file > Upload files ».
2. **Netlify** : créez un compte gratuit, puis « Add new project > Import an existing project > GitHub ». Choisissez le dépôt et déployez. Aucun réglage n'est nécessaire.
3. **Connexion** : dans le projet Netlify, ouvrez Identity et activez-le. Mettez l'inscription sur « Invite only », puis activez Git Gateway (Identity > Services).
4. **Administrateurs** : Identity > « Invite users ». La personne reçoit un e-mail, clique sur le lien et choisit son mot de passe.
5. **Modifier le site** : allez sur `https://<votre-site>/admin/`, connectez-vous, modifiez puis cliquez sur « Publier ». Le site se met à jour en une minute environ.
6. **Nom de domaine** (facultatif) : Domain management > Add a domain.

Les intitulés de Netlify peuvent varier légèrement selon les mises à jour de l'interface.
