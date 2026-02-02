## Funcionalidad aplicación

### 1. Ver Lista de Pedidos

**Ubicación:** Pantalla principal (Home)

![Pantalla principal](https://github.com/user-attachments/assets/3f79d55a-d15c-4ae4-aa06-6b35a0e7458d)


**¿Qué puedo hacer aquí?**
- Ver todos los pedidos activos
- Consultar el total de cada pedido
- Acceder a un pedido para editarlo

**Pasos:**
1. Abre la aplicación
2. En la pantalla principal verás la lista de pedidos
3. Cada tarjeta muestra:
   - Nombre de la mesa
   - Cantidad de productos
   - Precio total

**Estado vacío:**
Si no hay pedidos, verás un mensaje indicándote que crees uno nuevo.

---

### 2. Crear un Nuevo Pedido

![Pantalla nuevo pedido](https://github.com/user-attachments/assets/0336e093-ee14-4d10-a8fa-2678803e1b71)


**¿Cómo crear un pedido desde cero?**

#### Paso 1: Iniciar creación
1. En la pantalla principal, pulsa el botón **"Nuevo pedido"** (parte inferior)
2. Se abrirá la pantalla de creación de pedido

#### Paso 2: Asignar nombre a la mesa
1. En el campo **"Mesa / nombre"**, introduce un identificador único
   - Ejemplos válidos: "Mesa 1", "Mesa VIP", "Terraza 3"
   - No puedes usar un nombre que ya exista

2. Características del campo:
   - Es **obligatorio**
   - Debe ser **único** (no puede repetirse)
   - Se muestra un mensaje de error si está vacío o duplicado
   - Aparece un icono de mesa a la izquierda

3. Ayuda visual:
   - **Texto de ayuda:** "Introduce un nombre único para identificar la mesa"
   - **Ejemplo:** "Ej: Mesa 1, Mesa VIP, Terraza 3"

#### Paso 3: Verificación automática
La aplicación valida en tiempo real:
- Si el nombre está vacío → Muestra: "El nombre es obligatorio"
- Si el nombre ya existe → Muestra: "Ya existe un pedido con este nombre"

---

### 3. Añadir Productos al Pedido

![Pantalla productos](https://github.com/user-attachments/assets/a8f24419-7917-4ff0-b435-7e1a280e4367)


#### Paso 4: Acceder al catálogo
1. Pulsa el botón **"Añadir productos"** (icono 🛒)
2. Se abrirá la pantalla de selección de productos

**IMPORTANTE:** Debes introducir primero un nombre válido para la mesa. Si no lo haces, aparecerá un mensaje:
> "Primero debes introducir un nombre válido para la mesa"

#### Paso 5: Seleccionar productos
En la pantalla de productos verás:
- Cabecera mostrando el nombre de la mesa
- Lista de productos disponibles con:
  - Imagen del producto
  - Nombre
  - Precio por unidad
  - Controles para añadir/quitar

#### Paso 6: Ajustar cantidades
Para cada producto puedes:

**Añadir unidades:**
1. Pulsa el botón **[+]** (morado) a la derecha
2. La cantidad aumenta en 1
3. Aparece una notificación verde: "Producto añadido"

**Quitar unidades:**
1. Pulsa el botón **[-]** (rojo) a la izquierda
2. La cantidad disminuye en 1
3. Si llegas a 0, el producto se elimina del pedido
4. Aparece una notificación naranja: "Producto eliminado"

**Indicador visual:**
- En la parte superior verás: "X productos añadidos" en verde
- El contador se actualiza automáticamente

#### Paso 7: Confirmar selección
1. Una vez hayas añadido todos los productos deseados
2. Pulsa el botón **"Confirmar"** (parte inferior derecha)
3. Volverás a la pantalla de creación del pedido

**Botones disponibles:**
- **Cancelar** (rojo): Descarta cambios y vuelve sin guardar
- **Confirmar** (morado): Guarda los productos seleccionados

---

### 4. Ver Resumen del Pedido

![Resumen pedido](https://github.com/user-attachments/assets/ccaef1c7-43d9-4637-bf24-d4766686b90d)


**¿Cuándo usar esta función?**
Antes de guardar definitivamente el pedido, puedes ver un resumen completo.

#### Pasos:
1. En la pantalla de creación, pulsa **"Ver resumen"** (icono 🧾)
2. Se mostrará la pantalla de detalles con:
   - Nombre de la mesa (cabecera morada clara)
   - Lista completa de productos con cantidades
   - **Total del pedido** (parte inferior morada)

#### Información mostrada:
Para cada producto verás:
- Imagen identificativa
- Nombre del producto
- Cantidad de unidades (Ej: "2 Ud")

**Total:** Se calcula automáticamente sumando: (precio × cantidad) de cada producto

**Navegación:**
- Pulsa el botón **"Volver"** para regresar a la edición

---

### 5. Editar un Pedido Existente

![Edición pedido](https://github.com/user-attachments/assets/57db2903-ac25-4791-aa28-3bd7e2043675)


**¿Cómo modificar un pedido ya creado?**

#### Paso 1: Seleccionar pedido
1. En la pantalla principal (Home)
2. Pulsa sobre la **tarjeta** del pedido que quieres editar
3. Se abrirá la pantalla de edición

#### Paso 2: Identificar modo edición
Cuando editas un pedido existente:
- El título cambia a: **"Editar Pedido"**
- El campo de nombre está **deshabilitado** (fondo gris)
- Aparece un mensaje: "El nombre no se puede modificar al editar"

**¿Por qué no puedo cambiar el nombre?**
Para mantener la integridad de los datos, el nombre de la mesa no se puede modificar una vez creado el pedido.

#### Paso 3: Modificar productos
1. Pulsa **"Añadir productos"**
2. En la lista de productos:
   - Los productos ya añadidos mostrarán su cantidad actual
   - Puedes aumentar o disminuir cantidades
   - Puedes añadir nuevos productos

#### Paso 4: Guardar cambios
1. Pulsa **"Guardar"** (parte inferior derecha)
2. Aparecerá un mensaje de confirmación:
   > "Pedido 'Mesa X' actualizado"
3. Volverás a la pantalla principal

**Opciones:**
- **Cancelar**: Descarta todos los cambios
- **Guardar**: Aplica las modificaciones
