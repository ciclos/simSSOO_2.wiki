**SimSSOO_2 - Documentación**

**1. La aplicación en una frase:**

Web interactiva para entender cómo un sistema operativo gestiona la memoria, probando con procesos y particiones de forma práctica

**2. Wireframes**

<img width="768" height="532" alt="image" src="https://github.com/user-attachments/assets/d6ed03a9-84a6-491f-9c0d-302ed3eecef2" />
<img width="738" height="526" alt="image" src="https://github.com/user-attachments/assets/2d6d6160-4c20-4533-ab78-1904247c0198" />

**3. Codigo**

**COMMIT 1. Particiones fijas. Dibujo de las particiones. **

Vamos a comentar los aspectos mas importantes para este primer COMMIT y de como hemos conseguido recrear una version del wireframe de ejemplo que tenemos en el aulaVirtual.

<img width="1304" height="529" alt="image" src="https://github.com/user-attachments/assets/37a577d4-f69a-450a-97b1-fcf8246865bf" />

**Etiquetas <span>:**
 He metido el nombre y los megas en etiquetas separadas. Si no lo hago asi, luego no hay forma de mover el tamaño a la esquina y dejar el nombre en el medio con CSS.

**Atributos data-tam:**
 Es un detalle de prevision. Ahora no se ven, pero es la "chuleta" que usaremos en los siguientes commits para que el programa sepa si un proceso cabe o no en ese hueco.

**Semantica:**
 Uso "section" y "div" para que el codigo sea facil de leer y cada componente (memoria, particiones, botón) este bien localizado.

**SCSS:**

Tratamos de hacer partials para cada componente con el objetivo de tener todo lo mas aislado posible y asi poder reutilizar codigo evitando malas practicas. 

**_base.scss**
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
<img width="692" height="611" alt="image" src="https://github.com/user-attachments/assets/18a3deb1-9c79-4aba-b663-e78b9161d5ac" />
<img width="696" height="298" alt="image" src="https://github.com/user-attachments/assets/8d6423e1-f35f-4f1c-a5c8-a0dcac048030" />

El bucle @each: Es lo que más tiempo me ahorra. En lugar de crear 5 o 10 clases a mano, dejo que SASS haga las cuentas de la altura y rellene el texto de los megas solo. Si cambio el mapa de variables, se actualiza todo aquí.

**Uso de ::after:** Me parece la forma mas limpia de poner los MB fuera de la memoria. Asi el HTML no tiene etiquetas vacias que solo sirven para decorar; el CSS se encarga de "dibujar" ese cuadrito blanco a la derecha.

**Posicionamiento relativo/absoluto:** Es fundamental para que las etiquetas de tamaño (tanto las de fuera como las de dentro cuando esta ocupada) sepan respecto a quéecaja tienen que colocarse. Sin el relative en la particion, se descolocaría todo el esquema.

**Flexbox en la memoria:** Lo he usado para que las particiones mantengan siempre el mismo espacio entre ellas (gap) y se apilen perfectamente sin importar cuántas añadamos.

**WEBGRAFIA**

Documentación oficial de SASS (@each y Maps):

(https://sass-lang.com/documentation/at-rules/control/each)

MDN Web Docs - Posicionamiento CSS: Para el manejo de flujos absolute y relative.

(https://developer.mozilla.org/es/docs/Web/CSS/position)

CSS-Tricks - A Guide to Flexbox: Para el alineamiento del botón con margin-top: auto.

(https://css-tricks.com/snippets/css/a-guide-to-flexbox/)

W3Schools - CSS Pseudo-elements: Uso de ::after para contenido dinámico.

(https://www.w3schools.com/css/css_pseudo_elements.asp)



**COMMIT 2. Particiones fijas. Dibujo de los procesos. **

**COMMIT 3. Particiones fijas. Drag and drop. ** 
https://github.com/ciclos/DIW/tree/main/EntendiendoCSS/8-Drag/1-tresEnRaya/5-funcionesGeneralizadas

**COMMIT 4. Particiones fijas. Calculo del espacio disponible. Tooltip. **
https://github.com/ciclos/DIW/tree/main/EntendiendoCSS/3-Flex/Propiedades_Flex

**COMMIT 5. Particiones fijas. Limitación drag and drop según espacio.**

**COMMIT 6. Particiones fijas. Creación de procesos nuevos. **

**COMMIT 7. Particiones fijas. Creación de particiones nuevas.**

**COMMIT 8. Particiones fijas. Calculo de direcciones fisicas en función del tamaño de las particiones.**

**COMMIT 9. Particiones fijas. Pantalla reubicación.**
https://github.com/ciclos/DIW/tree/main/EntendiendoCSS/7-Skeleton/cambio%20tema

**COMMIT 10. Particiones fijas. Tour inicial.**




