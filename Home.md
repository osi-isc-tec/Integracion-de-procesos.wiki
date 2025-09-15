Planteamiento del problema y levantamiento de requerimientos
En la era digital, los usuarios demandan experiencias de búsqueda más rápidas, precisas y personalizadas. Aunque YouTube ofrece un motor de búsqueda avanzado dentro de su plataforma, este carece de una integración sencilla que permita a los usuarios realizar consultas específicas dentro de un sitio web propio y con la posibilidad de controlar el alcance geográfico de los resultados.

Actualmente, muchas páginas web que integran videos desde YouTube solo muestran contenidos generales sin filtros de ubicación, lo que provoca que los usuarios no encuentren información contextualizada a su región o ciudad. Asimismo, no existe en la mayoría de los casos una opción para activar o desactivar la geolocalización de acuerdo con las necesidades individuales, limitando la flexibilidad en la búsqueda de contenido.

Por lo tanto, surge la necesidad de desarrollar una página web interactiva que integre la API de YouTube y que permita al usuario buscar videos dentro del país con base en su ubicación geográfica, ofreciendo además la posibilidad de activar o desactivar este filtro.
Objetivo General

Desarrollar una página web con integración a la API de YouTube que permita realizar búsquedas de videos personalizadas con geolocalización dentro del país o región, brindando la opción de activar o desactivar este filtro según las necesidades del usuario.

Objetivos Específicos
1.	Diseñar la estructura de la página web implementando una interfaz intuitiva, adaptable  y fácil de usar.
2.	Conectar la página con la API de YouTube para obtener resultados dinámicos de búsqueda en tiempo real, utilizando parámetros personalizados.
3.	Incorporar un sistema de geolocalización que filtre los resultados de búsqueda por región, ciudad dentro del país.
4.	Implementar la funcionalidad de activación y desactivación de filtros de geolocalización, permitiendo al usuario alternar entre resultados locales y globales.
5.	Optimizar la visualización de los resultados, mostrando datos relevantes como título del video, miniatura, canal, duración y enlace de reproducción.
6.	Probar y validar el sistema en diferentes navegadores y dispositivos para garantizar su correcto funcionamiento y una experiencia de usuario fluida.

Levantamiento de Requerimientos: API de Sugerencia de Videos por Geolocalización A continuación, se detalla el análisis y la especificación de los requerimientos para el desarrollo de una API que conecte la ubicación de un usuario en Google Maps con sugerencias de videos relevantes de YouTube. 1. Problema a Resolver Actualmente, no existe una forma directa y automatizada para que los usuarios descubran contenido de video en YouTube que sea geográficamente relevante para su ubicación actual o un lugar de interés específico en Google Maps. Los viajeros, exploradores urbanos o personas interesadas en un lugar particular, necesitan una herramienta que les permita encontrar videos (documentales, vlogs de viajes, reseñas, eventos, etc.) directamente relacionados con los lugares que están viendo en un mapa. El objetivo es crear un puente entre la exploración geográfica (Google Maps) y el descubrimiento de contenido audiovisual (YouTube), enriqueciendo la experiencia del usuario al ofrecerle una capa de información contextual y dinámica sobre cualquier punto geográfico.

2. Requerimientos Funcionales (RF) Los requerimientos funcionales describen las acciones y servicios que el sistema debe ser capaz de realizar. 
● RF-01: Recepción de Coordenadas Geográficas. La API debe ser capaz de recibir coordenadas geográficas (latitud y longitud) como entrada principal. 
● RF-02: Búsqueda de Videos en YouTube. La API debe utilizar las coordenadas recibidas para consultar la API de YouTube y buscar videos relevantes. La búsqueda debe considerar: ○ Palabras clave asociadas a la ubicación (nombre de la ciudad, monumento, restaurante, etc.). ○ Videos etiquetados con esa geolocalización. 
● RF-03: Integración con Google Maps API. La API deberá poder usar servicios de Google Maps (como Geocoding API) para traducir las coordenadas en nombres de lugares legibles (ej. "Torre Eiffel, París"), y usar estos nombres para refinar la búsqueda de videos.
 ● RF-04: Filtrado y Categorización de Resultados. La API debe permitir filtrar los resultados de búsqueda por parámetros como: ○ Relevancia. ○ Fecha de publicación (videos recientes primero). ○ Popularidad (número de vistas). ○ Categoría (ej. "Viajes", "Comida", "Historia", "Música").
 ● RF-05: Devolución de Datos Estructurados. La API debe devolver una respuesta en un formato estándar y fácil de consumir (como JSON), conteniendo una lista de videos sugeridos. Cada video en la lista debe incluir:
○ Título del video. ○ URL del video. ○ URL de la miniatura (thumbnail). ○ Nombre del canal. ○ Número de vistas y fecha de publicación. 
● RF-06: Manejo de Búsqueda por Radio. La API debe aceptar un parámetro opcional de radio (ej. 500 metros, 1 kilómetro) para ampliar el área de búsqueda de videos alrededor de las coordenadas proporcionadas. 


3. Requerimientos No Funcionales (RNF) Los requerimientos no funcionales definen las cualidades y restricciones del sistema, asegurando que funcione de manera eficiente y segura. 
● RNF-01: Performance y Latencia. El tiempo de respuesta de la API desde que recibe la petición hasta que devuelve los resultados no debe superar los 800 milisegundos en el 95% de los casos para garantizar una experiencia de usuario fluida.
 ● RNF-02: Disponibilidad. El sistema debe tener una disponibilidad del 99.8%, asegurando que esté operativo y accesible para las aplicaciones cliente en todo momento.
 ● RNF-03: Escalabilidad. La arquitectura de la API debe ser capaz de manejar un aumento en el número de peticiones concurrentes sin degradar el rendimiento. Deberá soportar inicialmente hasta 1,000 peticiones por minuto, con capacidad de escalar horizontalmente. 
● RNF-04: Seguridad. ○ Toda la comunicación entre el cliente y la API debe estar cifrada mediante HTTPS (TLS 1.2 o superior). ○ El acceso a la API debe estar protegido mediante un sistema de claves de API (API Keys) para autenticar y autorizar las peticiones. ○ Se deben implementar medidas para prevenir ataques comunes como inyección de dependencias y Cross-Site Scripting (XSS). 
● RNF-05: Usabilidad (para desarrolladores). La API debe contar con una documentación clara y completa, incluyendo ejemplos de peticiones y respuestas (ej. utilizando Swagger o Postman), para facilitar su integración por parte de los desarrolladores
● RNF-06: Compatibilidad. La API debe seguir los principios RESTful para asegurar la compatibilidad con una amplia gama de clientes HTTP (navegadores web, aplicaciones móviles, otros servidores). ● RNF-07: Manejo de Errores. La API debe devolver códigos de estado HTTP apropiados y mensajes de error claros y descriptivos cuando una petición no pueda ser procesada correctamente (ej. 400 para una petición mal formada, 404 si no se encuentran videos, 500 para errores internos)

