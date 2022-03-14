# SPRINT 1
## 1. Introducción

Nombre de la compañía: Koice

Grupo: Juan José García García, Laura Pérez Gómez, Antonio Castro Corona, Laura Morales Caro

Roles tecnológicos (Backend, Frontend y Testing):

- Juan José García: Backend
- Laura Pérez: Testing
- Laura Morales: Frontend
- Antonio: Frontend

## 2. Motivación y objetivos

Queremos crear un asistente por voz para la aplicación Kodi. En cuanto a los objetivos, queremos controlar mediante un asistente de voz las funciones del software de Kodi. Como subobjetivos podemos encontrar los siguientes:
- Prevenir los errores de comandos por voz
- Usabilidad 
- Garantizar la eficiencia en la ejecución

## 3. Casos de uso
Este asistente de voz tiene diferentes usos, hemos puesto 3 como ejemplos.
- ¿Cuántas películas tengo?
- Ordenar en función de diferentes parámetros
- Búsqueda de películas por nombre

![alt text](https://github.com/Lauris26/isi-Koice/blob/main/recursos/casosUso.jpeg?raw=true "Casos de uso")

## 4. TAM, SAM y perfil del cliente
- Perfil cliente: Gente que quiere más comodidad a la hora de organizar su contenido de entretenimiento (películas y series).
- TAM: El total de personas que tienen un rango de edad entre 10 y 64 en la población española es 33.910.812. Según las últimas estadísticas un 83% de los españoles tienen ordenador por tanto esto nos dejaría un total de 28.145.974 de personas objetivo para nuestro TAM.


|      Rango Edad  | Numero de personas |
|:-----------:|:-----------:|
|10-14     | 2.526.140		|
|15-19 |2.417.918		       | 
|20-24		 | 2.382.448     |    
|25-29		 | 2.548.736    |    
|30-34		 | 2.786.314     |    
|35-39		 | 3.250.538    | 
|40-44     | 3.923.707		|
|45-49 |3.945.845		       | 
|50-54		 | 3.699.275     |    
|55-59		 | 3.422.655    |    
|60-64		 | 3.007.236     |    
|Total	 | 33.910.812     | 

- SAM: Actualmente hay un total de 6.200.000 usuarios activos de Netlix en España un total de 4.000.000 y uno de 3.798.000 en Disney+ y Movistar+ respectivamente y 2.667.000 y 1.754.000 en Amazon Prime Video y HBO Max y 1.600.000 de Vodafone TV junto con Orange TV con 642.000. Esto nos da un total de 20.661.000 contando con que un gran porcentaje de estas personas tienen varias o todas las plataformas podemos predecir que aproximadamente un 55% de esas personas podrían usar nuestra aplicación esto nos da un total de 11.363.000 para nuestro SAM.

## 5. Business model canvas y customer journey
### Business model canvas
Estructura de costes
- Coste: 1455 euros (alquiler Amazon Web Services)

![alt text](https://github.com/Lauris26/isi-Koice/blob/main/recursos/canvas.jpeg?raw=true "Business model canvas")

*Tras unos meses de funcionamiento en local y obtener más masa monetaria

![alt text](https://github.com/Lauris26/isi-Koice/blob/main/recursos/AWS.jpeg?raw=true "Amazon Web Services")

### Customer journey
- Descubrimiento: El cliente se entera de la existencia de esta aplicación gracias a un primer momento por el boca a boca o por las redes sociales.
- Consideración: El cliente podrá obtener información sobre el servicio gratuito de esta aplicación además de la información sobre el uso de los comandos de voz a usar en ella, para poder comprobar la comodidad que se publicita.
- Descarga: El cliente podrá obtener nuestra aplicación desde la página web de la empresa, durante la descarga el usuario podrá ver clips publicitarios del uso de nuestra aplicación para que se familiarice con ella antes del uso.
- Servicio: El cliente desde nuestra aplicación podrá obtener información sobre las películas y series que más le interesan, una lista de sus películas y series favoritas las cuales se descargará y consultar las películas y series por su género para poder comenzar una nueva según su género favorito. Además, en caso de algún fallo o duda el cliente podrá contactar con nosotros a través del correo electrónico o desde un teléfono de empresa para informar de incidencias a la hora de la descarga o uso.
- Recomendaciones: El cliente nos podrá recomendar en redes sociales.
- Fidelidad: El cliente se mantendrá con nosotros por la gran variedad de opciones que podrá realizar con la comodidad de únicamente unos comandos de voz.


## 6.KPIs & OKR
- KPIs: descargas de la aplicación
- KPIs: clicks anuncios desde la web
- KPIs: donaciones
- KPIs: visitas en la web
- KPIs: descargas del addon del Marketplace de Kodi
- KPIs: número usuarios se registran menos los que se dan de baja (usuarios activos)


- OKR: Número de usuarios registrados: 3.000
- OKR: Número de personas que visita la página: 100.000
- OKR: Número de personas que se descarga la aplicación: 3.000


# SPRINT 2

## 1. Contrato mercantil de alcance del proyecto
[Enlace](https://github.com/Lauris26/isi-Koice/blob/main/recursos/contrato-prestacion-servicios.pdf)
## 2. Arquitectura global detallada
![alt text](https://github.com/Lauris26/isi-Koice/blob/main/recursos/DiagramadeClases.png?raw=true "Diagrama")

## 3. Tecnologías a usar
En este proyecto vamos a utilizar las siguientes tecnologías:
- Para la parte del backend, vamos a utilizar la API públicas de la aplicación Kodi con la librería kodipydent de Python junto con la implementación de rhasspy que se comunica por medio de get y post con el servidor el cual también estará implementado en Python a través del marco de trabajo Flask.
- Para el caso del frontend, utilizaremos el marco Bootstrap de javascript, html y css y una implementación de la api de imdb en javascript.
- Para la realización del mockup hemos utilizado la herramienta de generación de prototipos Figma. 

## 4. Interfaces y estructuras de datos
La estructura de datos usada será Json para todas las API tanto para las públicas utilizadas como para la comunicación entre el backend y el frontend.
Las interfaces usadas son las siguientes.
my_kodi.VideoLibrary.GetMovies()
my_kodi.VideoLibrary.GetTVShows()
my_kodi.VideoLibrary.GetMovieDetails()
my_kodi.Player.Open()
my_kodi.Application.SetVolume()
my_kodi.Player.PlayPause()
my_kodi.Player.Stop()

## Prototipos/test tecnologías individuales
Instancio Kodi y le pido los métodos de obtener los métodos de videolibrary.getmovies(), player.playpause.


## 5. Pruebas conceptos
[Enlace](https://github.com/Lauris26/isi-Koice/tree/main/pruebasConcepto)

## 6. Mockup de GUI y user experience
[Enlace Figma](https://www.figma.com/file/ZweFjjtq1f7fCcefL5Lgn5/Koice?node-id=2%3A0)


![alt text](https://github.com/Lauris26/isi-Koice/blob/main/recursos/UserExperience%20-%20Vista%20Ordenador.PNG?raw=true "User Experience - Vista Ordenador")
![alt text](https://github.com/Lauris26/isi-Koice/blob/main/recursos/UserExperience%20-%20Vista%20movil.PNG?raw=true "User Experience - Vista movil")


