# Journal de la séance 1 : HTML, CSS et Bootstrap

|                          |                                              |
| :----------------------- | :------------------------------------------- |
| **Numéro ETU**           | ETU002380                                    |
| **Nom et prénom**        | ANDRIAMASINORO Otisoa Vallinah               |
| **Date**                 | 26/12/26                                     |
| **Durée réelle**         |                                              |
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
|       | 6      |                                                                                                        |                                                                                                                                                               |                                                                                                       |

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

---

## 4\. Erreurs et corrections

| Symptôme ou message | Cause trouvée | Correction | Comment l'éviter |
| :------------------ | :------------ | :--------- | :--------------- |
|                     |               |            |                  |

---

## 5\. Défi de niveau 3 (si réalisé)

- **Défi choisi** (A, B, C ou D) :
- **Démarche suivie** :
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

**2\. Pourquoi associer `label` et champ avec `for` et `id` ?**

**3\. Effet de `col-md-6` à 500 px, puis à 900 px**

**4\. Différence entre `container` et `container-fluid`**

**5\. Priorité entre `style.css` et Bootstrap pour une même propriété**

**6\. Intérêt et coût d'un framework CSS**

---

## 7\. Bilan

- **Une notion maintenant claire** :
- **Une notion encore floue** :
- **Une ligne de code que je ne saurais pas expliquer** (fichier, ligne) :
- **Part du travail assistée par l'IA** (estimation en %) :
- **Question à poser en début de séance 2** :

### Niveau perçu après la séance

| Compétence                        | 1   | 2   | 3   | 4   |
| :-------------------------------- | :-- | :-- | :-- | :-- |
| Structure d'une page HTML         | ☐   | ☐   | ☐   | ☐   |
| Formulaire HTML                   | ☐   | ☐   | ☐   | ☐   |
| CSS (sélecteurs, boîte, priorité) | ☐   | ☐   | ☐   | ☐   |
| Grille Bootstrap                  | ☐   | ☐   | ☐   | ☐   |
| Tests responsive                  | ☐   | ☐   | ☐   | ☐   |

---

## 8\. Liste de contrôle avant rendu

- [ ] Pages validées sans erreur
- [ ] Numéro ETU renseigné en tête de journal
- [ ] Journal placé dans `journal/seance-01/` du dépôt public
- [ ] Captures à 360, 768 et 1280 px dans `journal/seance-01/captures/`
- [ ] Sources placées dans `seance-01/`, commits poussés
- [ ] Tag `seance-01` créé et poussé
