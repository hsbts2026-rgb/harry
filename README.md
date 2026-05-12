# harry

Pagina web sencilla con un formulario de suscripcion en HTML.

## Archivos

- `index.html`: pagina principal con 5 campos en el formulario.

## Publicar en GitHub

```bash
git init
git add README.md index.html
git commit -m "Agregar pagina web con formulario de 5 campos"
git branch -M main
git remote add origin https://github.com/hsbts2026-rgb/harry.git
git push -u origin main
```

## Volver a la version anterior

Para regresar al estado anterior sin borrar el historial:

```bash
git revert HEAD
```

Si despues hacemos la version con 12 campos, este comando creara un nuevo commit que revierte ese ultimo cambio y deja de nuevo la version anterior.
