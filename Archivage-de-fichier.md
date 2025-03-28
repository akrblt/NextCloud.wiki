Archivage de fichier :

La manière assurant la meilleure compatibilité entre les versions et le moins d’ajout pouvant potentiellement créer des problèmes de compatibilités à terme, est d’ajouter manuellement un script dans la machine hébergeant NextCloud.

Pour ce faire, voici les étapes et les commandes à taper :

1)	Créer le fichier de script.

nano /chemin/vers/archivage_30jours.sh

1)	Y mettre le contenu suivant grâce à un éditeur de texte :

#!/bin/bash


DOSSIER_SOURCE="/chemin/vers/dossier/source"
DOSSIER_ARCHIVE="/chemin/vers/dossier/archive"


mkdir -p "$DOSSIER_ARCHIVE"


find "$DOSSIER_SOURCE" -type f -mtime +30 -exec mv {} "$DOSSIER_ARCHIVE" \;


chown -R www-data:www-data "$DOSSIER_ARCHIVE"
chmod -R 750 "$DOSSIER_ARCHIVE"

2)	Rendre ce script exécutable.

chmod +x /chemin/vers/archivage_30jours.sh

3)	Activer une exécution automatique via cron par un fichier crontab.

 	crontab -e

4)	Y ajouter le contenu suivant :

0 0 * * * /chemin/vers/archivage_30jours.sh
