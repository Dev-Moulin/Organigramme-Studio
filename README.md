# Organigramme

**Créez l'organigramme de votre équipe, avec ses horaires, et imprimez-le. Un seul fichier, rien à installer, 100 % hors ligne.**

![L'outil : le panneau de saisie à gauche, l'aperçu de la page à droite](captures/interface.png)

<sub>Toutes les captures utilisent une structure et des noms inventés.</sub>

---

## En bref

|  |  |
|---|---|
| 📄 **Un seul fichier** | `Organigramme.html`, à ouvrir dans Microsoft Edge ou Google Chrome. Pas d'installation, pas de compte, pas de droits administrateur. |
| 🔒 **Hors ligne** | La page interdit elle-même toute connexion : rien n'est envoyé, nulle part. |
| 🗂️ **Plusieurs structures** | Entreprise, association, service, établissement… Un dossier par structure, sur votre ordinateur ou un lecteur réseau. |
| 🖨️ **Prêt à imprimer** | Chaque présentation tient sur une page (A4 ou A3, portrait ou paysage), en PDF en deux clics. |

## Quatre présentations, les mêmes données

Vous saisissez les pôles et les personnes une fois. Vous changez ensuite de présentation d'un clic.

| En rond | Colonnes |
|:---:|:---:|
| ![Organigramme en rond](captures/rond.png) | ![Organigramme en colonnes](captures/colonnes.png) |
| **Trombinoscope** | **Planning des horaires** |
| ![Trombinoscope avec photos](captures/trombinoscope.png) | ![Planning de la semaine](captures/planning.png) |

- **Pôles** (direction, administration, commercial, atelier…) avec un ou plusieurs responsables et leurs agents.
- **Photos** ajoutées directement dans l'outil, ou initiales si vous n'en mettez pas.
- **Mise en page réglable** : couleurs par pôle, tailles des textes, longueur des traits, logo en haut de page, titre et sous-titre. Les cases se déplacent à la souris dans l'aperçu.
- **Style commun** : les mêmes couleurs et réglages pour toutes vos structures, si vous le souhaitez.

## Les horaires, y compris par période

![Planning des vacances d'été à côté de celui de la période habituelle](captures/vacances.png)

- **Un horaire par pôle**, saisi une seule fois et suivi par tout le pôle. Chaque personne peut avoir son **horaire personnel**, ou pas d'horaire du tout.
- **Temps de travail** (50 %, 80 %…) et informations libres (jours, missions…).
- **Des périodes** (vacances d'été, haute saison, fêtes de fin d'année…) : pour chacune, le pôle garde le même horaire, en change, ou est fermé. Chaque personne peut avoir son propre réglage.
- **Côte à côte** : le planning d'une période à côté de celui de la période habituelle.
- La **plage horaire** s'adapte toute seule (de la première arrivée au dernier départ), et l'heure est toujours écrite sur chaque barre.

## Démarrer

1. **Téléchargez** `Organigramme.html` : ouvrez le fichier ci-dessus, puis cliquez sur l'icône **Download raw file** (ou **Code › Download ZIP**).
2. **Créez un dossier**, par exemple « Organigrammes », et rangez-y le fichier.
3. **Ouvrez** `Organigramme.html` dans **Edge** ou **Chrome**. Firefox et Safari ne conviennent pas : ils ne permettent pas à une page d'enregistrer dans un dossier.
4. **Créez votre première structure** : tapez son nom, puis cliquez sur « Créer ». La première fois, choisissez le dossier « Organigrammes » et autorisez la modification des fichiers.

<p align="center"><img src="captures/accueil.png" alt="Écran d'accueil : ouvrir une structure ou en créer une" width="520"></p>

Tout est **enregistré automatiquement** dans le dossier de la structure. Le navigateur se souvient du dossier : la fois suivante, un clic suffit.

```
Organigrammes/
├── Organigramme.html
├── style-commun.json            (si vous utilisez un style commun)
├── Atelier Lumen/
│   ├── Atelier Lumen.json       (les données de la structure)
│   └── Atelier Lumen - Colonnes.pdf
└── Association du Parc/
    └── …
```

## Faire un PDF

Cliquez sur **« Imprimer / PDF »**, puis choisissez **« Enregistrer au format PDF »**. Le nom du fichier est déjà rempli, par exemple « Atelier Lumen - Planning des horaires - Vacances d'été ».

Avec « Microsoft Print to PDF », ce nom est copié au moment du clic : collez-le avec **Ctrl+V**.

## Sécurité et vie privée

- La page déclare une **politique de sécurité (CSP)** qui bloque toute requête réseau (`default-src 'none'; connect-src 'none'`). Elle n'utilise aucune ressource externe : ni police, ni script, ni image, ni statistiques.
- **Pas de cookie, pas de compte, pas de serveur.** Le navigateur garde seulement l'autorisation d'accès au dossier et quelques préférences d'affichage.
- **Le code est lisible** en clair dans le fichier. Pour vérifier : F12, onglet Réseau, aucune requête.
- Les fichiers d'une structure contiennent des **données personnelles** (noms, horaires, photos). Gardez-les en interne et ne les publiez pas.

## Questions fréquentes

**La fenêtre de choix du dossier ne s'ouvre pas.**
Le navigateur est peut-être verrouillé par votre service informatique : l'outil a besoin de l'API « File System Access » pour les pages locales. Vous pouvez aussi travailler sans dossier : « Continuer sans ouvrir de structure », puis « Enregistrer » télécharge un fichier `.json`.

**Comment sauvegarder ?**
Copiez tout le dossier « Organigrammes » (clé USB, lecteur réseau).

**Puis-je l'utiliser dans deux onglets ?**
Évitez : chaque onglet enregistrerait par-dessus l'autre.

## Licence

[MIT](LICENSE) : libre d'utiliser, de copier, de modifier et de redistribuer, en gardant la mention de copyright.

Créé par [Dev-Moulin](https://github.com/Dev-Moulin).
