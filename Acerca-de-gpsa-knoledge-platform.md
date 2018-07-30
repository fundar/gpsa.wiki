.
.
.
.
.
.
.


## Tell your Story  ##

En esta sección aparecen los testimonios de casos de éxito al rededor del globo. Para ello se vale de una proyección Mollweide la cual es muy exacta en expresar las áreas reales de los países y destaca los que pertenecen al cono sur.

El código que se encarga del funcionamiento del mapa se encuentra en
* /wp-content/themes/wplms/functions.php
* /wp-content/themes/wplms/assets/js/map_d3.js
* /wp-content/themes/wplms/testmap-page.php

Las librerias usadas son
* /wp-content/themes/wplms/assets/js/libs/d3.min.js
* /wp-content/themes/wplms/assets/js/libs/topojson.v1.min.js
* /wp-content/themes/wplms/assets/js/data/world-topo.json.packed (como fuente para el mapa)

#### function.php
En este archivo se registra las acciones *wp_ajax_search_stories_by_country* y *wp_ajax_nopriv_search_stories_by_country* para hacer rerferencia a la función ajax que se encarga de colocar los videos en los paises.

La función usada es *function search_stories_by_country_callback* y devuelve los resultados de la búsqueda en una lista formateada.

#### map_d3.js
Este archivo contiene 3 funciones principales: setup que prepara las variables básicas de d3, draw que toma el svg contenido en world-topo.min.json y le asigna los métodos de interacción y search_stories_by_country que se comunica con él método de *function.php* y crea animaciones con los datos devueltos.

#### testmap-page.php
Finalmente en este archivo se integran todos los componentes y se agregan algunas funciones para mejorar la presentación.
