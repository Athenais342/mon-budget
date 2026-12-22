# Mon Budget — première version PWA

## Fonctionnalités
- Revenus mensuels ou ponctuels
- Charges fixes récurrentes
- Dépenses extras avec catégories et étiquettes Kakeibo
- Vue mensuelle, solde estimé et répartition
- Bilan de fin de mois à copier dans ChatGPT
- Export/import JSON et impression
- Stockage local dans le navigateur, sans connexion bancaire ni serveur

## Installer sur téléphone
Pour l'installation PWA, les fichiers doivent être servis depuis une adresse HTTPS (ou localhost).
1. Publier le contenu de ce dossier sur un hébergement statique HTTPS (par exemple GitHub Pages).
2. Ouvrir l'adresse sur le téléphone.
3. iPhone/iPad : Safari > Partager > Sur l'écran d'accueil.
4. Android : menu du navigateur > Installer l'application.

## Confidentialité et limites
Les données restent dans le stockage local du navigateur de l'appareil utilisé. Il n'y a pas de synchronisation entre appareils dans cette version. Exporter régulièrement une sauvegarde JSON et la conserver en lieu sûr. Le fichier de sauvegarde n'est pas chiffré : ne pas le partager publiquement.
L'IA n'est pas connectée automatiquement : le bilan peut être copié volontairement dans ChatGPT. Ne pas saisir de données sensibles dans un service IA externe.
