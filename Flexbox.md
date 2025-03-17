| **Propiedad**         | **Descripción**                                         | **Ejemplo / Recomendación**                                   |
|------------------------|---------------------------------------------------------|---------------------------------------------------------------|
| 🎯 **display: flex;**   | Activa Flexbox en el contenedor padre.                  | `display: flex;` en el contenedor que agrupa los elementos hijos. |
| 🔄 **flex-direction**   | Define la dirección de los elementos (`row`, `column`). | `row` (horizontal) o `column` (vertical) según el diseño deseado. |
| 📏 **justify-content**  | Alinea los elementos horizontalmente (`start`, `center`, `space-between`, etc.). | Usa `space-between` para distribuir los elementos con espacio entre ellos. |
| 🎯 **align-items**      | Alinea los elementos verticalmente (`flex-start`, `center`, `stretch`). | `center` es ideal para centrar contenido verticalmente. |
| 🛠️ **flex-wrap**        | Permite que los elementos pasen a la siguiente línea (`nowrap`, `wrap`). | Usa `wrap` cuando los elementos sean muchos o de tamaño fijo. |
| 📐 **align-content**    | Controla el espacio entre líneas cuando hay **wrap** (`stretch`, `space-around`, etc.). | `space-around` distribuye el espacio entre las filas de forma pareja. |
| 🔧 **flex-grow**        | Permite que los elementos crezcan para ocupar el espacio extra. | `flex-grow: 1;` hace que los elementos se expandan equitativamente. |
| 🔍 **flex-shrink**      | Permite que los elementos se reduzcan si no hay espacio suficiente. | `flex-shrink: 0;` evita que un elemento se achique. |
| ✨ **flex-basis**       | Define el tamaño inicial de un elemento antes de aplicar **grow** o **shrink**. | `flex-basis: 200px;` establece un tamaño base. |
| 🧩 **order**            | Cambia el orden visual de los elementos.                | `order: 1;` mueve el elemento al final, sin cambiar el HTML. |
