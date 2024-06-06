## 10. Anexos

### 10.1 Creación de los modelos

Para la creación y entrenamiento de los modelos hemos utilizado varias librerías, Pandas que principalmente se usa para leer los datasets y Sklearn.
## Pasos para la Creación de los Modelos:

1. **Elegir el dataset que vamos a utilizar.**
2. **Separar el dataset entre los datos de entrenamiento y datos de testing:**
   - Se sacarían dos CSV, uno con el 80% para entrenar y otro con el 20% para testing aproximadamente.
3. **Filtrar los datos no numéricos:**
   - En nuestro caso, elegimos la función de esta forma: ```select_dtypes(include=['number'])``` para eliminar los datos string ya que no se aceptan datos no numéricos.
4. **Buscar los datos más relevantes para que los utilice el modelo:**
   - Esto va a depender, entre otras cosas, del número de características de cada registro. En nuestro caso, es de aproximadamente 120 características por registro, lo cual se considera "justo" para modelos de aprendizaje. Por lo tanto, muchas veces debemos usar todos los valores para realizar las predicciones. Esto se realiza con el método ```.corr()```. Luego, creamos un mapa de calor y escogemos las características más relevantes, que normalmente son las que más se acercan a 1, con los siguientes métodos:
     1. Para el tamaño de la figura: ```plt.figure(figsize=(10, 8))```.
     2. Crear el mapa de calor: ```sns.heatmap(*variable que calcula la correlación*, annot=True, vmin=*Valor mínimo a mostrar*, vmax=*Valor máximo a mostrar*)```.
     3. Para mostrarlo: ```plt.show()```.
5. **Una vez conocidas las características a usar, cargarlas en una variable:**
   - ```x = datos[['Pos', 'MP', 'Starts', 'Min', '90s']]```.
6. **Cargar en la variable y el dato a predecir:**
   - ```y = datos['Goals']```.
7. **Entrenar con ```train_test_split()```.**
8. **Elegir parámetros para entrenar:**
   - LinearRegression():
      * fit_intercept=True: Calcula la ordenada al origen.
      * normalize='deprecated': Normaliza las variables explicativas (obsoleto desde sklearn 0.24).
      * copy_X=True: Realiza una copia de X.
      * n_jobs=None: Número de CPUs a usar (None significa 1, -1 usa todas las CPUs disponibles).
      * positive=False: Restringe los coeficientes para que sean positivos.
   - RandomForestClassifier():
      * n_estimators: Número de árboles en el bosque (default=100)
      * criterion: La función para medir la calidad de una división (default="gini")
      * max_depth: Profundidad máxima de los árboles de decisión (default=None)
      * min_samples_split: Número mínimo de muestras requeridas para dividir un nodo interno (default=2)
      * min_samples_leaf: Número mínimo de muestras requeridas para estar en un nodo hoja (default=1)
      * max_features: Número de características a considerar cuando se busca la mejor división (default="auto")
      * bootstrap: Indica si se debe utilizar el método de remuestreo bootstrap (default=True)
   - KMeans():
      * n_clusters: El número de grupos a generar
      * init: Método de inicialización de centroides (default='k-means++')
      * n_init: Número de veces que se ejecutará el algoritmo con diferentes centroides iniciales (default=10)
      * max_iter: Número máximo de iteraciones para cada ejecución (default=300)
      * tol: Tolerancia para declarar convergencia (default=1e-4)
      * random_state: Semilla utilizada por el generador de números aleatorios (default=None)
    - MLPClassifier():
      * hidden_layer_sizes=(100, 50): Dos capas ocultas con 100 y 50 neuronas respectivamente.
      * activation='relu': Utiliza la función de activación ReLU.
      * solver='adam': Usa el algoritmo de optimización Adam.
      * max_iter=500: Entrena por un máximo de 500 iteraciones.
      * random_state=42: Semilla aleatoria establecida en 42 para reproducibilidad.
    - Sequential():
      * model.add: Añade una capa al modelo secuencial.
      * Dense(): Crea una capa densa en la red neuronal.
         + Número de neuronas en la capa.
         + Función de activación para la capa.
         + Dimensión de entrada de la capa inicial.

9. **Crear el modelo:**
   - ```model = LinearRegression()``` y entrenarlo: ```model.fit(x_train, y_train)```.
10. **Realizar la predicción:**
    - ```y_pred = model.predict(x_test)```.
11. **Calcular el porcentaje de acierto y fallo:**
    - Para predicciones usaremos el error cuadrático (cuanto más cercano a 0, más preciso será el modelo) y el R2 score (cuanto más cercano al 100, mejor será el modelo).
    - Para clasificación, se utilizaría la matriz de confusión, centrando la evaluación en la precisión y el f1-score.
    - En clustering, se utilizaría el coeficiente de silueta (cuanto más cercano a 100, más preciso).

## 10.2 Creación de los Componentes

### Pasos para Crear Servicios, Componentes, Módulos de Enrutamiento y Más en Angular

### 1. Crear un Nuevo Proyecto de Angular

`` ng new nombre-del-proyecto --no-standalone``

### 2. Crear un Nuevo Componente
Para crear un nuevo componente, se usa el comando `ng generate component nombre` o su alias `ng g c nombre`:
```ng generate component nombre-del-componente```

### 3. Crear un Nuevo Servicio
Para crear un nuevo servicio, se usa el comando `ng generate service nombre` o su alias `ng g s nombre`
```ng generate service nombre-del-servicio```

### 4. Crear un Nuevo Módulo
Para crear un nuevo módulo, se usa el comando `ng generate module nombre` o su alias `ng g m nombre`:
```ng generate module nombre-del-modulo```

### 5. Crear un Nuevo Módulo de Enrutamiento
Para crear un módulo de enrutamiento para un módulo específico, se usa el comando `ng generate module` con la opción `--routing`:
```ng generate module nombre-del-modulo --routing```

### Estructura del proyecto

En cuanto a la estructura del proyecto se decidió tener la carpeta ``dashboard``, dentro de esta tendremos 3 carpetas para cada tipo de predicción con sus respectivos componentes y páginas. También tendremos la carpeta ``components`` que alberga los menús de navegación, una carpeta para ``interfaces``, una carpeta ``pages`` con Inicio, Documentación y Contacto, la carpeta de ``services`` que contacta con la API y la carpeta ``Shared`` que contiene el formulario que se usa en todos los componentes de predicción, clasificación y clustering.

### 10.3 Dataset

#### Traducción de las 124 columnas del Dataset:

  **Rk**: "Identificador del jugador",

  **Player**: "Nombre del Jugador",

  **Nation**: "Nación del Jugador",

  **Pos**: "Posición",

  **Squad**: "Nombre del Equipo",
  
  **Comp**: "Liga del Equipo",
  
  **Age**: "Edad del Jugador",
  
  **Born**: "Año de Nacimiento",
  
  **MP**: "Partidos Jugados",
  
  **Starts**: "Partidos Iniciados",
  
  **Min**: "Minutos Jugados",
  
  **90s**: "Minutos Jugados divididos por 90",
  
  **Goals**: "Goles",
  
  **Shots**: "Tiros Totales",
  
  **SoT**: "Tiros a Puerta",
  
  **SoT%**: "Porcentaje de Tiros a Puerta",
  
  **G/Sh**: "Goles por Tiro",
  
  **G/SoT**: "Goles por Tiro a Puerta",
  
  **ShoDist**: "Distancia Promedio de Tiros",
  
  **ShoFK**: "Tiros de Tiros Libres",
  
  **ShoPK**: "Penales Anotados",
  
  **PKatt**: "Penales Intentados",
  
  **PasTotCmp**: "Pases Completados (Total)",
  
  **PasTotAtt**: "Pases Intentados (Total)",
  
  **PasTotCmp%**: "Porcentaje de Pases Completados (Total)",
  
  **PasTotDist**: "Distancia Total de Pases Completados",
  
  **PasTotPrgDist**: "Distancia Total de Progreso de Pases Completados",
  
  **PasShoCmp**: "Pases Completados (5-15 yardas)",
  
  **PasShoAtt**: "Pases Intentados (5-15 yardas)",
  
  **PasShoCmp%**: "Porcentaje de Pases Completados (5-15 yardas)",
  
  **PasMedCmp**: "Pases Completados (15-30 yardas)",
  
  **PasMedAtt**: "Pases Intentados (15-30 yardas)",
  
  **PasMedCmp%**: "Porcentaje de Pases Completados (15-30 yardas)",
  
  **PasLonCmp**: "Pases Completados (Más de 30 yardas)",
  
  **PasLonAtt**: "Pases Intentados (Más de 30 yardas)",
  
  **PasLonCmp%**: "Porcentaje de Pases Completados (Más de 30 yardas)",
  
  **Assists**: "Asistencias",
  
  **PasAss**: "Pases que Lideran a un Tiro",
  
  **Pas3rd**: "Pases Completados en 1/3 más cercano al Gol",
  
  **PPA**: "Pases Completados en el Área de 18 yardas",
  
  **CrsPA**: "Centros Completados en el Área de 18 yardas",
  
  **PasProg**: "Pases Progresivos",
  
  **PasAtt**: "Pases Intentados",
  
  **PasLive**: "Pases en Juego",
  
  **PasDead**: "Pases Muertos",
  
  **PasFK**: "Pases desde Tiros Libres",
  
  **TB**: "Pases entre Defensores al Espacio Abierto",
  
  **Sw**: "Pases que Viajan más de 40 yardas del Ancho del Campo",
  
  **PasCrs**: "Centros",
  
  **TI**: "Tiros de Esquina",
  
  **CK**: "Tiros de Esquina",
  
  **CkIn**: "Tiros de Esquina Inswinging",
  
  **CkOut**: "Tiros de Esquina Outswinging",
  
  **CkStr**: "Tiros de Esquina Rectos",
  
  **PasCmp**: "Pases Completados",
  
  **PasOff**: "Offsides",

  **PasBlocks**: "Bloqueados por el Oponente",
  
  **SCA**: "Acciones que Crean Tiros",
  
  **ScaPassLive**: "Pases que Lideran a un Intento de Tiro",

  **ScaPassDead**: "Pases Muertos que Lideran a un Intento de Tiro",
  
  **ScaDrib**: "Regates Exitosos que Lideran a un Intento de Tiro",
  
  **ScaSh**: "Tiros que Lideran a Otro Intento de Tiro",
  
  **ScaFld**: "Faltas Dibujadas que Lideran a un Intento de Tiro",
  
  **ScaDef**: "Acciones Defensivas que Lideran a un Intento de Tiro",
  
  **GCA**: "Acciones que Crean Goles",
  
  **GcaPassLive**: "Pases en Vivo que Lideran a un Gol",
  
  **GcaPassDead**: "Pases Muertos que Lideran a un Gol",
  
  **GcaDrib**: "Regates Exitosos que Lideran a un Gol",
  
  **GcaSh**: "Tiros que Lideran a Otro Gol",
  
  **GcaFld**: "Faltas Dibujadas que Lideran a un Gol",
  
  **GcaDef**: "Acciones Defensivas que Lideran a un Gol",
  
  **Tkl**: "Tackles",
  
  **TklWon**: "Tackles Ganados",
  
  **TklDef3rd**: "Tackles en 1/3 Defensivo",
  
  **TklMid3rd**: "Tackles en 1/3 Medio",
  
  **TklAtt3rd**: "Tackles en 1/3 Ofensivo",
  
  **TklDri**: "Jugadores Tackeados con Regate",
  
  **TklDriAtt**: "Veces Regateado más Número de Tackles",
  
  **TklDri%**: "Porcentaje de Jugadores Regateados",
  
  **TklDriPast**: "Veces Regateado por un Jugador Contrario",
  
  **Blocks**: "Bloqueos",
  
  **BlkSh**: "Bloqueos de Tiros",
  
  **BlkPass**: "Bloqueos de Pases",
  
  **Int**: "Intercepciones",
  
  **Tkl+Int**: "Tackles más Intercepciones",
  
  **Clr**: "Despejes",
  
  **Err**: "Errores que Lideran a un Intento de Tiro del Oponente",
  
  **Touches**: "Toques",
  
  **TouDefPen**: "Toques en Área Penal Defensiva",
  
  **TouDef3rd**: "Toques en 1/3 Defensivo",
  
  **TouMid3rd**: "Toques en 1/3 Medio",
  
  **TouAtt3rd**: "Toques en 1/3 Ofensivo",
  
  **TouAttPen**: "Toques en Área Penal Ofensiva",
  
  **TouLive**: "Toques en Juego",
  
  **ToAtt**: "Intentos de Regate",
  
  **ToSuc**: "Regates Exitosos",
  
  **ToSuc%**: "Porcentaje de Regates Exitosos",
  
  **ToTkl**: "Veces Tackled Durante un Intento de Regate",
  
  **ToTkl%**: "Porcentaje de Veces Tackled Durante un Intento de Regate",
  
  **Carries**: "Controles de Balón con los Pies",
  
  **CarTotDist**: "Distancia Total de Control de Balón con los Pies",
  
  **CarPrgDist**: "Distancia Total de Progreso de Control de Balón con los Pies",
  
  **CarProg**: "Controles de Balón que Avanzan hacia el Gol del Oponente",
  
  **Car3rd**: "Controles de Balón en el 1/3 más Cercano al Gol",
  
  **CPA**: "Controles de Balón en el Área de 18 yardas",
  
  **CarMis**: "Intentos Fallidos de Control de Balón",
  
  **CarDis**: "Pérdidas de Balón Después de Ser Tackled por un Jugador Contrario",
  
  **Rec**: "Número de veces que un jugador recibió un pase",
  
  **RecProg**: "Pases Completados que Avanzan hacia el Gol del Oponente",
  
  **CrdY**: "Tarjetas Amarillas",
  
  **CrdR**: "Tarjetas Rojas",
  
  **2CrdY**: "Segunda Tarjeta Amarilla",
  
  **Fls**: "Faltas Cometidas",
  
  **Fld**: "Faltas Provocadas",
  
  **Off**: "Fuera de Juego",
  
  **Crs**: "Centros",
  
  **TklW**: "Tackles en los que el Equipo del Tackler Ganó Posesión del Balón",
  
  **PKwon**: "Penales Ganados",
  
  **PKcon**: "Penales Concedidos",
  
  **OG**: "Autogoles",
  
  **Recov**: "Recuperaciones de Balones Suelto",
  
  **AerWon**: "Duelos Aéreos Ganados",
  
  **AerLost**: "Duelos Aéreos Perdidos",
  
  **AerWon%**: "Porcentaje de Duelos Aéreos Ganados"
