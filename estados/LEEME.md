# Apps de estados de Paso

Paso tiene dos apps para Android que trabajan juntas en el teléfono del negocio:

- **Paso Estados:** se ocupa de los estados de WhatsApp de Paso.
- **Paso Buzón:** baja al teléfono los videos y textos ya aprobados.

## El código no está en esta carpeta

El código de las dos apps y su compilación viven en un repositorio **privado** aparte. Ahí se generan los instalables (`PasoEstados.apk` y `PasoBuzon.apk`). Se decidió no copiarlos acá (21/12/2026) por tres motivos:

1. Para que haya una sola copia del código y no dos que se desactualicen.
2. Las versiones nuevas solo se instalan arriba de las anteriores si se compilan en el mismo repositorio de siempre, con la misma clave de firma.
3. Este repositorio es público.

Para trabajar en las apps hay que abrir ese repositorio privado, no este.

## Qué nunca va en este repositorio

- La llave de GitHub del buzón.
- La clave de firma de las apps.
- El PIN del teléfono, el código de ingreso y el número de avisos.

Esos datos se cargan en las apps, en el teléfono, y quedan solo ahí.
