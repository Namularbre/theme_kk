# 🎨 Thème Bootstrap Personnalisé - Knowledge Keeper

Ce projet contient un thème Bootstrap 5 personnalisé basé sur votre palette harmonieuse de 9 couleurs spécifiques.

---

## 📌 Palette de Couleurs

Voici les variables SCSS exactes définies dans le thème et leur correspondance avec les classes standard de Bootstrap :

| Variable SCSS | Code HEX | Rôle Bootstrap | Classe utilitaire générée |
| :--- | :--- | :--- | :--- |
| `$prussian-blue` | `#0d1b32ff` | `dark` / Arrière-plan sombre | `.bg-prussian-blue`, `.text-prussian-blue`, `.btn-prussian-blue` |
| `$alabaster-grey` | `#dbe3e7ff` | `light` / Arrière-plan clair | `.bg-alabaster-grey`, `.text-alabaster-grey`, `.btn-alabaster-grey` |
| `$ocean-mist` | `#55c2aeff` | `info` / Informations | `.bg-ocean-mist`, `.text-ocean-mist`, `.btn-ocean-mist` |
| `$golden-sand` | `#dbc858ff` | `warning` / Attention | `.bg-golden-sand`, `.text-golden-sand`, `.btn-golden-sand` |
| `$brown-red` | `#9b3431ff` | `danger` / Danger, Erreur | `.bg-brown-red`, `.text-brown-red`, `.btn-brown-red` |
| `$jungle-teal` | `#228872ff` | `success` / Succès, Validation | `.bg-jungle-teal`, `.text-jungle-teal`, `.btn-jungle-teal` |
| `$sandy-brown` | `#fca657ff` | Accent personnalisé | `.bg-sandy-brown`, `.text-sandy-brown`, `.btn-sandy-brown` |
| `$baltic-blue` | `#26619cff` | `primary` / Couleur principale | `.bg-baltic-blue`, `.text-baltic-blue`, `.btn-baltic-blue` |
| `$cinnamon-wood` | `#bf734aff` | `secondary` / Couleur secondaire | `.bg-cinnamon-wood`, `.text-cinnamon-wood`, `.btn-cinnamon-wood` |

---

## 🛠️ Installation et Dépendances

Assurez-vous d'avoir [Node.js](https://nodejs.org/) installé sur votre machine, puis installez les dépendances du projet :

```bash
npm install
```

> [!NOTE]
> Ce projet utilise `bootstrap` (version `^5.3.8`) et `sass` pour compiler les fichiers `.scss` en feuilles de style CSS prêtes à l'emploi.

---

## 🚀 Compilation du Thème

Les scripts de compilation sont configurés dans le [package.json](file:///C:/Users/namul/WebstormProjects/theme_kk/package.json).

### Compiler une fois
Pour compiler le fichier SCSS personnalisé en CSS :
```bash
npm run build-css
```

### Compiler en continu (Watch)
Pour observer en direct les changements du fichier [custom.scss](file:///C:/Users/namul/WebstormProjects/theme_kk/scss/custom.scss) et recompiler automatiquement :
```bash
npm run watch-css
```

Le fichier compilé est généré à l'emplacement [css/custom.css](file:///C:/Users/namul/WebstormProjects/theme_kk/css/custom.css).

---

## 💻 Utilisation dans vos pages HTML

Pour appliquer le thème à votre page HTML, incluez simplement le fichier CSS compilé dans le `<head>` de votre document :

```html
<link rel="stylesheet" href="css/custom.css">
```

### Exemples d'intégration :

#### Boutons
Vous pouvez utiliser les classes Bootstrap classiques ou appeler directement vos boutons personnalisés par leur nom de couleur :
```html
<!-- Rôle sémantique Bootstrap classique -->
<button class="btn btn-primary">Bouton Principal (Baltic Blue)</button>
<button class="btn btn-success">Valider (Jungle Teal)</button>

<!-- Nom exact de la couleur -->
<button class="btn btn-prussian-blue text-white">Prussian Blue</button>
<button class="btn btn-sandy-brown">Sandy Brown</button>
```

#### Utilitaires de couleur (Texte & Backgrounds)
```html
<div class="bg-prussian-blue text-alabaster-grey p-4 rounded">
  Ce bloc utilise Prussian Blue comme fond et Alabaster Grey comme texte.
</div>
```

---

## 🖥️ Démo Interactive
Ouvrez le fichier [index.html](file:///C:/Users/namul/WebstormProjects/theme_kk/index.html) dans votre navigateur pour accéder au **tableau de bord de démo**. Il contient :
1. Une grille des couleurs interactives avec un bouton pour **copier le code HEX** ou la variable dans votre presse-papiers.
2. Des exemples de tous les types de boutons, alertes, badges de statuts et formulaires mis à jour en direct avec votre thème.
