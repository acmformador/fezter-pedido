# 🛒 Formulario de Pedido — Moda FezTer

Este repositorio contiene el código fuente del **Formulario de Pedido Oficial de Moda FezTer**. Se trata de una aplicación web de una sola página (SPA) diseñada para ofrecer una experiencia de compra fluida, visual y totalmente personalizada.

## ✨ Características Principales

* **Diseño Premium y Responsivo:** Interfaz moderna optimizada para móviles y escritorio utilizando CSS Grid y Flexbox.
* **Lógica de Producto Dinámica:**
    * Cambio de opciones según la prenda seleccionada (Camisetas, Sudaderas, etc.).
    * Selector de tallas y colores visual.
    * Previsualización dinámica de selecciones.
* **Cálculo Automático de Costes:** Sistema de resumen de pedido que calcula precios, cantidades y totales en tiempo real.
* **Gestión de Pagos:** Soporte integrado para instrucciones de **Bizum** y **Transferencia Bancaria**.
* **Seguridad y Validación:**
    * Validación de campos obligatorios.
    * Sistema de Captcha visual personalizado.
    * Aceptación de términos y condiciones.
* **Flujo Post-Envío:** Pantalla de confirmación con opción de realizar un nuevo pedido manteniendo los datos de contacto o reiniciando el proceso.

## 🛠️ Tecnologías Utilizadas

* **HTML5 Semántico:** Para una estructura sólida y accesible.
* **CSS3 Avanzado:**
    * Uso de **variables CSS** para una fácil gestión de la paleta de colores corporativa (Amarillo `#f5c000`, Coral `#e8524a`).
    * Animaciones suaves y estados de hover interactivos.
* **JavaScript (Vanilla):** Lógica pura sin dependencias externas (jQuery, React, etc.), lo que garantiza una carga ultrarrápida.
* **Google Fonts:** Integración de la tipografía *Jost* para un acabado profesional.

## 📂 Estructura del Archivo

El proyecto está contenido en un único archivo autónomo:
* `formulario-moda-fezter-FINAL-v5.html`: Contiene los estilos, la estructura HTML y todos los scripts de funcionamiento.

## 🚀 Cómo ponerlo en marcha

1.  **Descarga** el archivo `.html`.
2.  **Súbelo** a tu repositorio de GitHub.
3.  **Activa GitHub Pages** (Settings > Pages) para que el formulario sea accesible públicamente a través de una URL.
4.  *(Opcional)* Renombra el archivo a `index.html` para que sea la página de inicio predeterminada.

## ⚙️ Personalización

Para modificar los precios o añadir nuevos productos, busca la función `updateResumen()` dentro del bloque `<script>` en el archivo HTML. Allí podrás ajustar las constantes de precios y las condiciones lógicas.

---
© 2024 Moda FezTer - Todos los derechos reservados.
