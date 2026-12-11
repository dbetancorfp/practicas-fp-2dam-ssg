# UT05-A2 - Mejorando el módulo de tareas: asignación y vista gráfica

<a class="md-button md-button--primary" href="ut05-a3-mejorando-el-modulo-lista-de-tareas.pdf">&#x2B07; Descargar pr&aacute;ctica en PDF</a>

## 1. Resultado de aprendizaje, contenido y criterios de evaluación

### Resultado de aprendizaje

RA5. Desarrolla componentes para un sistema ERP-CRM analizando y utilizando el lenguaje de programación incorporado.

### Contenido

- Inserción, modificación y eliminación de datos en los objetos.
- Operaciones de consulta. Herramientas.
- Formularios e informes en sistemas ERP-CRM.

### Criterios de evaluación

- b) Se han utilizado los elementos de programación del lenguaje para crear componentes de manipulación de datos y extracción de información.
- d) Se han integrado los nuevos componentes software en el sistema ERP-CRM.
- e) Se ha verificado el correcto funcionamiento de los componentes creados.

## 2. Agrupamiento

Individual.

## 3. Contexto

Partes del módulo `gestion_tareas` que construiste con la guía *UT05-A2 - Guía paso a paso: módulo "Gestión de Tareas" en Odoo 17*. Ese módulo ya está instalado y funciona. Tiene:

- Un modelo `gestion.tareas.tarea` con los campos `name` (Título), `description`, `date_deadline`, `user_id` (Responsable) y `state` (Pendiente / En progreso / Hecha).
- Una vista lista, una vista formulario con botones de estado, una acción de ventana y un menú.

Ahora toca mejorarlo: cada tarea debe poder **asignarse a una persona usuaria de Odoo**, y hay que poder **analizar las tareas por persona y por estado** con un gráfico.

Esta vez **no tienes el código**. Tienes lo que hay que conseguir, pistas y una comprobación al final de cada paso. El código lo escribes tú, usando como modelo lo que hiciste en la guía, la documentación de Odoo 17 y, si quieres, una IA.

En caso de usar IA agrega la documento de entrega el **prompt** usado.

## 4. Objetivo de la actividad

Convertir el campo de responsable en un campo **«Asignado a»** bien definido (con su decisión de obligatorio u opcional justificada), mostrarlo en las vistas, añadir una **vista de búsqueda** con filtros y agrupaciones, crear una **vista gráfica** (barras y tarta) de tareas por usuario y estado, integrarla en la acción de ventana y cargar **datos de prueba** desde XML para comprobar que todo funciona. Y, sobre todo, **entender y saber explicar** cada pieza que añades.

## 5. Enunciado de la actividad

Sigue los pasos en orden. Cada paso termina con una comprobación: no pases al siguiente hasta que la comprobación salga bien.

### Puedes usar IA, con estas condiciones

Puedes pedir ayuda a una IA (ChatGPT, Claude, Gemini, Copilot...) para escribir el código. Pero:

1. **Dile siempre el contexto**: «Odoo 17 Community, módulo propio `gestion_tareas`, modelo `gestion.tareas.tarea`» y pégale el fichero que quieres modificar. Sin eso, la IA inventa nombres o mezcla versiones.
2. **Comprueba la versión**. Las IA mezclan versiones de Odoo con frecuencia. En **Odoo 17**:
   - la vista lista se escribe con la etiqueta `tree` (`list` es de Odoo 18 y aquí da error);
   - la visibilidad condicional se escribe `invisible="..."` (el antiguo `attrs="{...}"` está en desuso).
3. **No pegues nada que no entiendas.** En cada paso hay un apartado **«Explícalo con tus palabras»**. Esas respuestas van en la entrega y cuentan en la nota: tienes que explicar **qué** ha añadido la IA (o tú) y **por qué** hace falta. Si no sabes explicar una línea, pregúntale a la IA qué hace, pruébalo quitándola o cambiándola, y después escríbelo tú, sin copiar su respuesta.
4. **Guarda los prompts** que hayas usado. Van en la entrega.
5. Si la IA te propone algo que contradice una **pista** de este enunciado, manda la pista: están puestas porque esos errores ocurren de verdad en este entorno.

### Antes de empezar

Entorno de la práctica (el mismo que en la guía):

- Odoo 17 en Docker. La carpeta `addons` del proyecto está montada en el contenedor como `/mnt/extra-addons`.
- El módulo está en `addons/gestion_tareas/`.
- Los comandos `docker compose ...` se lanzan **desde la carpeta donde está el fichero `compose.yaml`**.
- Modo desarrollador activado (Ajustes → Activar el modo de desarrollador).

Haz una copia del módulo antes de tocar nada, por si tienes que volver atrás. Desde la carpeta del `compose.yaml`:

```bash
tar czf ~/gestion_tareas_copia.tgz -C addons gestion_tareas
```

Cómo aplicar los cambios, según lo que hayas tocado:

| Has cambiado... | Qué tienes que hacer |
|---|---|
| Un fichero **Python** (`.py`) | `docker compose restart web` y después **actualizar el módulo** |
| Solo ficheros **XML o CSV** | Solo **actualizar el módulo** |
| El `__manifest__.py` | `docker compose restart web` y después **actualizar el módulo** |

**Actualizar el módulo** = Aplicaciones → escribe «Gestión de Tareas» en el buscador y pulsa Intro → en la tarjeta del módulo, ⋮ (tres puntos de la esquina superior derecha) → **Actualizar**. Si no aparece la tarjeta, quita el filtro «Aplicaciones» del buscador (la ✕ de la etiqueta) y vuelve a buscar.

> **Pista general — si algo no aparece después de actualizar, recarga la página del navegador (F5).** El navegador guarda las vistas en caché: los filtros nuevos o el botón del gráfico no salen hasta recargar.

> **Pista general — si la actualización falla**, lee el mensaje entero. Si empieza por `while parsing <fichero>.xml:<línea>`, el problema está en ese fichero y cerca de esa línea. Para ver el error completo: `docker compose logs --tail 50 web`.

---

### Paso 1 — El campo «Asignado a» en el modelo

#### Qué tienes que conseguir

Fichero: `models/gestion_tareas.py`.

El modelo ya tiene `user_id`, un `Many2one` hacia `res.users`. **No crees un campo nuevo: mejora el que ya existe** para que:

- En pantalla se llame **«Asignado a»**.
- Al crear una tarea, venga relleno con **el usuario que está conectado**.
- Si se borra un usuario, sus tareas **no se borren**: solo se quedan sin asignar.
- La base de datos tenga un **índice** en esa columna, porque vas a filtrar y agrupar mucho por ella.
- Decide si es **obligatorio u opcional**.

#### Pistas

- Busca qué parámetros admite un campo `Many2one` en Odoo 17: `string`, `default`, `required`, `ondelete`, `index`...
- El valor por defecto «usuario conectado» tiene que calcularse **cada vez que se crea una tarea**, no una sola vez al arrancar Odoo. Por eso no vale un valor fijo: se usa una función (normalmente una `lambda`) que recibe `self`. El usuario conectado está en `self.env`.
- Se mantiene el nombre técnico `user_id` porque es la convención de Odoo para «usuario asignado» (la usan Proyecto, CRM, Ventas...). Solo cambia la etiqueta.
- Para decidir si es obligatorio, piensa: ¿se puede apuntar una tarea antes de saber quién la hará? ¿Qué le pasa a una base de datos que ya tiene tareas sin responsable si de repente el campo pasa a ser obligatorio (`NOT NULL`)? En el Paso 4 habrá un filtro «Sin asignar»: ¿tendría sentido si el campo fuese obligatorio?
- Has tocado un `.py`: reinicia y actualiza.

#### ✅ Comprueba

- Ajustes → Técnico → Estructura de la base de datos → **Campos** → busca `user_id` con modelo `gestion.tareas.tarea`. La «Descripción del campo» es **Asignado a**. «Obligatorio» coincide con tu decisión. «Indexado» está marcado.
- Gestión de Tareas → Tareas: la columna se llama **Asignado a**.

#### Explícalo con tus palabras

1. ¿Qué hace cada parámetro que has añadido o cambiado en `user_id`?
2. ¿Por qué el valor por defecto necesita una `lambda` y no basta con poner un valor fijo?
3. ¿Obligatorio u opcional? Justifica tu decisión con al menos dos argumentos.
4. ¿Qué cambia en la tabla de PostgreSQL al poner `index=True`? ¿Por qué no se indexan todos los campos?

---

### Paso 2 — Vista lista con «Asignado a»

#### Qué tienes que conseguir

Fichero: `views/gestion_tareas_views.xml`, vista lista.

- La columna **Asignado a** muestra la **foto o inicial** del usuario junto a su nombre.
- La columna **Estado** se ve como una **etiqueta de color** (azul en progreso, verde hecha).
- Se mantienen las columnas y los colores de fila que ya tenías.

#### Pistas

- No cambia el campo, cambia **cómo se dibuja**: busca qué *widgets* tiene Odoo 17 para un `Many2one` a usuarios (pista: su nombre lleva *avatar* y *user*) y para mostrar un `Selection` como etiqueta (*badge*).
- El color de la etiqueta se pone con atributos `decoration-...` **en el propio campo**, igual que ya hiciste en la fila de la lista.

#### ✅ Comprueba

Gestión de Tareas → Tareas: se ve el avatar con la inicial junto al nombre del usuario, y el estado aparece como etiqueta de color.

#### Explícalo con tus palabras

1. ¿Qué es un *widget* en una vista de Odoo? ¿Cambia algo en la base de datos al ponerlo?
2. ¿Qué diferencia hay entre poner `decoration-success` en la etiqueta `<tree>` y ponerlo en un `<field>`?

---

### Paso 3 — Vista formulario organizada con `<group>`

#### Qué tienes que conseguir

Fichero: `views/gestion_tareas_views.xml`, vista formulario.

- El **título** de la tarea sale **grande** en la parte de arriba de la hoja, con un texto de ayuda gris («Título de la tarea») cuando está vacío.
- Debajo, **dos bloques con título**: **Asignación** (Asignado a y Fecha límite) y **Detalle** (Descripción).
- **Asignado a** también muestra el avatar.
- La cabecera con los botones y la barra de estado **no cambia**.

#### Pistas

- Mira cómo están hechos los formularios estándar de Odoo (por ejemplo, el de un contacto en modo desarrollador: ⚙ → Ver vista → Editar vista: Formulario). El título grande suele estar dentro de un `div` con la clase `oe_title` y un `<h1>`.
- Un `<group>` que contiene otros `<group>` reparte los bloques en columnas. El atributo `string` del `<group>` interior le pone título.
- El texto gris de ayuda es el atributo `placeholder`.

#### ✅ Comprueba

- Abre una tarea: el título sale grande, y debajo aparecen los bloques **ASIGNACIÓN** y **DETALLE**. En una ventana estrecha salen uno debajo del otro; en una ancha, en dos columnas.
- Pulsa **Nuevo**: **Asignado a** ya viene relleno con tu usuario (el valor por defecto del Paso 1).
- Si el campo es opcional: vacíalo, escribe un título y guarda. La tarea se guarda sin asignar. Después borra esa tarea de prueba.

#### Explícalo con tus palabras

1. ¿Para qué sirve el `<group>` exterior y para qué los interiores?
2. ¿Por qué el título no va dentro de un `<group>` como los demás campos?

---

### Paso 4 — Vista de búsqueda: filtros y agrupaciones

#### Qué tienes que conseguir

Fichero: `views/gestion_tareas_views.xml`, **vista nueva de tipo `search`** (con su propio `<record>`, como las otras vistas).

Al pulsar la flecha ▾ del buscador deben aparecer:

- **Búsqueda** escribiendo por **Título** y por **Asignado a**.
- **Filtros**, en dos bloques separados por una línea:
  - Bloque 1: **Mis tareas** (las del usuario conectado) y **Sin asignar**.
  - Bloque 2: **No realizadas** (estado distinto de Hecha) y **Realizadas**.
- **Agrupar por**: **Asignado a** y **Estado**.

#### Pistas

- Cada filtro tiene un **dominio**: una lista de condiciones `(campo, operador, valor)` que Odoo traduce a un `WHERE` de SQL.
- «Mis tareas» no puede llevar un número de usuario fijo, porque debe funcionar para cualquiera. Dentro de los dominios de una vista existe una variable con el **id del usuario conectado**: averigua cómo se llama.
- «Sin asignar» es un campo **vacío**. En los dominios de Odoo, vacío se compara con `False`.
- Los dos bloques de filtros se separan con una etiqueta `separator`. Averigua cómo combina Odoo los filtros **del mismo bloque** y los **de bloques distintos**: lo necesitarás para explicarlo.
- Agrupar no es filtrar: los filtros de «Agrupar por» no llevan dominio, llevan un **contexto** con `group_by`.
- **No hace falta tocar la acción de ventana**: si la acción no indica una vista de búsqueda concreta, Odoo usa la del modelo.
- Solo XML: actualiza el módulo y **recarga con F5**.

#### ✅ Comprueba

- Flecha ▾ del buscador → en **Filtros** aparecen «Mis tareas», «Sin asignar», una línea separadora, «No realizadas» y «Realizadas».
- En **Agrupar por** aparecen «Asignado a» y «Estado».
- **Agrupar por → Asignado a** agrupa la lista por persona (por ejemplo, «David (1)»).
- Escribe un nombre de usuario en el buscador: Odoo propone «Buscar Asignado a por: ...».

Con pocas tareas se ve poco. En el Paso 8 volverás a probar los filtros con los datos de prueba.

#### Explícalo con tus palabras

1. Escribe el dominio de cada filtro y explica qué condición SQL genera, más o menos.
2. ¿Qué variable has usado para «Mis tareas» y por qué no se puede poner un número?
3. Si se activan a la vez «Mis tareas» y «No realizadas», ¿qué tareas salen? ¿Y si se activan «Mis tareas» y «Sin asignar»? Explica por qué.
4. ¿Qué diferencia hay entre un filtro y un «Agrupar por»?

---

### Paso 5 — Vista gráfica e integración en la acción

#### Qué tienes que conseguir

Ficheros: `views/gestion_tareas_views.xml` (**vista nueva de tipo `graph`**) y `views/gestion_tareas_menus.xml` (acción de ventana).

- Un gráfico que cuente **cuántas tareas tiene cada persona asignada** y que, dentro de cada persona, **separe por estado**.
- Que se abra en **barras apiladas**: una barra por persona, partida en colores por estado.
- Que se pueda ver también como **tarta**.
- Que aparezca como una vista más de **Gestión de Tareas → Tareas**, junto a la lista y el formulario. La lista sigue siendo la vista que se abre por defecto.

#### Pistas

- En la vista `graph`, cada campo indica su papel: uno va en el **eje X** (filas) y otro forma las **series** (columnas o colores). Busca qué valores admite el atributo `type` de un `<field>` dentro de `<graph>`.
- El tipo de gráfico inicial y el apilado son atributos de la etiqueta `<graph>`.
- **No necesitas una vista distinta para la tarta**: la vista gráfica permite cambiar entre barras, líneas y tarta desde sus propios botones.
- Si no indicas medida, Odoo cuenta registros, que es justo lo que se pide.
- Para que la vista aparezca hay que añadirla a `view_mode` de la acción: tipos separados por comas, **sin espacios**. El primero es el que se abre al entrar en el menú.
- Solo XML: actualiza el módulo y **recarga con F5**.

#### ✅ Comprueba

- Gestión de Tareas → Tareas: arriba a la derecha está el selector de vistas (lista y gráfico). En una ventana estrecha sale como desplegable.
- El gráfico muestra una barra por persona asignada.
- Debajo del buscador, junto a **Medidas**, están los botones **Gráfica de barras**, **Gráfica de líneas** y **Gráfica circular**. **Gráfica circular** muestra la tarta.
- Puedes pasar de lista a formulario y a gráfico sin errores.

#### Explícalo con tus palabras

1. ¿Qué papel tiene cada campo de tu vista `graph` y qué cambiaría si los intercambias? Pruébalo y explícalo.
2. ¿Qué has cambiado en la acción de ventana y qué pasaría si `graph` fuese el primero de `view_mode`?
3. ¿Por qué no hace falta indicar una medida?

---

### Paso 6 — Datos de prueba cargados desde XML

#### Qué tienes que conseguir

Fichero nuevo: `data/gestion_tareas_datos_prueba.xml`. Hay que **declararlo en el `__manifest__.py`**.

Al actualizar el módulo deben crearse estas 5 tareas:

| Título | Asignado a | Estado | Fecha límite |
|---|---|---|---|
| Preparar presupuesto cliente | administrador | Pendiente | hoy + 7 días |
| Revisar inventario | administrador | Hecha | — |
| Llamar a proveedor | administrador | En progreso | hoy + 2 días |
| Actualizar ficha de producto | administrador | Hecha | — |
| Organizar reunión de equipo | **nadie** | Pendiente | — |

Los datos deben cargarse **una sola vez**: si después los cambias a mano, una nueva actualización del módulo no debe pisar tus cambios.

#### Pistas

- Cada tarea es un `<record>` con su `id` (identificador externo) y `model="gestion.tareas.tarea"`. Es la misma estructura que usaste para las vistas y la acción, pero con otro modelo.
- Para que se carguen una sola vez, busca el atributo `noupdate`.
- Para asignar una tarea al administrador **no uses un número de id**: cambia de una base de datos a otra. Usa el **identificador externo** del usuario administrador que crea Odoo al instalarse (está en el módulo `base`). Para rellenar un `Many2one` con un identificador externo se usa el atributo `ref`.
- Las fechas relativas a hoy se calculan con el atributo `eval`. En los XML de datos de Odoo puedes usar `DateTime` y `relativedelta`. Un campo `Date` espera el formato `AAAA-MM-DD`.
- ⚠️ **La tarea «Organizar reunión de equipo» debe quedar sin asignar.** Recuerda el valor por defecto del Paso 1: si no pones nada en `user_id`, Odoo lo rellena con el usuario que instala el módulo (el usuario interno del sistema, *OdooBot*). Tienes que indicar **explícitamente** que va vacío.
- ⚠️ **No crees usuarios desde este XML**, aunque la IA te lo proponga. En un Odoo con aplicaciones que usan mensajería (Conversaciones, Ventas, CRM...), `res.users` exige campos que un módulo que solo depende de `base` no rellena, y la actualización falla con `null value in column "notification_type"`. El segundo usuario se crea en el Paso 7, desde la interfaz.
- Los ficheros de datos van **al final** de la lista `data` del manifest, después de seguridad, vistas y menús.
- Has tocado el `__manifest__.py`: reinicia y actualiza.

#### ✅ Comprueba

- Gestión de Tareas → Tareas: aparecen las 5 tareas con los valores de la tabla. El nombre del administrador puede ser Administrator, Mitchell Admin o el que pusieras al crear la base de datos.
- «Organizar reunión de equipo» tiene **Asignado a vacío**, no «OdooBot».
- Las fechas límite son hoy + 7 y hoy + 2 días.
- Ajustes → Técnico → Secuencias e identificadores → **Identificadores externos** → busca `tarea_prueba` (o el `id` que hayas usado): aparecen tus 5 registros con el módulo `gestion_tareas`.

#### Explícalo con tus palabras

1. ¿Qué es un identificador externo y por qué se usa `ref` en lugar del id numérico del usuario?
2. ¿Qué hace `noupdate` y qué pasaría en el Paso 7 si no lo pusieras?
3. ¿Cómo has dejado sin asignar la última tarea y por qué no basta con no escribir el campo?
4. Explica la expresión `eval` que has usado para las fechas.

---

### Paso 7 — Segundo usuario y reparto de tareas

#### Qué tienes que conseguir

Al menos **dos usuarios** con tareas, para que el gráfico compare personas.

1. Ajustes → **Usuarios y compañías** → **Usuarios** → **Nuevo**.
   - **Nombre**: `Ana Pruebas`.
   - **Dirección de correo electrónico**: `ana.pruebas` (en Odoo este campo es el *login*; para la prueba no hace falta que sea un correo real).
   - Pulsa **Guardar** (el icono de la nube junto al nombre). No hace falta enviar la invitación ni poner contraseña.
2. Gestión de Tareas → Tareas → abre **Llamar a proveedor** → en **Asignado a** escribe `Ana` y elige **Ana Pruebas** en el desplegable → **Guardar**.
3. Haz lo mismo con **Actualizar ficha de producto**.

> **Pista**: en el desplegable de **Asignado a**, elige el usuario existente y **no** «Crear "Ana"», que intentaría crear otro usuario.

#### ✅ Comprueba

| Título | Asignado a | Estado |
|---|---|---|
| Preparar presupuesto cliente | administrador | Pendiente |
| Revisar inventario | administrador | Hecha |
| Llamar a proveedor | Ana Pruebas | En progreso |
| Actualizar ficha de producto | Ana Pruebas | Hecha |
| Organizar reunión de equipo | *(vacío)* | Pendiente |

Actualiza el módulo una vez más: las dos tareas **siguen asignadas a Ana Pruebas**. Si vuelven al administrador, revisa el `noupdate` del Paso 6.

---

### Paso 8 — Verificación final

Haz una **captura de pantalla** de cada punto marcado con 📷: forman parte de la entrega.

1. 📷 **Lista**: columna **Asignado a** con avatar y estado como etiqueta de color.
2. 📷 **Formulario** de «Llamar a proveedor»: título grande, bloques **Asignación** y **Detalle**, Asignado a = Ana Pruebas.
3. **Filtros**:
   - **Mis tareas** → solo las del administrador (si has entrado como administrador).
   - **Sin asignar** → solo «Organizar reunión de equipo».
   - **No realizadas** → las que están en Pendiente o En progreso.
   - **Mis tareas** + **No realizadas** → solo «Preparar presupuesto cliente».
   - Quita los filtros antes de seguir (la ✕ de cada etiqueta del buscador).
4. 📷 **Agrupar por → Asignado a** en la lista: un grupo por persona con el número de tareas, y un grupo **Ninguno** con la tarea sin asignar.
5. 📷 **Gráfica de barras**: una barra por persona (Administrator, Ana Pruebas, Ninguno...) partida en colores por estado. La línea discontinua «Suma» de la leyenda es el total de cada barra.
6. 📷 **Gráfica circular** (tarta): cada porción es una combinación persona / estado (por ejemplo «Ana Pruebas / Hecha»).
7. Vuelve a **Gráfica de barras** y activa **No realizadas**. El gráfico se recalcula: con los datos de prueba queda administrador 1 pendiente, Ana Pruebas 1 en progreso y Ninguno 1 pendiente.

Si todo esto funciona, la parte técnica está terminada. Revisa que has respondido todos los «Explícalo con tus palabras».

---

## 6. Material proporcionado al alumnado

- Módulo `gestion_tareas` creado e instalado siguiendo la guía *UT05-A2 - Guía paso a paso: módulo "Gestión de Tareas" en Odoo 17*.
- Entorno Odoo 17 en Docker con la carpeta `addons` montada como `/mnt/extra-addons`.
- Documentación oficial de desarrollo de Odoo 17 (tutorial *Server framework 101* y referencia de vistas).

## 7. Entrega

Un único PDF con:

1. **Código final** de `models/gestion_tareas.py`, `views/gestion_tareas_views.xml`, `views/gestion_tareas_menus.xml`, `data/gestion_tareas_datos_prueba.xml` y `__manifest__.py`.
2. **Respuestas a todos los «Explícalo con tus palabras»**, paso por paso. Deben estar escritas por ti: no se aceptan respuestas copiadas de la IA.
3. **Uso de la IA**: si la has usado, los prompts principales y, para cada paso, una frase sobre qué te propuso, qué aceptaste, qué cambiaste y por qué. Si te propuso algo erróneo (otra versión de Odoo, crear usuarios desde XML...), cuéntalo: también puntúa.
4. **Capturas** marcadas con 📷 en el Paso 8.

Formato del documento: pdf.
Nombre del fichero: `tuNombre_Apellido1_Apellido2_UT05-A2.pdf`

> El profesorado puede pedirte que expliques o modifiques en clase alguna parte de tu código (por ejemplo, añadir un filtro nuevo o cambiar los ejes del gráfico). Si no sabes explicar el código entregado, ese apartado puede calificarse como «Mal».

## 8. Rúbrica

| Apartado de la Actividad | Criterio Relacionado | Mal | Regular | Bien | Muy Bien | Excelente |
|---|---|---|---|---|---|---|
| Paso 1: campo «Asignado a» (2 puntos) | b) | El campo no está o el módulo no se actualiza. (0 puntos) | Funciona, pero conserva la etiqueta antigua o no tiene valor por defecto. (0,5 puntos) | Campo correcto sin justificar la decisión obligatorio/opcional. (1 punto) | Campo correcto con una justificación básica y explicaciones incompletas. (1,5 puntos) | Campo correcto (etiqueta, valor por defecto, `ondelete`, índice), decisión justificada con argumentos propios y todas las preguntas bien explicadas. (2 puntos) |
| Pasos 2, 3 y 4: lista, formulario y búsqueda (2,5 puntos) | b), d) | Las vistas no cargan o dan error. (0 puntos) | Solo funciona una de las tres vistas. (1 punto) | Funcionan lista y formulario, pero falta la búsqueda o sus filtros fallan. (1,5 puntos) | Las tres vistas funcionan, con algún filtro o agrupación que falla, o explicaciones incompletas. (2 puntos) | Las tres vistas cumplen lo pedido, los 4 filtros y las 2 agrupaciones funcionan, y los dominios y la combinación de filtros están bien explicados. (2,5 puntos) |
| Paso 5: vista gráfica integrada (2 puntos) | d) | No hay vista gráfica. (0 puntos) | La vista existe pero no aparece en la acción. (0,5 puntos) | El gráfico aparece pero no separa por persona o por estado. (1 punto) | Gráfico por persona y estado con algún detalle pendiente (apilado, explicación). (1,5 puntos) | Gráfico apilado por persona y estado, en barras y en tarta, integrado en `view_mode`, con el papel de cada campo bien explicado. (2 puntos) |
| Pasos 6, 7 y 8: datos de prueba y verificación (2 puntos) | b), e) | No hay datos de prueba ni capturas. (0 puntos) | Tareas creadas a mano, sin fichero XML. (0,5 puntos) | XML cargado, pero la tarea sin asignar queda en OdooBot, falta `noupdate` o falta el segundo usuario. (1 punto) | Datos y reparto correctos; faltan capturas o explicaciones. (1,5 puntos) | XML correcto (`ref`, `eval`, `noupdate`, tarea sin asignar), reparto conservado tras actualizar, todas las capturas y explicaciones correctas. (2 puntos) |
| Uso crítico de la IA (1,5 puntos) | b), e) | Código entregado que no sabe explicar, o explicaciones copiadas de la IA. (0 puntos) | Solo entrega los prompts, sin valorar las respuestas. (0,5 puntos) | Indica qué aceptó de la IA, pero no por qué. (0,75 puntos) | Explica qué aceptó y qué cambió en la mayoría de los pasos. (1 punto) | Explica paso a paso qué propuso la IA, qué aceptó, qué corrigió y por qué, y detecta algún error de la IA (versión, enfoque...). Si no usó IA, explica igual cómo resolvió cada paso. (1,5 puntos) |

<br>

|  | Se retrasa más de 5 días | Se retrasa entre 4 y 5 días | Se retrasa entre 2 y 3 días | Se retrasa 1 día. | Entrega en plazo |
|---|---|---|---|---|---|
| Entrega tarea en plazo | - 5 | - 3 | -2 | -1 | 0 |
