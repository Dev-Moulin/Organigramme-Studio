# Organigramme

Un outil pour faire l'**organigramme** et le **planning du personnel** d'une ou plusieurs écoles, puis l'imprimer ou en faire un PDF.

- **Rien à installer** : un seul fichier, `Organigramme.html`, à ouvrir dans Microsoft Edge ou Google Chrome.
- **Hors ligne** : la page interdit elle-même toute connexion. Rien n'est envoyé, nulle part.
- **Vos données restent chez vous** : chaque école est enregistrée dans un fichier `.json`, dans un dossier de votre ordinateur.

## Ce qu'il sait faire

- Des **pôles** (direction, enseignants, ATSEM, entretien, restauration…) avec leurs responsables et leurs agents, photos comprises.
- Plusieurs **présentations** : en rond, en colonnes, trombinoscope, planning de la semaine.
- Des **horaires** : un horaire commun par pôle, des horaires personnels, le temps de travail, et une **période par vacances** (affichable côte à côte avec la période scolaire).
- Couleurs, tailles, logo et format de page réglables. Chaque présentation tient sur **une seule page**.
- Un **style commun** à toutes les écoles, annuler / rétablir, enregistrement automatique.

## Démarrer

1. Téléchargez `Organigramme.html` (bouton **Code › Download ZIP**, ou ouvrez le fichier puis **Download raw file**).
2. Créez un dossier, par exemple **« Organigrammes »**, et rangez-y le fichier.
3. Double-cliquez sur `Organigramme.html`. Il doit s'ouvrir dans **Edge** ou **Chrome** (Firefox et Safari ne conviennent pas : ils n'ont pas l'accès aux dossiers dont l'outil a besoin).
4. Cliquez sur **« Ouvrir une école… »**, choisissez le dossier « Organigrammes », puis autorisez la modification des fichiers.
5. Créez votre première école : l'outil crée un sous-dossier pour elle et y enregistre tout.

Le navigateur se souvient du dossier. Si vous le déplacez, refaites l'étape 4.

## Faire un PDF

Cliquez sur **« Imprimer / PDF »**, puis choisissez **« Enregistrer au format PDF »** : le nom du fichier est déjà rempli (école, présentation, période).
Avec « Microsoft Print to PDF », le nom est copié au moment du clic : collez-le avec **Ctrl+V**.

## Sécurité et vie privée

- La page déclare une politique de sécurité (CSP) qui bloque toute requête réseau : `connect-src 'none'`, aucune ressource externe (police, script, image, statistiques).
- Pas de cookie, pas de compte, pas de serveur. Le navigateur garde seulement l'autorisation d'accès au dossier et quelques préférences d'affichage.
- Le code est lisible en clair dans le fichier : vous pouvez le vérifier (F12 › Réseau : aucune requête).
- Les fichiers d'une école contiennent des données personnelles d'agents : ne les publiez pas.

## Licence

[MIT](LICENSE) : libre d'utiliser, de copier, de modifier et de redistribuer, en gardant la mention de copyright.

Créé par [Dev-Moulin](https://github.com/Dev-Moulin) — dépôt : [Organigramme-Studio](https://github.com/Dev-Moulin/Organigramme-Studio).
