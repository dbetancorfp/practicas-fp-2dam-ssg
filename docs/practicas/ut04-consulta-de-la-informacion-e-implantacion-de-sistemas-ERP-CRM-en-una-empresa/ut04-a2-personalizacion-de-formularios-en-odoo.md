# UT04-A2 - Personalización de formularios en Odoo

## 1. Resultado de aprendizaje, contenido y criterios de evaluación

### Resultado de aprendizaje

**RA4.** Adapta sistemas ERP-CRM identificando los requerimientos de un supuesto empresarial y utilizando las herramientas proporcionadas por los mismos.

### Contenido

- Tablas y vistas que es preciso adaptar.
- Creación de formularios personalizados.

### Criterios de evaluación
- CE4b. Se han adaptado definiciones de campos, tablas y vistas de la base de datos del ERP-CRM.
- CE4d. Se han adaptado interfaces de entrada de datos y de procesos.
- CE4h. Se han realizado pruebas.
- CE4i. Se han documentado las operaciones realizadas y las incidencias observadas.

## 2. Agrupamiento

Actividad individual.

## 3. Contexto

RetroByte Canarias utiliza Odoo para gestionar sus clientes, pero el formulario estándar no recoge determinados datos que necesita su departamento comercial.

Para orientar sus campañas a los clientes aficionados a los videojuegos retro, la empresa quiere registrar en la ficha de cada contacto cuál es su consola favorita, eligiéndola de una lista cerrada de consolas.

Como desarrollador del ERP, deberás adaptar el formulario de contactos sin perder sus funcionalidades originales.

## 4. Objetivo de la actividad

Personalizar un formulario de Odoo mediante la ampliación de un modelo existente y la herencia de una vista XML.

Se pretende que el alumnado comprenda la relación entre los modelos Python, las vistas XML y la información almacenada en PostgreSQL.

## 5. Enunciado de la actividad

RetroByte Canarias quiere registrar la consola favorita de sus clientes en Odoo. Tu trabajo consistirá en ampliar el formulario de contactos mediante un módulo personalizado llamado `retrobyte_clientes`.

Sigue el paso a paso detallado a continuación para completar la práctica. Anota en `incidencias.md`, a medida que trabajas, cualquier problema que encuentres (síntoma, causa y solución).

### Parte A. Preparar el módulo y examinar el formulario

1. **Examinar el formulario original**:
   Accede a la aplicación **Contactos** de Odoo, abre un contacto existente y activa el **Modo Desarrollador** (**Ajustes → Activar el modo de desarrollador**). Pasa el ratón sobre los campos para identificar el modelo subyacente (`res.partner`) y el nombre técnico del campo **Puesto de trabajo** (`function`).

   Haz ahora una **captura del formulario original**, antes de instalar el módulo: la necesitarás en la entrega para compararlo con el formulario modificado.

2. **Crear la estructura del módulo**:
   En tu entorno, prepara el directorio del módulo con la siguiente estructura básica. Odoo descubre los módulos por carpeta y exige un archivo `__manifest__.py` en su raíz.

   ```text
   odoo_resources/
   ├── config/
   │   └── odoo.conf
   └── addons/
       └── retrobyte_clientes/
           ├── __init__.py
           ├── __manifest__.py
           ├── README.md
           ├── models/
           │   ├── __init__.py
           │   └── res_partner.py
           └── views/
               └── res_partner_views.xml
   ```

   El archivo `config/odoo.conf` debe incluir en `addons_path` la ruta donde el contenedor ve los módulos adicionales (`/mnt/extra-addons`); si no, Odoo no encontrará el módulo:

   ```ini
   [options]
   addons_path = /mnt/extra-addons
   ```

   El `README.md` lo completarás al final con las instrucciones de instalación, actualización y uso del módulo.

3. **Definir el manifiesto (`__manifest__.py`)**:

   ```python
   {
       "name": "RetroByte Clientes",
       "summary": "Personalización de contactos para RetroByte Canarias",
       "version": "17.0.1.0.0",
       "category": "Contacts",
       "author": "RetroByte Canarias",
       "license": "LGPL-3",
       "depends": ["contacts"],
       "data": ["views/res_partner_views.xml"],
       "installable": True,
       "application": False,
   }
   ```

   `contacts` es una dependencia necesaria porque la práctica amplía el formulario de contactos. `application: False` hace que el complemento se trate como extensión, no como una aplicación independiente.

4. **Configurar los archivos de inicialización (`__init__.py`)**:

   Archivo `retrobyte_clientes/__init__.py`:

   ```python
   from . import models
   ```

   Archivo `retrobyte_clientes/models/__init__.py`:

   ```python
   from . import res_partner
   ```

   Estos dos importes son necesarios para que Odoo cargue el archivo Python del modelo al instalar o actualizar el módulo.

### Parte B. Añadir el campo al modelo

1. Abre el archivo `retrobyte_clientes/models/res_partner.py`.
2. Añade el campo de selección heredando del modelo principal sin alterar el núcleo de Odoo. Utiliza el siguiente código:

   ```python
   from odoo import fields, models


   class ResPartner(models.Model):
       _inherit = "res.partner"

       x_rb_consola_favorita = fields.Selection(
           selection=[
               ("nes", "NES"),
               ("mega_drive", "Mega Drive"),
               ("playstation", "PlayStation"),
               ("game_boy", "Game Boy"),
           ],
           string="Consola favorita",
           help="Consola retro preferida del contacto.",
       )
   ```

   `_inherit = "res.partner"` extiende el modelo estándar sin editar el núcleo de Odoo. El primer valor de cada opción (`nes`, `mega_drive`, etc.) es el que se guarda; el segundo es el texto visible en la interfaz. El prefijo `x_rb_` reduce el riesgo de colisión con campos estándar o de otros módulos.

### Parte C. Heredar el formulario y desplegar

1. **Modificar la vista XML**:
   Abre el archivo `retrobyte_clientes/views/res_partner_views.xml` e incorpora el nuevo campo insertándolo mediante `xpath` justo después del Puesto de trabajo (`function`):

   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <odoo>
       <record id="view_partner_form_retrobyte_clientes" model="ir.ui.view">
           <field name="name">res.partner.form.retrobyte.clientes</field>
           <field name="model">res.partner</field>
           <field name="inherit_id" ref="base.view_partner_form"/>
           <field name="arch" type="xml">
               <xpath expr="//field[@name='function']" position="after">
                   <field name="x_rb_consola_favorita"/>
               </xpath>
           </field>
       </record>
   </odoo>
   ```

   La vista no copia ni reemplaza el formulario completo: hereda `base.view_partner_form` y usa `xpath` para insertar el nuevo campo inmediatamente después de `function` (Puesto de trabajo). Así se conservan las prestaciones originales de Contactos y las futuras mejoras de la vista base.

2. **Desplegar en la instancia real**:
   1. En la **máquina anfitriona**, copia la carpeta `retrobyte_clientes` dentro del directorio de addons que está montado como volumen en el contenedor (por ejemplo, `<ruta_addons_anfitrión>/retrobyte_clientes`). No copies nada dentro del contenedor: el volumen hace que la carpeta aparezca allí automáticamente.
   2. Comprueba que el contenedor ve el módulo en `/mnt/extra-addons/retrobyte_clientes`:

      ```bash
      docker exec <contenedor_odoo> ls /mnt/extra-addons/retrobyte_clientes
      ```

   3. Comprueba que el usuario con el que se ejecuta Odoo dentro del contenedor (`odoo`) puede leer el módulo y recorrer todas las carpetas de la ruta. Si no puede, concédele solo los permisos de lectura y recorrido necesarios sobre la ruta y el módulo (por ejemplo, con ACL mediante `setfacl`); no abras permisos para todos los usuarios. Registra en `incidencias.md` lo que hayas tenido que hacer.
   4. En Odoo, abre **Aplicaciones** y pulsa **Actualizar lista de aplicaciones**; en el cuadro de diálogo, confirma con **Actualizar**.
   5. Busca `retrobyte`. Quita el filtro predeterminado **Aplicaciones** de la barra de búsqueda: como el manifiesto define `application: False`, el módulo no se muestra mientras ese filtro esté activo.
   6. Pulsa **Activar** en **RetroByte Clientes** y espera a que Odoo termine la instalación y recargue la interfaz.

3. **Prueba funcional**:
   1. Ve a **Contactos** y abre un contacto. Comprueba que, tras **Puesto de trabajo**, aparece el desplegable **Consola favorita** con las cuatro opciones: **NES**, **Mega Drive**, **PlayStation** y **Game Boy**. Haz una **captura del formulario modificado**.
   2. Repite la prueba con **tres contactos distintos**: en cada uno, selecciona una consola diferente y guarda (icono de nube **Guardar manualmente**). Haz una captura de cada uno de los tres registros.
   3. **Persistencia tras recarga:** recarga la página (F5) de cada contacto y confirma que el valor elegido se mantiene.
   4. **Persistencia tras reinicio:** reinicia el contenedor de Odoo, vuelve a entrar y confirma que los tres valores siguen guardados:

      ```bash
      docker restart <contenedor_odoo>
      ```

   5. **Actualización del módulo:** en **Aplicaciones**, abre **RetroByte Clientes** y pulsa **Actualizar** (en el menú del módulo). Comprueba que el formulario sigue funcionando y que los valores no se han perdido.
   6. **Comprobación en PostgreSQL:** el campo añadido en Python se ha convertido en una columna de la tabla `res_partner`. Compruébalo consultando la base de datos de Odoo (sustituye `<contenedor_db>`, `<usuario_db>` y `<base_de_datos>` por los de tu entorno; el usuario suele ser `odoo`):

      ```bash
      docker exec -it <contenedor_db> psql -U <usuario_db> -d <base_de_datos>
      ```

      ```sql
      SELECT id, name, x_rb_consola_favorita
      FROM res_partner
      WHERE x_rb_consola_favorita IS NOT NULL;
      ```

      Deben aparecer los tres contactos de prueba con el valor técnico guardado (`nes`, `mega_drive`, `playstation` o `game_boy`), no el texto visible. Haz una captura del resultado.

   Anota en `pruebas.md` cada comprobación (qué se hizo, resultado esperado, resultado obtenido).

### Parte D. Evidencias

Prepara y empaqueta los siguientes elementos (ver apartado 7):

- Carpeta completa del módulo `retrobyte_clientes` con los archivos Python y XML.
- `README.md` del módulo con instrucciones de instalación, actualización y uso.
- Capturas del formulario original (Parte A, paso 1) y del formulario modificado (Parte C, paso 3.1).
- Capturas de los tres registros de prueba y de la consulta SQL.
- `pruebas.md` con los resultados de las comprobaciones de la Parte C, paso 3 (recarga, reinicio, actualización y PostgreSQL).
- `incidencias.md` con los problemas encontrados y sus soluciones (síntoma, causa, solución).

**Tiempo estimado total: 2 horas.**

## 6. Material proporcionado al alumnado

- Odoo 17 Community en Docker.
- Base de datos de pruebas utilizada en la actividad anterior.
- Ejemplos de modelos Python y de vistas XML heredadas.
- Documentación de los campos del ORM (`fields.Selection`).
- Guía del modo desarrollador.

## 7. Entrega

Archivo `UT4-A2_Apellidos_Nombre.zip` con:

- Carpeta completa del módulo `retrobyte_clientes`.
- `README.md` con instrucciones de instalación, actualización y uso.
- Capturas del formulario original y del modificado.
- Capturas de los tres registros de prueba y de la consulta SQL en PostgreSQL.
- `pruebas.md` con resultados de las comprobaciones.
- `incidencias.md` con problemas encontrados y soluciones.

## 8. Rúbrica

La calificación total es de **10 puntos**. Se aplicará la siguiente rúbrica para evaluar los entregables, dividida según los apartados de la práctica:

| Apartado de la Actividad | Mal | Regular | Bien | Muy Bien | Excelente |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Parte A (pasos 2-4) y Parte B · Preparación del módulo y ampliación del modelo.**<br>CE4b) Se han adaptado definiciones de campos, tablas y vistas. | No prepara la estructura del módulo ni define el campo. El módulo no se instala o crashea severamente. (0 puntos) | Crea la estructura básica pero falla al heredar el modelo (`_inherit`) o al definir el tipo de campo, impidiendo su funcionamiento. (0,75 puntos) | Define el campo de manera funcional, pero presenta varios errores en la estructura del módulo (en `__manifest__.py` o `__init__.py`) o faltan opciones requeridas del `Selection`. (1,5 puntos) | Define la estructura, dependencias y el campo casi perfectamente, pero comete algún error menor (por ejemplo, olvida el prefijo `x_rb_` o hay errores de sintaxis leves). (2,25 puntos) | Define correctamente toda la estructura, dependencias, e incluye el campo `Selection` en Python de forma completa, precisa y siguiendo buenas prácticas. (3 puntos) |
| **Parte C, paso 1 · Herencia de la vista (XML).**<br>CE4d) Se han adaptado interfaces de entrada de datos. | No logra heredar la vista o edita directamente los archivos base del núcleo de Odoo. (0 puntos) | Intenta heredar la vista pero la sintaxis XML es incorrecta, provocando errores en la interfaz, o sobrescribe elementos base inintencionadamente. (0,75 puntos) | Modifica la vista de forma funcional pero rudimentaria, quizás sobrescribiendo partes innecesarias de la vista padre en lugar de usar inyecciones limpias. (1,5 puntos) | Hereda la vista usando `xpath` correctamente, pero utiliza un punto de anclaje menos idóneo o la expresión es poco robusta a largo plazo. (2,25 puntos) | Hereda la vista base usando `xpath` perfectamente para insertar el campo nuevo sin alterar ni sobrescribir ninguna parte del núcleo original. (3 puntos) |
| **Parte C, pasos 2 y 3.1 · Despliegue y organización visual.**<br>CE4d) Se han adaptado interfaces de entrada de datos. | El campo no se visualiza en absoluto en la vista formulario tras el despliegue del módulo. (0 puntos) | El campo aparece pero rompe significativamente el diseño del formulario o se despliega fuera del marco normal de Odoo. (0,25 puntos) | El campo se muestra y funciona, pero aparece totalmente descolocado visualmente, afectando ligeramente la estética original del formulario. (0,5 puntos) | El campo se muestra correctamente, es funcional y conserva el estilo, pero no respeta la ubicación exacta solicitada en el enunciado (tras *Puesto de trabajo*). (0,75 puntos) | Despliega correctamente. La interfaz final es intuitiva, conserva el estilo estándar y el campo se muestra exactamente en la ubicación requerida. (1 punto) |
| **Parte C, pasos 3.2-3.6 · Pruebas de funcionamiento.**<br>CE4h) Se han realizado pruebas. | No realiza comprobaciones o las que aporta evidencian errores graves del servidor. (0 puntos) | Realiza comprobaciones muy superficiales (solo muestra el módulo instalado) sin demostrar que el campo llega a almacenar datos. (0,5 puntos) | Demuestra que el campo existe en la interfaz, pero no adjunta evidencias suficientes de los 3 registros solicitados ni prueba el guardado. (1 punto) | Prueba y documenta el guardado en los 3 registros solicitados mediante capturas, pero omite o deja incompleta alguna de las comprobaciones posteriores: persistencia tras recargar y reiniciar el contenedor, funcionamiento tras actualizar el módulo o consulta SQL en PostgreSQL. (1,5 puntos) | Adjunta capturas claras de los 3 registros y documenta explícitamente la persistencia del dato tras recargas y reinicios del contenedor, comprueba que todo sigue funcionando tras actualizar el módulo y verifica con una consulta SQL que la columna `x_rb_consola_favorita` de `res_partner` guarda los valores técnicos de los 3 contactos. (2 puntos) |
| **Parte D · Evidencias, documentación e incidencias.**<br>CE4i) Se han documentado las operaciones. | No entrega documentos, el formato es incomprensible o carece por completo de la estructura y evidencias solicitadas. (0 puntos) | Entrega el ZIP pero la documentación está desordenada, faltan casi todas las capturas, o no adjunta los archivos README ni de incidencias. (0,25 puntos) | Entrega los archivos solicitados, pero faltan capturas clave o no recoge adecuadamente los problemas surgidos (incidencias vacías sin justificar). (0,5 puntos) | El formato general (README, evidencias, ZIP) es correcto, pero faltan detalles menores en el documento de incidencias o explicaciones incompletas en las pruebas. (0,75 puntos) | El archivo ZIP contiene todo de forma ordenada. Incluye README detallado, capturas completas, y recoge las incidencias (síntoma, causa, solución) impecablemente. (1 punto) |

<br></br>

**Penalización por entrega tardía:**

| | Se retrasa más de 5 días | Se retrasa entre 4 y 5 días | Se retrasa entre 2 y 3 días | Se retrasa 1 día | Entrega en plazo |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Entrega tarea en plazo** | -5 | -3 | -2 | -1 | 0 |

**Condiciones adicionales:**
La ampliación se realizará obligatoriamente mediante un **módulo personalizado**. No se permite modificar directamente los archivos del núcleo de Odoo. El formulario deberá funcionar perfectamente después de reiniciar el contenedor y actualizar el módulo en la interfaz gráfica.