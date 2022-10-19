Lors du clic sur le bouton se connecter, le logiciel ouvre la page web https://nuage.apps.education.fr/

Comme l'utilisateur n'est pas connecté, la page de connexion académique s'affiche.

Le logiciel attend que l'utilisateur arrive sur la page du cloud en étant connecté.

Une requête est alors effectuée afin de créer un mot de passe d'application (comme un utilisateur pourrait le faire lui même en se rendant sur la page Sécurité de la page paramètres) et le logiciel récupère le mot de passe généré par le cloud. Il s'agit d'un mot de passe d'application et non pas du mot de passe académique. Ce mot de passe permet uniquement d'accéder aux fichiers sur le cloud.

Il communique ensuite cette information à rclone afin de configurer la connexion au cloud et rclone enregistre ce mot de passe d'application dans un fichier `.rclone.conf`. A noter que le mot de passe est stocké de manière illisible par un œil humain dans ce fichier mais qu'il est possible informatiquement de retrouver le mot de passe d'application généré.