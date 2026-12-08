# UT04-A2 - Club RetroByte: adaptación integral de Odoo (formulario, procedimiento de servidor, informe, dashboard e integración)

<a class="md-button md-button--primary" href="ut04-a2-formulario-informe-y-dashboard.pdf">&#x2B07; Descargar pr&aacute;ctica en PDF</a>

## 1. Resultado de aprendizaje, contenido y criterios de evaluación

### Resultado de aprendizaje

**RA4.** Adapta sistemas ERP-CRM identificando los requerimientos de un supuesto empresarial y utilizando las herramientas proporcionadas por los mismos.

### Contenido

- Posibilidades de adaptación de un ERP-CRM.
- Creación de formularios personalizados.
- Procedimientos de servidor: acciones de servidor y acciones planificadas.
- Creación de informes personalizados.
- Paneles de control (Dashboards).
- Integración con otros sistemas de gestión.

### Criterios de evaluación

- CE4a. Se han identificado las posibilidades de adaptación del ERP-CRM.
- CE4d. Se han adaptado interfaces de entrada de datos y de procesos.
- CE4e. Se han personalizado informes.
- CE4f. Se han creado paneles de control.
- CE4g. Se han adaptado procedimientos almacenados de servidor.
- CE4j. Se han realizado integraciones con otro sistema de gestión empresarial.

## 2. Agrupamiento

Actividad individual.

## 3. Contexto

RetroByte Canarias, la tienda de videojuegos y consolas retro con la que trabajamos en esta unidad, va a lanzar el **Club RetroByte**, un programa de fidelización con tres niveles:

| Nivel | Ventas confirmadas del cliente |
|---|---|
| Bronce | Menos de 200 € |
| Plata | De 200 € a 499,99 € |
| Oro | 500 € o más |

La dirección pide que Odoo:

1. Muestre en la ficha de cada cliente su nivel y el total comprado.
2. Calcule el nivel automáticamente a partir de los pedidos de venta confirmados, bajo demanda y también cada noche.
3. Indique el nivel del cliente en los presupuestos y pedidos que se le envían.
4. Ofrezca a la dirección un panel de control con las ventas y los clientes de cada nivel.
5. Comunique el nivel de cada cliente al **sistema externo de fidelización** (la plataforma que envía las promociones), que es un programa distinto de Odoo.

Todo esto se hará con las herramientas que el propio Odoo ofrece en **modo desarrollador**, sin modificar el código fuente de Odoo y sin instalar módulos de terceros.

## 4. Objetivo de la actividad

Analizar un requerimiento empresarial, elegir el mecanismo de adaptación de Odoo más adecuado para cada parte y aplicarlo:

- Campos personalizados y una vista de formulario heredada.
- Una acción de servidor en Python y una acción planificada.
- Una plantilla QWeb heredada para el informe de presupuestos.
- Un tablero de control.
- Una integración por *webhook* con un sistema externo.

Al terminar podrás comprobar que un cambio en los datos (un pedido nuevo) se propaga por todo el sistema: ficha del cliente, informe, tablero y sistema externo.

## 5. Enunciado de la actividad

> **Antes de empezar, ten en cuenta que tu pantalla puede no ser idéntica a las capturas:**
> - **Importes, totales e IDs:** dependen de los pedidos de tu base de datos y del orden de creación (por ejemplo, el ID de tu acción de servidor no tiene por qué ser `473`).
> - **Desplegables con más opciones:** al buscar vistas heredadas (`res.partner.form`, `report_saleorder_document`), elige siempre la que tenga **exactamente** el nombre indicado.
> - **Modo desarrollador y ventana:** asegúrate de tener la ventana del navegador maximizada y ver el icono 🐞 en la barra superior cuando uses **Ajustes → Técnico**.
> - **Base de datos reutilizada:** si repites la práctica en una base ya usada y encuentras campos, vistas o acciones con los mismos nombres, consulta al profesor antes de crear duplicados o borrar datos.

### Paso 0. Preparación previa

#### 0.1. Comprobar y preparar los clientes de prueba

Para realizar toda la práctica necesitas **tres clientes con pedidos de venta confirmados**:

1. **Dos clientes previos** que ya deben existir en tu base de datos: al menos uno de ellos debe sumar **500 € o más** en pedidos confirmados (para probar el nivel Oro). Si no los tienes, pídeles al profesor la base de datos de la actividad anterior o las indicaciones para crearlos.
2. **Un tercer cliente** para la *Comprobación final*, que debe empezar con un único pedido confirmado de **menos de 200 €** (para ver después cómo sube de Bronce a Plata). Créalo así:
   - En **Contactos**, pulsa **Nuevo**, marca **Compañía**, escribe el nombre `Tienda Pixel Canarias SL` y un correo (por ejemplo, `compras@tiendapixel.example`) y guarda. *(Si esa empresa ya existe en tu base con 200 € o más, no borres sus pedidos: crea un cliente nuevo con otro nombre y úsalo en todos los pasos posteriores).*
   - En **Ventas**, pulsa **Nuevo** y en **Cliente** escribe `Tienda Pixel`. Elige **exactamente** *Tienda Pixel Canarias SL* (evita elegir sugerencias externas de autocompletado).
   - Añade una línea de producto con un total **entre 100 € y 199 €** (en la guía de ejemplo: 5 unidades de *[CAF1K] Café en grano 1 kg*, total **108,90 €** con impuestos).
   - Pulsa **Confirmar** para que pase a estado *Pedido de venta*.

#### 0.2. Activar el modo desarrollador

Todas las tareas usan el menú **Ajustes → Técnico**, que solo aparece en modo desarrollador. Accede a Odoo añadiendo `?debug=1` a la dirección:

```text
http://localhost:8069/web?debug=1
```

Sabrás que está activo porque aparece el icono del insecto 🐞 en la barra superior.

> **Dos reglas de oro para toda la práctica:**
> - **Copia y pega el código; no lo teclees.** Los editores de Odoo (*Arquitectura* y *Código*) cierran solos las etiquetas XML y añaden sangría automáticamente. Teclearlo suele duplicar etiquetas o sangrías y provocar errores al guardar.
> - **Si no ves un cambio, pulsa F5.** El navegador guarda en caché las vistas y los tableros; recargar la página suele resolverlo.

---

### Tarea 1. Análisis de las posibilidades de adaptación (CE4a)

Antes de empezar a configurar Odoo, ponte en el papel de **analista técnico**. Cuando una empresa pide cambios en un ERP, el primer paso es decidir **qué herramienta del sistema resuelve mejor cada necesidad** sin romper el funcionamiento estándar.

Esta tarea tiene dos partes que debes incluir en tu documento de entrega:

#### Parte A. Tabla de decisión técnica

Copia la siguiente tabla y complétala para los requisitos **2 a 5** (el 1 ya está resuelto como modelo):

- **En la columna «Herramienta de Odoo elegida»:** indica qué mecanismo de Odoo vas a utilizar para resolver ese requisito. Puedes apoyarte en los apartados siguientes de esta guía y en lo visto en clase (por ejemplo: *acción de servidor, acción planificada, vista QWeb heredada, tablero/dashboard, webhook*).
- **En la columna «Justificación»:** explica **por qué esa herramienta es la más adecuada** y qué problema tendría otra alternativa (por ejemplo: *por qué automatizarlo en lugar de hacerlo a mano, por qué heredar una vista en lugar de editar la original, por qué un tablero vivo en lugar de exportar a Excel, o por qué un webhook en lugar de exportar CSV manualmente*).

| N.º | Requisito de RetroByte | Herramienta de Odoo elegida | Justificación (por qué esta y no otra alternativa) |
|---|---|---|---|
| 1 | Ver el nivel y el total comprado en la ficha del cliente | Campos personalizados (`x_`) en `res.partner` y vista de formulario heredada | Los datos deben guardarse en la base de datos y verse junto al resto de la ficha. La vista heredada añade una pestaña nueva sin modificar el formulario original, evitando perder cambios al actualizar. |
| 2 | Calcular el nivel bajo demanda y cada noche | | |
| 3 | Mostrar el nivel en presupuestos y pedidos | | |
| 4 | Panel de control para la dirección | | |
| 5 | Enviar el nivel al sistema externo de fidelización | | |

#### Parte B. Modo desarrollador frente a módulo propio

Debajo de la tabla, escribe una reflexión de **5 a 10 líneas** respondiendo a esta pregunta:

> **¿Qué ventajas e inconvenientes tiene adaptar Odoo desde el modo desarrollador (como en esta práctica) frente a programar un módulo propio en Python?**

Para que tu respuesta esté completa, debes comentar obligatoriamente estos **tres aspectos**:
1. **Mantenimiento:** facilidad para corregir errores, llevar control de versiones (Git) o trabajar en equipo.
2. **Traslado a otra base de datos:** qué ocurre si quieres instalar estos mismos cambios en otro Odoo (por ejemplo, pasar de pruebas a producción).
3. **Actualizaciones de Odoo:** qué riesgo corren estos cambios cuando se actualiza el sistema a una versión nueva.

---

### Tarea 2. Adaptar el formulario de contactos (CE4d)

#### 2.1. Crear el campo «Nivel Club RetroByte»

1. Ve a **Ajustes → Técnico → Estructura de la base de datos → Campos** y pulsa **Nuevo**.
2. Rellena los datos principales:

   | Campo del formulario | Valor |
   |---|---|
   | Nombre de campo | `x_rb_nivel_club` *(el campo ya trae `x_` escrito: selecciónalo todo antes de escribir o añade solo `rb_nivel_club` para no dejar `x_x_rb_nivel_club`)* |
   | Etiqueta de campo | `Nivel Club RetroByte` |
   | Modelo | `Contacto` *(al escribir `res.partner` aparece en la lista; **no** pulses Crear "res.partner")* |
   | Tipo de campo | `selección` |
   | Campo ayuda | `Nivel de fidelización calculado según las ventas confirmadas del cliente.` |

3. En la pestaña **Propiedades**, marca **Sólo lectura** y desmarca **Copiado**:
   - **Sólo lectura:** el usuario no debe poder cambiar el nivel a mano, porque lo calculará el servidor (Tarea 3).
   - **Copiado:** viene marcado por defecto. Si se deja marcado, al duplicar un contacto la copia heredaría un nivel que no le corresponde.
4. Baja hasta **Opciones de selección** y añade tres líneas con **Añadir una línea**:

   | Valor | Nombre |
   |---|---|
   | `bronce` | Bronce |
   | `plata` | Plata |
   | `oro` | Oro |

   El **Valor** es lo que se guarda en la base de datos y el **Nombre** es lo que ve el usuario.
5. Guarda con el icono de la nube ☁.

![Campo x_rb_nivel_club creado sobre el modelo Contacto](./ut04-a2-img/01-campo-nivel-club.jpg)

> **Nota sobre la captura:** en la imagen de referencia la casilla **Copiado** aparece marcada; recuerda dejarla **desmarcada**. Además, ten en cuenta que Odoo obliga a que todos los campos creados desde la interfaz empiecen por `x_`.

#### 2.2. Crear el campo «Total compras Club»

Repite el procedimiento con un segundo campo:

| Campo del formulario | Valor |
|---|---|
| Nombre de campo | `x_rb_total_compras` |
| Etiqueta de campo | `Total compras Club` |
| Modelo | `Contacto` |
| Tipo de campo | `número flotante` |
| Campo ayuda | `Suma de los pedidos de venta confirmados del cliente.` |
| Sólo lectura | Marcado |
| Copiado | Desmarcado |

#### 2.3. Añadir la pestaña «Club RetroByte» al formulario de contactos

No vamos a modificar el formulario original. Crearemos una **vista heredada** que solo describe los cambios.

1. Ve a **Ajustes → Técnico → Interfaz de usuario → Vistas** y pulsa **Nuevo**.
2. Rellena:

   | Campo | Valor |
   |---|---|
   | Nombre de la vista | `res.partner.form.club.retrobyte` |
   | Tipo de vista | `Formulario` |
   | Modelo de la vista | `Contacto` |
   | Vista heredada | `res.partner.form` *(elige **exactamente** esa, la primera de la lista)* |
   | Modo de herencia de la vista | **Vista de extensión** |

3. En la pestaña **Arquitectura**, pega este código:

   ```xml
   <data>
       <!-- Pestaña nueva con los datos del Club RetroByte -->
       <xpath expr="//notebook" position="inside">
           <page string="Club RetroByte" name="club_retrobyte">
               <group>
                   <group string="Fidelización">
                       <field name="x_rb_nivel_club" widget="badge"
                              decoration-warning="x_rb_nivel_club == 'bronce'"
                              decoration-info="x_rb_nivel_club == 'plata'"
                              decoration-success="x_rb_nivel_club == 'oro'"/>
                       <field name="x_rb_total_compras"/>
                   </group>
               </group>
           </page>
       </xpath>
   </data>
   ```

   - `xpath expr="//notebook" position="inside"` añade una pestaña nueva al final del bloque de pestañas del formulario original.
   - `widget="badge"` muestra el nivel como una etiqueta de color, y cada `decoration-*` elige un color según el valor.

4. Guarda.

> **Cuidado con el modo de herencia:** asegúrate de cambiarlo a **Vista de extensión**. Si lo dejas en *Vista base* (valor por defecto), Odoo crea un formulario independiente y los contactos no cambiarán.

5. Abre **Contactos**, entra en un cliente y comprueba que aparece la pestaña **Club RetroByte** con los dos campos vacíos (nivel sin valor y total `0,00`). Se rellenarán en la Tarea 3.

---

### Tarea 3. Procedimiento de servidor: cálculo del nivel (CE4g)

Odoo ejecuta lógica propia en el servidor mediante **acciones de servidor**: código Python que se guarda en la base de datos y se ejecuta dentro de Odoo, con acceso al ORM (la capa que permite leer y escribir datos en la base de datos de Odoo). Es el equivalente a un procedimiento almacenado. Además, una **acción planificada** puede ejecutarlo automáticamente cada cierto tiempo.

#### 3.1. Crear la acción de servidor «Calcular nivel Club RetroByte»

1. Ve a **Ajustes → Técnico → Acciones → Acciones de servidor** y pulsa **Nuevo**.
2. Escribe el nombre `Calcular nivel Club RetroByte`.
3. En **Tipo**, pulsa **Ejecutar código**.
4. En **Modelo**, elige `Contacto`.

![Datos generales de la acción de servidor](./ut04-a2-img/02-accion-servidor-datos.jpg)

5. En la pestaña **Código**, borra los comentarios de ejemplo y pega este código:

   ```python
   # Calcular el nivel del Club RetroByte
   # - Desde un contacto (botón o menú Acción): records = contactos seleccionados.
   # - Desde la acción planificada: records está vacío y se procesan todos los
   #   clientes con pedidos confirmados y los que ya tenían nivel.
   UMBRAL_PLATA = 200
   UMBRAL_ORO = 500

   if records:
       clientes = records
   else:
       confirmados = env['sale.order'].search([('state', '=', 'sale')])
       clientes = (confirmados.mapped('partner_id.commercial_partner_id')
                   | model.search([('x_rb_nivel_club', '!=', False)]))

   for cliente in clientes:
       pedidos = env['sale.order'].search([
           ('partner_id', 'child_of', cliente.commercial_partner_id.id),
           ('state', '=', 'sale'),
       ])
       total = sum(pedidos.mapped('amount_total'))
       if total >= UMBRAL_ORO:
           nivel = 'oro'
       elif total >= UMBRAL_PLATA:
           nivel = 'plata'
       else:
           nivel = 'bronce'
       cliente.write({'x_rb_total_compras': total, 'x_rb_nivel_club': nivel})

   log('Nivel Club recalculado para %s contacto(s)' % len(clientes))
   ```

   | Elemento | Significado |
   |---|---|
   | `records` | Contactos sobre los que se lanza la acción. Está vacío si la lanza una acción planificada. |
   | `confirmados.mapped('partner_id.commercial_partner_id')` | Las empresas cliente de todos los pedidos confirmados. |
   | `\| model.search([('x_rb_nivel_club', '!=', False)])` | Añade (unión de conjuntos) los contactos que ya tenían nivel, para recalcularlos aunque se les cancele un pedido. |
   | `child_of ... commercial_partner_id` | Suma también los pedidos hechos a nombre de personas de contacto de la empresa. |
   | `('state', '=', 'sale')` | Solo cuenta los pedidos **confirmados** (ni presupuestos ni cancelados). |
   | `write(...)` | Guarda en la base de datos el total y el nivel calculados. |
   | `log(...)` | Deja constancia en **Ajustes → Técnico → Estructura de la base de datos → Registro**. |

![Código de la acción de servidor](./ut04-a2-img/03-accion-servidor-codigo.jpg)

6. Guarda.
7. Pulsa **Crear acción contextual** (botón superior izquierdo). Así la acción aparece en el menú ⚙ **Acciones** de los contactos.
8. Anota el **ID** de la acción: es el número que aparece al final de la URL del navegador (por ejemplo `...&model=ir.actions.server&view_type=form&id=473`). Lo necesitarás en el paso 3.3.

#### 3.2. Crear la acción planificada «Recalcular niveles Club RetroByte»

1. Ve a **Ajustes → Técnico → Automatización → Acciones planificadas** y pulsa **Nuevo**.
2. Rellena estos campos **antes de guardar** *(si guardas con los valores por defecto, Odoo la ejecutará una vez al instante y se desactivará sola)*:

   | Campo | Valor |
   |---|---|
   | Nombre | `Recalcular niveles Club RetroByte` |
   | Modelo | `Contacto` |
   | Ejecutar cada | `1` `Días` |
   | Número de ejecuciones | `-1` *(sin límite)* |
   | Siguiente fecha de ejecución | Mañana a las 03:00, por ejemplo |

3. En la pestaña **Código**, en lugar de repetir el cálculo, **reutiliza** la acción anterior. Borra los comentarios de ejemplo y pega este código:

   ```python
   # Recalcula cada día el nivel de TODOS los clientes
   # reutilizando la acción de servidor creada en el paso anterior.
   accion = env['ir.actions.server'].search(
       [('name', '=', 'Calcular nivel Club RetroByte')], limit=1)
   accion.run()
   ```

   > **Importante:** el nombre entre comillas debe coincidir exactamente con el de la acción creada en el paso 3.1. Si hay alguna diferencia (una tilde, mayúscula o espacio), la acción planificada no hará nada ni mostrará error.

4. Guarda.

![Acción planificada diaria](./ut04-a2-img/04-accion-planificada.jpg)

5. **Prueba:** pulsa **Ejecutar manualmente**. Odoo no muestra ningún aviso al terminar; es normal. Abre tus clientes en **Contactos** y comprueba que la pestaña **Club RetroByte** ya muestra su nivel y su total (*Tienda Pixel Canarias SL* debe aparecer como **Bronce**).
6. Ve a **Ajustes → Técnico → Estructura de la base de datos → Registro**. Debe aparecer una línea nueva con la función `Calcular nivel Club RetroByte`. **Abre la línea** para ver el texto *Nivel Club recalculado para N contacto(s)*.

#### 3.3. Conectar el proceso con el formulario: botón «Calcular nivel Club»

Ahora adaptamos también la interfaz **de procesos** (CE4d): un botón en la cabecera del formulario que ejecuta la acción de servidor.

1. Vuelve a **Ajustes → Técnico → Interfaz de usuario → Vistas** y abre `res.partner.form.club.retrobyte`.
2. En **Arquitectura**, pega este bloque justo después de `<data>`. Sustituye `473` por el **ID** de tu acción de servidor anotado en el paso 3.1 (el parámetro `id` de su URL, no `action` ni `menu_id`):

   ```xml
       <!-- Barra de botones con el proceso "Calcular nivel Club" -->
       <xpath expr="//sheet" position="before">
           <header>
               <field name="sale_order_count" invisible="1"/>
               <button name="473" type="action" string="Calcular nivel Club"
                       class="btn-primary" invisible="sale_order_count == 0"/>
           </header>
       </xpath>
   ```

   - El formulario de contactos no tiene cabecera (`<header>`), así que la creamos justo antes de la hoja (`//sheet`).
   - Con `type="action"`, el botón ejecuta la acción cuyo ID está en `name`.
   - `invisible="sale_order_count == 0"` oculta el botón en los contactos sin pedidos ni presupuestos. En Odoo 17, todo campo usado en una condición `invisible` debe estar presente en la vista, por eso se incluye `<field name="sale_order_count" invisible="1"/>`.

3. Guarda. Al recargar con F5, Odoo formatea el código en líneas más largas como en la captura:

![Arquitectura final de la vista heredada](./ut04-a2-img/05-vista-heredada-arquitectura.jpg)

4. **Prueba:** abre un cliente con pedidos (si no ves el botón, pulsa **F5**). Arriba a la izquierda aparece el botón **Calcular nivel Club**, y en el menú ⚙ **Acciones** aparece **Calcular nivel Club RetroByte**. Abre también un contacto sin pedidos y comprueba que el botón **no** aparece.

> **Cuidado con el menú ⚙ Acciones:** la acción contextual aparece en **todos** los contactos (aunque el botón esté oculto). Lánzala solo sobre clientes con pedidos; si la lanzas sobre *Administrator* o un proveedor, quedará en Bronce con 0 € y aparecerá en tu tablero de la Tarea 5.

![Botón en la cabecera y acción en el menú ⚙](./ut04-a2-img/06-contacto-boton-y-menu-accion.jpg)

5. Pulsa el botón y abre la pestaña **Club RetroByte**. En la prueba de ejemplo, *Hotel Teide Mar SA* (573,54 € en pedidos confirmados) pasó a nivel **Oro**:

![Nivel Oro calculado en la ficha del cliente](./ut04-a2-img/07-contacto-nivel-oro.jpg)

---

### Tarea 4. Personalizar el informe de presupuestos (CE4e)

Vamos a añadir al PDF de presupuestos y pedidos un aviso con el nivel del cliente y un mensaje especial para los clientes Oro.

1. Ve a **Ajustes → Técnico → Interfaz de usuario → Vistas** y pulsa **Nuevo**.
2. Rellena:

   | Campo | Valor |
   |---|---|
   | Nombre de la vista | `report_saleorder_document_club_retrobyte` |
   | Tipo de vista | `QWeb` |
   | Vista heredada | `report_saleorder_document` *(elige el que se llama **exactamente** así, sin nada detrás)* |
   | Modo de herencia de la vista | **Vista de extensión** |

3. En **Arquitectura**, pega este código:

   ```xml
   <data>
       <!-- Bloque Club RetroByte debajo de los datos del presupuesto -->
       <xpath expr="//div[@id='informations']" position="after">
           <t t-set="cliente_club" t-value="doc.partner_id.commercial_partner_id"/>
           <div t-if="cliente_club.x_rb_nivel_club" class="alert alert-info mb-3">
               <strong>Club RetroByte · Nivel </strong>
               <span t-field="cliente_club.x_rb_nivel_club"/>
               <span> · Compras confirmadas: </span>
               <span t-field="cliente_club.x_rb_total_compras"
                     t-options="{'widget': 'float', 'precision': 2}"/> €
               <p t-if="cliente_club.x_rb_nivel_club == 'oro'" class="mb-0">
                   ¡Gracias por ser cliente Oro! Tienes envío gratuito en este pedido.
               </p>
           </div>
       </xpath>
   </data>
   ```

   | Elemento QWeb | Qué hace |
   |---|---|
   | `doc` | El presupuesto o pedido que se está imprimiendo. |
   | `xpath ... @id='informations'` | Localiza el bloque con la fecha y el comercial, y coloca el nuestro justo debajo. |
   | `t-set` | Guarda la empresa cliente en una variable para no repetir la expresión. |
   | `t-if` | Solo muestra el bloque si el cliente tiene nivel. El segundo `t-if` muestra el mensaje solo a los clientes Oro. |
   | `t-field` | Muestra el valor con su formato: el nivel aparece como «Oro», no como `oro`. |

![Arquitectura de la vista QWeb heredada](./ut04-a2-img/08-vista-qweb-arquitectura.jpg)

4. Guarda.
5. **Prueba:** ve a **Ventas → Pedidos**, abre un pedido de un cliente con nivel y pulsa ⚙ → **Imprimir** (**Presupuesto en PDF** o **Presupuesto / Pedido**; el bloque sale en ambos).
   - Para una vista previa rápida en el navegador sin descargar el PDF, puedes abrir `http://localhost:8069/report/html/sale.report_saleorder/ID_DEL_PEDIDO` (sustituyendo `ID_DEL_PEDIDO` por el parámetro `id` de la URL del pedido, no por la referencia `S000xx`).
   - **Para la entrega:** las dos capturas de informes de distinto nivel deben tomarse abriendo los PDF descargados. Si tarda en descargarse, pulsa Imprimir una sola vez y espera a que desaparezca *Cargando*.

![Bloque Club RetroByte en el pedido S00003 de un cliente Oro](./ut04-a2-img/09-informe-presupuesto-club.jpg)

6. Imprime también un presupuesto de un cliente **sin** nivel calculado (o de nivel Bronce o Plata) y comprueba que el mensaje de cliente Oro no aparece.

---

### Tarea 5. Panel de control para la dirección (CE4f)

#### 5.1. Instalar el módulo «Tableros»

> **No te confundas con la app «Tableros» del menú:** Odoo trae preinstalado otro módulo llamado igual (`spreadsheet_dashboard`). Necesitas instalar el módulo técnico **`board`**.

1. Ve a **Aplicaciones**, quita el filtro **Aplicaciones** del buscador, escribe `Tableros` y pulsa Intro.
2. En la tarjeta **Tableros** (`board`), pulsa **Activar** (si ya aparece instalado, pasa al paso 5.2).

![Módulo Tableros en Aplicaciones](./ut04-a2-img/10-modulo-tableros.jpg)

3. **Vuelve a activar el modo desarrollador:** tras instalar un módulo, Odoo recarga la interfaz sin `?debug=1`. Entra de nuevo en `http://localhost:8069/web?debug=1`.

#### 5.2. Elemento 1: gráfico «Ventas confirmadas por cliente»

1. Ve a **Ventas → Informes → Ventas**. Revisa los filtros por defecto:
   - **Pedidos de venta:** déjalo (limita los datos a pedidos confirmados).
   - **Fecha del pedido: últimos 365 días:** **quítalo** con su ✕ (el Club cuenta todas las ventas confirmadas sin límite de fecha).
2. Pulsa el icono de **gráfico de barras** (el primero de la barra de botones debajo de **Medidas**).
3. En **Medidas**, elige **Total** (sustituye a *Importe base total*, que es sin impuestos).
4. Abre el desplegable del buscador (▼) y en **Agrupar por** elige **Cliente**.
5. Pulsa el engranaje ⚙ junto al título **Análisis de ventas → Tablero**. Borra el nombre propuesto (*Análisis de ventas*), escribe `Ventas confirmadas por cliente` y pulsa **Añadir una sola vez**.

> Al pulsar **Añadir**, el submenú se queda abierto: no vuelvas a pulsarlo o duplicarás el elemento. Haz clic fuera para cerrarlo.

![Engranaje ⚙ → Tablero → Añadir a mi tablero](./ut04-a2-img/11-anadir-a-mi-tablero.jpg)

#### 5.3. Elemento 2: KPI «Total ventas confirmadas»

1. En la misma pantalla, cambia a la vista **Tabla dinámica** con el selector de vistas de la derecha. Comprueba que se mantienen el filtro *Pedidos de venta* y la agrupación *Cliente* (sin filtro de fecha).
2. En **Medidas**, marca **Total** y desmarca **Importe base total**.
3. La fila **Total** es el indicador de ventas confirmadas con el desglose por cliente.
4. Engranaje ⚙ → **Tablero**. Borra el nombre propuesto, escribe `KPI - Total ventas confirmadas` y pulsa **Añadir** una sola vez.

#### 5.4. Elemento 3: lista «Clientes por nivel Club»

1. Ve a **Contactos** y cambia a la vista de **lista**.
2. Filtra solo los contactos que tienen nivel (para evitar que aparezca un grupo *Ninguno*):
   1. Abre el desplegable del buscador y pulsa **Añadir filtro personalizado**.
   2. Pulsa sobre el campo de la regla (*País*), escribe `Nivel Club` y elige **Nivel Club RetroByte**.
   3. Despliega el operador (`=`) y elige **está definido**.
   4. Pulsa **Añadir**. En el buscador aparece la etiqueta de filtro *Nivel Club RetroByte está definido*.

   *(Con modo desarrollador activo también verás un cuadro de código debajo de la regla donde puedes pegar `[("x_rb_nivel_club", "!=", False)]`).*

   ![Filtro personalizado «Nivel Club RetroByte está definido»](./ut04-a2-img/11b-filtro-nivel-definido.jpg)

3. Abre otra vez el desplegable y, en **Agrupar por → Añadir grupo personalizado**, elige **Nivel Club RetroByte**.
4. Engranaje ⚙ → **Tablero**. Borra el nombre propuesto (*Contactos*), escribe `Clientes por nivel Club` y pulsa **Añadir** una sola vez.

#### 5.5. Organizar el tablero

1. Abre la aplicación **Tableros**. Lo primero que verás es el tablero *Ventas* de Odoo (no es el tuyo). Pulsa **Mi tablero** en la barra superior y **pulsa F5** para recargar.
2. Pulsa **Cambiar diseño** y elige **dos columnas iguales**.
3. Arrastra cada bloque por su título para organizarlos (por ejemplo: lista y KPI en una columna, y el gráfico en la otra).

![Mi tablero con los tres elementos](./ut04-a2-img/12-mi-tablero.jpg)

Antes de continuar, comprueba que tienes **exactamente tres bloques** (si sobra alguno duplicado, elimínalo con su ✕). Los elementos del tablero son vistas vivas que se recalculan solas cada vez que abres el tablero.

---

### Tarea 6. Integración con el sistema externo de fidelización (CE4j)

Usaremos un *webhook*: al lanzar la acción, Odoo envía por HTTP un mensaje JSON con los datos del cliente a un pequeño servidor en Python (`receptor_fidelizacion.py`) proporcionado por el profesorado, que guarda los datos en `socios_club.csv`.

#### 6.1. Poner en marcha el sistema externo

1. Localiza el archivo **`UT04-A2-recursos/receptor_fidelizacion.py`**. Abre una terminal **dentro de la carpeta `UT04-A2-recursos`** y ejecuta:

   ```bash
   python3 receptor_fidelizacion.py
   ```

   Debe mostrar:

   ```text
   Sistema de fidelización escuchando en el puerto 8000...
   ```

   Deja la terminal abierta y comprueba que el programa sigue en ejecución sin mostrar errores ni volver al prompt. El fichero `socios_club.csv` se creará automáticamente en esa misma carpeta al recibir el primer mensaje.

2. Averigua la **dirección IP con la que el servidor de Odoo llega a ese equipo**. Como Odoo corre dentro de Docker, **no sirve `localhost`**:

   | Situación | Dirección que hay que usar |
   |---|---|
   | Odoo en Docker dentro de una máquina virtual de VirtualBox con red NAT, y el receptor en el equipo anfitrión | `10.0.2.2` |
   | Otros casos | La IP de red del equipo donde corre el receptor (en Linux, `hostname -I`), por ejemplo `192.168.0.23`, con el puerto 8000 permitido en el cortafuegos. |

   > Comprueba con el profesor cuál es la IP válida en tu entorno de aula antes de configurar el webhook.

#### 6.2. Crear la acción «Enviar al sistema de fidelización»

1. Ve a **Ajustes → Técnico → Acciones → Acciones de servidor** y pulsa **Nuevo**.
2. Escribe el nombre `Enviar al sistema de fidelización`.
3. En **Tipo**, pulsa **Enviar notificación webhook**.
4. En **Modelo**, elige `Contacto`.
5. Rellena la URL y los campos:
   - **URL:** `http://10.0.2.2:8000/socios` *(cambia la IP según el paso 6.1)*.
   - **Campos:** añade los cuatro de esta tabla haciendo **clic** en el nombre exacto (no pulses Intro ni *Crear "…"*):

     | Elige en la lista | Clave que debe aparecer en el JSON |
     |---|---|
     | `Nombre` | `name` |
     | `Correo electrónico` *(el primero, no Correo electrónico formateado)* | `email` |
     | `Nivel Club RetroByte` | `x_rb_nivel_club` |
     | `Total compras Club` | `x_rb_total_compras` |

   Comprueba en **Carga efectiva de ejemplo** (a la derecha) que aparecen exactamente esas cuatro claves.

![URL y campos del webhook](./ut04-a2-img/13-webhook-url-campos.png)

6. Guarda y pulsa **Crear acción contextual**.

#### 6.3. Probar la integración

1. Abre en **Contactos** un cliente que ya tenga el nivel calculado.
2. Pulsa ⚙ **Acciones → Enviar al sistema de fidelización**.
3. Comprueba que en la terminal del receptor aparece el JSON recibido y una línea con **`POST /socios` y código `200`**:

   ```text
   Datos recibidos desde Odoo:
   {
     "_action": "Enviar al sistema de fidelización(#472)",
     "_id": 24,
     "_model": "res.partner",
     "email": "admin@teidemar.example",
     "id": 24,
     "name": "Hotel Teide Mar SA",
     "x_rb_nivel_club": "oro",
     "x_rb_total_compras": 573.54
   }
   127.0.0.1 - - [01/Dec/2026 11:26:57] "POST /socios HTTP/1.1" 200 -
   ```

4. Abre `socios_club.csv` y comprueba que se ha añadido una línea nueva con el cliente y su nivel actual:

   ```text
   recibido,id_odoo,nombre,email,nivel,total_compras
   2026-12-01T11:26:57,24,Hotel Teide Mar SA,admin@teidemar.example,oro,573.54
   ```

5. Repite el envío con **varios** clientes a la vez: en la vista de lista de **Contactos**, marca sus casillas y pulsa **⚙ Acciones → Enviar al sistema de fidelización**. Comprueba en la terminal y en el CSV que llega una fila por cada cliente seleccionado.

> **Odoo no muestra ningún aviso al enviar un webhook, ni si funciona ni si falla.** Si no llega nada a la terminal, revisa que el receptor esté en marcha, que la IP sea accesible desde Odoo y que el cortafuegos no bloquee el puerto 8000.

---

### Comprobación final: un cambio que recorre todo el sistema

Esta prueba demuestra que todas las adaptaciones funcionan juntas:

1. Abre *Tienda Pixel Canarias SL*. En la pestaña **Club RetroByte** debe estar en **Bronce**. Anota su total actual.
2. En **Ventas**, crea y **confirma** un pedido nuevo para ese cliente con el que su total acumulado alcance **200 € o más**.
3. Vuelve a abrir el cliente: el nivel **sigue siendo Bronce** porque el recálculo se ejecuta bajo demanda o por la noche.
4. Pulsa **Calcular nivel Club**. El cliente pasa a **Plata** con el nuevo total:

![Tienda Pixel Canarias SL pasa a nivel Plata (217,80 €)](./ut04-a2-img/14-cliente-pasa-a-plata.jpg)

5. Imprime el pedido nuevo y comprueba que el bloque del Club muestra **Plata** y **no** muestra el mensaje de cliente Oro.
6. Con el receptor en marcha, pulsa ⚙ **Acciones → Enviar al sistema de fidelización** y comprueba que `socios_club.csv` añade una línea nueva con el nivel `plata` y el total actualizado.
7. Abre **Tableros → Mi tablero** y pulsa **F5**. Comprueba que:
   - el KPI suma el nuevo pedido;
   - en la lista, *Bronce* tiene un cliente menos y aparece el grupo *Plata* con *Tienda Pixel Canarias SL*.

![Tablero actualizado tras el pedido nuevo](./ut04-a2-img/15-tablero-actualizado.jpg)

8. Responde en tu documento: **¿qué tendrías que añadir para que el nivel se recalculase en el mismo momento en que se confirma un pedido, sin esperar a la acción planificada?** No hace falta que lo implementes.

---

### Incidencias frecuentes y soluciones

Si te ocurre alguno de estos problemas, consulta la solución e inclúyelo en el apartado de incidencias de tu documento:

| Tarea | Situación | Causa | Solución |
|---|---|---|---|
| **T2** | El campo se guarda como `x_x_rb_nivel_club` | El *Nombre de campo* ya trae `x_` escrito y se añadió otro | Borrar el campo y crearlo seleccionando todo el texto antes de escribir |
| **T2 / T3** | Error de XML o de sangría (`IndentationError`) al guardar | Se tecleó el código y el editor duplicó etiquetas o sangrías | Borrar el contenido del editor y pegar el código del enunciado |
| **T2** | Al guardar la vista heredada, los contactos no cambian | El *Modo de herencia* quedó en **Vista base** | Cambiarlo a **Vista de extensión** y guardar |
| **T3** | Error: *El campo 'sale_order_count' debe estar presente en la vista* | Falta `<field name="sale_order_count" invisible="1"/>` | Añadirlo dentro de `<header>`, antes del botón |
| **T3** | Error: *La acción N (id: N) no existe…* | El `name` del botón no coincide con el ID de tu acción de servidor | Copiar el parámetro `id` de la URL de tu acción de servidor |
| **T3** | El botón *Calcular nivel Club* no aparece | La vista está en caché o el contacto no tiene pedidos | Pulsar F5 o comprobar que el contacto tiene pedidos |
| **T3** | La acción no aparece en el menú ⚙ Acciones | No se pulsó *Crear acción contextual* | Abrir la acción de servidor y pulsar **Crear acción contextual** |
| **T3** | *Ejecutar manualmente* la acción planificada no hace nada | El nombre de la acción de servidor no coincide exactamente con el del código | Corregir el nombre para que sean idénticos |
| **T3** | La acción planificada aparece desactivada | Se guardó con *Número de ejecuciones* `1` y fecha actual | Poner `1 Días`, `-1`, fecha de mañana y activar **Activo** |
| **T3** | Un contacto que no es cliente (*Administrator*, proveedor…) sale en Bronce con 0 € | Se lanzó la acción desde el menú ⚙ sobre ese contacto | Lanzarla solo sobre clientes con pedidos |
| **T3** | Un contacto con solo un presupuesto ve el botón y queda en Bronce con 0 € | `sale_order_count` cuenta también presupuestos | Comportamiento esperado; el cálculo solo suma pedidos confirmados |
| **T5** | Tras instalar *Tableros* desaparece el menú **Técnico** | Odoo recarga la interfaz sin modo desarrollador | Volver a entrar en `http://localhost:8069/web?debug=1` |
| **T5** | No aparece *Añadir a mi tablero* en *Favoritos* | En Odoo 17 está en otro menú | Engranaje ⚙ del título de la vista → **Tablero** |
| **T5** | En el gráfico, al marcar una segunda medida desaparece la primera | Los gráficos solo admiten una medida | Elegir solo **Total** |
| **T5** | En *Añadir filtro personalizado* no sale el cuadro de código | Solo aparece con modo desarrollador activo | Usar la regla visual o activar `?debug=1` |
| **T5** | Al abrir **Tableros** sale un tablero *Ventas* que no es el tuyo | Es el tablero de hoja de cálculo preinstalado | Pulsar **Mi tablero** en la barra superior |
| **T5** | *Mi tablero* aparece vacío tras añadir elementos | El navegador muestra la versión en caché | Pulsar **F5** |
| **T5** | Un elemento sale duplicado o con el nombre mal | Se pulsó **Añadir** dos veces o no se borró el nombre propuesto | Quitar el bloque sobrante con su ✕ |
| **T5** | La lista del tablero muestra un grupo *Ninguno* | Falta el filtro *Nivel Club RetroByte está definido* | Repetir el paso 5.4 con el filtro y quitar el bloque antiguo |
| **T6** | La *Carga efectiva de ejemplo* muestra claves distintas | Se eligió un campo parecido pulsando Intro | Quitar el campo y seleccionar el exacto con clic |
| **T6** | No llega nada al receptor y Odoo no da error | Receptor parado, IP inaccesible o cortafuegos | Revisar terminal, URL y puerto 8000 |
| **T6** | En `socios_club.csv` el correo sale como `False` | El contacto no tiene correo electrónico | Añadir correo en su ficha y volver a enviar |

**Duración estimada:** 4 horas lectivas.

## 6. Material proporcionado al alumnado

- Odoo 17 Community en Docker con la base de datos de pruebas de RetroByte Canarias, con los módulos Ventas y Contactos instalados y al menos dos clientes con pedidos confirmados. El tercero lo crea el alumnado (ver *Paso 0*).
- Programa `receptor_fidelizacion.py`, que simula el sistema externo de fidelización (carpeta `UT04-A2-recursos`). Necesita Python 3 y no usa librerías externas.
- Esta guía con las capturas de referencia.

## 7. Entrega

Un único documento PDF que contenga, en este orden:

1. **Tarea 1:** la tabla de análisis completa (Parte A) y la reflexión sobre ventajas e inconvenientes (Parte B).
2. **Tarea 2:** captura de los dos campos creados (desde el formulario de cada campo) y de la arquitectura final de la vista heredada.
3. **Tarea 3:** captura del código de la acción de servidor, de la acción planificada y de la línea del registro (abierta, para que se vea el mensaje) tras *Ejecutar manualmente*.
4. **Tarea 4:** captura del PDF descargado de un cliente Oro y de otro cliente sin el mensaje de Oro.
5. **Tarea 5:** captura de **Mi tablero** con los tres elementos.
6. **Tarea 6:** captura de la configuración del webhook, de la terminal del receptor con los datos recibidos y del contenido de `socios_club.csv`.
7. **Comprobación final:** capturas de *Tienda Pixel Canarias SL* antes (Bronce) y después (Plata), del informe del pedido nuevo, de la línea `plata` en `socios_club.csv` y del tablero actualizado, además de la respuesta a la pregunta del paso 8.
8. **Incidencias:** problemas encontrados y cómo se resolvieron.

Formato del documento: PDF.
Nombre del fichero: `tuNombre_Apellido1_Apellido2_UT04-A2.pdf`

## 8. Rúbrica

| Apartado de la Actividad | Mal | Regular | Bien | Muy Bien | Excelente |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tarea 1 · Análisis de las posibilidades de adaptación.**<br>CE a) Se han identificado las posibilidades de adaptación del ERP-CRM. | No entrega la tabla de análisis o la deja casi vacía. (0 puntos) | Completa la tabla pero asocia mal varias herramientas a los requisitos y no justifica las elecciones. (0,25 puntos) | Asocia correctamente la mayoría de herramientas, pero las justificaciones son genéricas o falta el párrafo de ventajas e inconvenientes. (0,5 puntos) | Tabla correcta y justificada. El párrafo de ventajas e inconvenientes es correcto pero superficial (no trata el mantenimiento, el traslado o las actualizaciones). (0,75 puntos) | Asocia cada requisito con la herramienta adecuada, justifica por qué frente a otras alternativas y razona con precisión las ventajas e inconvenientes del modo desarrollador frente a un módulo propio. (1 punto) |
| **Tarea 2 · Adaptación del formulario de contactos.**<br>CE d) Se han adaptado interfaces de entrada de datos y de procesos. | No crea los campos o la vista heredada, o el formulario de contactos deja de funcionar. (0 puntos) | Crea los campos pero la vista no los muestra (por ejemplo, la deja como *Vista base*) o los tipos u opciones de selección son incorrectos. (0,5 puntos) | La pestaña *Club RetroByte* muestra los dos campos, pero falta el botón de proceso, o los campos no son de solo lectura, o faltan los colores por nivel. (1 punto) | Pestaña y botón funcionan, pero comete un error menor: el botón aparece también en contactos sin pedidos, falta la acción contextual, los campos se copian al duplicar o faltan evidencias de la prueba. (1,5 puntos) | Crea los dos campos con su tipo, opciones, solo lectura y sin copiar al duplicar, hereda el formulario como *Vista de extensión* con la pestaña y los colores por nivel, y añade el botón *Calcular nivel Club*, que funciona desde la ficha y solo aparece en contactos con pedidos. Aporta todas las capturas. (2 puntos) |
| **Tarea 3 · Procedimiento de servidor para el cálculo del nivel.**<br>CE g) Se han adaptado procedimientos almacenados de servidor. | No crea la acción de servidor o esta produce un error al ejecutarse. (0 puntos) | Crea la acción, pero el cálculo es incorrecto: cuenta presupuestos o pedidos cancelados, o los umbrales no son los del enunciado. (0,5 puntos) | La acción calcula bien desde un contacto, pero no crea la acción planificada o esta no funciona al ejecutarla manualmente. (1 punto) | Acción de servidor y acción planificada funcionan, pero la acción planificada duplica el código en lugar de reutilizar la acción, o falta la evidencia del registro. (1,5 puntos) | La acción calcula correctamente el total y el nivel con pedidos confirmados, funciona sobre uno o varios contactos y sobre todos los clientes, deja traza en el registro, y la acción planificada diaria la reutiliza y se ha probado con *Ejecutar manualmente*. (2 puntos) |
| **Tarea 4 · Personalización del informe de presupuestos.**<br>CE e) Se han personalizado informes. | No personaliza el informe, o el informe deja de generarse. (0 puntos) | Crea la vista QWeb pero no aparece en el PDF (herencia o modo incorrectos) o muestra valores técnicos (`oro`) en lugar de los textos. (0,375 puntos) | El bloque del Club aparece con el nivel, pero falta el total o el mensaje condicional de cliente Oro. (0,75 puntos) | El informe es completo, pero solo aporta la prueba de un cliente, o el bloque aparece también a clientes sin nivel. (1,125 puntos) | Hereda `report_saleorder_document` como extensión, muestra nivel y total con formato, el mensaje de Oro solo aparece a clientes Oro, y lo demuestra con dos PDF generados desde Odoo para clientes de distinto nivel. (1,5 puntos) |
| **Tarea 5 · Panel de control para la dirección.**<br>CE f) Se han creado paneles de control. | No crea ningún tablero. (0 puntos) | El tablero tiene un solo elemento o los elementos no muestran los datos pedidos. (0,375 puntos) | El tablero tiene los tres elementos, pero alguno es incorrecto: el gráfico usa el importe sin impuestos, se mantiene el filtro de 365 días, o la lista no está filtrada y agrupada por nivel. (0,75 puntos) | Los tres elementos son correctos, pero no organiza el tablero o no demuestra que se actualiza con datos nuevos. (1,125 puntos) | Instala *Tableros* y crea *Mi tablero* con el gráfico de ventas confirmadas por cliente (Total, sin límite de fecha), el KPI en tabla dinámica y la lista de clientes con nivel agrupada por nivel. Lo organiza en columnas y demuestra que se actualiza tras el pedido nuevo de la comprobación final. (1,5 puntos) |
| **Tarea 6 · Integración con el sistema externo de fidelización.**<br>CE j) Se han realizado integraciones con otro sistema de gestión empresarial. | No configura ninguna integración. (0 puntos) | Configura la acción webhook pero no llega ningún dato al receptor y no documenta el motivo. (0,5 puntos) | Envía los datos de un cliente al receptor, pero faltan campos en el mensaje o la evidencia del fichero `socios_club.csv`. (1 punto) | La integración funciona y está documentada, pero no prueba el envío de varios clientes o el envío tras el cambio a Plata. (1,5 puntos) | Configura el webhook con la URL correcta para su entorno y los cuatro campos, crea la acción contextual, demuestra la recepción en la terminal y en `socios_club.csv` para varios clientes y para el cambio de nivel, y explica las incidencias de conectividad. (2 puntos) |

<br>

|  | Se retrasa más de 5 días | Se retrasa entre 4 y 5 días | Se retrasa entre 2 y 3 días | Se retrasa 1 día. | Entrega en plazo |
|---|---|---|---|---|---|
| Entrega tarea en plazo | - 5 | - 3 | -2 | -1 | 0 |