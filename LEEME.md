# Mi Estudio v0.5.3

Aplicación personal independiente, inspirada en la organización semanal de WOL. No es material oficial.

Consulta CHANGELOG.md o Biblioteca > Historial de versiones para revisar los cambios.

La biblioteca se actualiza automáticamente o desde Buscar actualizaciones. Aumentar revision en reuniones corregidas y conservar IDs. No publicar notas privadas ni publicaciones originales. Respaldos JSON sin cifrar.

21 semanas indexadas. Semana del 4 al 10 de enero de 2027: preparación piloto ampliada, pendiente de verificación de preguntas oficiales, referencias, imágenes y duración de asignaciones. No marcar como lista hasta completar la revisión.

La interfaz permite plegar preguntas y secciones, expandir o contraer toda la reunión y distinguir elementos preparados en verde. Las preferencias de plegado se guardan localmente; la impresión incluye el contenido plegado de los elementos filtrados.

La semana piloto tiene preguntas cotejadas con los RTF, enlaces oficiales y comentarios revisados. No se han incorporado imágenes originales ni verificado la duración mediante ensayo; no marcar como lista todavía.

Formato: pregunta, asignación o contexto, texto bíblico y referencias mediante resources, seguidos de la preparación personal. Campos songs y readings. No almacenar ni incrustar ilustraciones o música; enlazar a fuentes oficiales. Los recursos externos requieren Internet.

El botón Copiar conserva su ubicación original debajo del comentario, junto a Editar.

Cada pregunta tiene un encabezado alternado azul/lila según su posición original. La perla oficial usa ámbar. Al preparar un elemento, el verde prevalece. No se modifica la ubicación de los controles.

Multimedia: songs[].placement admite opening, section:ID o closing; songs[].mediaPage apunta a una página oficial con el reproductor de origen. Secciones e ítems pueden contener media: [{title,url}] con enlaces oficiales, o meeting.media con placement opening, section:ID, item:SECCION:ITEM o closing. Reproductor local temporal HTML5 mediante archivos elegidos por el usuario; sin subir, almacenar ni obtener automáticamente archivos de JW.ORG. Al cerrar el desplegable se pausa; al redibujar la vista se libera la URL temporal. El navegador determina los formatos compatibles.

Actualización multimedia: audioUrl y videoUrl permiten cargar MP3/MP4 desde enlaces públicos oficiales verificados mediante una solicitud del usuario y reproducirlos localmente con URL temporal. No se alojan archivos ni se usa proxy; si CORS/red impide la carga, se ofrece JW.ORG o archivo local. La sección Tesoros conserva su orden oficial y todos sus IDs.

Actualización de la aplicación: botón ↻ en la cabecera o Biblioteca > Actualizar aplicación. Consulta version.json directamente en red, solicita actualización del service worker y recarga. No modifica la clave de datos personales. Mantener APP_VERSION, version.json, caché del service worker, etiqueta del pie de página e historial sincronizados en todas las publicaciones futuras. No cambiar el formato ni borrar datos locales. Las ediciones no guardadas impiden la recarga.

Calendario en Biblioteca: cada semana conserva publication.vmc y publication.at con status published, url oficial, verifiedOn y kind regular/special. No confundir publicación oficial con estudio preparado. ready exige contenido completo y revisado; pilot se muestra En revisión. No convertir progreso local en estado editorial. El calendario usa los estados de la biblioteca y enlaces de fuentes oficiales. APP_UPDATED y version.json.date se actualizan al publicar. No mostrar cantidades de reuniones incorporadas.

Los MP3 oficiales se reproducen con audio.src directo, sin fetch ni Blob previo. No se guardan en el repositorio. El video conserva su método de carga anterior. La reproducción depende de la disponibilidad del servidor oficial y del navegador; en caso de error, usar los accesos oficiales. No confundir mostrar el reproductor con confirmar reproducción efectiva.

Desde v0.4.10 ambos formatos oficiales usan la reproducción nativa directa. El método previo de fetch para video queda reemplazado. Se muestra el código de error de HTMLMediaElement y se mantiene la alternativa oficial o local. Actualizar usa appv y refresh en la URL para reducir caché antigua. No se modifica la biblioteca.

Visor de imágenes: resources con kind image y URL directa oficial WOL verificada. Activar una vez para consulta personal en el dispositivo (Biblioteca o tarjeta de imagen). Las miniaturas se cargan desde su fuente; el diálogo se cierra sin navegación. No se almacenan archivos de imágenes en GitHub ni se interceptan en la caché de la app. En caso de bloqueo se mantiene el enlace oficial. No presentar esta función como permiso de redistribución.

Lectura simplificada: Opciones de estudio agrupa controles secundarios. El selector Ir a sección o párrafo abre la sección y el elemento elegido. Los números de párrafo se distinguen de los comentarios originales; la publicación oficial conserva el texto íntegro. Referencias y miniaturas quedan en la asignación. Se mantienen todos los datos personales.

Las referencias de cada ítem admiten resources[].summary, síntesis contextual original de la fuente verificada. El desplegable presenta dicha síntesis, enlace original y Copiar referencia. No republicar párrafos íntegros de publicaciones protegidas. Si falta una síntesis se indica como pendiente. El comentario personal permanece independiente.

Las referencias originales se conservan privadamente en state.exactRefs. Importar desde Biblioteca > Importar referencias originales con formato mi-estudio-exact-refs-v1 y entries: [{week,meeting,section,item,label,text,source}]. La importación no sustituye referencias locales ya guardadas. Copiar referencia usa el texto literal almacenado; se incluye en el respaldo personal. No subir transcripciones de publicaciones a GitHub. Si falta texto exacto, indicarlo y ofrecer el enlace oficial.

Contenido: La Atalaya del 7–13 de diciembre de 2026 preparada a partir de w_S_202610_02.rtf y WOL 2026601. Referencias literales privadas postergadas; no se incorporan transcripciones a GitHub.

Diciembre: los tres artículos restantes tienen comentarios y materiales de apoyo; estado pilot hasta validar medios y completar revisión. Las transcripciones originales se mantienen en un JSON privado.

Activación privada de referencias: paquete AES-256-GCM private-refs-dic-ene.aes.json. La clave se entrega exclusivamente al usuario, nunca se almacena en GitHub. El fragmento #refs=CLAVE permite descifrar e importar localmente y se elimina de la URL al finalizar. En una PWA iOS con almacenamiento separado, usar Biblioteca > Activar referencias privadas y pegar el enlace. No se envía la clave al servidor.

Biblioteca muestra referencias originales realmente guardadas en este dispositivo. Nuevos estudios en revisión: VMC 7–13 dic 2026 y Atalaya 11–17 ene 2027. El paquete privado anterior no se modifica.

0.5.4: Seis Atalayas de enero y febrero en revisión; referencias privadas originales previas preservadas.

0.5.5: La Atalaya hasta el 2 de mayo de 2027 tiene preparación incorporada, pendiente de cierre editorial y multimedia.

0.5.6: todas las reuniones regulares hasta el 2 de mayo de 2027 tienen preparación inicial. No confundir borrador editorial con estudio completo; verificar el material original y multimedia.

0.5.7: pregunta, párrafo original visible y comentario sugerido en ese orden. Los textos originales se leen localmente; si faltan, se indica el estado sin sustituirlos por síntesis.
