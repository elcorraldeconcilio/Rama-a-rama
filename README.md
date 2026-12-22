# Rama a rama

La gran carrera de la ardilla roja por cinco bosques ibéricos.

- `www/` — el juego (HTML, con las fuentes incluidas para jugar sin conexión).
- `assets/` — icono y pantalla de inicio de la app.
- `keystore/debug.keystore` — firma de prueba (no es secreta): hace que cada APK nueva se instale encima de la anterior.
- `.github/workflows/build-apk.yml` — GitHub compila la APK solo cada vez que subes cambios.

Para actualizar el juego: sustituye `www/index.html` y GitHub fabricará una APK nueva en la pestaña Actions.
