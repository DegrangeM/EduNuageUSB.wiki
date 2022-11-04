Lors du clic sur le bouton se connecter, la page web https://nuage.apps.education.fr/ est ouverte par le navigateur [<sup>cs</sup>](https://github.com/DegrangeM/EduNuageUSB/blob/v1.0.0/src/main/lib/login.js#L16)

Comme l'utilisateur n'est pas connecté, la page de connexion académique s'affiche.

Le logiciel attend que l'utilisateur arrive sur la page du cloud en étant connecté.[<sup>cs</sup>](https://github.com/DegrangeM/EduNuageUSB/blob/v1.0.0/src/main/lib/login.js#L20)

Une requête est alors effectuée[<sup>cs</sup>](https://github.com/DegrangeM/EduNuageUSB/blob/v1.0.0/src/main/lib/login.js#L30) afin de créer un mot de passe d'application (comme un utilisateur pourrait le faire lui même en se rendant sur la page Sécurité de la page paramètres) et le logiciel récupère le mot de passe généré par le cloud. Il s'agit d'un mot de passe d'application et non pas du mot de passe académique. Ce mot de passe permet uniquement d'accéder aux fichiers sur le cloud.

Il communique[<sup>cs</sup>](https://github.com/DegrangeM/EduNuageUSB/blob/v1.0.0/src/main/lib/login.js#L57) ensuite cette information à rclone afin de configurer la connexion au cloud et rclone enregistre ce mot de passe d'application dans un fichier `.rclone.conf`. A noter que le mot de passe est stocké de manière illisible par un œil humain dans ce fichier mais qu'il est possible informatiquement de retrouver le mot de passe d'application généré.

Le logiciel se déconnecte[<sup>cs</sup>](https://github.com/DegrangeM/EduNuageUSB/blob/v1.0.0/src/main/lib/login.js#L50) ensuite du cloud officiel puis efface les cookies[<sup>cs</sup>](https://github.com/DegrangeM/EduNuageUSB/blob/v1.0.0/src/main/lib/login.js#L26).

Lors de la déconnexion, les informations de connexions sont retirées[<sup>cs</sup>](https://github.com/DegrangeM/EduNuageUSB/blob/master/src/main/lib/logout.js#L8) du fichier `.rclone.conf`. En revanche le mot de passe de connexion n'est pas supprimé. Il est possible de supprimer ce mot de passe (enregistré sous le nom `EduNuageUSB`) de connexion en passant par la page Sécurité des paramètres du cloud et en révoquant la clef. Pour cette raison il n'est pas conseillé de se déconnecter à chaque fois car cela encombrerait votre liste de mots de passe d'application.

Pour les raisons détaillées ci-dessous, toutes personnes ayant accès à votre clef usb a en théorie accès à tout vos fichiers sur le cloud (y compris ceux en dehors du dossier `EduNuageUSB`). En cas de perte de la clef USB, il est donc important d'aller révoquer le mot de passe d'application.