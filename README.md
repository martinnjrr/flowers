# Loves me, loves me not 🌼

Animación pixel-art de una margarita (HTML + Canvas, sin dependencias ni build).
Haz clic o toca la pantalla para quitar un pétalo; al terminar, otro toque reinicia la margarita.

## Probar en local
Abre `index.html` en el navegador.

## Subir a GitHub
```bash
git init
git add .
git commit -m "Loves me, loves me not"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/loves-me.git
git push -u origin main
```

## Publicar en Render
1. En Render: **New → Static Site** y conecta el repositorio.
2. **Build Command:** vacío (o `echo "sin build"`). **Publish Directory:** `.`
3. Deploy. (También puedes usar `render.yaml` con **New → Blueprint**.)
