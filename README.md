# Crée ton CV HTML en ligne

Alexandra Vauclair

**C'est ton tour !** Réalise cet exercice étape par étape.
Une fois terminé, compare ton travail avec la **Check-list** en bas de page.

## Contexte

Tu cherches du travail et tu décides de créer ton CV en ligne.
Pour cela, tu vas créer ta première page HTML et la publier sur Internet.

> Pour t'aider, tu peux t'inspirer de [cet exemple de CV](https://m293.tirtho.ch/exemples/cv-dexter/)

## Avant de commencer

Termine les **modules 1 à 3 de Nuxy** : structure d'une page, liens, images et tableaux, HTML sémantique.

## Avant de publier ton CV : tes données personnelles

Ton dépôt et ton site sont **publics** : n'importe qui peut les voir, et un moteur de recherche peut les retrouver, même longtemps après. Une page supprimée reste souvent accessible.

- Ton prénom, ta formation, tes compétences et tes centres d'intérêt : pas de problème.
- Ton adresse, ton numéro de téléphone, ta date de naissance ou ta photo : ce sont des **données personnelles**. Ne les mets pas.
- Pour la photo, utilise un **avatar** ou une **illustration**.
- Pour l'e-mail, une adresse suffit comme contact. Mieux : un **alias** (par exemple avec Proton Pass), que tu peux désactiver en cas de spam.

> **Tu préfères ne rien mettre de toi ?** Pas de souci : fais le CV d'un **personnage fictif**, d'un **artiste** ou d'une personnalité que tu aimes. Le but est d'apprendre le HTML, pas de raconter ta vie.

La bonne question : *« Est-ce que je serais à l'aise si un employeur, un inconnu ou ma famille tombait là-dessus dans cinq ans ? »* Si la réponse est non, ça n'a rien à faire sur la page.

## Mise en place

1. Crée ton dépôt à partir de ce modèle en cliquant sur ce lien : [**Créer mon dépôt CV**](https://github.com/new?template_owner=divtec-cejef&template_name=293-TTI-HTML-CV&name=m293-cv-26-27-prenom-nom&visibility=public)
   * Owner : vérifie que c'est **ton compte**
   * Repository name : remplace `prenom-nom` par tes prénom et nom, par exemple `m293-cv-26-27-laure-dinateur` (minuscules, tirets, sans accents)
   * Visibilité : **Public** (obligatoire pour GitHub Pages)
   * Laisse **Include all branches** décoché
1. **Clone** ton nouveau dépôt dans WebStorm (bouton vert **Code → HTTPS**, puis **Clone Repository** dans WebStorm).
   * Range-le dans un dossier local, **pas dans OneDrive** ni un autre dossier synchronisé.
1. Pour l'instant, tu travailles **uniquement sur la branche `main`** : tu modifies, tu **commit**, tu **push**.

## Ta mission

1. Crée un fichier `index.html` **à la racine** du dépôt (exactement ce nom, en minuscules).
1. Lis et mets en pratique les 5 étapes de l'article [Créer une page web de base avec HTML et CSS](https://m293.tirtho.ch/articles/page-web-de-base/)
   1. Ajoute les éléments de base à ton fichier `index.html`
   1. Ajoute le reset CSS _Normalize.css_ (copie-le dans un dossier `css/main.css`)
   1. Crée un fichier CSS de base `css/main.css` et ajoute les styles de base
      * Le nom du fichier CSS est libre (`css/main.css`, `style.css`...), tant que ton `<link>` pointe dessus. Dans cet exercice, on utilise `css/main.css`.
   1. Crée et ajoute une **icône** à ton site (une seule ligne `<link rel="icon">` suffit)
   1. Crée la structure de base de ta page avec un **entête**, un **contenu principal** et un **pied de page**.
1. Dans l'entête, ajoute une **image** (avatar ou illustration, voir plus haut).
   * Un clic dessus ouvre l'image dans un nouvel onglet.
   > **Ton image est trop grande ?** Ajoute l'attribut `width` sur ta balise `<img>` pour l'afficher plus petite, par exemple `<img src="img/photo.jpg" alt="..." width="200">`. C'est une solution rapide : idéalement, la taille d'affichage se règle en CSS, ce que tu apprendras ensuite.
1. Toujours dans l'entête, crée un **menu de navigation** avec **trois liens** vers les sections de ta page. Pour l'instant, laisse les liens vides : `<a href="#">Mon expérience</a>`
   * Mon expérience
   * Mes compétences
   * Ma formation
1. Dans le contenu principal, insère ton **nom** et ton **prénom** dans un **titre de niveau 1**.
1. Juste après le titre principal, ajoute **trois `<section>`**, chacune avec un **titre `<h2>`**.
   * Mon expérience (n'hésite pas à en inventer)
   * Mes compétences (ce que tu maîtrises en informatique)
   * Ma formation (ton parcours scolaire)
   * _Chaque section contient un paragraphe ou une liste à puces._
1. Ajoute une **ancre** à tes titres de niveau 2 avec un attribut `id`.
    ```html
    <h2 id="experience">Mon expérience</h2>
    ```
1. Modifie les liens de ton menu pour qu'ils pointent vers tes `id`.
    ```html
    <a href="#experience">Mon expérience</a>
    ```
1. Dans le pied de page, ajoute le copyright, l'**année actuelle** et ton adresse e-mail (cliquable).
1. Publie ton CV sur **GitHub Pages** : Settings → Pages → Deploy from a branch → `main`, dossier `/ (root)` → Save.
   * [Vidéo « Créer et publier une page HTML avec GitHub »](https://www.youtube.com/watch?v=W7Appo5snbQ)

> **Commit** et **push** régulièrement. Un bon message de commit complète la phrase « Ce commit va… », par exemple « Ajouter le menu de navigation ».

## Check-list

- [ ] Ton CV est une page `index.html` à la racine du dépôt.
- [ ] Ton nom et ton prénom sont visibles dans l'onglet de la page.
- [ ] L'icône de la page s'affiche dans l'onglet.
- [ ] La page contient un entête `<header>`, un contenu principal `<main>` et un pied de page `<footer>`.
- [ ] Dans l'entête, on trouve ton image (avatar ou illustration).
- [ ] L'image est un lien qui ouvre l'image dans un nouvel onglet.
- [ ] Le menu permet d'atteindre les trois sections (expérience, compétences, formation).
- [ ] Le titre principal est un `<h1>` avec ton nom et ton prénom.
- [ ] La page a trois `<section>`, chacune avec un titre `<h2>`.
- [ ] Chaque section contient au minimum un paragraphe ou une liste à puces.
- [ ] Le pied de page affiche le copyright, l'année actuelle et ton e-mail.
- [ ] Ton e-mail est un lien cliquable (`mailto:`).
- [ ] Aucune donnée personnelle sensible (adresse, téléphone, date de naissance, photo).
- [ ] Noms de fichiers en minuscules, sans espace ni accent.
- [ ] Ton CV est publié sur GitHub Pages.

## Rendu

Dans le **devoir Teams**, rends :
1. L'adresse de ton site GitHub Pages (du type `https://ton-compte.github.io/m293-cv-26-27-prenom-nom/`)
1. Le lien de ton dépôt GitHub

# Prochaine étape

La suite (mettre ton CV en forme avec du CSS) te sera donnée en classe le 22 décembre.
