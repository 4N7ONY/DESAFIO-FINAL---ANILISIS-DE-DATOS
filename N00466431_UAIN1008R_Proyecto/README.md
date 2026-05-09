# Dashboard Analítico Multisectorial: Telecomunicaciones en Perú
Este es el repositorio de nuestro proyecto para el curso de Análisis de Datos en la UPN. Somos el Grupo 10 y acá subimos todo el trabajo que hicimos para analizar la infraestructura y calidad de los servicios de telecomunicaciones en el país.

De qué trata el proyecto
Básicamente, agarramos varios datasets de datos abiertos del Estado (específicamente de OSIPTEL y la PCM) para ver qué tan bien o mal están operando las empresas de telecomunicaciones. Limpiamos toda esa data, que la verdad venía con varios problemas y formatos raros, y armamos un dashboard para visualizar dónde hay más reclamos, cómo va la cobertura y qué zonas están más desatendidas.

Herramientas que usamos
Para la extracción y limpieza de datos (todo el proceso ETL) usamos Python puro en Google Colab, apoyándonos bastante en las librerías pandas y numpy. Para validar que nuestro modelo relacional funcionara bien, simulamos consultas con sqlite3. Las pruebas estadísticas las sacamos con scipy, y finalmente todo el apartado visual lo montamos en un dashboard interactivo.


# Equipo de Desarrollo
1. Fernández Vigo, Sergio Esteban

2. Malca Chilon, Antony

3. Herrera Cajaleon, Jhoan Alejandro

4. Plasencia Sánchez, Jefferson Pierre