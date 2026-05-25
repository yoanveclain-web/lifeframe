# 🎬 LIFEFRAME PWA - Installation sur ton téléphone

## Méthode 1 — La plus simple (GitHub Pages gratuit)

### Étape 1 : Crée un compte GitHub
- Va sur https://github.com
- Inscris-toi (c'est gratuit)

### Étape 2 : Crée un nouveau repository
- Clique sur **"New repository"**
- Nom : **lifeframe**
- Coche **"Public"**
- Coche **"Add a README"**
- **Create repository**

### Étape 3 : Upload les fichiers
- Dans ton repo, clique sur **"Add file"** → **"Upload files"**
- Glisse-dépose les 5 fichiers :
  - `index.html`
  - `manifest.json`
  - `sw.js`
  - `icon-192.png`
  - `icon-512.png`
- **Commit changes** en bas

### Étape 4 : Active GitHub Pages
- Dans ton repo, va dans **Settings** (onglet en haut)
- À gauche, clique **Pages**
- Source : **Deploy from a branch**
- Branch : **main** / Folder : **/ (root)**
- **Save**

### Étape 5 : Attends 1-2 minutes
GitHub te donne une URL du type :
**https://ton-pseudo.github.io/lifeframe/**

### Étape 6 : Sur ton téléphone
1. Ouvre l'URL dans Chrome
2. Une bannière "Installer Lifeframe" apparaîtra (ou menu Chrome → "Ajouter à l'écran d'accueil")
3. **Installer**
4. 🎉 Icône Lifeframe sur ton écran d'accueil, ça marche comme une vraie app !

---

## Méthode 2 — Test rapide local (sans installation app)

Si tu veux juste tester immédiatement :
1. Double-clique sur `index.html`
2. Ça s'ouvre dans Chrome sur ton PC

Mais pour l'installation mobile, il FAUT héberger sur le web (GitHub Pages = solution gratuite).

---

## Avantages PWA vs Expo

✅ Pas de bug Android  
✅ Installation en 1 clic  
✅ Marche hors-ligne après la 1ère ouverture  
✅ Icône sur l'écran d'accueil  
✅ Plein écran sans barre de navigateur  
✅ Tu peux mettre à jour facilement (juste push sur GitHub)  
✅ Tu peux partager le lien à n'importe qui  

---

## Pour aller plus loin

- **Domaine perso** : tu peux acheter un domaine (lifeframe.app par exemple) et le lier à GitHub Pages
- **Vraie app Play Store** : il existe des outils comme PWABuilder.com qui transforment ta PWA en APK Android et la publient sur le Play Store
