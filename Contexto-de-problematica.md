# Contexto propuesta aplicación de bicicletas

Se plantea la idea de negocio de la aplicación móvil “CycleGroup”, la cual tiene como cometido incentivar el uso de la bicicleta de una persona común, creando grupos, integrándose a grupos y siguiendo el modelo de una red social, donde podrá encontrar personas con sus mismos intereses. Adicionalmente se tiene un perfilamiento, de acuerdo a experiencia, con el cual la segmentación de usuarios y la búsqueda de usuarios en grupos, será más enriquecida; además de dar un impulso de seguir creciendo como ciclista, evolucionar su perfil ante su red social como ciclista experimentado y conseguir diferentes promociones en locales o talleres locales.

Dependiendo de los diferentes segmentos de mercado a enfocar, fueron necesarios la creación de tres tipos de paquetes, traducidos en 1 aplicación con actualizaciones por suscripción, que estará expuesta en las tiendas de descarga de aplicaciones móviles. El primero se enfocará en miembros “amateur” del ciclismo, que quieran emprender en el mundo del ciclismo, con lo cual contarán con una aplicación gratuita que les permitirá integrarse en la red social de ciclismo y en grupos; el segundo se enfocará en miembros deportivos ciclistas, los cuales quieran entrar a competir en torneos, crear torneos entre ellos, ganar recompensas y tener funcionalidades de cálculo de mejores rutas para ciclistas experimentados, para esto deberán contar con la actualización de la aplicación del paquete “Medium”; por último enfocado en un mercado de empresas o personas deportivas, promotoras de productos y servicios de ciclismo, se tiene una actualización a un paquete “Premium”, donde, además de realizar todas las funcionalidades del paquete “Medium”, podrán dar a conocer sus productos mediante promociones, desbloqueables, tras realizar recompensas otros ciclistas dentro del aplicativo, podrán recibir realimentación de comentarios de personas que hayan pasado por sus talleres o locales y podrán publicar publicidad que le llegará a los usuarios a través de diferentes medios.

Entre los requerimientos, para llevar a cabo el proyecto, se identifican los siguientes subsistemas y casos de uso:

* Usuarios

o Registro de usuario: Módulo donde los ciclistas o empresas se registran al sistema, para poder acceder a las diferentes funcionalidades del sistema.

o Asociación de usuarios: Permite invitar y asociar usuarios, como en una red social.

o Edición de perfil: Permite editar datos y adjuntos del perfil del usuario registrado.

o Notificar usuarios asociados cercanos: Notifica qué usuarios registrados, están cerca del usuario autenticado en el sistema.

* Grupos

o Buscar grupo: Permite buscar grupos activos de bicicleta, para poder integrarse.

o Armar grupo: Permite crear un grupo de bicicleta (Con una ruta definida) y enviar invitaciones a usuarios asociados, el cual puede realizarse en el momento de la creación del grupo o posteriormente.

o Armar evento: Permite crear un evento competitivo y enviar invitaciones a usuario, con base en una segmentación de perfilamiento de experiencia de usuario.

o Notificar grupos sugeridos: Dependiendo del nivel de perfilamiento de un usuario, se notifican grupos creados sugeridos para el usuario.

o Buscar evento: Busca un evento deportivo para poder inscribirse.

o Inscribir evento: Crea un evento deportivo y una ruta asociada a éste.

* Rutas

o Calcular rutas preferenciales: Muestra en un mapa, de un punto a otro, la ruta óptima a seguir con base en variables como tráfico, ciclorrutas y ciclovías.

o Guardar rutas preferidas: Almacena destinos predeterminados.

o Localizar talleres: Muestra talleres de bicicletas en el mapa.

o Localizar locales de bicicleta: Muestra locales ventas de productos de ciclismo en el mapa.

* Niveles y recompensas

o Registro de puntaje: Dependiendo de los destinos alcanzados, se adiciona en el perfil experiencia en el perfil de ciclismo.

o Evolución del perfil: A medida que se vaya registrando puntaje en el sistema, se evoluciona el nivel del perfil de ciclismo.

o Retos diarios: Se trazan rutas de ciclismo, con lo cual los usuarios podrán adquirir mayor cantidad de experiencia diariamente y evolucionar el perfil del usuario.

o Agregar promociones por recompensas: Los locales y talleres de ciclismo, pueden adicionar recompensas que se alcanzan en niveles específicos, como promociones en sus servicios y productos.

o Reclamar promociones por recompensas: Al llegar a un nivel específico del perfilamiento de ciclismo, se reclaman recompensas de promociones creadas por talleres y locales.

* Foros y calificaciones

o Calificar usuario: Se califican los diferentes usuarios asociados y usuarios conocidos en grupos.

o Calificar evento: Se califican los eventos recorridos por usuarios que se hayan inscrito y participado.

o Calificar taller:

o Calificar local de bicicleta

o Recibir realimentación

o Postear anuncio