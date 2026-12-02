<div align="center">
  <img src="logo.png" alt="Finanzas Pro VE Logo" width="120" style="border-radius: 24px;" />
  <h1>💸 Finanzas Pro VE • Control Financiero Integral 2026</h1>
  <p><strong>Aplicación Web Progresiva (PWA) móvil-first para el control financiero personal y bimonetario (VES / USD / USDT) en Venezuela.</strong></p>
</div>

---

## ✨ Características Principales

* **💱 Sistema Bimonetario en Tiempo Real:** Manejo integrado de tasas **Dólar BCV**, **Euro BCV**, **Promedio EUR/USD** y **Binance P2P**, con calculadora instantánea al registrar cualquier monto.
* **🔄 Cambios P2P y Transferencias en 1 Paso:** Registra ventas de USDT hacia Bolívares (ej. Binance $\rightarrow$ Banco Mercantil) descontando el origen, acreditando el destino y calculando automáticamente la ganancia por diferencial cambiario.
* **🛍️ Control de Cuotas Cashea (Cada 14 días):** Generación automática del calendario de cuotas quincenales, alertas de próximos vencimientos y liquidación de cuotas con descuento directo en cuenta.
* **⚡ Productividad y Presupuestos:**
  * **Gastos Fijos en 1 Toque:** Plantillas rápidas personalizables para pagos recurrentes.
  * **Presupuestos Mensuales:** Topes por categoría con barras de progreso y alertas visuales al superar el 80% y 100%.
  * **Buscador y Filtros:** Filtra por quincena (`1–15` / `16–31`), cuenta, tipo de movimiento o palabra clave.
* **🔒 Privacidad y Multiusuario:**
  * Almacenamiento 100% aislado en el dispositivo (`localStorage`) con soporte para **perfiles múltiples** (*Personal*, *Negocio*, etc.) y **bloqueo por PIN de 4 dígitos**.
  * **Modo Claro / Modo Oscuro** y alternador entre vista **App Móvil** y **Tabla tipo Excel**.
* **☁️ Sincronización Opcional con Google Sheets:** Funciona completamente offline/local sin configuración previa, o puede conectarse a tu propia hoja de Google Sheets mediante **Google Apps Script** (`doGet` / `doPost`) con cola de sincronización offline.

---

## 📱 Cómo Instalarla en tu Teléfono (Android y iPhone)

Abre el enlace de **GitHub Pages** de este proyecto desde el navegador principal de tu dispositivo:

* **Android (Google Chrome):** Toca el menú **`⋮`** (arriba a la derecha) $\rightarrow$ **Instalar aplicación** (o *Agregar a pantalla de inicio*).
* **iPhone / iOS (Safari):** Toca el botón **Compartir** (cuadrado con flecha hacia arriba) $\rightarrow$ **Añadir a pantalla de inicio** $\rightarrow$ **Añadir**.
* **PC (Chrome / Edge):** Haz clic en el ícono de **Instalar app** en el extremo derecho de la barra de direcciones.

> ⚠️ **Recomendación importante:** Evita usar la app dentro del navegador integrado de WhatsApp, Telegram o Instagram, ya que esos visores borran los datos locales al cerrar la ventana. Ábrela siempre en **Chrome** o **Safari**.

---

## 📊 Conexión Opcional con Google Sheets

Si deseas respaldar y sincronizar tus registros con tu propia hoja de cálculo:
1. Configura tu libro de Google Sheets y despliega el código de **Google Apps Script** como **Aplicación web** (*Ejecutar como: Yo* / *Acceso: Cualquier persona* protegido con tu `API_TOKEN`).
2. Dentro de la app, ve a **⚙️ Más & Excel**, pega tu URL `/exec?token=TU_CLAVE` y pulsa **⬇️ Traer de Excel** o **⬆️ Subir Todo a Excel**.

---

## 📂 Estructura del Repositorio

* `index.html` — Aplicación completa autocontenida (HTML5 + CSS3 + JS Vanilla, sin dependencias externas).
* `logo.png` — Ícono ejecutivo de la aplicación (usado como favicon, cabecera e ícono de inicio en Android/iOS).
* `README.md` — Documentación principal del proyecto.

---

## 💬 Sugerencias y Mejoras

¿Tienes alguna idea o reporte de error? Puedes abrir un **Issue** en este repositorio para proponer nuevas funciones o mejoras.
