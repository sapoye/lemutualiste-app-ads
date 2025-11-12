# LeMutualiste — app-ads.txt

Ce dépôt sert uniquement à héberger le fichier `app-ads.txt` pour Google AdMob via **GitHub Pages**.

## Contenu
- `app-ads.txt` : fichier de déclaration des vendeurs autorisés (IAB / AdMob).

## Instructions rapides (GitHub Pages)
1. Créez un dépôt public (ex. `lemutualiste-app-ads`) sur votre compte GitHub.
2. Uploadez ces deux fichiers (`app-ads.txt` et `README.md`) à la **racine** du dépôt.
3. Allez dans **Settings → Pages** : 
   - Source : *Deploy from a branch*
   - Branch : `main`
   - Folder : `/ (root)`
4. L’URL publique sera : `https://sapoye.github.io/lemutualiste-app-ads/app-ads.txt`.

### (Optionnel) Domaine personnalisé
- Ajoutez un domaine (ex. `ads.lemutualiste.com`) dans **Settings → Pages → Custom domain**.
- Créez un enregistrement **CNAME** dans votre DNS : `ads.lemutualiste.com` → `<votre-pseudo>.github.io`.

### Vérification AdMob
Dans **AdMob → Paramètres → app-ads.txt**, ajoutez le domaine public (par ex. `ads.lemutualiste.com`). La validation peut prendre 24–48 h.
