**1.Creation du Compte Gmail**

**2.Activer l'Authentification à deux facteurs sur votre compte Gmail.**

Pour cela aller dans Gérer votre compte en cliquant sur votre profil

Puis dans Sécurité ensuite descendez et aller dans Validation en deux étapes.

**3.Génerer un mot de passe d'application** 

Aller dans Validation en deux étapes puis descendez jusqu'a Mots de passe d'application

Cliquez sur la flèche et Vous arrivez ici:


![MDP appli](https://github.com/user-attachments/assets/7db859c0-f690-4fc0-8385-430849898b6e)


Mettez le nom de votre Appli et cliquer sur créer et un mot de passe de 16 lettres s'affichent.

**4.Configuration VMWare**

Connecter vous en ssh puis mettez cette ligne de commande ":"

sudo nano /opt/nextcloud/LocalSettings.php


Insérer ca dans LocalSettings.php :

$wgSMTP = [

    'host' => 'ssl://smtp.gmail.com',  // hostname of the email server

    'IDHost' => 'your-nextcloud.com',

    'port' => 587,

    'username' => 'myemail@gmail.com', // user of the email account

    'password' => '****************',  // app password of the email account


    'auth' => true
];

![Screen Shot 10 03 2025 at 14 21](https://github.com/user-attachments/assets/abb1f9e2-d16b-4627-94fb-7414996eb671)



