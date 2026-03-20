# 🔌 Guía de Integración de Testimonios

Esta guía explica cómo mostrar los testimonios de este CMS en tu propio sitio web.

## Opción 1: Consumo de API (Recomendado)
Para un control total del diseño, realiza una petición `GET` a nuestro servidor. El sistema te devolverá un listado de testimonios en formato JSON.

**Ejemplo de solicitud:**
`GET https://api.tu-cms-edtech.com/v1/testimonials?category=desarrollo-web`

**Ejemplo de integración (JavaScript):**
```javascript
// Realiza la petición al servidor para obtener los datos
fetch('[https://api.tu-cms-edtech.com/v1/testimonials?category=desarrollo-web](https://api.tu-cms-edtech.com/v1/testimonials?category=desarrollo-web)')
  .then(res => {
    if (!res.ok) throw new Error('Error al conectar con el CMS');
    return res.json();
  })
  .then(data => {
    // Aquí recibes el array de testimonios aprobados
    console.log("Testimonios cargados:", data);
    
    // Renderiza aquí tus componentes de interfaz (Cards, Carruseles, etc.)
  })
  .catch(error => console.error("Hubo un problema:", error));