# ✏️ Texto con Stroke en CSS

Pequeño ejemplo de **cómo crear texto con contorno (stroke) usando CSS**.

En este caso el texto es **transparente por dentro** y solo se muestra el **borde del texto**, logrando un efecto visual muy usado en diseños modernos, headers o títulos llamativos.

---

## ✨ Características

- 🔵 Texto con **contorno visible**
- 🪟 Interior del texto **transparente**
- 🎨 Efecto visual logrado **solo con CSS**
- ⚡ Sin JavaScript ni librerías externas

---

## 🛠 Tecnologías

- 🌐 HTML5  
- 🎨 CSS3

---

## ⚙️ Cómo funciona

El efecto se logra combinando:

- `color: transparent` → hace invisible el interior del texto  
- `-webkit-text-stroke` → dibuja el borde del texto  

Ejemplo:

```css
h1 {
  color: transparent;
  -webkit-text-stroke-color: blue;
  -webkit-text-stroke-width: 1px;
}
