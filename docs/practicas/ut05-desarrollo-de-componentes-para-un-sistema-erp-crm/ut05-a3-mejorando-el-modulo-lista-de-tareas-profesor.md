# UT05-A3 - Mejorando el módulo de tareas: asignación y vista gráfica

<a class="md-button md-button--primary" href="ut05-a3-mejorando-el-modulo-lista-de-tareas-profesor.pdf">&#x2B07; Descargar pr&aacute;ctica en PDF</a>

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
- Una vista lista (`tree`), una vista formulario (`form`) con botones de estado, una acción de ventana y un menú.

Ahora toca mejorarlo: cada tarea debe poder **asignarse a una persona usuaria de Odoo**, y hay que poder **analizar las tareas por persona y por estado** con un gráfico.

## 4. Objetivo de la actividad

Convertir el campo de responsable en un campo **«Asignado a»** bien definido (con su decisión de obligatorio u opcional justificada), mostrarlo en las vistas, añadir una **vista de búsqueda** con filtros y agrupaciones, crear una **vista gráfica** (barras y tarta) de tareas por usuario y estado, integrarla en la acción de ventana y cargar **datos de prueba** desde XML para comprobar que todo funciona.

## 5. Enunciado de la actividad

Sigue los pasos en orden. Cada paso termina con una comprobación: no pases al siguiente hasta que la comprobación salga bien.

### Antes de empezar

Entorno usado en esta práctica (el mismo que en la guía):

- Odoo 17 en Docker. La carpeta `addons` del proyecto está montada en el contenedor como `/mnt/extra-addons`.
- El módulo está en `addons/gestion_tareas/`.
- Todos los comandos `docker compose ...` se lanzan **desde la carpeta donde está el fichero `compose.yaml`**.
- Modo desarrollador activado (Ajustes → Activar el modo de desarrollador).

Haz una copia del módulo antes de tocar nada, por si tienes que volver atrás. Desde la carpeta del `compose.yaml`:

```bash
tar czf ~/gestion_tareas_copia.tgz -C addons gestion_tareas
```

Dos formas de aplicar los cambios, según lo que hayas tocado:

| Has cambiado... | Qué tienes que hacer |
|---|---|
| Un fichero **Python** (`.py`) | `docker compose restart web` y después **actualizar el módulo** |
| Solo ficheros **XML o CSV** | Solo **actualizar el módulo** |
| El `__manifest__.py` | `docker compose restart web` y después **actualizar el módulo** |

**Actualizar el módulo** = Aplicaciones → escribe «Gestión de Tareas» en el buscador y pulsa Intro → en la tarjeta del módulo, ⋮ (tres puntos de la esquina superior derecha) → **Actualizar**. Si no aparece la tarjeta, quita el filtro «Aplicaciones» del buscador (la ✕ de la etiqueta) y vuelve a buscar.

---

### Paso 1 — El campo «Asignado a» en el modelo

#### Qué vas a hacer

El modelo ya tiene `user_id = fields.Many2one('res.users', ...)`. Un `Many2one` hacia `res.users` es justo lo que necesitamos: cada tarea apunta a **una** persona usuaria y una persona puede tener **muchas** tareas. No crees un campo nuevo: **mejora el que ya existe**.

> Se mantiene el nombre técnico `user_id` porque es la convención de Odoo para «usuario asignado» (la usan Proyecto, CRM, Ventas...). Lo que la persona ve en pantalla es la etiqueta `string`, que pasará a ser «Asignado a».

#### Decisión: ¿obligatorio u opcional?

En esta práctica el campo es **opcional**, pero con un **valor por defecto** (el usuario que crea la tarea). Motivos:

- Hay tareas que se apuntan antes de saber quién las hará. Si el campo fuese obligatorio (`required=True`), no se podrían guardar.
- Así la lista puede tener tareas «sin asignar» y podemos filtrarlas (lo harás en el Paso 4).
- Con el valor por defecto, en el caso normal nadie tiene que escribir nada: la tarea queda asignada a quien la crea.
- Si la base de datos ya tuviera tareas sin responsable y pusieras `required=True`, Odoo no podría aplicar la restricción `NOT NULL` en la tabla y daría error o aviso al actualizar.

Si tú decides que en tu caso debe ser obligatorio, también vale, pero tienes que **justificarlo** en la entrega.

#### Fichero `models/gestion_tareas.py`

Cambia **solo** la definición de `user_id`. El fichero completo queda así:

```python
from odoo import fields, models


class GestionTareasTarea(models.Model):
    _name = 'gestion.tareas.tarea'
    _description = 'Tarea de Gestión de Tareas'

    name = fields.Char(string='Título', required=True)
    description = fields.Text(string='Descripción')
    date_deadline = fields.Date(string='Fecha límite')
    user_id = fields.Many2one(
        'res.users',
        string='Asignado a',
        default=lambda self: self.env.user,
        ondelete='set null',
        index=True,
    )
    state = fields.Selection(
        [
            ('pendiente', 'Pendiente'),
            ('en_progreso', 'En progreso'),
            ('hecha', 'Hecha'),
        ],
        string='Estado',
        default='pendiente',
        required=True,
    )

    def action_iniciar(self):
        self.state = 'en_progreso'

    def action_finalizar(self):
        self.state = 'hecha'

    def action_reiniciar(self):
        self.state = 'pendiente'
```

Qué significa cada parámetro nuevo:

- `string='Asignado a'`: la etiqueta que se ve en listas, formularios y filtros.
- `default=lambda self: self.env.user`: al crear una tarea, el campo se rellena con el usuario conectado. Se usa `lambda` para que se calcule **cada vez** que se crea una tarea, no una sola vez al arrancar Odoo.
- `ondelete='set null'`: si se borra ese usuario, la tarea **no** se borra; solo se queda sin asignar.
- `index=True`: crea un índice en la columna `user_id` de la base de datos. Vamos a filtrar y agrupar mucho por este campo, y el índice acelera esas consultas.
- No se pone `required=True`: el campo es opcional (ver la decisión de arriba).

#### Aplica el cambio

1. Has cambiado un `.py`, así que reinicia Odoo:

   ```bash
   docker compose restart web
   ```

2. Espera unos segundos y **actualiza el módulo** (Aplicaciones → Gestión de Tareas → ⋮ → Actualizar).

#### ✅ Comprueba

- Ajustes → Técnico → Estructura de la base de datos → **Campos** → busca `user_id` con modelo `gestion.tareas.tarea`. La «Descripción del campo» debe ser **Asignado a** y «Obligatorio» debe estar desmarcado.
- Gestión de Tareas → Tareas: la columna se llama ahora **Asignado a**.

---

### Paso 2 — Vista lista con «Asignado a»

#### Qué vas a hacer

La lista ya muestra el campo. La vas a mejorar para que se lea de un vistazo **quién** tiene cada tarea y en qué **estado** está:

- `widget="many2one_avatar_user"`: muestra la foto (o la inicial) del usuario junto a su nombre.
- `widget="badge"` en el estado: lo pinta como una etiqueta de color.

### Paso 3 — Vista formulario organizada con `<group>`

#### Qué vas a hacer

El formulario debe mostrar el título destacado arriba y los campos repartidos en dos bloques:

- **Asignación**: Asignado a y Fecha límite.
- **Detalle**: Descripción.

Un `<group>` que contiene otros `<group>` reparte esos bloques en **dos columnas**. El atributo `string` de cada `<group>` interior le pone un título.

#### Fichero `views/gestion_tareas_views.xml` (Pasos 2 y 3)

Sustituye el fichero completo por este:

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo>

    <record id="view_gestion_tareas_tarea_tree" model="ir.ui.view">
        <field name="name">gestion.tareas.tarea.tree</field>
        <field name="model">gestion.tareas.tarea</field>
        <field name="arch" type="xml">
            <tree decoration-info="state == 'en_progreso'" decoration-success="state == 'hecha'">
                <field name="name"/>
                <field name="user_id" widget="many2one_avatar_user"/>
                <field name="date_deadline"/>
                <field name="state" widget="badge"
                       decoration-info="state == 'en_progreso'"
                       decoration-success="state == 'hecha'"/>
            </tree>
        </field>
    </record>

    <record id="view_gestion_tareas_tarea_form" model="ir.ui.view">
        <field name="name">gestion.tareas.tarea.form</field>
        <field name="model">gestion.tareas.tarea</field>
        <field name="arch" type="xml">
            <form>
                <header>
                    <button name="action_iniciar" type="object" string="Iniciar"
                            class="oe_highlight" invisible="state != 'pendiente'"/>
                    <button name="action_finalizar" type="object" string="Finalizar"
                            class="oe_highlight" invisible="state != 'en_progreso'"/>
                    <button name="action_reiniciar" type="object" string="Reiniciar"
                            invisible="state != 'hecha'"/>
                    <field name="state" widget="statusbar" statusbar_visible="pendiente,en_progreso,hecha"/>
                </header>
                <sheet>
                    <div class="oe_title">
                        <h1>
                            <field name="name" placeholder="Título de la tarea"/>
                        </h1>
                    </div>
                    <group>
                        <group string="Asignación">
                            <field name="user_id" widget="many2one_avatar_user"/>
                            <field name="date_deadline"/>
                        </group>
                        <group string="Detalle">
                            <field name="description"/>
                        </group>
                    </group>
                </sheet>
            </form>
        </field>
    </record>

</odoo>
```

Novedades:

- `<div class="oe_title"><h1>...</h1></div>`: pone el título de la tarea en grande, como hacen los formularios estándar de Odoo.
- `placeholder="..."`: texto gris de ayuda que se ve cuando el campo está vacío.
- `<group>` exterior con dos `<group string="...">` dentro: dos columnas con título. En una ventana estrecha Odoo las coloca una debajo de otra.

#### Aplica el cambio

Solo has cambiado XML: **actualiza el módulo** (no hace falta reiniciar).

#### ✅ Comprueba

- Gestión de Tareas → Tareas: la columna **Asignado a** muestra el avatar con la inicial y el nombre, y el **Estado** aparece como etiqueta de color.
- Abre una tarea: el título sale grande y debajo aparecen los bloques **ASIGNACIÓN** (Asignado a, Fecha límite) y **DETALLE** (Descripción).
- Pulsa **Nuevo**: el campo **Asignado a** ya viene relleno con tu usuario (el valor por defecto del Paso 1). Puedes vaciarlo y guardar: la tarea se guarda sin asignar. Descarta o borra esa tarea de prueba.

---

### Paso 4 — Vista de búsqueda: filtros y agrupaciones

#### Qué vas a hacer

La vista `search` define qué aparece al pulsar la flecha ▾ del buscador. Vas a crear:

- **Búsqueda** por título y por persona asignada.
- **Filtros**: «Mis tareas», «Sin asignar», «No realizadas» y «Realizadas».
- **Agrupar por**: «Asignado a» y «Estado».

Es una **operación de consulta**: cada filtro es un **dominio** (una lista de condiciones) que Odoo convierte en un `WHERE` de SQL.

#### Fichero `views/gestion_tareas_views.xml`

Añade este `<record>` **al final del fichero, justo antes de `</odoo>`** (no borres las vistas lista y formulario):

```xml
    <record id="view_gestion_tareas_tarea_search" model="ir.ui.view">
        <field name="name">gestion.tareas.tarea.search</field>
        <field name="model">gestion.tareas.tarea</field>
        <field name="arch" type="xml">
            <search>
                <field name="name"/>
                <field name="user_id"/>
                <filter name="mis_tareas" string="Mis tareas"
                        domain="[('user_id', '=', uid)]"/>
                <filter name="sin_asignar" string="Sin asignar"
                        domain="[('user_id', '=', False)]"/>
                <separator/>
                <filter name="no_realizadas" string="No realizadas"
                        domain="[('state', '!=', 'hecha')]"/>
                <filter name="realizadas" string="Realizadas"
                        domain="[('state', '=', 'hecha')]"/>
                <group expand="0" string="Agrupar por">
                    <filter name="agrupar_usuario" string="Asignado a"
                            context="{'group_by': 'user_id'}"/>
                    <filter name="agrupar_estado" string="Estado"
                            context="{'group_by': 'state'}"/>
                </group>
            </search>
        </field>
    </record>
```

Explicación:

- `<field name="..."/>` dentro de `<search>`: campos por los que se puede escribir en el buscador. Al teclear, Odoo propone «Buscar Título por...» y «Buscar Asignado a por...».
- `<filter domain="...">`: filtro listo para usar. El dominio `[('campo', 'operador', valor)]` es la condición.
- `uid`: variable que Odoo sustituye por el **id del usuario conectado**. Por eso «Mis tareas» funciona para cada persona sin cambiar nada.
- `('user_id', '=', False)`: tareas con el campo vacío (en SQL, `user_id IS NULL`).
- Filtros **del mismo bloque** se combinan con **O**; el `<separator/>` separa bloques, y **bloques distintos** se combinan con **Y**. Ejemplo: «Mis tareas» + «No realizadas» = mis tareas que no están hechas.
- `context="{'group_by': 'user_id'}"`: no filtra; **agrupa** los registros por ese campo.
- No hace falta tocar la acción de ventana: si la acción no indica una vista de búsqueda concreta, Odoo usa la vista `search` del modelo automáticamente.

#### Aplica el cambio

Solo XML: **actualiza el módulo**. Después **recarga la página del navegador (F5)**: si no, el navegador sigue usando la versión anterior de la vista y los filtros nuevos no aparecen.

#### ✅ Comprueba

Gestión de Tareas → Tareas → pulsa la flecha ▾ de la derecha del buscador:

- En **Filtros** aparecen «Mis tareas», «Sin asignar», una línea separadora, «No realizadas» y «Realizadas».
- En **Agrupar por** aparecen «Asignado a» y «Estado».
- Pulsa **Agrupar por → Asignado a**: la lista se agrupa por persona (por ejemplo, «David (1)»).

Con una sola tarea se ve poco. En el Paso 6 cargarás datos de prueba y volverás a probar los filtros.

---

### Paso 5 — Vista gráfica (`graph`) e integración en la acción

#### Qué vas a hacer

Una vista `graph` resume los registros en un gráfico. Vas a crear uno que cuente **cuántas tareas tiene cada persona** y que, dentro de cada persona, **separe por estado** (Pendiente, En progreso, Hecha). Así se ve de un vistazo quién tiene trabajo pendiente y quién lo ha terminado.

Después la añadirás a la acción de ventana para que aparezca el botón de cambio de vista.

#### Fichero `views/gestion_tareas_views.xml`

Añade este `<record>` **al final del fichero, justo antes de `</odoo>`** (después de la vista de búsqueda):

```xml
    <record id="view_gestion_tareas_tarea_graph" model="ir.ui.view">
        <field name="name">gestion.tareas.tarea.graph</field>
        <field name="model">gestion.tareas.tarea</field>
        <field name="arch" type="xml">
            <graph string="Tareas por usuario y estado" type="bar" stacked="1">
                <field name="user_id" type="row"/>
                <field name="state" type="col"/>
            </graph>
        </field>
    </record>
```

Explicación:

- `<graph type="bar">`: el gráfico se abre en **barras**. Desde la propia vista se puede cambiar a líneas o a **tarta** (botón «Gráfica circular»), así que no hace falta una vista distinta para la tarta.
- `stacked="1"`: barras **apiladas**. Cada persona tiene una sola barra, partida en trozos de colores según el estado.
- `<field name="user_id" type="row"/>`: el **eje X** (una barra por persona asignada).
- `<field name="state" type="col"/>`: la **serie** (un color por estado).
- No se indica ninguna medida: por defecto Odoo usa **Recuento** (número de registros), que es justo lo que queremos.

#### Fichero `views/gestion_tareas_menus.xml`

En la acción de ventana cambia `view_mode` para añadir `graph`:

```xml
        <field name="view_mode">tree,form,graph</field>
```

El resto del fichero (los `<menuitem>`) no cambia.

Recuerda: los tipos van separados por comas **sin espacios**. El orden importa: el primero (`tree`) es la vista que se abre al entrar en el menú.

#### Aplica el cambio

Solo XML: **actualiza el módulo** y **recarga la página (F5)**.

#### ✅ Comprueba

- Gestión de Tareas → Tareas: arriba a la derecha aparecen los botones de cambio de vista (lista y gráfico). Si la ventana es estrecha, salen juntos en un desplegable.
- Pulsa el de **gráfico**: aparece una barra por persona asignada. Con una sola tarea verás una sola barra; en el Paso 7 lo verás completo.
- Debajo del buscador, junto a **Medidas**, están los botones **Gráfica de barras**, **Gráfica de líneas** y **Gráfica circular** (la tarta). Pulsa **Gráfica circular** y comprueba que también funciona.
- Vuelve a la lista, abre una tarea (formulario) y vuelve a la lista con la ruta de migas de pan de arriba. Las tres vistas funcionan.

---

### Paso 6 — Datos de prueba cargados desde XML

#### Qué vas a hacer

En lugar de crear las tareas de prueba a mano, las vas a **insertar desde un fichero XML** del módulo. Es lo que hace Odoo con los datos iniciales: cada `<record>` es una **inserción** en la tabla del modelo.

#### Fichero nuevo `data/gestion_tareas_datos_prueba.xml`

Crea la carpeta `data` dentro de `addons/gestion_tareas/` y dentro el fichero:

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo noupdate="1">

    <record id="tarea_prueba_1" model="gestion.tareas.tarea">
        <field name="name">Preparar presupuesto cliente</field>
        <field name="user_id" ref="base.user_admin"/>
        <field name="state">pendiente</field>
        <field name="date_deadline" eval="(DateTime.today() + relativedelta(days=7)).strftime('%Y-%m-%d')"/>
    </record>

    <record id="tarea_prueba_2" model="gestion.tareas.tarea">
        <field name="name">Revisar inventario</field>
        <field name="user_id" ref="base.user_admin"/>
        <field name="state">hecha</field>
    </record>

    <record id="tarea_prueba_3" model="gestion.tareas.tarea">
        <field name="name">Llamar a proveedor</field>
        <field name="user_id" ref="base.user_admin"/>
        <field name="state">en_progreso</field>
        <field name="date_deadline" eval="(DateTime.today() + relativedelta(days=2)).strftime('%Y-%m-%d')"/>
    </record>

    <record id="tarea_prueba_4" model="gestion.tareas.tarea">
        <field name="name">Actualizar ficha de producto</field>
        <field name="user_id" ref="base.user_admin"/>
        <field name="state">hecha</field>
    </record>

    <record id="tarea_prueba_5" model="gestion.tareas.tarea">
        <field name="name">Organizar reunión de equipo</field>
        <field name="user_id" eval="False"/>
        <field name="state">pendiente</field>
    </record>

</odoo>
```

Explicación:

- `<odoo noupdate="1">`: estos registros se crean **solo al cargarse por primera vez**. En las siguientes actualizaciones del módulo Odoo **no** los vuelve a sobrescribir, así que los cambios que hagas a mano (Paso 7) se conservan.
- `id="tarea_prueba_1"`: el **identificador externo** (External ID) del registro. Odoo lo guarda como `gestion_tareas.tarea_prueba_1` y así sabe que ese registro ya existe.
- `ref="base.user_admin"`: rellena un `Many2one` con el registro cuyo identificador externo es `base.user_admin` (el usuario administrador que crea Odoo al instalarse). Funciona en cualquier base de datos, sin depender de ids numéricos.
- `eval="..."`: calcula el valor con una expresión Python. Aquí, la fecha de hoy más 7 o 2 días, en el formato `AAAA-MM-DD` que espera un campo `Date`.
- `<field name="user_id" eval="False"/>`: **importante**. La tarea 5 debe quedar **sin asignar**. Si no pones esta línea, el valor por defecto del Paso 1 la asignaría al usuario que instala el módulo (el usuario interno del sistema, *OdooBot*).

> No crees usuarios desde este XML. Si en Odoo está instalada alguna aplicación que use mensajería (Conversaciones, Ventas, CRM...), el modelo `res.users` exige campos que un módulo que solo depende de `base` no rellena, y la actualización falla con `null value in column "notification_type"`. El segundo usuario lo crearás desde la interfaz en el Paso 7.

#### Fichero `__manifest__.py`

Añade el fichero nuevo **al final** de la lista `data` (los datos van después de seguridad, vistas y menús):

```python
    'data': [
        'security/ir.model.access.csv',
        'views/gestion_tareas_views.xml',
        'views/gestion_tareas_menus.xml',
        'data/gestion_tareas_datos_prueba.xml',
    ],
```

#### Aplica el cambio

Has tocado el `__manifest__.py`, así que:

```bash
docker compose restart web
```

Espera unos segundos y **actualiza el módulo**.

#### ✅ Comprueba

Gestión de Tareas → Tareas: aparecen las 5 tareas nuevas (además de las que ya tuvieras):

| Título | Asignado a | Estado |
|---|---|---|
| Preparar presupuesto cliente | Administrator | Pendiente |
| Revisar inventario | Administrator | Hecha |
| Llamar a proveedor | Administrator | En progreso |
| Actualizar ficha de producto | Administrator | Hecha |
| Organizar reunión de equipo | *(vacío)* | Pendiente |

> El nombre del administrador puede ser distinto en tu Odoo (Administrator, Mitchell Admin o el que le pusieras al crear la base de datos).

Si al actualizar sale un error que empieza por `while parsing .../gestion_tareas_datos_prueba.xml`, revisa ese fichero: suele ser una etiqueta mal cerrada o un valor de `state` que no existe (solo valen `pendiente`, `en_progreso` y `hecha`).

---

### Paso 7 — Segundo usuario y reparto de tareas

#### Qué vas a hacer

Para que el gráfico compare personas necesitas al menos **dos usuarios** con tareas. Vas a crear un usuario de prueba y a **modificar** desde la interfaz la asignación de dos tareas.

#### Crea el usuario

1. Ajustes → **Usuarios y compañías** → **Usuarios** → **Nuevo**.
2. **Nombre**: `Ana Pruebas`.
3. **Dirección de correo electrónico**: `ana.pruebas` (en Odoo este campo es el *login*; para esta prueba no hace falta que sea un correo real).
4. Deja los permisos de acceso como vienen y pulsa **Guardar** (el icono de la nube junto al nombre).

No hace falta enviar la invitación ni ponerle contraseña: el usuario solo se usa para repartir tareas.

#### Reasigna dos tareas

1. Gestión de Tareas → Tareas → abre **Llamar a proveedor**.
2. En **Asignado a** borra el nombre, escribe `Ana` y elige **Ana Pruebas** en la lista desplegable.
   No elijas «Crear "Ana"»: eso intentaría crear otro usuario distinto.
3. Pulsa **Guardar** (icono de la nube).
4. Repite con **Actualizar ficha de producto**.

#### ✅ Comprueba

La lista queda así:

| Título | Asignado a | Estado |
|---|---|---|
| Preparar presupuesto cliente | Administrator | Pendiente |
| Revisar inventario | Administrator | Hecha |
| Llamar a proveedor | Ana Pruebas | En progreso |
| Actualizar ficha de producto | Ana Pruebas | Hecha |
| Organizar reunión de equipo | *(vacío)* | Pendiente |

---

### Paso 8 — Verificación final

Comprueba todo con los datos de prueba. Haz una **captura de pantalla** de cada punto marcado con 📷: forman parte de la entrega.

1. 📷 **Lista** (Gestión de Tareas → Tareas): se ve la columna **Asignado a** con avatar, y el estado como etiqueta de color.
2. 📷 **Formulario** de «Llamar a proveedor»: título grande, bloques **Asignación** y **Detalle**, y **Asignado a** = Ana Pruebas.
3. **Filtros** (flecha ▾ del buscador):
   - **Mis tareas** → solo las del administrador (si has entrado como administrador).
   - **Sin asignar** → solo «Organizar reunión de equipo».
   - **No realizadas** → las que están en Pendiente o En progreso.
   - **Mis tareas** + **No realizadas** a la vez → las tareas del administrador que no están hechas (bloques distintos = Y).
   - Quita los filtros antes de seguir (la ✕ de cada etiqueta del buscador).
4. 📷 **Agrupar por → Asignado a** en la lista: un grupo por persona, con el número de tareas entre paréntesis, y un grupo **Ninguno** con la tarea sin asignar.
5. 📷 **Gráfico de barras**: una barra por persona (Administrator, Ana Pruebas, David, Ninguno...) partida en colores por estado. La leyenda de arriba indica qué color es cada estado; la línea discontinua «Suma» es el total de cada barra (Odoo la añade en las barras apiladas).
6. 📷 **Gráfico de tarta**: pulsa el botón **Gráfica circular**. Cada porción es una combinación persona / estado (por ejemplo «Ana Pruebas / Hecha»).
7. Vuelve a **Gráfica de barras** y activa el filtro **No realizadas**: el gráfico se recalcula y solo quedan las tareas Pendientes o En progreso (con los datos de prueba: Administrator 1 pendiente, Ana Pruebas 1 en progreso, Ninguno 1 pendiente). Los filtros de la vista `search` también sirven en la vista `graph`.

Si todo esto funciona, la práctica está terminada.

---

## 6. Material proporcionado al alumnado

- Módulo `gestion_tareas` creado e instalado siguiendo la guía *UT05-A2 - Guía paso a paso: módulo "Gestión de Tareas" en Odoo 17*.
- Entorno Odoo 17 en Docker con la carpeta `addons` montada como `/mnt/extra-addons`.

## 7. Entrega

Un único PDF con:

1. El contenido final de `models/gestion_tareas.py`, `views/gestion_tareas_views.xml`, `views/gestion_tareas_menus.xml`, `data/gestion_tareas_datos_prueba.xml` y `__manifest__.py`.
2. La justificación (unas líneas) de tu decisión: ¿«Asignado a» obligatorio u opcional? ¿Por qué?
3. Las capturas marcadas con 📷 en el Paso 8: lista, formulario, lista agrupada por «Asignado a», gráfico de barras y gráfico de tarta.

Formato del documento: pdf.
Nombre del fichero: `tuNombre_Apellido1_Apellido2_UT05-A2.pdf`

## 8. Rúbrica

| Apartado de la Actividad | Criterio Relacionado | Mal | Regular | Bien | Muy Bien | Excelente |
|---|---|---|---|---|---|---|
| Paso 1: campo «Asignado a» (2,5 puntos) | b) | El campo no está o Odoo no actualiza el módulo. (0 puntos) | El campo funciona pero conserva la etiqueta antigua o no tiene valor por defecto. (1 punto) | Campo correcto (`Many2one` a `res.users`, etiqueta y valor por defecto) sin justificar la decisión obligatorio/opcional. (1,5 puntos) | Campo correcto con una justificación básica. (2 puntos) | Campo correcto (etiqueta, valor por defecto, `ondelete`, índice) y decisión justificada con argumentos propios. (2,5 puntos) |
| Pasos 2, 3 y 4: vistas lista, formulario y búsqueda (2,5 puntos) | b), d) | Las vistas no cargan o dan error. (0 puntos) | Solo funciona una de las tres vistas. (1 punto) | Funcionan lista y formulario, pero falta la búsqueda o sus filtros no funcionan. (1,5 puntos) | Las tres vistas funcionan, con algún filtro o agrupación que falla. (2 puntos) | Lista con avatar y estado en color, formulario con `<group>` y título, y búsqueda con los 4 filtros y las 2 agrupaciones funcionando. (2,5 puntos) |
| Paso 5: vista gráfica integrada en la acción (2,5 puntos) | d) | No hay vista gráfica. (0 puntos) | La vista existe pero no aparece en la acción. (1 punto) | El gráfico aparece pero no separa por persona o por estado. (1,5 puntos) | Gráfico por persona y estado; falta algún detalle (apilado, cambio a tarta). (2 puntos) | Gráfico apilado por persona y estado, integrado en `view_mode` y funcionando en barras y en tarta; cambio fluido entre las tres vistas. (2,5 puntos) |
| Pasos 6, 7 y 8: datos de prueba y verificación (2,5 puntos) | b), e) | No hay datos de prueba ni capturas. (0 puntos) | Tareas creadas a mano, sin fichero XML. (1 punto) | XML de datos correcto, pero sin segundo usuario o sin tarea sin asignar. (1,5 puntos) | Datos y reparto correctos; faltan algunas capturas del Paso 8. (2 puntos) | XML de datos cargado (`ref`, `eval`, `noupdate`), segundo usuario con tareas reasignadas y todas las capturas del Paso 8 correctas. (2,5 puntos) |

<br>

|  | Se retrasa más de 5 días | Se retrasa entre 4 y 5 días | Se retrasa entre 2 y 3 días | Se retrasa 1 día. | Entrega en plazo |
|---|---|---|---|---|---|
| Entrega tarea en plazo | - 5 | - 3 | -2 | -1 | 0 |
