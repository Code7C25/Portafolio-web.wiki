# 🎯 Guía Básica de CSS

## 🛠️ ¿Qué es CSS?

CSS (Cascading Style Sheets) es el lenguaje que usamos para darle **estilo y diseño** a las páginas web. Sirve para controlar el color, la tipografía, los márgenes, la disposición de los elementos y más.

---

## 🌟 ¿Cómo conectar CSS con HTML?

Para vincular tu archivo CSS (`styles.css`) a un HTML (`index.html`), usa la etiqueta `<link>` dentro de `<head>`:

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="css/styles.css">
    <title>Mi Página</title>
</head>
<body>
    <h1>¡Hola, mundo!</h1>
</body>
</html>
```

🔹 `href="css/styles.css"` apunta a la ruta del archivo CSS.

---

## 🎨 Sintaxis básica de CSS

Cada regla de CSS tiene esta estructura:

```css
selector {
    propiedad: valor;
}
```

**Ejemplo:**

```css
body {
    background-color: #f4f4f4; /* Fondo gris claro */
    color: #333; /* Texto gris oscuro */
    font-family: Arial, sans-serif; /* Tipo de letra */
}
```

🔹 **Selector:** elige los elementos (ejemplo: `body`).  
🔹 **Propiedad:** define qué queremos modificar (ejemplo: `color`).  
🔹 **Valor:** el estilo que aplicamos (ejemplo: `#333`).

---

## 🔧 Variables CSS

Las variables permiten guardar valores reutilizables:

```css
:root {
    --color-primario: #4CAF50;
    --color-secundario: #333;
}

h1 {
    color: var(--color-primario);
}
```

🔹 `:root` define las variables globales.  
🔹 `var()` las llama donde las necesites.

---

## 🔥 Flexbox: diseño flexible

Flexbox ayuda a distribuir elementos fácilmente:

```css
.container {
    display: flex; /* Activa flexbox */
    justify-content: center; /* Centra horizontalmente */
    align-items: center; /* Centra verticalmente */
    gap: 10px; /* Espacio entre los elementos */
}
```

🔹 `justify-content`: controla la alineación horizontal.  
🔹 `align-items`: controla la alineación vertical.  
🔹 `gap`: define el espacio entre los elementos.

---

## 📲 Media Queries: diseño responsivo

Adapta la página a distintos tamaños de pantalla:

```css
@media (max-width: 600px) {
    body {
        background-color: lightblue;
    }
}
```

🔹 `@media` define reglas según el ancho de la pantalla.

---

## ✅ Buenas prácticas CSS

1. **Separa contenido y estilo:** HTML para la estructura, CSS para los estilos.  
2. **Usa clases en lugar de IDs** para estilos reutilizables.  
3. **Nombra las clases de forma clara y coherente** (`.boton-primario` mejor que `.b1`).  
4. **Agrupa estilos similares** para mantener el código ordenado.  
5. **Usa variables CSS** para colores, márgenes o fuentes frecuentes.  
6. **Prueba siempre en varios dispositivos** para asegurar la responsividad.

---




