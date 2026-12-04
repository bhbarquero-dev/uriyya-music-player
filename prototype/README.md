# Prueba Fase 0

Página desechable para validar Firefox y Chrome 138 en macOS 11 antes de migrar a PWA. No forma parte de la app.

## Publicado

https://bhbarquero-dev.github.io/uriyya-music-player/prototype/

Se despliega con `.github/workflows/prototype-pages.yml` al hacer push a la rama `claude/awesome-allen-9z4p1n`. Para la prueba offline: abrir la página una vez, apagar el Wi-Fi y recargar.

## Ejecutar en local (alternativa)

```bash
cd prototype
ruby -run -e httpd . -p 8000
```

Abrir `http://localhost:8000`. Debe ser `localhost`; una IP no es contexto seguro.

## Pruebas

**Firefox**
1. Elegir la carpeta real de música. Anotar el tiempo, si aparece algún aviso y si encuentra `_uriyya/backup.json`. Para verificarlo, primero hay que crearlo con Chrome (paso 2 de Chrome) o a mano.
2. Clic en una canción: debe sonar.
3. "Descargar backup 3 veces seguidas": anotar si bloquea, pregunta o nombra los archivos `(1)`, `(2)`.
4. Detener el servidor (Ctrl+C) y recargar: la página debe abrir.

**Chrome 138**
1. "Elegir carpeta" y aceptar edición.
2. "Escribir _uriyya/backup.json".
3. Cerrar Chrome por completo, reabrir y pulsar "Recuperar acceso guardado". Anotar el permiso que muestra el registro.

Copiar el contenido de "Registro" de cada navegador y compartirlo.
