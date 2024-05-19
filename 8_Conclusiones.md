## 8. Conclusiones

### 8.1 Backend

El backend del proyecto se centra en la creación de una API utilizando Flask, un framework ligero y flexible de Python. Esta API actúa como intermediaria entre los modelos de machine learning y la interfaz de usuario, proporcionando una forma eficiente de gestionar las solicitudes de predicción y devolver los resultados en formato JSON. Utilizando datasets de Kaggle, se desarrollaron modelos de regresión lineal, clasificación y clustering empleando bibliotecas como Scikit-learn, pandas y numpy. Estos modelos fueron integrados en rutas de la API que permiten recibir datos, procesarlos y generar predicciones que son consumidas por el frontend.

### 8.2 Frontend

El frontend del proyecto se desarrolló en Angular, proporcionando una interfaz de usuario interactiva que se comunica con la API de Flask para obtener predicciones. A través de un diseño web responsive, se garantiza una experiencia de usuario optimizada tanto en dispositivos móviles como en ordenadores. El servicio Angular consume la API, enviando datos y recibiendo predicciones en formato JSON, las cuales son presentadas de manera intuitiva en la interfaz. Esto permite a los usuarios interactuar con los modelos de machine learning y visualizar los resultados de las predicciones de manera clara y comprensible.

### 8.3 Conclusión General

El proyecto desarrollado combina múltiples tecnologías modernas para crear una herramienta completa y robusta que permite predecir diversos aspectos del rendimiento de los jugadores de fútbol. A través del uso de datasets obtenidos de Kaggle, se han creado modelos de machine learning utilizando bibliotecas como Scikit-learn, pandas y numpy. La implementación de una API mediante Flask facilita la integración de estos modelos con una interfaz de usuario interactiva desarrollada en Angular, permitiendo que los usuarios finales puedan acceder fácilmente a las predicciones y analizarlas de manera intuitiva.

Este enfoque integral no solo demuestra la aplicabilidad de técnicas de machine learning en el análisis deportivo, sino que también proporciona una experiencia de usuario optimizada gracias a un diseño web responsive y amigable. La combinación de herramientas de análisis de datos, desarrollo web y machine learning crea una solución integral que tiene el potencial de ser utilizada en diversos contextos dentro del mundo del deporte. La experiencia obtenida a través de este proceso es inestimable para quienes buscan especializarse en el análisis de datos deportivos y el desarrollo de tecnologías avanzadas para mejorar el rendimiento en el fútbol.
