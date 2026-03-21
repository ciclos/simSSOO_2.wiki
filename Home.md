# **SimSSOO_2 - Documentación**

## **1. La aplicación en una frase:**

Web interactiva para entender cómo un sistema operativo gestiona la memoria, probando con procesos y particiones de forma práctica

## **2. Wireframes**

<img width="768" height="532" alt="image" src="https://github.com/user-attachments/assets/d6ed03a9-84a6-491f-9c0d-302ed3eecef2" />
<img width="738" height="526" alt="image" src="https://github.com/user-attachments/assets/2d6d6160-4c20-4533-ab78-1904247c0198" />

## **3. Codigo**

### **COMMIT 1. Particiones fijas. Dibujo de las particiones.**

Vamos a comentar los aspectos mas importantes para este primer COMMIT y de como hemos conseguido recrear una version del wireframe de ejemplo que tenemos en el aulaVirtual.

<img width="1304" height="529" alt="image" src="https://github.com/user-attachments/assets/37a577d4-f69a-450a-97b1-fcf8246865bf" />

**Etiquetas <span>:**
 He metido el nombre y los megas en etiquetas separadas. Si no lo hago asi, luego no hay forma de mover el tamaño a la esquina y dejar el nombre en el medio con CSS.

**Atributos data-tam:**
 Es un detalle de prevision. Ahora no se ven, pero es la "chuleta" que usaremos en los siguientes commits para que el programa sepa si un proceso cabe o no en ese hueco.

**Semantica:**
 Uso "section" y "div" para que el codigo sea facil de leer y cada componente (memoria, particiones, botón) este bien localizado.

**SCSS:**

**_base.scss**

Tratamos de hacer partials para cada componente con el objetivo de tener todo lo mas aislado posible y asi poder reutilizar codigo evitando malas practicas. 


<img width="627" height="321" alt="image" src="https://github.com/user-attachments/assets/e1600133-066d-465d-9fd1-83050e49defd" />

Aqui dejo lo que "sujeta" el diseño general.
H1/H2: Centrados para que no se queden pegados a la izquierda.

panel-memoria: Damos el ancho de la variable (30%) y lo centramos en la pantalla. Es el sitio donde va a vivir todo el simulador.

<img width="1911" height="128" alt="Captura de pantalla 2026-03-21 121959" src="https://github.com/user-attachments/assets/956a7110-58f9-447c-95de-839577a3c09b" />

**_boton.scss**

<img width="412" height="221" alt="image" src="https://github.com/user-attachments/assets/90a38139-c50c-4d1f-956a-215d4c15c057" />

<img width="716" height="162" alt="image" src="https://github.com/user-attachments/assets/59a1306a-00e0-441f-b0c8-fa29e748abad" />

Como el boton es una cosa muy específica, lo separo ahi para que no moleste en el codigo de la memoria.
**align-self:** center: Para que el boton no ocupe todo el ancho y se quede centrado.
**margin-top: auto**: Este es el "truco" para que el boton se vaya siempre al fondo de la caja gris, da igual cuántas particiones haya arriba.

**_particion.scss**

<img width="306" height="569" alt="Captura de pantalla 2026-03-21 122028" src="https://github.com/user-attachments/assets/22cab71e-deb7-4a6d-a34b-1c7a350cd71e" />

<img width="1233" height="251" alt="image" src="https://github.com/user-attachments/assets/d1345322-af38-4040-bef8-9819a099b3f1" />

Este codigo scss nos pinta el tablero padre "cuadrito gris" o contenedor principal que contiene la informacion de todo los demas contenedores. A resaltar el uso de flex-direction: column para que las particiones se guarden una debajo de otra y el gap para darle la misma separacion entre ellas.

<img width="632" height="212" alt="image" src="https://github.com/user-attachments/assets/e43a01d4-50bb-4e60-9612-bcbd816d5e67" />

Con este .particion dibujamos los contenedores hijos dentro del contenedor principal "cuadritos azules". Position: relative para que cualquier cosa que posicione de forma "absoluta" dentro sepa que su punto de referencia es esta caja azul y no el borde de la pantalla.

<img width="717" height="340" alt="image" src="https://github.com/user-attachments/assets/9fadf872-e363-483e-99d9-ead796083ce1" />

Es el cuadrito blanco que aparece a la derecha indicando el tamaño total de la particion, creamos visualmente el cuadrito blanco sin tener que añadir mas etiquetas en el html, la clave es el left: 100% para "empujar" el cuadro fuera de la particion azul. Al ser absoluto puedo moverlo con total libertad para que quede alineado al lado.

<img width="574" height="239" alt="image" src="https://github.com/user-attachments/assets/a283f6e0-ade5-487e-9e1d-6f744af99348" />

El bucle @each me permite generar los tamaños de golpe evitando tener que escribir clases una por una, sass recorre mi lista de tamaños y calcula la altura de la caja y rellena el texto del cuadrito blanco con los megas correspondientes.


<img width="199" height="120" alt="image" src="https://github.com/user-attachments/assets/539795cf-f5bc-4e4b-867f-afddc82001d6" />

<img width="659" height="293" alt="image" src="https://github.com/user-attachments/assets/143deba3-39f2-4d4b-9361-18110c54a95b" />

Esta clase es la que aplicamos en el HTML cuando una particion no esta vacia. Sirve para organizar los textos que van dentro de la caja azul. Usamos de nuevo position: absolute para el tam interno. Al hacerlo asi puedo enviar el texto de los megas a la esquina superior derecha sin que empuje el nombre del proceso. El nombre se queda centrado gracias al flexbox que pusimos en la clase .particion, y con el font-weight: 700 nos aseguramos de que se lea bien quien esta ocupando ese sitio.

**WEBGRAFIA**

https://sass-lang.com/documentation/at-rules/control/each

https://developer.mozilla.org/es/docs/Web/CSS/position

https://css-tricks.com/snippets/css/a-guide-to-flexbox/

https://developer.mozilla.org/es/docs/Learn/HTML/Howto/Use_data_attributes

https://developer.mozilla.org/es/docs/Web/CSS/Using_CSS_custom_properties

https://www.w3schools.com/css/css_pseudo_elements.asp


### **COMMIT 2. Particiones fijas. Dibujo de los procesos.**

Para lograr este 2º COMMIT no es necesaria la creacion de mucho codigo ya que muchas de las cosas las heredamos de archivo _particion.scss.

<img width="1210" height="560" alt="image" src="https://github.com/user-attachments/assets/c5065039-b8ee-4a44-a9a9-8370f8c13782" />

Lo primero es en el HTML declarar un contenedor principal, que recoja ambas secciones para asi encuadrarlo todo y distribuirlo en secciones separadas para lograr el resultado de 2 contenedores separados entre si. Resaltar tambien el uso de las etiquetas "span" gracias a ellas nos sera mas facil poder distribuir la informacion numerica interna que acompaña a cada proceso obteniendo asi una version mas fiel al wireframe que tenemos en el aulaVirtual.

<img width="1919" height="1022" alt="image" src="https://github.com/user-attachments/assets/f53a4000-fba9-4f94-a43b-dcb917271200" />

<img width="272" height="649" alt="image" src="https://github.com/user-attachments/assets/1612c6ac-4d4c-4c4f-ab8d-64d7c0081b53" />

**SCSS**
Para lograr posicionarlos uno al lado del otro añado en el archivo **_base.scss** 

<img width="975" height="184" alt="image" src="https://github.com/user-attachments/assets/839751ce-7166-4fbd-bab3-3db091b6ed1d" />

Con estas pocas reglas somos capaces de alinear nuestros contenedores correctamente y se distribullan uno a cada lado de la pantalla para que no se solapen y todo este claro en todo momento.

**_proceso.scss**

<img width="1216" height="356" alt="image" src="https://github.com/user-attachments/assets/2600b844-5d64-44f7-b95f-1afa2f1cd67d" />


Conseguimos el aspecto exterior del contenedor con sus lineas discontinuas y un fondo transparente declaramos un display: none; para ocultar el cuadrito blanco ::after, usamos tambien la regla important! para que el color prevalezca por encima del color que teniamos declarado en .particion "aqua".

<img width="869" height="256" alt="image" src="https://github.com/user-attachments/assets/a2356137-ee50-4b4d-910f-3246c73d7f8c" />

<img width="206" height="103" alt="image" src="https://github.com/user-attachments/assets/a7f3c210-a536-4cfc-b2f8-8ab8e50610de" />

<img width="225" height="716" alt="image" src="https://github.com/user-attachments/assets/0ee9fabf-482f-4827-81c2-4079d6e3a875" />

Por ultimo la regla referente a la disposicion de la colocacion de los numeros que acompañan a cada proceso en su parte izquierda damos un tamaño de 0.2rem y top y bottom para su correcta colocacion. 

**Webgrafia**

https://developer.mozilla.org/es/docs/Learn/CSS/CSS_layout/Flexbox

https://css-tricks.com/almanac/properties/p/position/


### **COMMIT 3. Particiones fijas. Drag and drop.** 
https://github.com/ciclos/DIW/tree/main/EntendiendoCSS/8-Drag/1-tresEnRaya/5-funcionesGeneralizadas

Para este COMMIT 3 el ejemplo aportado en el aulaVirtual por el profesor nos ha ayudado mucho con las funciones Drag and drop ya que tan solo hemos tenido que hacer una pequeña adaptacion a nuestro proyecto de clase y cambiar pequeños detalles dentro del codigo como vamos a ver a continuacion:

<img width="856" height="100" alt="image" src="https://github.com/user-attachments/assets/874572b1-e83e-45f3-9d3c-f6155bdff928" />

Hemos ajustado las "var" que teniamos en el codigo de ejemplo https://github.com/ciclos/DIW/tree/main/EntendiendoCSS/8-Drag/1-tresEnRaya/5-funcionesGeneralizadas para que apuntaran a nuestras clases especificas de nuestro HTML

<img width="1261" height="152" alt="image" src="https://github.com/user-attachments/assets/bb5bb59f-3148-4a27-bcfe-38152a17b3c3" />
<img width="690" height="26" alt="image" src="https://github.com/user-attachments/assets/b410bb44-a464-445f-8486-51f9fc38f3d4" />

Tambien hemos añadido en la funcion **hacerDropable(particiones)** un pequeño if para controlar que el usuario no pueda añadir un proceso si la particion esta ocupada 
<img width="830" height="108" alt="image" src="https://github.com/user-attachments/assets/5d735660-9282-4d4b-a3bf-65775a2d8ee1" />

El resto del JS se mantiene por el que tenemos a modo de ejemplo del repo de DIW, con esto conseguido pasar de tener dos contenedores con texto plano a tener algo interactivo dentro de nuestro proyecto.

<img width="1588" height="821" alt="image" src="https://github.com/user-attachments/assets/0c69f1d0-eae7-49f0-bc28-0f79506572db" />

El ultimo ajusto añadido en este COMMIT lo aportamos dentro del partial _particion.scss

<img width="844" height="197" alt="image" src="https://github.com/user-attachments/assets/c17e87fc-e201-4620-8d99-6c7cce9c18b4" />

Indicamos que la particion esta ocupada con la regla border y con position hacemos que se superponga correctamente y ocupe el total del conteneddor con width y height.Finalmente conseguimos el objetivo de que el usuario pueda interactuar con ambos contenedores y tambien que vea visualmente que particiones estan ocupadase en rojo.

<img width="1625" height="852" alt="image" src="https://github.com/user-attachments/assets/b7efa72d-bf5c-4ccc-a299-4efb6f4b1afe" />


**Webgrafia**

https://github.com/ciclos/DIW/tree/main/EntendiendoCSS/8-Drag/1-tresEnRaya/5-funcionesGeneralizadas

https://developer.mozilla.org/es/docs/Web/API/HTML_Drag_and_Drop_API

https://developer.mozilla.org/es/docs/Web/API/ParentNode/children

https://eliseovega.github.io/css_posicionamiento.html


### **COMMIT 4. Particiones fijas. Calculo del espacio disponible. Tooltip.**
https://github.com/ciclos/DIW/tree/main/EntendiendoCSS/3-Flex/Propiedades_Flex

### **COMMIT 5. Particiones fijas. Limitación drag and drop según espacio.**

### **COMMIT 6. Particiones fijas. Creación de procesos nuevos.**

### **COMMIT 7. Particiones fijas. Creación de particiones nuevas.**

### **COMMIT 8. Particiones fijas. Calculo de direcciones fisicas en función del tamaño de las particiones.**

### **COMMIT 9. Particiones fijas. Pantalla reubicación.**
https://github.com/ciclos/DIW/tree/main/EntendiendoCSS/7-Skeleton/cambio%20tema

### **COMMIT 10. Particiones fijas. Tour inicial.**




