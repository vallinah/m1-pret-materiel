# Journal de la séance 1 : HTML, CSS et Bootstrap

|                          |                                              |
| :----------------------- | :------------------------------------------- |
| **Numéro ETU**           | ETU002380                                    |
| **Nom et prénom**        | ANDRIAMASINORO Otisoa Vallinah               |
| **Date**                 | 26/12/26                                     |
| **Durée réelle**         | 2 heures                                     |
| **Dépôt public**         | https://github.com/vallinah/m1-pret-materiel |
| **Chemin de ce journal** | `journal/seance-01/journal-seance-01.md`     |
| **Dernier commit**       |                                              |

---

## 1\. Avant de commencer (3 min)

Auto-évaluation de départ : cochez le niveau perçu, de 1 (jamais fait) à 4 (je pourrais l'enseigner).

| Compétence                        | 1   | 2   | 3   | 4   |
| :-------------------------------- | :-- | :-- | :-- | :-- |
| Structure d'une page HTML         | ☐   | ☐   | ☒   | ☐   |
| Formulaire HTML                   | ☐   | ☐   | ☒   | ☐   |
| CSS (sélecteurs, boîte, priorité) | ☐   | ☒   | ☐   | ☐   |
| Grille Bootstrap                  | ☐   | ☒   | ☐   | ☐   |
| Tests responsive                  | ☐   | ☒   | ☐   | ☐   |

---

## 2\. Journal des étapes

Une ligne par étape, remplie pendant le travail.

| Heure | Partie | Actions réalisées                                                                                      | Difficulté rencontrée                                                                                                                                         | Solution trouvée                                                                                      |
| :---- | :----- | :----------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------ | :---------------------------------------------------------------------------------------------------- |
| 19:30 | 1      | Squelette liste.html complété, 3 équipements saisis                                                    | Comprendre la signification, le rôle et l'utilité des différentes balises et attributs HTML, ainsi que leur utilisation dans la structuration d'une page web. | Comprendre le rôle de chaque balise et de savoir comment les utiliser correctement dans le code HTML. |
| 20:03 | 2      | Création et complétion de formulaire.html avec les champs nom, e-mail, équipement, dates et remarques. |
| 20:20 | 3      | Intégration de bootstrap                                                                               |                                                                                                                                                               |                                                                                                       |
| 20:40 | 4      | Test responsive                                                                                        |                                                                                                                                                               |                                                                                                       |
| 20:58 | 5      | Construction de détail.html                                                                            |                                                                                                                                                               |                                                                                                       |
| 21:29 | 6      | Activation de mode sombre                                                                              |                                                                                                                                                               |                                                                                                       |

### Questions posées par le TP

**Partie 1 : à quoi sert `meta viewport` ? Pourquoi séparer `thead` et `tbody` ?**

> Réponse : `meta viewport` sert à adapter la page à la taille de l'écran. Il faut séparer `thead` et `tbody` pour bien distinguer l'entête du tableau et les contenus, pour mieux manipuler les données et pour avoir une meilleure structure.

**Partie 2 : quelle différence entre `id` et `name` ? Laquelle servira à PHP ?**

> Réponse : `id` est l'identification unique d'un champ qui le distingue des autres et `name` est nom de la donnée qui sera envoyée au serveur lorsque le formulaire est soumis. C'est `name` qui servira à PHP.

**Partie 4 : à quelle largeur la navigation se replie-t-elle ? Quelle classe commande ce seuil ?**

> Réponse : La navigation est repliée à 768 px et à 360 px. La classe navbar-expand-lg commande ce comportement.

---

## 3\. Journal IA

Un bloc par échange. Si aucune IA n'est utilisée, écrivez « aucun usage » et passez à la section suivante.

### Échange n° 1

- **Partie / niveau** : Partie 3 – Niveau 2, semi-guidé : habiller le tableau avec Bootstrap.
- **Essai seul avant le prompt** (durée, résultat) : J'ai essayé d'ajouter les couleurs aux états du tableau en utilisant les classes Bootstrap comme bg-primary, text-bg-success et text-bg-danger. Cependant, je n'arrivais pas à obtenir correctement les pastilles de couleur. (5 minutes)
- **Prompt envoyé** : Comment ajouter des couleurs aux états (vert, orange, rouge) avec Bootstrap, sous forme de pastilles
- **Réponse retenue** (résumé) : j'ai appris qu'il fallait utiliser la balise `span` avec la classe badge et les classes de couleur Bootstrap
- **Réponse rejetée ou modifiée**, avec la raison :
- **Vérification effectuée** (documentation, test dans le navigateur, validateur) : Test dans le navigateur
- **Apprentissage** (une phrase, avec vos mots) : j'ai compris que la classe badge permet de créer des petites pastilles et que text-bg-success, text-bg-warning et text-bg-danger permettent de leur donner des couleurs différentes.

### Échange n° 2

- **Partie / niveau** : Partie 6 – Niveau 3, défi A : Thème sombre (25 min).
- **Essai seul avant le prompt** : J'ai essayé de comprendre comment activer le mode sombre avec Bootstrap 5.3.3 en utilisant data-bs-theme="dark", mais je ne savais pas comment créer un bouton permettant de passer du mode clair au mode sombre.
- **Prompt envoyé** : Comment activer data-bs-theme="dark" avec un bouton de bascule en JavaScript d'une dizaine de lignes avec Bootstrap 5.3.3 ?
- **Réponse retenue** : J'ai retenu l'utilisation de addEventListener("click", ...) pour écouter les clics sur le bouton. Lorsqu'on clique dessus, JavaScript vérifie le thème actuel avec getAttribute("data-bs-theme"), puis change le thème entre dark et light avec setAttribute(). Le texte du bouton change également selon le thème activé.
- **Réponse rejetée ou modifiée** :
- **Vérification effectuée** : Test dans le navigateur
- **Apprentissage** : 'ai appris que Bootstrap 5.3 possède un système de thèmes intégré grâce à data-bs-theme et que JavaScript permet de changer facilement de thème avec un événement au clic.

---

## 4\. Erreurs et corrections

| Symptôme ou message | Cause trouvée | Correction | Comment l'éviter |
| :------------------ | :------------ | :--------- | :--------------- |
|                     |               |            |                  |

---

## 5\. Défi de niveau 3 (si réalisé)

- **Défi choisi** (A, B, C ou D) : A
- **Démarche suivie** : recherche sur documentation bootstrap puis assistée par IA
- **Résultat** (captures dans `journal/seance-01/captures/`) :
- **Limites constatées** :

Pour le défi C (Tailwind), complétez la comparaison :

| Critère                                   | Bootstrap | Tailwind |
| :---------------------------------------- | :-------- | :------- |
| Nombre de classes sur la page liste       |           |          |
| Lisibilité du HTML                        |           |          |
| Rapidité pour obtenir un premier résultat |           |          |
| Liberté de personnalisation               |           |          |

---

## 6\. Auto-évaluation finale (sans IA, de mémoire)

**1\. Quatre balises sémantiques de structure et leur rôle**
`header` : représente l'en-tête de la page.
`nav` : contient les liens de navigation.
`main` : contient le contenu principal de la page.
`footer` : représente le pied de page.

**2\. Pourquoi associer `label` et champ avec `for` et `id` ?**
Pour que lorsqu'on clique sur le label, le curseur se place automatiquement dans le champ correspondant.

**3\. Effet de `col-md-6` à 500 px, puis à 900 px**
À 500 px : le champ occupe toute la largeur.
À 900 px : le champ occupe la moitié de la largeur.

**4\. Différence entre `container` et `container-fluid`**
container : crée un conteneur centré avec une largeur qui dépend de la taille de l'écran.
container-fluid : occupe toute la largeur disponible de l'écran.

**5\. Priorité entre `style.css` et Bootstrap pour une même propriété**
Si les deux fichiers définissent la même propriété, c'est la dernière règle chargée qui prend la priorité.

**6\. Intérêt et coût d'un framework CSS**
L'intérêt est de faciliter et d'accélérer la création d'un site responsive. Le coût est qu'il faut apprendre ses classes.

---

## 7\. Bilan

- **Une notion maintenant claire** : Je comprends mieux comment utiliser les classes Bootstrap pour organiser une page, styliser un tableau, mettre des pastilles de couleur et rendre un formulaire responsive.
- **Une notion encore floue** : Je dois encore mieux comprendre certaines classes Bootstrap, notamment leur utilisation et leurs différences ainsi que les seuils responsive de Bootstrap
- **Une ligne de code que je ne saurais pas expliquer** (fichier, ligne) : addEventListener("click", function() {...}) dans le fichier HTML de la page : je comprends son utilisation, mais je dois encore approfondir le fonctionnement des événements JavaScript.
- **Part du travail assistée par l'IA** (estimation en %) : 25 %.
- **Question à poser en début de séance 2** :

### Niveau perçu après la séance

| Compétence                        | 1   | 2   | 3   | 4   |
| :-------------------------------- | :-- | :-- | :-- | :-- |
| Structure d'une page HTML         | ☐   | ☐   | ☐   | ☒   |
| Formulaire HTML                   | ☐   | ☐   | ☐   | ☒   |
| CSS (sélecteurs, boîte, priorité) | ☐   | ☒   | ☐   | ☐   |
| Grille Bootstrap                  | ☐   | ☐   | ☒   | ☐   |
| Tests responsive                  | ☐   | ☐   | ☐   | ☒   |

---

## 8\. Liste de contrôle avant rendu

- [x] Pages validées sans erreur
- [x] Numéro ETU renseigné en tête de journal
- [x] Journal placé dans `journal/seance-01/` du dépôt public
- [x] Captures à 360, 768 et 1280 px dans `journal/seance-01/captures/`
- [x] Sources placées dans `seance-01/`, commits poussés
- [x] Tag `seance-01` créé et poussé
