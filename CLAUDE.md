# Paso — Bebidas y Mini Market

Repositorio único del negocio (Reconquista, Argentina). Este repositorio es **público**.

## Con quién trabajás

Ferna es el dueño. No es programador y está aprendiendo.

- Hablale en español rioplatense, simple y sin tecnicismos. Explicá el porqué en una o dos líneas, en términos del negocio (la cajera, el cliente, la plata).
- Muchas veces dicta desde el celular: respuestas cortas.
- **Pedí permiso antes de cada paso que cambie algo** (tocar código, instalar, subir a GitHub). Mirar, leer y probar en copias no necesita permiso.
- Decí siempre lo que no se hizo, lo que falló y lo que no se pudo probar.

## Reglas que no se negocian

1. **Nunca pidas ni aceptes en el chat** contraseñas, PIN, códigos de entrada, llaves ni tokens (Firebase, Mercado Pago, Telegram, GitHub). Se cargan directo en la caja, en Firebase o en el teléfono. Si Ferna pega uno, avisale y pedile que lo cambie.
2. **Nada privado en este repositorio.** No se suben: llaves ni claves de firma, reglas de Firebase, copias de seguridad `.json` (tienen datos de socios), el RESUMEN del proyecto, instalables `.apk`.
3. **Mudar no es cambiar.** Cuando se mueve o reordena algo, el código pasa tal cual. Las mejoras van en otra tanda.
4. **No se borra ningún repositorio** ni se sube nada sin que Ferna lo pida.

## Qué hay en cada carpeta

| Carpeta | Qué es | Dirección |
|---|---|---|
| `caja/` | La caja (POS): programa web que usa la cajera en la compu y Ferna en el celu | `https://ferq32-ship-it.github.io/Paso/caja/` |
| `club/` | Página del Club Paso para clientes (la que abre el QR) | `https://ferq32-ship-it.github.io/Paso/club/` |
| `banners/` | Copia de respaldo de los carteles para imprimir (ver su LEEME) | — |
| `estados/` | Solo un LEEME: las apps de estados viven en un repositorio privado aparte | — |

Se publica con GitHub Pages desde la rama `main`. Subir a `main` es publicar: tarda 1 o 2 minutos y los equipos se actualizan solos.

Los repositorios viejos `Link-para-movil-app` y `Club-Paso` solo tienen una página que redirige acá. No se tocan: el QR impreso y los links de Instagram dependen de eso.

## Reglas de producto de la caja

- **La velocidad de la caja es lo primero.** Nada puede frenar la venta ni la fila.
- **La pantalla del cliente no calcula nada:** muestra lo que le manda la caja.
- **Los montos gastados por cada socio se ven solo en Admin.**
- **Sin luces de borde en las animaciones.**
- La cajera no ve el stock ni el efectivo esperado (conteo y cierre a ciegas).

## Cómo se trabaja

- **"Anotamos":** no se toca código. Se investiga si hace falta y se anota en la próxima tanda del RESUMEN.
- **"Arrancamos":** se arma la tanda completa (lista de tareas, código, pruebas, entrega) sin volver a preguntar lo ya decidido.
- Los cambios se juntan y se entregan por tandas, no de a uno.
- Lo que toca plata, stock, precios o sincronización entre equipos lo revisa además un revisor que no armó la tanda.
- La simulación larga de ventas se corre solo cuando Ferna la pide.

El historial completo, las decisiones tomadas y lo pendiente están en `RESUMEN-PROYECTO-PASO.md`. Ferna lo guarda fuera de este repositorio y lo pasa al empezar. Si no lo pasó, pedíselo antes de tocar la caja.

## Cosas técnicas de la caja que rompen si se olvidan

- **Candado de dirección** (`caja/js/00-candado.js`): la caja solo arranca en `/paso/caja`. Si cambia el nombre del repositorio o de la carpeta, hay que cambiar `PASO_HOME_PATH`.
- **Candado de conexiones** (mismo archivo): la caja solo puede conectarse a las direcciones de esa lista. Una conexión nueva hay que sumarla ahí.
- **Cada versión nueva** cambia juntos `PASO_BUILD` (`caja/js/36-v29-caja.js`) y `CACHE` (`caja/sw.js`). Si no coinciden, los equipos no se actualizan bien.
- **Cada archivo `js` nuevo** se suma a `FILES` (`caja/js/00-arranque.js`) y a `ARCHIVOS` (`caja/sw.js`).
- Antes de entregar, revisar todos los `js` con `node --check`.
- Los datos viven en cada equipo (IndexedDB) y se sincronizan con Firebase Realtime Database. Las reglas y las funciones de Firebase no están en este repositorio: esos cambios los hace Ferna en la consola de Firebase, guiado paso a paso.

## Pendiente de la mudanza (21/12/2026)

- El QR del club que muestra la pantalla del cliente (`CLUB_URL_DEFAULT` en `caja/js/31-v24-compra.js`) todavía apunta a la dirección vieja. Anda por la redirección; cambiarlo es una mejora para otra tanda.
- Las pruebas automáticas todavía no están en este repositorio.
