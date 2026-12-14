# MirrorDeck

**MirrorDeck** es una aplicación de Windows, de Roden Labs, para ver y usar tu celular Android en la PC por WiFi (con ADB y scrcpy), transmitirlo a OBS, grabarlo y, desde la versión 4.3, ordenar el celular con la sección **Optimizar celular**.

**MirrorDeck** is a Windows app by Roden Labs to see and use your Android phone on your PC over WiFi (using ADB and scrcpy), stream it to OBS, record it and, since version 4.3, tidy up your phone with the **Optimize phone** section.

- Sitio / Website: https://mirrordeck.netlify.app
- Descargar / Download: pestaña **Releases** de este repositorio, o el botón del sitio. / **Releases** tab of this repository, or the button on the website.
- Términos / Terms: https://mirrordeck.netlify.app/terms.html · Privacidad / Privacy: https://mirrordeck.netlify.app/privacy.html
- Soporte / Support: rodenlabsapps@gmail.com

## Qué hay en este repositorio / What is in this repository

Este repositorio **no contiene código fuente**. Solo tiene:

- **Releases**: los instaladores de MirrorDeck. La aplicación consulta acá si hay una versión nueva.
- **`apps_db.json`**: la base de datos de apps de la sección *Optimizar celular* (descripción y nivel de riesgo de cada paquete de Android). MirrorDeck la descarga sola para mantener la lista al día sin tener que reinstalar.

This repository does **not** contain source code. It only holds the **Releases** (installers, which the app checks for updates) and **`apps_db.json`** (the app database used by *Optimize phone*, downloaded automatically by MirrorDeck).

## Licencia / License

© Roden Labs. Todos los derechos reservados. / All rights reserved.
MirrorDeck usa componentes de terceros con sus propias licencias (scrcpy y ADB, FFmpeg, CustomTkinter, pyaxmlparser); ver la sección *Acerca de* dentro de la app.
