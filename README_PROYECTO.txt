================================================================================
            GUÍA DETALLADA DEL SISTEMA - MOBILESTORE (TECNOCODE)
================================================================================

Este documento explica cómo funciona todo el programa de MOBILESTORE, pensado 
para que cualquier persona (vendedor, gerente o técnico) pueda entenderlo 
fácilmente.

--------------------------------------------------------------------------------
1. ¿QUÉ ES MOBILESTORE?
--------------------------------------------------------------------------------
Es un sistema diseñado específicamente para tiendas que venden celulares y 
accesorios. No es solo una página web; es una herramienta de gestión que 
controla quién vende, qué vende, a quién le vende y cuánto producto queda 
en el depósito.

--------------------------------------------------------------------------------
2. LOS ROLES (¿QUIÉN PUEDE HACER QUÉ?)
--------------------------------------------------------------------------------
El sistema está dividido en dos grandes "permisos":

A. EL ADMINISTRADOR (SUPERUSUARIO):
   - Puede dar de alta, modificar o borrar usuarios (vendedores).
   - Puede agregar nuevos celulares al catálogo, cambiar precios y subir fotos.
   - Tiene acceso a ver todos los reportes de ventas y movimientos.

B. EL VENDEDOR:
   - Su función principal es atender al cliente.
   - Puede ver el catálogo de productos y su disponibilidad.
   - Gestiona el carrito de compras y realiza la facturación.
   - Puede registrar nuevos clientes de forma rápida.

--------------------------------------------------------------------------------
3. MÓDULOS DEL SISTEMA (¿CÓMO ESTÁ DIVIDIDO?)
--------------------------------------------------------------------------------
Para que el programa sea ordenado, se divide en 5 módulos de trabajo:

- MÓDULO DE PRODUCTOS: Controla el catálogo, los precios, las fotos y el SKU.
- MÓDULO DE CLIENTES: Almacena los datos de las personas que compran.
- MÓDULO DE VENTAS (POS): Es la caja donde el vendedor cobra y arma el carrito.
- MÓDULO DE INVENTARIO: Rastrea cada entrada y salida de equipos del almacén.
- MÓDULO DE FACTURACIÓN: Genera los comprobantes legales con su numeración.

--------------------------------------------------------------------------------
4. EL CORAZÓN DEL SISTEMA: EL INVENTARIO
--------------------------------------------------------------------------------
El programa es "inteligente" en el manejo del stock. Cada producto tiene un 
código único llamado SKU (ejemplo: SAM-S24-ULTRA).

- ¿Qué pasa cuando vendes?: Ni bien haces clic en "Terminar Venta", el sistema 
  automáticamente resta la cantidad vendida del stock. 
- ¿Cómo se rastrea?: El sistema registra un "Movimiento de Inventario". Si 
  algún día falta un producto, el administrador puede entrar y ver exactamente 
  en qué fecha, a qué hora y qué vendedor lo retiró del sistema.

--------------------------------------------------------------------------------
5. EL PROCESO DE VENTA (PASO A PASO)
--------------------------------------------------------------------------------
Hemos diseñado el flujo para que sea casi imposible cometer errores:

Paso 1: CATÁLOGO
   El vendedor navega por la tienda. Al encontrar el celular deseado, hace clic 
   en "Comprar Ahora". Esto lo guarda en una "Bolsa de Compras" temporal.

Paso 2: EL CARRITO (Terminal de Punto de Venta)
   Aquí el vendedor revisa los totales. El sistema suma todo automáticamente.

Paso 3: IDENTIFICACIÓN DEL CLIENTE
   El sistema NO permite vender a un desconocido. El vendedor debe:
   - Elegir un cliente de la lista.
   - O presionar "Nuevo Cliente" para registrarlo en segundos (Nombre, CI, Tel).

Paso 4: COBRO Y FACTURACIÓN
   Al confirmar, ocurre lo siguiente en fracción de segundos:
   - Se genera una Factura con un número único (ej: FAC-000001).
   - Se crea el comprobante de pago en Efectivo.
   - El stock se actualiza en la base de datos MySQL.

Paso 5: LA FACTURA FINAL
   Aparece una factura profesional en pantalla con el logo de la tienda. 
   Incluye un botón de IMPRIMIR para entregar el comprobante físico al cliente.

--------------------------------------------------------------------------------
6. PARA EL TÉCNICO (CÓMO ESTÁ CONSTRUIDO)
--------------------------------------------------------------------------------
Para los curiosos del código, el sistema funciona así:

- BASE DE DATOS (MySQL en Laragon): Aquí viven todos los datos. Las tablas 
  son: 'usuario', 'producto', 'cliente', 'venta', 'pago' y 'factura'.
  
- MODELS.PY (La Inteligencia): Es el archivo más importante. Aquí están las 
  reglas que dicen, por ejemplo: "Si el stock es menor a la venta, lanza un 
  error" o "Genera el próximo número de factura sumándole uno al anterior".

- VIEWS.PY (El Tráfico): Decide qué pantalla mostrar. Si entras a /ventas, este 
  archivo busca los datos en la base de datos y los envía a la pantalla.

- TEMPLATES (Lo que ves): Son archivos HTML con diseño moderno (Bootstrap 5) 
  pensados para que se vean bien tanto en una computadora de escritorio como 
  en una tablet.

--------------------------------------------------------------------------------
7. RESUMEN DE SEGURIDAD
--------------------------------------------------------------------------------
- Los datos están protegidos por contraseñas seguras.
- El sistema usa un "CSRF Token", una medida de seguridad avanzada para evitar 
  que extraños intenten hacer ventas falsas desde afuera.
- Todas las imágenes se guardan de forma organizada en la carpeta /media/.

================================================================================
                    SISTEMA CREADO POR TECNOCODE 2026
================================================================================
