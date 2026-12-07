# Organigramme

**L'organigramme et le planning du personnel de vos écoles, prêts à imprimer. Un seul fichier, rien à installer, 100 % hors ligne.**

![L'outil : le panneau de saisie à gauche, l'aperçu de la page à droite](captures/interface.png)

<sub>Toutes les captures utilisent une école et des noms inventés.</sub>

---

## En bref

|  |  |
|---|---|
| 📄 **Un seul fichier** | `Organigramme.html`, à ouvrir dans Microsoft Edge ou Google Chrome. Pas d'installation, pas de compte, pas de droits administrateur. |
| 🔒 **Hors ligne** | La page interdit elle-même toute connexion : rien n'est envoyé, nulle part. |
| 🏫 **Plusieurs écoles** | Un dossier par école, sur votre ordinateur ou un lecteur réseau. |
| 🖨️ **Prêt à imprimer** | Chaque présentation tient sur une page (A4 ou A3, portrait ou paysage), en PDF en deux clics. |

## Quatre présentations, les mêmes données

Vous saisissez les pôles et les personnes une fois. Vous changez ensuite de présentation d'un clic.

| En rond | Colonnes |
|:---:|:---:|
| ![Organigramme en rond](captures/rond.png) | ![Organigramme en colonnes](captures/colonnes.png) |
| **Trombinoscope** | **Planning des horaires** |
| ![Trombinoscope avec photos](captures/trombinoscope.png) | ![Planning de la semaine](captures/planning.png) |

- **Pôles** (direction, enseignants, ATSEM, restauration, entretien, animation…) avec un ou plusieurs responsables et leurs agents.
- **Photos** ajoutées directement dans l'outil, ou initiales si vous n'en mettez pas.
- **Mise en page réglable** : couleurs par pôle, tailles des textes, longueur des traits, logo en haut de page, titre et sous-titre. Les cases se déplacent à la souris dans l'aperçu.
- **Style commun** : les mêmes couleurs et réglages pour toutes vos écoles, si vous le souhaitez.

## Les horaires, y compris pendant les vacances

![Planning des vacances d'été à côté de celui de la période scolaire](captures/vacances.png)

- **Un horaire par pôle**, saisi une seule fois et suivi par tout le pôle. Chaque personne peut avoir son **horaire personnel**, ou pas d'horaire du tout.
- **Temps de travail** (50 %, 80 %…) et informations libres (classe, jour de décharge…).
- **Une période par vacances** (Toussaint, Noël, été…) : pour chacune, le pôle garde le même horaire, en change, ou est fermé. Chaque personne peut avoir son propre réglage.
- **Côte à côte** : le planning d'une période de vacances à côté de celui de la période scolaire.
- La **plage horaire** s'adapte toute seule (de la première arrivée au dernier départ), et l'heure est toujours écrite sur chaque barre.

## Démarrer

1. **Téléchargez** `Organigramme.html` : ouvrez le fichier ci-dessus, puis cliquez sur l'icône **Download raw file** (ou **Code › Download ZIP**).
2. **Créez un dossier**, par exemple « Organigrammes », et rangez-y le fichier.
3. **Ouvrez** `Organigramme.html` dans **Edge** ou **Chrome**. Firefox et Safari ne conviennent pas : ils ne permettent pas à une page d'enregistrer dans un dossier.
4. **Créez votre première école** : tapez son nom, puis cliquez sur « Créer ». La première fois, choisissez le dossier « Organigrammes » et autorisez la modification des fichiers.

<p align="center"><img src="captures/accueil.png" alt="Écran d'accueil : ouvrir une école ou en créer une" width="520"></p>

Tout est **enregistré automatiquement** dans le dossier de l'école. Le navigateur se souvient du dossier : la fois suivante, un clic suffit.

```
Organigrammes/
├── Organigramme.html
├── style-commun.json            (si vous utilisez un style commun)
├── École des Tilleuls/
│   ├── École des Tilleuls.json  (les données de l'école)
│   └── École des Tilleuls - Colonnes.pdf
└── École du Parc/
    └── …
```

## Faire un PDF

Cliquez sur **« Imprimer / PDF »**, puis choisissez **« Enregistrer au format PDF »**. Le nom du fichier est déjà rempli, par exemple « École des Tilleuls - Planning des horaires - Vacances d'été ».

Avec « Microsoft Print to PDF », ce nom est copié au moment du clic : collez-le avec **Ctrl+V**.

## Sécurité et vie privée

- La page déclare une **politique de sécurité (CSP)** qui bloque toute requête réseau (`default-src 'none'; connect-src 'none'`). Elle n'utilise aucune ressource externe : ni police, ni script, ni image, ni statistiques.
- **Pas de cookie, pas de compte, pas de serveur.** Le navigateur garde seulement l'autorisation d'accès au dossier et quelques préférences d'affichage.
- **Le code est lisible** en clair dans le fichier. Pour vérifier : F12, onglet Réseau, aucune requête.
- Les fichiers d'une école contiennent des **données personnelles** d'agents (noms, horaires, photos). Gardez-les au sein de votre service et ne les publiez pas.

## Questions fréquentes

**La fenêtre de choix du dossier ne s'ouvre pas.**
Le navigateur est peut-être verrouillé par votre service informatique : l'outil a besoin de l'API « File System Access » pour les pages locales. Vous pouvez aussi travailler sans dossier : « Continuer sans ouvrir d'école », puis « Enregistrer » télécharge un fichier `.json`.

**Comment sauvegarder ?**
Copiez tout le dossier « Organigrammes » (clé USB, lecteur réseau).

**Puis-je l'utiliser dans deux onglets ?**
Évitez : chaque onglet enregistrerait par-dessus l'autre.

## Licence

[MIT](LICENSE) : libre d'utiliser, de copier, de modifier et de redistribuer, en gardant la mention de copyright.

Créé par [Dev-Moulin](https://github.com/Dev-Moulin).
