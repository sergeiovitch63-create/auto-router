# Router — démos auto-écoles

Petit projet Vercel qui aiguille `/glieres` et `/foucher` vers les démos déployées séparément.

## Comment ça marche

```
tonsite.vercel.app/foucher           →  https://foucher.vercel.app/
tonsite.vercel.app/foucher/tarifs    →  https://foucher.vercel.app/tarifs
tonsite.vercel.app/glieres           →  https://glieres.vercel.app/
tonsite.vercel.app/glieres/...       →  https://glieres.vercel.app/...
tonsite.vercel.app/                  →  404
tonsite.vercel.app/n'importe-quoi    →  404
```

## Déployer

1. Push ce dossier sur un nouveau repo GitHub (ex. `auto-router`)
2. Sur vercel.com → Add Project → import ce repo
3. Framework Preset : **Other**
4. Build Command : laisser vide
5. Output Directory : `public`
6. Deploy

## Ajouter une nouvelle auto-école

Édite `vercel.json` :

```json
{
  "rewrites": [
    ...,
    { "source": "/dupont", "destination": "https://dupont.vercel.app" },
    { "source": "/dupont/:path*", "destination": "https://dupont.vercel.app/:path*" }
  ]
}
```

`git push` → Vercel redéploie automatiquement.
