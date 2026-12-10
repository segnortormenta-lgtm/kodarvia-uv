# Lumina UV · Landing y pedidos de impresión UV (proyecto Kodarvia)

> Este README está escrito para una persona que **no sabe programar**. Cada vez que aparezca una palabra técnica, se explica con palabras sencillas.
>
> **Versión de la página a la que corresponde:** 29. README revisado el 10 de diciembre de 2026.
> **Todos los precios, nombres y pedidos de esta demo son inventados.**

**Índice rápido**

1. [Nombre del proyecto](#1-nombre-del-proyecto)
2. [Objetivo de la aplicación](#2-objetivo-de-la-aplicación)
3. [Tecnologías utilizadas](#3-tecnologías-utilizadas)
4. [Cómo abrir y ejecutar el proyecto](#4-cómo-abrir-y-ejecutar-el-proyecto)
5. [Cómo se preparan los datos sintéticos](#5-cómo-se-preparan-los-datos-sintéticos)
6. [Cómo sustituir los datos demo](#6-cómo-sustituir-los-datos-demo)
7. [Cómo cambiar materiales](#7-cómo-cambiar-materiales)
8. [Cómo cambiar medidas máximas](#8-cómo-cambiar-medidas-máximas)
9. [Cómo cambiar precios orientativos](#9-cómo-cambiar-precios-orientativos)
10. [Fórmula del precio estimado](#10-fórmula-del-precio-estimado)
11. [Ejemplo de cálculo](#11-ejemplo-de-cálculo)
12. [Clave de localStorage donde se guardan los pedidos](#12-clave-de-localstorage-donde-se-guardan-los-pedidos)
13. [Cómo probar un guardado fallido](#13-cómo-probar-un-guardado-fallido)
14. [Cómo exportar JSON](#14-cómo-exportar-json)
15. [Cómo validar una restauración](#15-cómo-validar-una-restauración)
16. [Recorrido de demostración paso a paso](#16-recorrido-de-demostración-paso-a-paso)
17. [Especificación breve del dominio](#17-especificación-breve-del-dominio)
18. [Entidades y relaciones](#18-entidades-y-relaciones)
19. [Estados de los pedidos](#19-estados-de-los-pedidos)
20. [Unidades utilizadas](#20-unidades-utilizadas)
21. [Reglas de cálculo](#21-reglas-de-cálculo)
22. [Qué significa «configuración dimensional versionada»](#22-qué-significa-configuración-dimensional-versionada)
23. [Por qué las operaciones se confirman o rechazan completas](#23-por-qué-las-operaciones-se-confirman-o-rechazan-completas)
24. [Limitaciones de la demo](#24-limitaciones-de-la-demo)
25. [Resultados de pruebas realmente ejecutadas](#25-resultados-de-pruebas-realmente-ejecutadas)
26. [URL de previsualización](#26-url-de-previsualización)

---

## 1. Nombre del proyecto

- **Nombre del proyecto:** Landing Impresión UV · Kodarvia.
- **Carpeta y repositorio de GitHub:** `kodarvia-uv` (https://github.com/segnortormenta-lgtm/kodarvia-uv).
- **Qué contiene el repositorio:** solo dos archivos, en la carpeta principal: `index.html` (**toda la aplicación**, el código fuente completo) y `README.md` (esta documentación). No hay nada que instalar ni compilar.
- **Marca que ve el cliente en la página:** **LUMINA UV**. Es un nombre **ficticio** de demostración; el nombre real del taller se decidirá más adelante.

## 2. Objetivo de la aplicación

Un taller de la zona acaba de incorporar impresoras UV de cama plana (imprimen directamente sobre placas y objetos), pero ese servicio se perdía entre todo lo demás que ofrece. Hoy, cuando una bodega manda una foto por mensaje y pregunta cuánto sale, el taller tiene que preguntar primero medida, material y cantidad.

El caso que guía el proyecto: **una bodega quiere 40 tablas de madera con su marca grabada para regalar a fin de año.**

La página existe para que el cliente pueda, sin escribir al taller:

1. **Entender** qué servicio se ofrece (materiales, terminaciones, horarios).
2. **Ver un precio estimado** de demostración.
3. **Dejar el pedido completo** (qué material, qué medidas, cuántas unidades, qué terminación).

> En esta versión el pedido **se guarda solo en el navegador de quien lo hace**. Todavía **no se envía al taller**: cómo se enviarán los pedidos se decidirá más adelante.

## 3. Tecnologías utilizadas

| Tecnología | Para qué sirve (en palabras sencillas) | Versión |
|---|---|---|
| **HTML** | Es el «esqueleto» de la página. | — |
| **JavaScript** | Es lo que hace que la página reaccione: validar el formulario, calcular el precio, guardar pedidos. | — |
| **React** | Una herramienta que ayuda a construir la página por piezas (cabecera, formulario, resumen…). | 18.3.1 |
| **Tailwind CSS** | Una herramienta para darle estilo (colores, tamaños, espacios) escribiendo clases cortas. | 3.4.17 |
| **Babel** | Traduce el código de React al que entienden los navegadores. | 7.23.5 |
| **localStorage** | Un pequeño «cajón» que tiene cada navegador para guardar datos de una página. Aquí se guardan los pedidos y la configuración. | del navegador |

- **Todo está en un solo archivo: `index.html`.** No hay servidor, ni base de datos, ni nada que instalar.
- React, Tailwind y Babel se descargan de internet cada vez que se abre la página (de `cdnjs.cloudflare.com` y `cdn.tailwindcss.com`). **Sin conexión a internet, la página no se ve bien.**

## 4. Cómo abrir y ejecutar el proyecto

**«Ejecutar» aquí solo significa abrir la página.** No hay que instalar ni compilar nada.

### Opción A: desde el enlace de previsualización
Es la forma más fácil. Mira el [apartado 26](#26-url-de-previsualización). Una página publicada empieza siendo **privada** y el propietario decide si la comparte desde el menú «Compartir»; consulta ese apartado para saber cómo está ahora.

### Opción A2: desde GitHub
En https://github.com/segnortormenta-lgtm/kodarvia-uv abre `index.html`, pulsa el icono de descarga («Download raw file») y haz doble clic en el archivo descargado, como en la Opción B. *(Este camino no lo he probado en un Windows real.)*

### Opción B: desde el archivo en tu ordenador (Windows)
1. Guarda el archivo `index.html` en la carpeta `kodarvia-uv` (por ejemplo, la del Escritorio).
2. Haz **doble clic** sobre `index.html`. Se abrirá en tu navegador.
3. Comprueba que ves la página con la marca **LUMINA UV**.

Si ves la página sin colores o en blanco, casi seguro es que **no hay internet** (ver apartado 3).

> **Importante:** el navegador guarda los datos **por separado para cada sitio**. Lo que guardes abriendo el archivo en tu ordenador **no aparece** en el enlace de previsualización, ni al revés. También es independiente entre navegadores (Chrome, Edge, Firefox…).
>
> La Opción B **no la he probado en un Windows real** (ver apartado 25).

### Cómo ver y editar el código
Clic derecho sobre `index.html` → **Abrir con** → **Bloc de notas**. Para buscar algo, pulsa **Ctrl + F**. Guarda con **Ctrl + S** y recarga la página en el navegador con **F5**.

### Si usas un Mac
La página es la misma; solo cambian algunos pasos:

| En Windows | En Mac |
|---|---|
| Doble clic sobre `index.html` | Doble clic, o clic derecho → **Abrir con** → tu navegador (Chrome, Safari o Firefox). |
| **Bloc de notas** para editar el código | **TextEdit** (en formato de texto sin formato) o cualquier editor de código. |
| Atajos con **Ctrl** (buscar, guardar, copiar…) | Los mismos atajos con **Cmd (⌘)**. |
| **F12** para ver los datos guardados | En Chrome: **Cmd + Opción + I**. En Safari, primero hay que activar el menú «Desarrollo» en Ajustes → Avanzado. |
| Ventana privada: **Ctrl + Mayús + N** | **Cmd + Mayús + N**. |

*No lo he probado en un Mac real ni en Safari (solo en Chromium).*

## 5. Cómo se preparan los datos sintéticos

«Datos sintéticos» son datos de ejemplo inventados, para poder probar sin datos reales.

**Se preparan solos la primera vez que se abre la página en un navegador.** No hay que hacer nada. En ese momento la página guarda en el navegador:

- **La configuración:** 5 materiales, 3 terminaciones y los precios (ver apartados 7 a 9).
- **2 pedidos de ejemplo:**

| Número | Cliente | Material | Medidas | Cantidad | Terminación | Uso |
|---|---|---|---|---|---|---|
| UV-001 | Bodega de Ejemplo | Madera | 20 × 30 cm | 40 | Barniz mate | Regalo empresarial |
| UV-002 | Estudio Demo | Acrílico | 30 × 45 cm | 10 | Relieve | Cartel o señalética |

Por eso **el primer pedido que confirmes recibirá el número UV-003**.

Estos datos solo se crean si **no existían ya** en ese navegador. Si ya los hay, no se tocan.

### Cómo reiniciar los datos sintéticos

Sirve para volver al estado inicial: otra vez solo UV-001 y UV-002, con el contador en 2 (el siguiente pedido será UV-003).

> **Atención:** esto **borra todos los pedidos y ajustes** guardados en ese navegador. Si quieres conservarlos, haz antes una copia (apartado 14).

1. Abre la página en el navegador donde quieres reiniciar (los datos son por navegador y por sitio; ver apartado 4).
2. Pulsa **F12** → pestaña **Aplicación** (*Application*) → **Almacenamiento local** (*Local Storage*) → elige el sitio de la página.
3. Selecciona la clave `kodarvia-uv:pedidos` y bórrala (clic derecho → **Eliminar**, o tecla **Supr**). Haz lo mismo con `kodarvia-uv:config`. Si existen `kodarvia-uv:respaldo-v1` o `kodarvia-uv:migraciones` (solo aparecen si hubo una migración), puedes borrarlas también.
4. Recarga la página con **F5**. Los datos de ejemplo se vuelven a crear solos.

**Qué se ha comprobado y qué no:** en una copia local de la página, con un navegador automatizado, al borrar las dos claves y recargar volvieron UV-001 y UV-002 y el contador quedó en 2. El paso a paso con el menú F12 y el ratón **no lo he probado en un Windows real**. Alternativa más drástica: borrar los datos del sitio desde los ajustes del navegador (borra también lo de ese sitio que no sea de esta página).

## 6. Cómo sustituir los datos demo

Hay que entender primero un detalle importante:

> Los datos viven en **dos sitios**:
> 1. **En el código** (`index.html`): son los datos de **partida**.
> 2. **En el navegador** (localStorage): son los datos que la página **usa de verdad** después de la primera visita.
>
> **Si cambias el código pero el navegador ya tiene datos guardados, la página seguirá usando los guardados.** Los cambios del código solo se ven en un navegador «limpio».

Pasos para sustituir los datos demo por datos nuevos:

1. **Haz una copia de seguridad** si hay pedidos que quieras conservar (apartado 14).
2. En el código, cambia lo que necesites (materiales, medidas y precios: apartados 7, 8 y 9; los pedidos de ejemplo están en el bloque `PEDIDOS_EJEMPLO`).
3. En `PRECIOS_CONFIG` cambia el texto de `versionCatalogo` (por ejemplo, de `DEMO-2026.11` a `DEMO-2026.12`) y la `fechaActualizacion` (formato `AAAA-MM-DD`, la fecha de hoy).
4. Guarda el archivo.
5. **Deja el navegador «limpio»**. Hay dos formas:
   - **La más fácil:** abre la página en una **ventana privada o de incógnito** (Ctrl + Mayús + N en Chrome y Edge). Ahí empieza sin datos guardados.
   - **Borrando solo las claves de esta página:** pulsa **F12** → pestaña **Aplicación** (o *Application*) → **Almacenamiento local** (*Local Storage*) → elige el sitio → borra las claves que empiezan por `kodarvia-uv:` (ver apartado 12). **No pulses «Borrar todo»**: borrarías datos de otras páginas.
6. Recarga con **F5**. La página volverá a crear los datos de partida con lo nuevo.

> ⚠️ **Esto borra los pedidos guardados en ese navegador.** Por eso el paso 1.

## 7. Cómo cambiar materiales

Los materiales están en el bloque `MATERIALES_CONFIG` del código. Cada material es **una línea** así:

```js
{ id: "madera", nombre: "Madera", descripcion: "Tablas, cajas y posavasos con tu marca. Perfecto para regalos empresariales.", anchoMax: 60, altoMax: 90, precio: 380 },
```

| Campo | Qué es |
|---|---|
| `id` | Un nombre interno **único**, en minúsculas y sin espacios ni tildes (`madera`, `acrilico`). No lo repitas. |
| `nombre` | El nombre que ve el cliente. |
| `descripcion` | El texto de la tarjeta del material. |
| `anchoMax` / `altoMax` | Medida máxima en centímetros (apartado 8). |
| `precio` | Precio base por unidad en pesos uruguayos de demo (apartado 9). |

**Para añadir un material:** copia una línea entera, pégala debajo, cambia sus valores (sobre todo el `id`) y no te olvides de la coma final.

**Para quitar un material:** borra su línea entera. Mejor **no borres materiales que ya tengan pedidos guardados**: la comprobación de las copias de seguridad rechaza pedidos de un material que no existe.

Las tarjetas de la página, el formulario y la galería **se actualizan solos** con esta lista. Después de cambiar, sigue los pasos del apartado 6 (versión del catálogo y navegador limpio).

Los materiales actuales son: Acrílico, Madera, Vidrio, Metal y Objetos.

### Cómo poner fotos en la galería
La galería muestra un hueco por cada material y cada terminación (8 en total). Hoy todos dicen «Foto próxima». Para poner una foto, busca en el código el bloque `IMAGENES_GALERIA` y escribe la **dirección de la imagen** entre las comillas vacías del hueco que corresponda, por ejemplo:

```js
"Madera": "https://mi-sitio.com/fotos/madera.jpg",
```

- El nombre de la izquierda (`"Madera"`) debe ser **idéntico** al nombre del material o de la terminación.
- Si subes las fotos al propio repositorio, en una carpeta `fotos`, la dirección sería `"fotos/madera.jpg"` y la carpeta debe estar junto a `index.html`.
- Guarda el archivo y recarga con **F5**. Las fotos salen del código, no del navegador, así que **no hace falta** dejar el navegador «limpio».
- **No lo he probado con una foto real** (ver apartado 25). Usa fotos de trabajos reales del taller, hechas con impresión UV de cama plana.

## 8. Cómo cambiar medidas máximas

En cada línea de `MATERIALES_CONFIG`, los campos `anchoMax` (ancho máximo) y `altoMax` (alto máximo), **en centímetros y números enteros**.

Valores actuales (inventados):

| Material | Ancho máx. | Alto máx. |
|---|---|---|
| Acrílico | 60 cm | 90 cm |
| Madera | 60 cm | 90 cm |
| Vidrio | 50 cm | 70 cm |
| Metal | 60 cm | 90 cm |
| Objetos | 30 cm | 40 cm |

Ejemplo: para que la madera admita hasta 80 cm de ancho, cambia `anchoMax: 60` por `anchoMax: 80` en la línea de la madera.

La medida mínima es siempre **1 cm** y no se cambia desde aquí. Tras el cambio, sigue los pasos del apartado 6. Cambiar un máximo **cambia también cómo se calcula el precio** (apartado 10).

## 9. Cómo cambiar precios orientativos

Hay tres tipos de precio, todos en `index.html`:

1. **Precio base por material:** el campo `precio` de cada línea de `MATERIALES_CONFIG`. La tarjeta lo muestra como «Desde $U 380».
2. **Recargo por terminación:** en `PRECIOS_CONFIG`, el bloque `recargoTerminacion`:
   ```js
   recargoTerminacion: { "Ninguna": 0, "Relieve": 120, "Barniz brillo": 60, "Barniz mate": 60 },
   ```
   Los nombres deben ser **idénticos** a los de la lista `TERMINACIONES`.
3. **Descuentos por cantidad:** en `PRECIOS_CONFIG`, el bloque `descuentos`. Va **del tramo mayor al menor**:
   ```js
   descuentos: [ { desde: 200, porcentaje: 15 }, { desde: 50, porcentaje: 10 }, { desde: 10, porcentaje: 5 } ],
   ```

### Muy importante: los precios caducan a los 30 días
Para que nadie confirme un pedido con precios viejos, la página considera que los precios **valen 30 días** desde `fechaActualizacion` (ahora `2026-11-24`). Según el código, a partir del **25 de diciembre de 2026** el precio dejará de mostrarse como válido y **no se podrán confirmar pedidos** hasta actualizar la fecha.

Para renovarlos: cambia `fechaActualizacion` a la fecha de hoy y sigue los pasos del apartado 6. Para una prueba rápida, el panel «Datos guardados y pruebas de errores» del pie tiene el botón **«Restaurar fecha de precios (hoy)»**. Ese botón solo existe mientras el panel «solo demo» siga en la página: si se oculta o se quita, habrá que renovar la fecha con los pasos del apartado 6.

## 10. Fórmula del precio estimado

Es **una estimación de demostración**, siempre marcada como no confirmada y ficticia.

```
Proporción de la pieza = (ancho × alto) ÷ (ancho máximo × alto máximo del material)

Precio por pieza = precio base × (1 + proporción de la pieza) + recargo de la terminación

Subtotal = precio por pieza × cantidad

Total = subtotal × (1 − descuento ÷ 100)
```

Es decir: una pieza del tamaño máximo cuesta **el doble** del precio base; una pequeña, algo más que el precio base.

**Descuentos por cantidad:**

| Cantidad | Descuento |
|---|---|
| 1 a 9 | 0 % |
| 10 a 49 | 5 % |
| 50 a 199 | 10 % |
| 200 a 500 | 15 % |

**Recargos por terminación:** Ninguna $U 0 · Relieve $U 120 · Barniz brillo $U 60 · Barniz mate $U 60 (por pieza).

**Cuándo NO se muestra precio:** si falta o es inválido el material, las medidas, la cantidad o la terminación, o si los precios tienen más de 30 días.

## 11. Ejemplo de cálculo

**El caso de la bodega:** 40 tablas de **madera** de **20 × 30 cm** con **barniz mate**.

1. Precio base de la madera: **$U 380**. Medidas máximas: 60 × 90 cm.
2. Proporción de la pieza: (20 × 30) ÷ (60 × 90) = 600 ÷ 5.400 = **0,1111**.
3. Precio por pieza: 380 × (1 + 0,1111) + 60 = 422,22 + 60 = **$U 482,22**.
4. Subtotal: 482,22 × 40 = **$U 19.288,89**.
5. Descuento: 40 unidades caen en el tramo «desde 10» → **5 %**.
6. Total: 19.288,89 × (1 − 0,05) = 18.324,44 → **$U 18.324** (la página redondea al peso).

Este es exactamente el importe que muestra la página al rellenar ese pedido (comprobado, ver apartado 25).

## 12. Clave de localStorage donde se guardan los pedidos

> Una «clave» es el nombre de uno de los cajones del localStorage.

**Los pedidos se guardan en la clave: `kodarvia-uv:pedidos`.**

Todas las claves de esta aplicación empiezan por `kodarvia-uv:`:

| Clave | Qué contiene |
|---|---|
| `kodarvia-uv:pedidos` | Los pedidos confirmados, el número del último pedido, los ajustes y los comandos ya ejecutados. |
| `kodarvia-uv:config` | Materiales, terminaciones y precios (el catálogo). |
| `kodarvia-uv:respaldo-v1` | Copia automática de los datos antiguos, creada al migrar (solo existe si hubo migración). |
| `kodarvia-uv:migraciones` | Historial de migraciones de formato (solo existe si hubo una migración). |

La aplicación **nunca borra todo el localStorage**; solo toca estas claves y deja intactas las de otras páginas.

**Para verlas:** F12 → **Aplicación** (*Application*) → **Almacenamiento local** (*Local Storage*) → elige el sitio.

## 13. Cómo probar un guardado fallido

La página trae un **simulador de fallos**. Hace que la página *crea* que algo falla, **sin borrar ni cambiar nada de lo guardado**. Se apaga solo al recargar.

1. Baja hasta el final de la página y abre **«Datos guardados y pruebas de errores (solo demo)»**.
2. En **«Simular un fallo de almacenamiento»** elige **«Fallo al guardar»**.
3. Sube al formulario, rellénalo (ver apartado 16, pasos 4 y 6), pulsa **Revisar pedido** y luego **Confirmar pedido**.
4. **Resultado esperado:**
   - Aparece un mensaje de error explicado con palabras sencillas.
   - **No** se muestra el pedido como confirmado y **no** se asigna número.
   - Lo que escribiste en el formulario **sigue ahí**.
   - Los pedidos anteriores **no cambian**.
5. Vuelve al panel y elige **«Ninguno (funcionamiento normal)»** (o recarga la página).

Otros modos del mismo desplegable: **«localStorage no disponible»** y **«Datos de pedidos corruptos (al leer)»**. También está el botón **«Simular precios vencidos»** (con **«Restaurar fecha de precios (hoy)»** para deshacerlo).

> Este panel está marcado «solo demo». Está previsto decidir más adelante si se oculta o se quita.

## 14. Cómo exportar JSON

> Un archivo **JSON** es un archivo de texto con los datos en un formato ordenado. Sirve de **copia de seguridad**.

**Vía 1: botón del pie de la página**
1. Baja hasta el final y abre **«Copia de seguridad»**.
2. Pulsa **«Exportar copia JSON»**.
3. Se guarda un archivo llamado `kodarvia-uv-copia-AAAA-MM-DD.json` (con la fecha de hoy).

> ⚠️ Esta descarga solo funciona dentro del visor de Claude donde está publicada la página. Si abres `index.html` desde tu ordenador, la página avisará de que este navegador no permite descargar; usa la Vía 2.

**Vía 2: copiar el texto (sirve en cualquier sitio)**
1. Abre **«Datos guardados y pruebas de errores (solo demo)»**.
2. Pulsa **«Generar copia de seguridad»**: aparece el texto de la copia en un cuadro.
3. Selecciónalo todo (Ctrl + A dentro del cuadro), cópialo (Ctrl + C), pégalo en el Bloc de notas y guárdalo con extensión `.json`.

**Qué contiene la copia:** la marca `"formato": "kodarvia-uv-copia"`, la `version` (2), la fecha en que se generó, el catálogo y todos los pedidos con sus ajustes.

## 15. Cómo validar una restauración

«Restaurar» es volver a cargar una copia de seguridad. La página **comprueba todo el archivo antes de cambiar nada**.

**Qué se comprueba:** que sea un JSON válido, que tenga la estructura de una copia de esta aplicación, que su versión sea reconocida, que los materiales sean válidos, que cada pedido tenga sus campos, que no haya números ni IDs repetidos y que se cumplan las reglas del negocio (medidas y cantidades dentro de los límites, ajustes con su historial completo).

**Prueba 1: una restauración válida**
1. Exporta una copia (apartado 14).
2. En el pie, abre **«Copia de seguridad»** → **«Restaurar desde archivo JSON»** y elige ese archivo (máximo 2 MB).
3. **Esperado:** aparece **«El archivo es válido. Resumen de la restauración»** con cuántos pedidos tiene.
4. Pulsa **«Cancelar»** (no se cambia nada) o **«Restaurar esta copia»** (se aplica).

**Prueba 2: una restauración inválida**
1. Abre en el Bloc de notas una copia exportada, cambia la palabra `kodarvia-uv-copia` por otra cosa (o borra una llave `}`), y guárdala con **otro nombre**.
2. Intenta restaurar ese archivo.
3. **Esperado:** la página **rechaza el archivo completo** y explica los errores. **No restaura nada a medias y no pierde tus datos actuales.**

La misma función existe en el panel «Datos guardados…» pegando el texto: **«Restaurar desde este JSON»** → **«Sí, restaurar»** / **«Cancelar»**.

## 16. Recorrido de demostración paso a paso

Pensado para enseñar la página a otra persona en unos 10 minutos.

1. **Abre la página.** Ves la marca LUMINA UV, el título «Impresión directa sobre acrílico, madera, vidrio, metal y objetos» y el botón negro **«Quiero cotizar»**.
2. **Mira las secciones** bajando: «Cómo funciona» (3 pasos), «Materiales» (5 tarjetas con medida máxima y precio orientativo), «Terminaciones» y «Horarios y retiro». La barra superior queda **fija** al bajar.
3. **Abre el menú de las tres rayas** (en móvil) y pulsa **«Galería»**: se despliega la galería (8 huecos «Foto próxima», pendientes de fotos reales). Pulsa **«Ocultar galería»** para plegarla.
4. **Pulsa «Quiero cotizar»** para ir al formulario.
5. **Prueba los errores:** sin escribir nada, pulsa **«Revisar pedido»**. Aparecen errores debajo de cada campo y el cursor salta al primero.
6. **Rellena el caso de la bodega:** Nombre «Bodega Los Olivos», correo `bodega@ejemplo.com`, material **Madera**, ancho **20**, alto **30**, cantidad **40**, terminación **Barniz mate**, uso **Regalo empresarial**. Verás el estimado **$U 18.324**.
6b. **Prueba la imagen (opcional):** en el campo **«Imagen que quieres imprimir»** pulsa el botón de elegir archivo y escoge una imagen PNG, JPG, WebP o SVG de hasta 10 MB. Verás una vista previa. Prueba también con un PDF: se rechaza con un aviso. **Recuerda:** la imagen solo se muestra en tu pantalla; no se guarda ni se envía.
7. **Prueba el cambio de material:** pon Madera con **55 × 85** (válido) y cambia el material a **Vidrio** (máximo 50 × 70). Las medidas se conservan, aparecen los dos errores y **no se muestra importe**. Vuelve a Madera.
8. **Pulsa «Revisar pedido».** Aparece el **resumen**: es un **borrador**, sin número definitivo, con un ID temporal, la versión del catálogo y el precio de demo.
9. **Pulsa «Volver al formulario»**: los datos siguen ahí, no se pierde nada.
10. **Revisa otra vez y pulsa «Confirmar pedido».** Aparece **UV-003**, el número del pedido.
11. **Pulsa «Hacer otro pedido»**, rellena otro y confírmalo: recibe **UV-004**.
12. **Recarga la página (F5).** Los pedidos siguen guardados y el siguiente será **UV-005**.
13. **Baja a «Pedidos confirmados y sus ajustes»** y pulsa **«Ver historial»** en un pedido. Pulsa **«Crear ajuste»**, cambia, por ejemplo, la cantidad, escribe un motivo (entre 5 y 300 caracteres) y pulsa **«Registrar ajuste»**. Verás los valores **originales** (que no cambian), los **actuales** y la **línea de tiempo**.
14. **Prueba un guardado fallido** (apartado 13).
15. **Exporta y valida una restauración** (apartados 14 y 15).
16. **Ejecuta la suite de pruebas** desde el panel «Datos guardados…» (apartado 25).

## 17. Especificación breve del dominio

El «dominio» es el negocio que la aplicación representa: **pedidos de impresión UV**.

- Un **cliente** elige un **material**, unas **medidas**, una **cantidad** y una **terminación**, y ve un **precio estimado** de demostración.
- Antes de confirmar, el pedido es un **borrador**: se puede revisar y corregir, no tiene número y no se guarda.
- Al **confirmar**, el pedido recibe un **número definitivo** (`UV-003`, `UV-004`…) y se guarda.
- Un pedido confirmado **nunca se sobrescribe ni se borra**. Si hay que corregir algo, se crea un **ajuste** vinculado al pedido original.
- Los precios y los límites de medidas salen de un **catálogo con versión** (apartado 22).
- Repetir una confirmación por accidente (por ejemplo, un doble clic) **no crea un pedido duplicado**.

## 18. Entidades y relaciones

Una «entidad» es una cosa que la aplicación guarda o maneja.

| Entidad | Qué es | Dato más importante |
|---|---|---|
| **Material** | Sobre qué se imprime. | `id` único, medidas máximas, precio base. |
| **Terminación** | Acabado final (Relieve, Barniz brillo, Barniz mate; «Ninguna» en el formulario). | Nombre y recargo. |
| **Catálogo** (configuración) | Materiales + terminaciones + precios. | `versionCatalogo` y `fechaActualizacion`. |
| **Borrador** | Pedido a medio hacer en la pantalla de revisión. **No se guarda.** | ID temporal, versión de catálogo usada. |
| **Comando de confirmación** | La «orden de confirmar» que lleva un ID propio. | `comandoId` (evita duplicados). |
| **Pedido** | Pedido confirmado. | Número `UV-###`, cliente, correo, material, medidas, cantidad, terminación, uso, total estimado, moneda, versión de catálogo, historial. |
| **Ajuste** | Corrección de un pedido ya confirmado. | ID tipo `UV-003-A1`, motivo, valores antes y después. |
| **Copia de seguridad** | Archivo JSON con catálogo y pedidos. | Formato `kodarvia-uv-copia`, versión 2. |

**Relaciones:**

```
Catálogo ──tiene──▶ Materiales (varios)
Catálogo ──tiene──▶ Terminaciones (varias) y reglas de precio

Borrador ──usa una versión del──▶ Catálogo
Borrador ──se convierte, al confirmar, en──▶ Pedido   (mediante un Comando de confirmación)

Pedido ──es de un──▶ Material y lleva una Terminación
Pedido ──tiene muchos──▶ Ajustes   (el pedido original nunca cambia)
Pedido ──guarda su──▶ Historial (línea de tiempo)

Copia de seguridad ──contiene──▶ Catálogo + Pedidos + Ajustes
```

## 19. Estados de los pedidos

**Lo que existe hoy es mínimo, a propósito:**

| Cosa | Estado | Significado |
|---|---|---|
| **Pedido** | `confirmado` | Es el **único estado** de un pedido guardado: tiene número definitivo y está registrado. |
| **Borrador** | (no es un pedido) | Existe solo en pantalla mientras se revisa. No tiene número y no se guarda. |

**El precio estimado**, en cambio, tiene sus propios estados internos:

| Estado del precio | Cuándo ocurre |
|---|---|
| `ok` | Todo es válido y los precios están al día: se muestra el importe. |
| `incompleto` | Falta algún dato o es inválido: no se muestra importe. |
| `desactualizado` | Los precios tienen más de 30 días: no se muestra importe ni se puede confirmar. |
| `catalogo_cambiado` | El catálogo cambió después de crear el borrador: hay que revisar de nuevo. |

> **No existen** todavía estados como «en producción», «listo para retirar», «entregado» o «cancelado». Quedan para una versión con servidor (apartado 24).

## 20. Unidades utilizadas

| Cosa | Unidad |
|---|---|
| Ancho y alto | **Centímetros (cm)**, siempre **números enteros**. |
| Cantidad | **Unidades**, número entero de 1 a 500. |
| Dinero | **Pesos uruguayos de demostración**, escritos `$U` (código interno `UYU`). Importes redondeados al peso, con punto de miles (`$U 18.324`). |
| Descuento y proporción | Porcentaje (%) y número sin unidad. |
| Fechas de precios | `AAAA-MM-DD` (por ejemplo `2026-11-24`). |
| Validez de precios | **30 días** corridos. |
| Fechas de pedidos y copias | Fecha y hora en formato internacional (UTC). |
| Número de pedido | `UV-` + tres cifras (`UV-003`). Los ajustes añaden `-A1`, `-A2`… |

## 21. Reglas de cálculo

**Validación del formulario**

| Campo | Regla |
|---|---|
| Nombre o empresa | Obligatorio, de 2 a 60 caracteres. |
| Correo | Obligatorio, con formato válido (`nombre@empresa.com`). |
| Material | Obligatorio, uno de los materiales del catálogo. |
| Ancho y alto | Enteros, desde 1 cm hasta el máximo del material elegido. |
| Cantidad | Entero de 1 a 500. |
| Terminación | Ninguna, Relieve, Barniz brillo o Barniz mate. |
| Uso | Regalo empresarial, Cartel o señalética, Producto para vender u Otro. |
| Detalle | Opcional, máximo 400 caracteres. |
| Imagen para imprimir | Opcional. PNG, JPG, WebP o SVG, de 1 byte hasta 10 MB. **Solo se muestra en pantalla: no forma parte del pedido, no se guarda y no se envía** (ver apartado 24). Si el archivo no es válido, se avisa y se conserva la imagen anterior, si la había. |

**Precio:** fórmula del apartado 10. Se redondea al peso solo al final. Sin precio si algún dato clave es inválido o si los precios tienen más de 30 días.

**Numeración:** los pedidos se numeran seguidos (`UV-001`, `UV-002`, `UV-003`…). El siguiente número es **el mayor entre el contador guardado y el mayor número de pedido guardado, más uno**. Un pedido **rechazado no consume número**. Un borrador **tampoco**.

**Confirmación:** se validan **todos** los campos otra vez, el catálogo y la fecha de precios. Si algo falla, no se guarda nada.

**Ajustes:** el motivo es obligatorio (5 a 300 caracteres). El total estimado de un ajuste solo se recalcula si cambia algo que afecta al precio (material, medidas, cantidad o terminación) y los precios están vigentes. El pedido original **nunca** se modifica.

## 22. Qué significa «configuración dimensional versionada»

**Configuración dimensional** = las **medidas máximas** (y precios) de cada material.
**Versionada** = esa configuración lleva una **versión** (`versionCatalogo`, por ejemplo `DEMO-2026.11`) y una **fecha de actualización**.

**Para qué sirve, con un ejemplo:**

1. Un cliente prepara un borrador de **madera de 55 × 85 cm**. Con la versión `DEMO-2026.11` es válido (el máximo es 60 × 90).
2. Mientras tanto, el taller actualiza el catálogo y el ancho máximo de la madera baja a 50 cm (versión `DEMO-2026.12`).
3. El borrador **recuerda con qué versión se preparó**. La página lo detecta como **desactualizado**, **anula el precio anterior**, pide **revisar de nuevo** y **no deja confirmar** con la versión vieja.
4. Además se comprueban las medidas contra los límites **actuales**.

**El caso obligatorio de cambio de material:** unas medidas válidas para un material pueden **no serlo para otro**. Ejemplo: 55 × 85 cm es válido en Madera, pero Vidrio solo admite 50 × 70. Al cambiar de Madera a Vidrio, la página **conserva las medidas, muestra el error, no muestra importe y no permite confirmar**. Esa misma comprobación se repite dentro del motor de confirmación, por si alguien se saltara el formulario.

> Por eso, cuando cambies medidas o precios, **cambia siempre el texto de `versionCatalogo`**.

## 23. Por qué las operaciones se confirman o rechazan completas

Cada operación importante (confirmar un pedido, crear un ajuste, restaurar una copia, migrar datos) es **«todo o nada»**:

- O **todo** sale bien y se guarda **de una sola vez**,
- o **no se guarda nada** y todo queda **exactamente como estaba**.

**Ejemplo sencillo:** es como una transferencia bancaria. Si el dinero sale de una cuenta pero falla antes de llegar a la otra, el banco no puede dejarlo «a medias»: lo devuelve todo. Aquí, si al confirmar un pedido falla el guardado a mitad de camino, **no se queda un pedido «medio guardado»**, **no se gasta un número** y el estado anterior se restaura.

**Por qué importa:**
- Un fallo no deja datos rotos ni números perdidos.
- Un doble clic o repetir la operación no crea dos pedidos: cada confirmación lleva un **ID de comando**. Si se repite el mismo ID con los **mismos datos**, se devuelve el resultado original; con **datos distintos**, se **rechaza**.
- Una copia de seguridad con un solo error **se rechaza entera** en lugar de restaurarse parcialmente.

## 24. Limitaciones de la demo

Estas cosas **no** están hechas o **no** son reales. Se dicen claramente para evitar confusiones:

1. **Los pedidos no llegan al taller.** Se guardan solo en el navegador de quien los hace. Cómo se enviarán se decidirá más adelante.
2. **No se envía ningún correo.** La página dice «te avisamos por correo electrónico», pero es solo un texto informativo: no hay servidor que envíe correos.
3. **Precios, nombres, correos y pedidos son inventados.** El precio es una estimación de demostración, no un presupuesto.
4. **No hay usuarios ni permisos.** Cualquiera que abra la página puede crear ajustes y no se registra quién los hizo. Para tener permisos reales haría falta un servidor.
5. **Los datos no se comparten.** Cada navegador (y cada ordenador o móvil) tiene sus propios datos. Si se borran los datos del navegador, se pierden: por eso existe la copia de seguridad.
6. **Solo hay un estado de pedido** (`confirmado`); no hay seguimiento de producción.
7. **Sin internet no se ve bien** (Tailwind, React y Babel se descargan al abrir).
8. **Las fotos de la galería están pendientes:** hay 8 huecos «Foto próxima» a la espera de fotos reales del taller.
9. **Logo, fotos y diseño definitivos** se concretarán más adelante.
10. **La imagen que el cliente quiere imprimir no se guarda ni se envía.** El botón del formulario solo permite elegirla, ver una vista previa y comprobar que sea válida. La imagen desaparece al confirmar el pedido o recargar la página, y la pantalla de confirmación lo avisa. No se guarda en el navegador a propósito: una foto normal ocuparía casi todo el espacio disponible y haría imposible restaurar las copias de seguridad (límite de 2 MB). Cómo llegará el archivo al taller se decidirá junto con el envío de los pedidos.
11. **Los precios caducan:** a partir del 25 de diciembre de 2026 (según `fechaActualizacion: 2026-11-24` y 30 días de validez) habrá que actualizar la fecha para volver a confirmar pedidos (apartado 9).
12. **La exportación con un clic** del pie solo funciona en el visor de Claude; fuera de él, usar el panel «Datos guardados…» (apartado 14).
13. **Panel de pruebas visible:** el panel «Datos guardados y pruebas de errores (solo demo)» sigue en el pie de la página; hay que decidir si se oculta antes de enseñarla a clientes. Mientras tanto, la página también muestra los dos pedidos de ejemplo («Bodega de Ejemplo» y «Estudio Demo») en la lista de pedidos.
14. **Defectos de diseño conocidos y todavía sin corregir** (se detectaron en la revisión del 10 de diciembre de 2026):
    - En el historial, un enlace muy largo en el campo «Detalle» se corta en el borde de la pantalla.
    - En la pantalla de resumen hay una etiqueta de 10 px («Borrador · No confirmado») y cinco etiquetas grises con poco contraste (4,35 a 1, por debajo del 4,5 recomendado).
    - En tabletas de 768 a 820 px de ancho el menú de la barra superior queda apretado (6 px de separación a 768 px).
    - La tarjeta «Objetos» dice «hasta 10 cm de alto», pero la medida máxima del formulario es 30 × 40 cm; el texto puede confundir.
    - Se aceptan un correo como `a@b..com` y medidas con ceros delante (`007`); un borrador a medio escribir se pierde al recargar la página.
15. **Las promesas de la página dependen del envío de pedidos:** frases como «subes tu logo o diseño y nosotros lo revisamos», «te avisamos por correo electrónico» o «trae el número de pedido que te enviamos» describen el servicio final; hoy no se envía ni correo ni archivo.

## 25. Resultados de pruebas realmente ejecutadas

> Esta sección solo recoge lo que **se ejecutó de verdad**. Todo lo demás se indica como **no comprobado**.

### Cómo y dónde se probó
- Las pruebas las ejecutó **Claude** en un entorno de pruebas propio, el **26 de noviembre de 2026** (versiones 27 y 28, según se indica en cada resultado) y de nuevo el **10 de diciembre de 2026** (versión 29, apartado 7), con una **copia local** de la página abierta en un navegador automático (**Chromium sin pantalla**, controlado con Playwright).
- Esa copia local usa **React 19 y Tailwind 4**, mientras que la página publicada usa **React 18.3.1 y Tailwind 3.4.17**. En el entorno de pruebas no había acceso a internet para descargar esas versiones. La lógica del motor no depende de ello, pero **no es la misma combinación exacta**.

### 1) Suite automática del motor: 60 de 60 pruebas pasaron
Resultado real de la ejecución sobre la versión 28: **60 pruebas ejecutadas · 60 pasaron · 0 fallaron.** (En la versión 27 eran 55; las 5 nuevas comprueban la validación de la imagen.) Se ejecuta dos veces seguidas y los resultados fueron **idénticos** (repetible). Comprobó además que **los datos reales del navegador no se modificaron**.

| Área | Pruebas |
|---|---|
| Fixture aislada y reloj fijo | 3 |
| Numeración consecutiva | 3 |
| Idempotencia (mismo ID con mismos datos, mismo ID con datos distintos, repeticiones) | 3 |
| Pedido duplicado | 2 |
| Revisiones desactualizadas (incluida la regla de 30 días: aceptado a los 29, rechazado a los 32) | 4 |
| Medidas inválidas y límites exactos | 10 |
| Cambio de material (Madera → Vidrio) | 2 |
| Fallos del almacenamiento (no se puede escribir, escritura cortada, no disponible, datos corruptos) | 4 |
| Migración v1 → v2 (válida e inválida) | 7 |
| Restauración desde JSON (válida e inválida) | 12 |
| Historial de ajustes | 4 |
| Aislamiento (no toca los datos reales) | 1 |
| Imagen adjunta, solo interfaz (formatos, límite de 10 MB, archivo vacío, tipo por extensión, no toca el almacenamiento) | 5 |
| **Total** | **60** |

### 2) Comprobación de que la suite detecta errores
Sobre la versión 19, se rompió el motor **a propósito** en una copia, de cinco maneras, y la suite **detectó cada una** (la copia sin romper dio 55/55 en aquel momento):
1. Aceptar un ID de comando repetido con datos distintos.
2. No comprobar el catálogo desactualizado.
3. Que los precios nunca caduquen.
4. No restaurar el estado tras un fallo de escritura.
5. Numerar sin mirar los pedidos ya guardados.

(La comprobación de las medidas al confirmar la detectó una prueba de ajustes, no la de confirmación.)

### 3) Flujo completo en navegador a 360 px de ancho: 30 comprobaciones correctas
Sobre la versión 28: barra fija, navegación del menú, errores del formulario, precio de la bodega (**$U 18.324**), cambio Madera → Vidrio, resumen, volver sin perder datos, confirmar (**UV-003**), segundo pedido (**UV-004**), recarga con datos guardados, historial, siguiente pedido (**UV-005**) y ausencia de errores de JavaScript.

### 4) Revisión de diseño a 360 y 320 px
Sobre la versión 27 con la galería plegada, y **solo en la pantalla inicial y el formulario**: **0** elementos que se salgan del ancho, **0** textos menores de 12 px, **0** problemas de contraste y **0** botones de menos de 44 px. **En la pantalla de resumen sí hay problemas** (1 texto de 10 px y 6 etiquetas con contraste de 4,35 a 1), confirmados otra vez el 10 de diciembre; ver apartado 24, punto 14.

### 5) Galería plegable (360 y 1280 px)
Sobre la versión 27: arranca plegada, se abre desde el menú, se vuelve a abrir si ya está abierta, se pliega con «Ocultar galería» (la página recupera su altura anterior), el botón mide 46 px de alto, sin desborde ni errores, y otros enlaces del menú siguen funcionando.

### 6) Botón de imagen (360 px; versión 28)
Con archivos reales: un PNG, un SVG, un PDF, un archivo vacío y uno de 10 MB y unos bytes. Resultados: el PDF, el vacío y el que supera 10 MB se rechazan con su aviso; el PNG se muestra en vista previa y se comprueba que el navegador lo decodifica de verdad (300 × 200); un archivo no válido conserva la imagen anterior; «Quitar imagen» funciona; la revisión muestra la imagen y avisa de que no se guarda; volver al formulario la conserva; «Hacer otro pedido» la limpia; **el pedido guardado no contiene nada de la imagen** (ni nombre, ni enlace, ni contenido) y se confirma igual que siempre (UV-003, $U 18.324); sin imagen el pedido también se confirma. Sin errores de JavaScript. Auditoría de diseño a 360 y 320 px con la imagen en el formulario y en la confirmación: 0 problemas nuevos.

### 7) Nueva ejecución sobre la versión 29 (10 de diciembre de 2026)
Se reconstruyó la copia local a partir del código actual (el que incluye el texto «Imprimimos directamente sobre el material sin pegar vinilos…») y se repitió lo anterior. Resultados reales:
- **Suite automática:** 60 pruebas ejecutadas · 60 pasaron · 0 fallaron; segunda ejecución idéntica; datos reales sin modificar.
- **Flujo completo a 360 y 390 px:** 30 comprobaciones correctas en cada ancho, sin errores de JavaScript. En 768 y 1280 px mi script de recorrido no sirve (busca el botón de menú móvil, que ahí no existe), así que en esos anchos solo se comprobó que no hay desborde horizontal y que el menú se ve en línea.
- **Galería (360 y 1280 px):** todas las comprobaciones correctas.
- **Botón de imagen (360 px):** 24 comprobaciones correctas.
- **Casos límite del formulario** (nombre de 2 y 60 caracteres, correos, medidas con ceros o decimales, cantidades 500 y 501, detalle de 400 y 401): las reglas se cumplen; las excepciones están en el apartado 24, punto 14.
- **Fallos de guardado, espacio lleno, migración, restauración válida e inválida, historial de ajustes y catálogo cambiado:** todo correcto. Los precios pasan de válidos (24 de diciembre) a vencidos (25 de diciembre), como dice el apartado 9.
- **Una comprobación falló por un error de mi propio script** (esperaba el número de ajuste `UV-001-A1` y el correcto es `UV-002-A1`, porque se ajustó el pedido UV-002); corregido el script, pasó. No era un fallo de la página.
- **Diseño en tableta y escritorio:** se miró el aspecto en 768 y 1280 px con capturas y se midió la separación del menú entre 640 y 1280 px (ver apartado 24, punto 14).

### Lo que NO se ha comprobado
- **La página publicada** (con React 18 y Tailwind 3.4) no fue abierta por Claude: solo la copia local.
- **Ningún móvil real** (solo un navegador de escritorio simulando 360 px).
- **Safari, Firefox y Edge.** Solo se usó Chromium.
- **Abrir `index.html` con doble clic en Windows.**
- **Abrir la página en un Mac** (apartado 4, «Si usas un Mac»).
- **Comportamiento de las zonas seguras (notch) de móviles.**
- **La exportación de JSON desde el pie** (depende del visor de Claude).
- **Que una foto real cargue en la galería** (hoy todos los huecos están vacíos) ni la ruta `fotos/…` explicada en el apartado 7.
- **Descargar `index.html` desde GitHub y abrirlo** (apartado 4, Opción A2).
- **Subir una imagen desde un móvil real** (cámara o galería) ni imágenes en formato HEIC.

### Cómo repetir la suite tú mismo, sin terminal
1. Abre la página y baja hasta el pie.
2. Abre **«Datos guardados y pruebas de errores (solo demo)»**.
3. Pulsa **«Ejecutar suite de pruebas»**.
4. Lee el resultado: verde ✔ = esa prueba pasó; rojo ✘ = falló (con el motivo al lado). La línea de arriba da el total («60 pruebas ejecutadas · 60 pasaron · 0 fallaron») y la de «Segunda ejecución» indica si los resultados se repiten.

La suite usa un almacenamiento falso en memoria y un reloj fijo (1 de diciembre de 2026, 12:00 UTC), así que **no toca tus datos reales**. Si al ejecutarla en tu navegador el resultado es distinto al de arriba, **vale más tu resultado que el de este documento**.

## 26. URL de previsualización

- **Sí existe una previsualización publicada:** https://claude.ai/artifact/35idGmSvkKCpyHfQmxJk2k
- **Quién puede verla:** una página publicada empieza siendo privada y su propietario decide, desde el menú **«Compartir»**, si la ve cualquiera que tenga el enlace. El 10 de diciembre de 2026 la copia abierta junto al chat figuraba como compartida con «cualquiera con el enlace». Si no quieres que sea pública, revisa ese menú.
- Corresponde a la **versión 29**.
- El **repositorio de GitHub** es https://github.com/segnortormenta-lgtm/kodarvia-uv (dirección comprobada el 10 de diciembre de 2026; contiene `index.html` y `README.md`).
