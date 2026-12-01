# Pastelería Dulce Tentación — Proyecto Integrador Web

Aplicación web interactiva para la pastelería artesanal **Dulce Tentación**, evolucionada como proyecto integrador individual sobre la base de las prácticas de desarrollo web y JavaScript.

## Enlace de la aplicación publicada

- **Sitio en vivo (Vercel):** `[Pega aquí tu URL pública de Vercel, ej. https://pasteleria-dulce-tentacion.vercel.app]`
- **Repositorio en GitHub:** `[Pega aquí la URL de tu repositorio en GitHub]`

## Tecnologías utilizadas

- **HTML5:** estructura semántica por secciones (*Inicio*, *Sabores*, *Pasteles*, *Precios*, *Pedidos*, *Historial de pedidos* y *Color de fondo*).
- **CSS3:** variables CSS, diseño *responsive* con Flexbox y CSS Grid, tipografías *Playfair Display* y *DM Sans*, modo oscuro y animaciones suaves.
- **JavaScript (Vanilla JS):** manipulación del DOM, eventos, `IntersectionObserver`, expresiones regulares para validación, cálculo dinámico y persistencia con `localStorage`.

## Funcionalidades implementadas

### Funcionalidades base integradas
- Cambio cíclico del tono de fondo de la página.
- Mostrar y ocultar aviso promocional.
- Galería interactiva de pasteles con botones anterior/siguiente, indicadores y descripciones.
- Contador de piezas con validación para no bajar del límite mínimo.
- Modo oscuro con preferencia guardada en `localStorage`.

### Nuevas funcionalidades (segunda etapa)
1. **Buscador y filtro de sabores en tiempo real:** búsqueda por texto y filtros por categoría (*Todos*, *Chocolate*, *Clásicos*, *Frutales*) con conteo de resultados.
2. **Cotizador rápido en vivo:** calcula subtotal en MXN, porciones aproximadas y aviso de envío gratis (> $500 MXN), con envío directo al formulario.
3. **Gestión de pedidos (CRUD con `localStorage`):** registro de pedidos, visualización en historial persistente al recargar, eliminación individual y vaciado del historial.
4. **Panel de estadísticas:** resumen automático de pedidos activos, total de pasteles solicitados y monto acumulado.
5. **Validaciones ampliadas del formulario:** verificación de nombre (mínimo 3 caracteres), teléfono de 10 dígitos, tamaño, cantidad entera positiva y fecha de entrega igual o posterior a hoy.
6. **Notificaciones flotantes (*toast*):** avisos visuales temporales al cotizar, registrar o eliminar pedidos.

## Pasos de instalación y ejecución local

1. Clona o descarga este repositorio en tu computadora:
   ```bash
   git clone [URL-DE-TU-REPOSITORIO].git