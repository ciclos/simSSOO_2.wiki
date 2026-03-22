# **SimSSOO_2 - Documentación**

## **1. La aplicación en una frase:**

Web interactiva para entender cómo un sistema operativo gestiona la memoria, probando con procesos y particiones de forma práctica.

---

## **2. Wireframes**

<img width="768" height="532" alt="image" src="https://github.com/user-attachments/assets/d6ed03a9-84a6-491f-9c0d-302ed3eecef2" />
<img width="738" height="526" alt="image" src="https://github.com/user-attachments/assets/2d6d6160-4c20-4533-ab78-1904247c0198" />

---

## **3. Codigo**

### **COMMIT 1. Particiones fijas. Dibujo de las particiones.**

Vamos a comentar los aspectos más importantes de este primer commit y cómo hemos conseguido recrear una versión del wireframe de ejemplo que tenemos en el aula virtual.

<img width="1304" height="529" alt="image" src="https://github.com/user-attachments/assets/37a577d4-f69a-450a-97b1-fcf8246865bf" />

**Etiquetas `<span>`:**  
He separado el nombre y los megas en etiquetas distintas. Si no lo hago así, luego no hay forma de mover el tamaño a la esquina y dejar el nombre centrado con CSS.

**Atributos `data-tam`:**  
Esto es un detalle de previsión. Ahora no se ven, pero es la **"chuleta"** que vamos a usar en los siguientes commits para que el programa sepa si un proceso cabe o no en ese hueco.

**Semántica:**  
Uso `section` y `div` para que el código sea fácil de leer y cada componente (memoria, particiones, botón) esté bien localizado.

---

### **SCSS**

### **_base.scss**

Tratamos de trabajar con *partials* para cada componente con el objetivo de tener todo lo más aislado posible y así poder reutilizar código evitando malas prácticas.

<img width="627" height="321" alt="image" src="https://github.com/user-attachments/assets/e1600133-066d-465d-9fd1-83050e49defd" />

Aquí definimos lo que “sujeta” el diseño general:

- **H1 / H2**: centrados para que no se queden pegados a la izquierda.  
- **panel-memoria**: damos el ancho de la variable (30%) y lo centramos en pantalla. Es el sitio donde vive todo el simulador.  

<img width="1911" height="128" alt="Captura de pantalla 2026-03-21 121959" src="https://github.com/user-attachments/assets/956a7110-58f9-447c-95de-839577a3c09b" />

---

### **_boton.scss**

<img width="412" height="221" alt="image" src="https://github.com/user-attachments/assets/90a38139-c50c-4d1f-956a-215d4c15c057" />

<img width="716" height="162" alt="image" src="https://github.com/user-attachments/assets/59a1306a-00e0-441f-b0c8-fa29e748abad" />

Como el botón es algo muy específico, lo separo aquí para que no moleste dentro del código de la memoria.

- **align-self: center**: evita que ocupe todo el ancho y lo centra.  
- **margin-top: auto**: este es el "truco" para que el botón se vaya siempre al fondo de la caja gris, da igual cuántas particiones haya arriba.  

---

### **_particion.scss**

<img width="306" height="569" alt="Captura de pantalla 2026-03-21 122028" src="https://github.com/user-attachments/assets/22cab71e-deb7-4a6d-a34b-1c7a350cd71e" />

<img width="1233" height="251" alt="image" src="https://github.com/user-attachments/assets/d1345322-af38-4040-bef8-9819a099b3f1" />

Este código SCSS pinta el contenedor padre (el “cuadrito gris”) que contiene toda la información del resto de elementos.

- `flex-direction: column` para que las particiones se coloquen una debajo de otra.  
- `gap` para mantener siempre la misma separación entre ellas.  

<img width="632" height="212" alt="image" src="https://github.com/user-attachments/assets/e43a01d4-50bb-4e60-9612-bcbd816d5e67" />

Con `.particion` dibujamos los contenedores hijos (los “cuadritos azules”).

- `position: relative` permite que cualquier cosa en `absolute` tome esta caja como referencia y no la pantalla.  

<img width="717" height="340" alt="image" src="https://github.com/user-attachments/assets/9fadf872-e363-483e-99d9-ead796083ce1" />

Este es el **cuadrito blanco** que aparece a la derecha indicando el tamaño total de la partición.

- Lo creamos sin añadir más etiquetas en el HTML.  
- `left: 100%` lo empuja fuera de la partición azul.  
- Al ser `absolute`, lo podemos mover con total libertad para dejarlo bien alineado.  

<img width="574" height="239" alt="image" src="https://github.com/user-attachments/assets/a283f6e0-ade5-487e-9e1d-6f744af99348" />

El bucle `@each` nos permite generar los tamaños de golpe evitando tener que escribir clases una por una. Sass recorre la lista y calcula tanto la altura como el contenido automáticamente.

<img width="199" height="120" alt="image" src="https://github.com/user-attachments/assets/539795cf-f5bc-4e4b-867f-afddc82001d6" />

<img width="659" height="293" alt="image" src="https://github.com/user-attachments/assets/143deba3-39f2-4d4b-9361-18110c54a95b" />

Esta clase es la que aplicamos cuando una partición está ocupada.

- Sirve para organizar los textos internos.  
- Usamos `position: absolute` para mandar los megas a la esquina superior derecha sin que molesten.  
- El nombre se queda centrado gracias al flex.  
- `font-weight: 700` para que se lea bien quién está ocupando ese sitio.  

---

## **WEBGRAFIA**

https://sass-lang.com/documentation/at-rules/control/each  
https://developer.mozilla.org/es/docs/Web/CSS/position  
https://css-tricks.com/snippets/css/a-guide-to-flexbox/  
https://developer.mozilla.org/es/docs/Learn/HTML/Howto/Use_data_attributes  
https://developer.mozilla.org/es/docs/Web/CSS/Using_CSS_custom_properties  
https://www.w3schools.com/css/css_pseudo_elements.asp  

---

### **COMMIT 2. Particiones fijas. Dibujo de los procesos.**

Para este segundo commit no ha sido necesario crear mucho código nuevo, ya que muchas cosas se heredan de `_particion.scss`.

<img width="1210" height="560" alt="image" src="https://github.com/user-attachments/assets/c5065039-b8ee-4a44-a9a9-8370f8c13782" />

Primero declaramos en HTML un contenedor principal que recoge ambas secciones. Esto nos permite encuadrarlo todo y distribuirlo en bloques separados.

El uso de `<span>` vuelve a ser clave para poder distribuir la información interna de cada proceso y acercarnos más al wireframe del aula virtual.

<img width="1919" height="1022" alt="image" src="https://github.com/user-attachments/assets/f53a4000-fba9-4f94-a43b-dcb917271200" />

---

### **SCSS**

En `_base.scss` añadimos:

<img width="975" height="184" alt="image" src="https://github.com/user-attachments/assets/839751ce-7166-4fbd-bab3-3db091b6ed1d" />

Con estas pocas reglas conseguimos alinear los contenedores correctamente y colocarlos uno al lado del otro para que no se solapen.

---

### **_proceso.scss**

<img width="1216" height="356" alt="image" src="https://github.com/user-attachments/assets/2600b844-5d64-44f7-b95f-1afa2f1cd67d" />

Con esto conseguimos el aspecto exterior del proceso:

- bordes discontinuos  
- fondo transparente  
- ocultamos el `::after` con `display: none`  
- usamos `!important` para que no herede el color de `.particion`  

<img width="225" height="716" alt="image" src="https://github.com/user-attachments/assets/0ee9fabf-482f-4827-81c2-4079d6e3a875" />

<img width="869" height="256" alt="image" src="https://github.com/user-attachments/assets/a2356137-ee50-4b4d-910f-3246c73d7f8c" />

<img width="206" height="103" alt="image" src="https://github.com/user-attachments/assets/a7f3c210-a536-4cfc-b2f8-8ab8e50610de" />

Por último, ajustamos la colocación de los números que acompañan a cada proceso:

- tamaño reducido (`0.2rem`)  
- uso de `top` y `bottom` para dejarlos bien colocados  

---

## **Webgrafia**

https://developer.mozilla.org/es/docs/Learn/CSS/CSS_layout/Flexbox  
https://css-tricks.com/almanac/properties/p/position/  

---

### **COMMIT 3. Particiones fijas. Drag and drop.**

https://github.com/ciclos/DIW/tree/main/EntendiendoCSS/8-Drag/1-tresEnRaya/5-funcionesGeneralizadas  

Para este commit, el ejemplo del aula virtual nos ha venido muy bien, ya que básicamente hemos tenido que adaptarlo a nuestro proyecto cambiando algunos detalles.

<img width="856" height="100" alt="image" src="https://github.com/user-attachments/assets/874572b1-e83e-45f3-9d3c-f6155bdff928" />

Hemos ajustado las variables para que apunten a nuestras clases del HTML:

<img width="1261" height="152" alt="image" src="https://github.com/user-attachments/assets/bb5bb59f-3148-4a27-bcfe-38152a17b3c3" />

<img width="690" height="26" alt="image" src="https://github.com/user-attachments/assets/b410bb44-a464-445f-8486-51f9fc38f3d4" />

También hemos añadido un pequeño `if` en la función `hacerDropable(particiones)` para controlar que el usuario no pueda añadir un proceso si la partición ya está ocupada.

<img width="830" height="108" alt="image" src="https://github.com/user-attachments/assets/5d735660-9282-4d4b-a3bf-65775a2d8ee1" />

El resto del JS se mantiene del ejemplo del repositorio de DIW.

Con esto conseguimos pasar de tener dos contenedores con texto plano a tener algo interactivo dentro de nuestro proyecto.

<img width="1588" height="821" alt="image" src="https://github.com/user-attachments/assets/0c69f1d0-eae7-49f0-bc28-0f79506572db" />

---

El último ajuste de este commit lo añadimos en `_particion.scss`:

<img width="844" height="197" alt="image" src="https://github.com/user-attachments/assets/c17e87fc-e201-4620-8d99-6c7cce9c18b4" />

- Indicamos que la partición está ocupada con un borde.  
- Con `position`, `width` y `height` hacemos que se superponga y ocupe todo el contenedor.  

Resultado: el usuario puede interactuar y ver claramente qué particiones están ocupadas.

<img width="1625" height="852" alt="image" src="https://github.com/user-attachments/assets/b7efa72d-bf5c-4ccc-a299-4efb6f4b1afe" />

---

## **Webgrafia**

https://github.com/ciclos/DIW/tree/main/EntendiendoCSS/8-Drag/1-tresEnRaya/5-funcionesGeneralizadas  
https://developer.mozilla.org/es/docs/Web/API/HTML_Drag_and_Drop_API  
https://developer.mozilla.org/es/docs/Web/API/ParentNode/children  
https://eliseovega.github.io/css_posicionamiento.html  

---

### **COMMIT 4. Particiones fijas. Cálculo del espacio disponible. Tooltip.**

https://github.com/ciclos/DIW/tree/main/EntendiendoCSS/3-Flex/Propiedades_Flex 

#### **Refactorización y limpieza previa**

Antes de meternos con las "mates" del espacio disponible, he tenido que hacer una limpieza general. En el Commit 1 puse procesos fijos para que se viera bien el diseño, pero ahora que el simulador ya es interactivo, esos procesos estáticos daban problemas de lógica.

* **Memoria limpia**: He movido VSCode y Calculadora al panel de la izquierda. Ahora la memoria empieza vacía de verdad, así el cálculo del espacio es real desde el principio.

<img width="1638" height="797" alt="image" src="https://github.com/user-attachments/assets/aeba7553-0291-43fb-ba85-b05a73ff0cc7" />

* **Eliminamos `.ocupada`**: He simplificado el SCSS. Ya no necesito una clase extra para el borde rojo porque ahora el CSS es más “listo”: detecta cuando una partición tiene algo dentro y la pinta automáticamente.

<img width="661" height="270" alt="image" src="https://github.com/user-attachments/assets/a5e19849-6f8a-4e39-bebd-4250fad9765b" />

#### **El cambio clave en JS (arreglo del bug)**

**Corrección del error en el Tooltip:**  
Al añadir el `<span>` del mensaje informativo, el Drag and Drop dejó de funcionar. Esto pasaba porque el código original contaba cualquier elemento hijo como si fuera un proceso ocupando el hueco.

Aquí estaba el fallo.

He ajustado la lógica para que ignore el tooltip y solo tenga en cuenta los elementos que realmente son procesos (los que tienen la clase `.particion`).

<img width="785" height="103" alt="image" src="https://github.com/user-attachments/assets/5ff0b5aa-7100-4d7b-8e31-fd2d1e853f34" />

#### **COMMIT 4 Código añadido para este apartado**

Lo primero que he tocado ha sido el HTML, como he comentado arriba.

He dejado limpio el contenedor de memoria y he añadido un `<span class="tooltiptext"></span>` dentro de cada partición.

<img width="946" height="455" alt="Captura de pantalla 2026-03-22 140202" src="https://github.com/user-attachments/assets/5990049c-9e2d-4591-b1c9-0b4dd735da6d" />

<img width="1174" height="318" alt="image" src="https://github.com/user-attachments/assets/2cc701fb-b182-4e26-909c-60b12fc73d46" />

Ya tengo todos los procesos recogidos en la parte izquierda.

Aquí un detalle importante:  
He cambiado los `data-tam` para usar punto (`.`) en vez de coma.  
Ejemplo: `1.5` en lugar de `1,5`.

Esto lo hago porque luego en JS los cálculos con decimales funcionan mejor así y evito errores raros.

También he quitado la clase `ocupada` de los `<div>`, porque ya no hace falta.  
Ahora todo eso lo controlo directamente desde el SCSS.

#### **SCSS para el tooltip**

<img width="961" height="391" alt="image" src="https://github.com/user-attachments/assets/4058cc7d-23cc-486d-8182-e67cdcb9a11b" />

Aquí básicamente juego con varias propiedades para colocar bien el tooltip y que no moleste.

* Uso `visibility` para que no esté siempre visible (solo aparece al pasar el ratón).
* Con `z-index: 1` soluciono un problema importante: sin esto, el tooltip se quedaba detrás del “cuadrito blanco”.
* Reutilizo el truco de `position: absolute` y `left: 105%` para colocarlo a la derecha sin que se monte encima de la partición.

<img width="362" height="573" alt="image" src="https://github.com/user-attachments/assets/dddcbd4a-6449-4ae0-a8ef-4f9d90a90e21" />
<img width="468" height="757" alt="image" src="https://github.com/user-attachments/assets/78b9c365-d95c-4958-8448-42eedd9a78ea" />

#### **El JavaScript del cálculo**

Por último, el JS que hace que todo esto funcione. Me he basado en el ejemplo de Diego pero adaptándolo para que las "mates" cuadren con los procesos que arrastramos.

Como se ve en los comentarios de la captura, la clave ha sido usar **this** para que el cálculo se haga solo en la partición donde tenemos el ratón y el **parseFloat** para que los decimales de los megas no den errores raros.

<img width="1166" height="555" alt="image" src="https://github.com/user-attachments/assets/68f234e5-c05b-4470-b440-10f3bb83ce56" />

Todavía tengo que afinar mejor esta lógica en los siguientes commits, pero para este punto el objetivo era dejar la base funcionando.

## **WEBGRAFIA**
* https://github.com/ciclos/DIW/tree/main/EntendiendoCSS/3-Flex/Propiedades_Flex
* https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/parseFloat
* https://www.w3schools.com/jsref/met_document_queryselectorall.asp
* https://www.w3schools.com/jsref/event_onmouseover.asp
* https://css-tricks.com/almanac/properties/z/z-index/
* https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/innerText

---

### **COMMIT 5. Particiones fijas. Limitación drag and drop según espacio.**

---

### **COMMIT 6. Particiones fijas. Creación de procesos nuevos.**

---

### **COMMIT 7. Particiones fijas. Creación de particiones nuevas.**

---

### **COMMIT 8. Particiones fijas. Calculo de direcciones fisicas en función del tamaño de las particiones.**

---

### **COMMIT 9. Particiones fijas. Pantalla reubicación.**

https://github.com/ciclos/DIW/tree/main/EntendiendoCSS/7-Skeleton/cambio%20tema  

---

### **COMMIT 10. Particiones fijas. Tour inicial.**