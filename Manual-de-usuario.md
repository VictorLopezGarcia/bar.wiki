# Manual de Usuario - Bar Mesón Pepe

---

<div align="center">

# 🍷 Bar Mesón Pepe

### Sistema de Gestión de Pedidos

---

**Versión:** 1.0.0

**Fecha:** 20 de Enero de 2026

**Desarrollado por:** Víctor López García

**Contacto:** victorlopez@example.com

---

*Aplicación desarrollada con Flutter*

</div>

---

<div style="page-break-after: always;"></div>

## 📑 Índice

1. [Introducción](#introducción)
2. [Pantalla Principal](#pantalla-principal)
   - [Vista de Pedidos](#vista-de-pedidos)
   - [Crear Nuevo Pedido](#crear-nuevo-pedido)
3. [Gestión de Pedidos](#gestión-de-pedidos)
   - [Formulario de Nuevo Pedido](#formulario-de-nuevo-pedido)
   - [Selección de Productos](#selección-de-productos)
   - [Resumen del Pedido](#resumen-del-pedido)
4. [Preguntas Frecuentes (FAQ)](#preguntas-frecuentes-faq)
5. [Contacto y Soporte](#contacto-y-soporte)

---

<div style="page-break-after: always;"></div>

## Introducción

**Bar Mesón Pepe** es una aplicación móvil diseñada para facilitar la gestión de pedidos en establecimientos de hostelería. Con una interfaz intuitiva y elegante, permite a los camareros registrar pedidos de manera rápida y eficiente.

### Características principales:
- ✅ Registro rápido de pedidos por mesa
- ✅ Catálogo de productos
- ✅ Cálculo automático de totales
- ✅ Visualización clara de pedidos activos
- ✅ Validación de datos en tiempo real

## Pantalla Principal

### Vista de Pedidos

Al abrir la aplicación, se muestra la **pantalla principal** con la lista de todos los pedidos activos. Cada pedido se presenta en una tarjeta que incluye:

- **Número de mesa**: Identificador de la mesa del cliente
- **Cantidad de productos**: Número total de artículos en el pedido
- **Precio total**: Suma de todos los productos del pedido
- **Detalle de productos**: Lista desglosada con precios unitarios y subtotales

#### Estado vacío
Si no hay pedidos registrados, aparecerá un mensaje indicando que no hay pedidos y una instrucción para crear uno nuevo.

### Crear Nuevo Pedido

Para crear un nuevo pedido:

1. Pulse el botón **"+ Nuevo Pedido"** en la esquina inferior derecha
2. Complete el formulario con el número de mesa
3. Seleccione los productos deseados
4. Guarde el pedido


---

## Gestión de Pedidos

### Formulario de Nuevo Pedido

La pantalla de creación de pedido contiene:

#### 1. Información del Pedido
- **Campo de texto para el número de mesa**: Ingrese el identificador de la mesa (puede ser numérico o alfanumérico)

#### 2. Productos Agregados
- Muestra en tiempo real los productos seleccionados
- Visualiza cantidad, nombre, precio unitario y subtotal de cada producto
- Calcula automáticamente el **total del pedido**

#### Botones disponibles:
| Botón | Función |
|-------|---------|
| **Seleccionar Productos** | Navega a la pantalla de selección del menú |
| **Ver Resumen** | Muestra una vista previa del pedido (solo si hay datos válidos) |
| **Guardar Pedido** | Confirma y registra el pedido en el sistema |
| **Cancelar** | Descarta el pedido y vuelve a la pantalla principal |

### Selección de Productos

En esta pantalla encontrará el **catálogo completo de productos** del establecimiento:

#### Cómo seleccionar productos:
1. Navegue por la lista de productos disponibles
2. Pulse el botón **"+"** para añadir una unidad del producto
3. Pulse el botón **"-"** para quitar una unidad
4. Los productos seleccionados se resaltan visualmente
5. Pulse **"Confirmar"** para guardar la selección

### Resumen del Pedido

La pantalla de resumen muestra una **vista detallada** del pedido antes de confirmarlo:

- Logotipo e identidad del establecimiento
- Número de mesa asignada
- Lista numerada de productos con cantidades y precios
- Subtotal con número de ítems
- **Total final destacado**

Esta vista es útil para verificar el pedido antes de entregarlo al cliente o para mostrárselo directamente.

---

<div style="page-break-after: always;"></div>

## Preguntas Frecuentes (FAQ)

### ❓ ¿Puedo crear dos pedidos para la misma mesa?

**No.** El sistema detecta automáticamente si ya existe un pedido activo para una mesa y mostrará un mensaje de error. Esto evita duplicaciones accidentales.

---

### ❓ ¿Los datos se guardan si cierro la aplicación?

En la versión actual, los datos se mantienen en memoria durante la sesión. Al cerrar completamente la aplicación, los pedidos se reiniciarán.

---

### ❓ ¿Puedo usar la aplicación sin conexión a internet?

**Sí.** La aplicación funciona completamente offline, ya que todos los datos se procesan localmente en el dispositivo.

---

### ❓ ¿Cómo añado nuevos productos al menú?

Los productos están definidos en el código fuente de la aplicación. Para añadir nuevos productos, es necesario modificar el archivo `products_data.dart` y recompilar la aplicación.

---

### ❓ ¿Qué significan los colores de las tarjetas de productos?

- **Color intenso**: Producto seleccionado (tiene cantidad > 0)
- **Color atenuado**: Producto no seleccionado

---

<div style="page-break-after: always;"></div>

## Contacto y Soporte

### 📧 Soporte Técnico

Para cualquier consulta, problema técnico o sugerencia:

- **victorlopez@example.com**


---

