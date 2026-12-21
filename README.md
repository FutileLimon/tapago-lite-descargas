<div align="center">

<img src="assets/logo.png" alt="Logo de Tapago" width="112">

# Tapago Lite

**Punto de venta táctil para locales de comida rápida.**<br>
Rápido de usar, fácil de aprender y 100 % local: funciona sin internet.

[![Versión](https://img.shields.io/github/v/release/FutileLimon/tapago-lite-descargas?label=versi%C3%B3n&color=2e7d32)](https://github.com/FutileLimon/tapago-lite-descargas/releases/latest)
![Windows 10 y 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white)
![Funciona sin internet](https://img.shields.io/badge/funciona-sin%20internet-6d4c41)

<br>

<a href="https://github.com/FutileLimon/tapago-lite-descargas/releases/latest">
  <img src="https://img.shields.io/github/v/release/FutileLimon/tapago-lite-descargas?style=for-the-badge&label=Descargar&logo=windows&logoColor=white&color=e65100" alt="Descargar Tapago Lite" height="40">
</a>

</div>

---

## Qué incluye

| | |
|---|---|
| 🧾 **Caja táctil** | Botones grandes, pensada para pantalla táctil, pero también se usa con mouse y teclado (atajos F1 a F10). |
| 🌭 **Pedidos a la medida** | Quita ingredientes, elige la mayonesa y agrega una nota a cada producto. |
| 🔎 **Lector de códigos** | Busca por nombre o escanea el código de barras. |
| 📦 **Productos y stock** | Productos, categorías con foto y stock, administrados desde la misma app. Tú eliges en qué categorías se pueden quitar ingredientes. |
| 🥫 **Mayonesas del local** | El dueño crea las mayonesas; cualquier cajero marca una como agotada hasta que vuelva a haber. |
| 🍔 **Menú de ejemplo** | Categorías y productos de comida rápida con ilustraciones, listos para ajustar a tu local. |
| 👥 **Usuarios con PIN** | Dueño y cajeros, cada uno con su PIN y sus permisos. |
| 💵 **Turnos y cierre de caja** | Apertura con monto inicial y cierre con el efectivo esperado y el contado. |
| 🏷️ **Descuentos y pedidos en espera** | Descuentos autorizados por el dueño y pedidos que se dejan en espera mientras atiendes otro. |
| 📊 **Ventas y reportes** | Resumen del día por método de pago. El dueño ve el historial de cierres de caja y la tabla de ventas antes de exportarla a Excel. |
| 🖨️ **Dos impresoras** | Ticket en el mostrador y comanda en la cocina, por USB o por red. Tú eliges qué productos van a la cocina y cuáles solo a la caja. |
| 🌗 **Tema claro u oscuro** | Elige el que se vea mejor en tu local. |
| 🔒 **Tus datos, en tu PC** | Todo queda en el equipo del local; no se envía nada a internet. |

## Requisitos

- **Windows 10 u 11** de 64 bits.
- Pantalla táctil *(opcional: también funciona con mouse y teclado)*.
- Impresoras térmicas de 58 u 80 mm por USB o red *(opcional: sin impresora, el ticket se muestra en pantalla)*.
- Lector de códigos de barras USB *(opcional)*.

## Instalación

1. Descarga **`TapagoLite-…-instalador.exe`** desde la [última versión](https://github.com/FutileLimon/tapago-lite-descargas/releases/latest) (sección *Assets*).
2. Ábrelo y sigue los pasos. **No pide permisos de administrador.**
3. Si Windows muestra «Windows protegió su PC», elige **Más información → Ejecutar de todas formas**.
4. La primera vez que se abre, Tapago Lite pide la zona horaria y muestra la pantalla de activación.

## Activación

Cada equipo necesita su propia licencia. La activación **no necesita internet**.

1. En la pantalla **«Activar Tapago Lite»**, toca **«Copiar datos»**.
2. Envía ese texto a tu proveedor (por WhatsApp o correo).
3. Pega la licencia que te devuelve y toca **«Activar»**.

Después, la primera vez, Tapago Lite te pide el nombre del local y crea el usuario dueño.

## Actualizar

Cierra Tapago Lite, descarga la versión nueva e **instálala encima de la anterior**. Tus productos, ventas, usuarios y la licencia se conservan, y no hay que activar de nuevo.

## Versiones

| Versión | Fecha | Novedades |
|---|---|---|
| [**1.1.1**](https://github.com/FutileLimon/tapago-lite-descargas/releases/tag/v1.1.1) | 20-12-2026 | Reportes y cierres de caja para el dueño, tabla de ventas antes de exportar a Excel y elección de dónde se imprime cada producto (el ticket puede servir de vale de entrega). |
| [1.1.0](https://github.com/FutileLimon/tapago-lite-descargas/releases/tag/v1.1.0) | 14-12-2026 | La mayonesa elegida siempre sale en la comanda y el ticket. Mayonesas editables y agotadas, categorías donde se quitan ingredientes, menú de ejemplo e ilustraciones nuevas. |
| [1.0.0](https://github.com/FutileLimon/tapago-lite-descargas/releases/tag/v1.0.0) | 13-12-2026 | Primera versión: caja táctil, productos y stock, usuarios con PIN, turnos, descuentos, dos impresoras y activación sin internet. |

El detalle de cada versión está en [Releases](https://github.com/FutileLimon/tapago-lite-descargas/releases).

## Preguntas frecuentes

<details>
<summary><b>¿Dónde quedan mis datos?</b></summary>
<br>
En el mismo PC, dentro de la carpeta del programa: <code>%LOCALAPPDATA%\Programs\Tapago Lite</code>. Para respaldarlos, cierra Tapago Lite y copia esa carpeta a un pendrive.
</details>

<details>
<summary><b>¿Si desinstalo, pierdo mis ventas?</b></summary>
<br>
No. Al desinstalar se borra el programa, pero los datos del local se conservan en esa carpeta; si vuelves a instalar, aparecen de nuevo.
</details>

<details>
<summary><b>¿Emite boleta electrónica?</b></summary>
<br>
No. El ticket es un <b>comprobante interno</b> y no reemplaza la boleta electrónica del SII.
</details>

<details>
<summary><b>¿Por qué Windows muestra una advertencia al instalar?</b></summary>
<br>
Porque el instalador aún no tiene firma de código, algo habitual en programas de empresas pequeñas. Puedes revisar que el archivo descargado es el original comparando su SHA-256 con el que aparece en las notas de cada versión.
</details>

<details>
<summary><b>¿Puedo usar la misma licencia en otro PC?</b></summary>
<br>
No: cada licencia queda asociada a un equipo. Para otro PC, pide una licencia nueva con el código que muestra ese equipo.
</details>

---

<div align="center">
<sub>Este repositorio contiene solo los instaladores y la ayuda de Tapago Lite; no incluye código fuente.<br>© 2026 Tapago</sub>
</div>
