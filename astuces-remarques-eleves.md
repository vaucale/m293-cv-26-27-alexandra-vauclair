# Astuces et remarques pour une meilleure revue de code HTML et CSS

Voici un guide qui regroupe les remarques et astuces données lors des revues de code. Il est divisé en deux parties : **HTML** et **CSS**.

---

## HTML

### Organisation et structure

- Organisez votre site avec des dossiers :

  ```
  racine-de-mon-site
    ├── css
    │   ├─ normalize.css
    │   └─ main.css
    ├── fonts
    │   └─ ma-police.woff2
    ├── img
    │   ├─ logo.svg
    │   └─ photo-plage.jpg
    ├─ favicon.ico
    └─ index.html
  ```

- Noms de fichiers et de dossiers **en minuscules**, sans espaces, sans accents ni caractères spéciaux (exemple : `css/main.css`). Windows ne fait pas la différence entre `Photo.jpg` et `photo.jpg`, mais un serveur web oui : ça marche chez vous et ça casse en ligne.

- La page d'accueil s'appelle obligatoirement **`index.html`**.

- **Chemins relatifs** : `img/photo.jpg` ou `./img/photo.jpg`. Pas de `/` au début (`/img/photo.jpg`) : il part de la racine du domaine et casse votre site sur GitHub Pages.

### Le `head`

- **Doctype** : la première ligne est toujours `<!DOCTYPE html>`.

- **Langue** : définissez la langue avec `<html lang="fr">`.

- **Encodage** : `<meta charset="UTF-8">`, tout en haut du `head`, sinon les accents s'affichent mal.

- **Viewport** : pour que votre site s'affiche correctement sur smartphone.

  ```html
  <meta name="viewport" content="width=device-width, initial-scale=1">
  ```

- **Titre** : un `<title>` pertinent, qui correspond au contenu de la page.

  ```html
  <title>Tout l'assortiment de jouets | Migros</title>
  ```

- **Favicon** : ajoutez une icône à votre site. Le bloc complet (toutes les tailles) est dans l'article [Créer une page web de base](https://m293.tirtho.ch/articles/page-web-de-base/). La version minimale :

  ```html
  <link rel="icon" href="favicon.ico">
  ```

- **CSS** : `css/normalize.css` en local (pas de CDN), puis votre `css/main.css` après.

### Règles de code

- **Indentation** : 2 ou 4 espaces, mais toujours la même dans tout le projet.

  ```html
  <main>
    <h1>Mon titre</h1>
    <p>Mon paragraphe</p>
  </main>
  ```

- **Pas d'espaces autour du `=`** :

  ```html
  <!-- Faux -->
  <ul class = "sommaire">
  <!-- Juste -->
  <ul class="sommaire">
  ```

- **Balises `<p>`** : elles contiennent des phrases, pas des mots isolés, et seulement des balises en ligne (`<strong>`, `<em>`, `<a>`, `<img>`...). Pas de `<h2>`, `<ul>` ou `<div>` dans un `<p>`.

- **Pas de `<br>` pour faire de l'espace** : utilisez le CSS (`margin`, `padding`).

- **Fin de fichier** : ajoutez une ligne vide à la fin de chaque fichier. Beaucoup d'outils (Git, terminal, certains éditeurs) considèrent qu'une ligne se termine par un retour à la ligne : sans lui, la dernière ligne est « incomplète », et Git l'affiche avec l'avertissement « No newline at end of file ».

### Structure et sens

- **Découpage** : séparez votre page en `<header>`, `<main>` et `<footer>`, avec le menu dans un `<nav>`.

- **Balises sémantiques** : utilisez les balises qui ont du sens (`<section>`, `<article>`, `<aside>`...) plutôt que des `<div>` partout.

- **Titres** : un seul `<h1>` par page. Les titres `<h1>` à `<h6>` suivent la hiérarchie du contenu, sans sauter de niveau. On ne choisit pas un `<h3>` parce qu'il est plus petit : la taille, c'est le rôle du CSS.

- **Texte alternatif** : chaque image a un attribut `alt` qui la décrit. Une image purement décorative a un `alt` vide (`alt=""`), mais présent.

  ```html
  <img src="img/fifty-burgers.png" alt="Logo Fifty Burgers">
  ```

- **Liens vers un autre site** : `target="_blank"` pour ouvrir un nouvel onglet, avec modération.

### Validation

- **Entités HTML** : `&copy;` pour ©, `&lt;` et `&gt;` pour afficher `<` et `>`.
- **Taille des images** : la taille d'affichage se règle en CSS. L'attribut `width` en HTML est accepté comme solution rapide au début.
- **Validateur** : testez votre page avec le [W3C Validator](https://validator.w3.org/nu/).
- **Accessibilité** : testez votre page avec l'extension [WAVE](https://wave.webaim.org/extension/).

---

## CSS

### Organisation et écriture

- **Noms de classes** : clairs, en minuscules, avec des tirets (`.photo-profil`, pas `.PhotoProfil` ni `.truc1`).

- **Espaces** : toujours un espace avant l'accolade et une ligne vide entre les règles.

  ```css
  h1 {
    color: red;
  }

  p {
    color: blue;
  }
  ```

- **Retour à la ligne** après chaque `,` dans un groupe de sélecteurs.

  ```css
  h1,
  h2,
  h3 {
    color: red;
  }
  ```

### Bonnes pratiques

- **Pas de style inline** (`style="..."` dans le HTML) : tout le style va dans le fichier CSS.

- **Pas de `!important`** : si une règle ne s'applique pas, cherchez pourquoi avec F12 (règle barrée, sélecteur trop faible).

- **Pas d'`id` pour le style** : utilisez des classes. Les `id` servent aux ancres (`#experience`).

- **Liens** : définissez leur style et leur effet de survol. Les liens dans un texte restent soulignés, pour qu'on les reconnaisse sans dépendre de la couleur.

  ```css
  a {
    color: steelblue;
  }

  a:hover {
    color: midnightblue;
  }
  ```

- **Images fluides** :

  ```css
  img {
    display: block;
    max-width: 100%;
    height: auto;
  }
  ```

- **Unités** : `rem` pour les tailles de texte, parce qu'elle respecte la taille de police choisie par l'utilisateur dans son navigateur. `px` reste très bien pour les bordures et les petits détails.

- **Couleurs** : noms de couleurs et codes hexadécimaux en minuscules (`steelblue`, `#1e90ff`). Regroupez votre palette dans des variables CSS :

  ```css
  :root {
    --couleur-principale: #1e90ff;
  }

  h1 {
    color: var(--couleur-principale);
  }
  ```

- **Polices** : terminez toujours votre pile de polices par une famille générique (`serif`, `sans-serif`), utilisée si les autres ne sont pas disponibles.

  ```css
  body {
    font-family: Georgia, "Times New Roman", serif;
    font-size: 1.125rem;
    line-height: 1.5;
  }
  ```

- **Contraste** : le texte doit rester lisible sur son fond. Vérifie avec WAVE.

### Détails

- **Pas d'unité pour `0`** :

  ```css
  margin: 0; /* et non 0px */
  ```

- **Images de fond** : mettez l'adresse entre guillemets.

  ```css
  background-image: url("../img/fond.jpg");
  ```

  Attention au chemin : il part du fichier CSS, pas de la page HTML. D'où le `../` pour remonter du dossier `css/main.css`.

---

Adoptez ces bonnes pratiques pour améliorer la qualité de votre code et le rendre plus facile à relire. Bonne continuation !
