## 5. Diseño

### 5.1. Diseño general

La idea original era una aplicación web conformado principalmente por 3 componentes:
El menú Top donde estaría el Inicio, la página que manda a la documentacion en Github y una página de formulario de contacto para cualquier tipo de pregunta, incidencia o duda.
El submenu de cada tipo de predicción que ofrecemos, Predicción, Clasificación o Clustering.
Y el tercer componente que iria variando según seleccionasemos una página u otra, los menus serían totalmente fijos.

### 5.2. Diseño detallado de los componentes

Hemos intentado desglosar todas las páginas en componentes más pequeños por varias razones:

La primera, para poder reutilizar funcionalidades, para la gente que no está familiarizada con los componentes se podría decir que, deberían hacer la misma función que una biblioteca de funciones a la cual puedes llamar desde muchos programas para que desempeñen una tarea concreta, como es por ejemplo el caso de los formularios que residen en cada predicción, que es un mismo componente que se encarga de pintar ese formulario.

Otra razón es por la fácil modificación de los estilos, hemos intentado mantener una estructura muy concreta en cada página de cada predicción, por lo cual en el momento que se implementa la funcionalidad y el diseño de una, las demás son bastante parecidas y la adaptación a cada predicción es una tarea menos laboriosa.

La última razón de las más destacables es la fácil depuración y localización de los fallos que supone, ya que, al tener muchos componentes que se reutilizan entre sí sumado a la estructura parecida entre las diferentes páginas de componentes, sabes que componente falla si falla en absolutamente todas las páginas, en el servicio que contacta con la API, la propia API o por ende si el código que falla reside en la página concreta de la predicción.