# Créditos de la imagen objetivo AR (provisional)

**Estado:** provisional, solo para pruebas privadas.

**Archivo:** `cajica-inmaculada-concepcion-target.jpg`

**Origen:** descarga desde
https://turismocajica.gov.co/wp-content/uploads/2022/02/Iglesia-imaculada-scaled.webp
(2560×1707, fachada frontal).

**Derechos:** Turismo Cajicá. Todos los derechos reservados.
Esta imagen **no** debe usarse en una publicación pública del proyecto.
Roger debe reemplazarla por una fotografía propia (o con licencia adecuada)
antes de desplegar.

**Recompilar `.mind` tras cambiar la foto:**

```bash
# Convertir la foto nueva a JPG (recomendado ~1280 px de ancho)
ffmpeg -y -i ruta/foto-propia.jpg -vf "scale=1280:-1" -q:v 3 \
  public/targets/cajica-inmaculada-concepcion-target.jpg

npm run compile-target
```

El archivo compilado queda en:
`public/targets/cajica-inmaculada-concepcion.mind`
