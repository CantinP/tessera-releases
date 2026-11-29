# Tessera : releases

Dépôt public qui ne contient que les exécutables publiés et le manifest de mise à jour lu
par les applications Tessera.

- Les installeurs sont joints aux [releases](../../releases) de ce dépôt.
- `manifest.json` décrit la dernière version de chaque canal.

## Format de `manifest.json`

```json
{
  "app": "tessera",
  "channels": {
    "pc": {
      "version": "X.Y.Z",
      "url": "https://github.com/CantinP/tessera-releases/releases/download/vX.Y.Z/…",
      "sha256": "empreinte SHA-256 du fichier, en hexadécimal",
      "signature": "signature Ed25519, en base64"
    },
    "android": { "version": "…", "url": "…", "sha256": "…", "signature": "…" }
  }
}
```

Une version `0.0.0` aux champs vides signifie que rien n'est encore publié sur ce canal.

## Vérifications faites par les applications

1. La version annoncée est plus récente que la version installée.
2. L'adresse commence par `https://github.com/CantinP/tessera-releases/releases/download/`.
3. Le SHA-256 du fichier téléchargé est celui annoncé.
4. La signature Ed25519, vérifiée avec la clé publique intégrée à l'application, couvre
   exactement ce texte (chaque ligne se termine par un saut de ligne) :

   ```
   tessera-update
   <canal>
   <version>
   <sha256>
   ```

Aucun installeur n'est lancé si une vérification échoue, ni sans l'accord de l'utilisateur.

Le manifest est écrit par la chaîne de publication ; la clé privée de signature ne figure
dans aucun dépôt.
