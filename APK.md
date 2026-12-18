# Appli Android (APK)

L'APK est construit automatiquement par GitHub (fichier `.github/workflows/apk.yml`) : le site est emballé avec Capacitor, signé, puis ajouté à une Release.

## Une seule fois : créer ta clé de signature

Cette clé doit rester la même pour toujours, sinon Android refuse les mises à jour. Garde-en une copie en lieu sûr (jamais dans le dépôt).

```bash
keytool -genkeypair -v -keystore seraph.jks -alias seraph -keyalg RSA -keysize 2048 -validity 10000
base64 -w0 seraph.jks
```

Dans GitHub → dépôt → Settings → Secrets and variables → Actions → New repository secret, crée :

| Nom | Valeur |
|---|---|
| `KEYSTORE_B64` | le texte affiché par la commande `base64` |
| `KEYSTORE_PASSWORD` | le mot de passe du keystore |
| `KEY_ALIAS` | `seraph` |
| `KEY_PASSWORD` | le mot de passe de la clé (le même si tu n'en as mis qu'un) |

## Publier une version

1. Change `const VERSION = '…'` dans `index.html` (par exemple `2026-12-19.2`).
2. Pousse le code, puis le tag correspondant, avec un `v` devant :

```bash
git tag v2026-12-19.2 && git push origin v2026-12-19.2
```

3. Après quelques minutes, `Seraph.apk` apparaît dans l'onglet **Releases**.

## Mises à jour sur le téléphone

L'appli compare sa version à la dernière Release. Si elle est plus récente, un message « Nouvelle version disponible » apparaît sur l'accueil avec un bouton qui télécharge l'APK. Android demande ensuite de valider l'installation. Les réglages sont conservés, à condition que la clé de signature soit la même.
