# monio-privacy

Sitio web estático que aloja la **Política de Privacidad** de la app Android [Monio](https://play.google.com/store/apps).

## URL pública

Una vez publicada, la política está disponible en:

```
https://<tu-usuario>.github.io/monio-privacy/
```

Esta URL es la que se usa en:

- Google Play Console → Ficha de la app → Política de privacidad
- La app Android → Ajustes → Información → Política de privacidad (`R.string.privacy_policy_url`)

## Cómo publicar (GitHub Pages)

1. Crear un repositorio público en GitHub llamado `monio-privacy`.
2. Subir este `index.html` y este `README.md`.
3. En el repo: **Settings → Pages → Source: Deploy from branch → main → / (root) → Save**.
4. Esperar 1–2 minutos. La URL de arriba estará activa.

## Cómo actualizar

Editar `index.html`, hacer commit, push. GitHub Pages republica solo en ~1 min.

Recordar actualizar también la fecha de "Última actualización" en el HTML cada vez que se cambie el contenido.
