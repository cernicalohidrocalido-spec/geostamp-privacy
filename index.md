Política de Privacidad de Cámara GeoEstampa
Versión: 2026.09
Fecha de vigencia: 8 de septiembre de 2026
Desarrollador: Chrysaetos Soluciones Ambientales
Contacto: flozanor@yahoo.com

1. Introducción
Cámara GeoEstampa es una aplicación de captura fotográfica y de video con estampado de datos de geolocalización, diseñada para trabajo de campo profesional. Esta política describe cómo se recopilan, usan y protegen los datos del usuario.
Cámara GeoEstampa está diseñada con un principio fundamental: tus datos son tuyos. La aplicación funciona completamente sin conexión a internet (offline-first) y no transmite información personal a servidores externos.

2. Datos que la aplicación procesa
2.1 Datos de ubicación GPS

La aplicación accede a las coordenadas GPS del dispositivo (latitud, longitud, altitud y precisión) para estampar la ubicación en las fotografías y videos.
Estos datos se procesan localmente en tu dispositivo y nunca se transmiten a servidores externos.
La ubicación se obtiene únicamente cuando la aplicación está en uso activo en primer plano.

2.2 Fotografías y video

Las fotografías y los videos se capturan a través de la cámara del dispositivo (trasera o frontal) y se guardan en la galería local.
El estampado de datos (sello con coordenadas, fecha, hora, brújula, mapa y demás campos) se realiza localmente en el dispositivo, tanto para fotos como para video.
Las imágenes y videos no se suben a ningún servidor ni se comparten sin la acción explícita del usuario.

2.3 Micrófono y audio

Si grabas un video, el audio capturado por el micrófono se guarda dentro del propio archivo de video, igual que en cualquier cámara nativa. No se almacena ni se transmite por separado.
Si activas el comando de voz para disparar la captura, el reconocimiento de voz se procesa en el dispositivo (a través del servicio de reconocimiento de voz del sistema operativo) únicamente para detectar la palabra clave configurada; el audio no se guarda ni se envía a los servidores de Cámara GeoEstampa.
El comando de voz es una función opcional que puedes activar o desactivar en cualquier momento desde Ajustes.

2.4 Bitácora de capturas

La aplicación mantiene una bitácora local con los registros de cada captura realizada (foto o video), incluyendo coordenadas, fecha, hora, altitud y código de sello.
Esta bitácora se almacena exclusivamente en el almacenamiento interno del dispositivo.

2.5 Archivos de exportación

El usuario puede exportar la bitácora en formatos CSV, KML y GeoJSON.
Estos archivos se generan y guardan localmente. Su distribución posterior es decisión exclusiva del usuario.

2.6 Preferencias y configuración

Los ajustes de la aplicación (plantilla de sello, colores, formato de coordenadas, idioma, etc.) se guardan localmente usando SharedPreferences del dispositivo.
Ninguna preferencia del usuario se sincroniza con servidores externos.


3. Datos que la aplicación NO recopila
Cámara GeoEstampa no recopila, almacena ni transmite ninguno de los siguientes datos:

Nombre, correo electrónico ni información de identificación personal.
Identificadores de dispositivo (IMEI, Android ID, etc.).
Datos de uso, telemetría ni estadísticas de comportamiento.
Información de contactos, calendario ni otras apps instaladas.
Datos biométricos de ningún tipo.
Grabaciones de audio o de voz fuera del video capturado o del reconocimiento de voz en el dispositivo descrito en la sección 2.3.
Información de pago (los pagos se gestionan por canales externos).


4. Llamadas de red opcionales
Estas funciones son completamente opcionales y se pueden desactivar desde Ajustes. Ninguna de ellas envía tus fotos, videos, ni otros datos personales a servidores de Cámara GeoEstampa (la app no tiene servidor propio):

Clima: si activas el campo de clima en el sello, se consulta el servicio meteorológico público Open-Meteo enviando únicamente las coordenadas necesarias para obtener el reporte del clima en ese punto.
Hora exacta (NTP): se consulta un servidor NTP público (pool.ntp.org) para verificar la hora del dispositivo y sellar la captura con hora confiable.
Mapa: si activas el mapa en vivo o el mapa dentro del sello, se descargan mosaicos de mapa desde servidores públicos de OpenStreetMap.
Geocodificación inversa: la conversión de coordenadas a dirección (calle, colonia, ciudad) utiliza el servicio de geocodificación del sistema operativo, que puede consultar servidores de Google sujeto a la política de privacidad de Google. La app no envía ningún identificador del usuario junto con estas consultas.

Si no hay conexión a internet, la aplicación sigue funcionando en modo offline-first sin estas funciones opcionales.

5. Permisos del sistema requeridos
La aplicación solicita los siguientes permisos, exclusivamente para las funciones descritas:
PermisoUsoCAMERACapturar fotografías y videoRECORD_AUDIOGrabar el audio del video y procesar el comando de voz opcionalACCESS_FINE_LOCATIONObtener coordenadas GPS precisas para el selloACCESS_COARSE_LOCATIONRespaldo cuando el GPS fino no está disponibleREAD_MEDIA_IMAGESSeleccionar fotos existentes de la galería para estamparWRITE_EXTERNAL_STORAGEGuardar fotografías y videos estampados en la galeríaINTERNETSincronización de hora NTP (verificación de timestamp), geocodificación de dirección, clima y mosaicos de mapa (todas opcionales)FOREGROUND_SERVICEMantener el servicio de GPS activo mientras la cámara está en uso
El permiso de internet se usa únicamente para las llamadas de red opcionales descritas en la sección 4. No se usa para enviar datos del usuario a terceros.

6. Compartir y terceros
6.1 Sin publicidad
Cámara GeoEstampa no contiene anuncios de ningún tipo. No está integrado con ninguna red publicitaria.
6.2 Sin SDKs de terceros de analítica
La aplicación no incluye SDKs de Facebook, Google Analytics, Firebase Analytics, Crashlytics ni ningún otro servicio de análisis de comportamiento del usuario.
6.3 Geocodificación
La conversión de coordenadas a dirección (nombre de calle, colonia, ciudad) utiliza el servicio de geocodificación del sistema operativo Android, que puede hacer consultas a los servidores de Google. Esta funcionalidad está sujeta a la política de privacidad de Google. La app no envía ningún identificador del usuario junto con estas consultas.
6.4 NTP
La verificación de hora usa servidores NTP públicos del pool pool.ntp.org. Solo se envía una consulta de tiempo estándar, sin ningún dato del usuario.
6.5 Clima y mapa
El clima usa el servicio público Open-Meteo y el mapa usa mosaicos públicos de OpenStreetMap. Ambos son servicios de terceros consultados directamente desde tu dispositivo, sin pasar por servidores de Cámara GeoEstampa, y sin enviar identificadores personales.

7. Almacenamiento y seguridad de datos

Todos los datos generados por la aplicación (fotos, videos, bitácora, exportaciones y preferencias) se almacenan localmente en el dispositivo del usuario.
No existe ningún servidor de Cámara GeoEstampa que almacene datos de usuarios.
La seguridad de los datos locales depende de la seguridad del propio dispositivo (pantalla de bloqueo, cifrado del dispositivo, etc.).
Al desinstalar la aplicación, todos los datos de configuración se eliminan automáticamente. Las fotografías y videos guardados en la galería permanecen hasta que el usuario los elimine manualmente.


8. Eliminación de datos
El usuario puede eliminar todos los datos de la aplicación en cualquier momento:

Bitácora completa: Ajustes → Privacidad y datos → Eliminar bitácora y datos locales.
Fotografías y videos: Desde la galería del dispositivo.
Toda la configuración: Desinstalando la aplicación.


9. Usuarios menores de edad
Cámara GeoEstampa está diseñada para uso profesional y académico por personas adultas. No está dirigida a menores de 13 años. No recopilamos conscientemente datos de menores de edad.

10. Cambios a esta política
Cualquier actualización a esta política de privacidad se reflejará en la versión publicada dentro de la aplicación y en la tienda de aplicaciones. La fecha de vigencia se actualizará con cada revisión. El uso continuado de la aplicación después de una actualización constituye la aceptación de los cambios.

11. Contacto
Si tienes preguntas, comentarios o solicitudes relacionadas con esta política de privacidad o el manejo de tus datos, puedes contactarnos en:
Chrysaetos Soluciones Ambientales
Biólogo Luis Felipe Lozano Román
📧 flozanor@yahoo.com

Esta política de privacidad fue redactada para cumplir con los requisitos de publicación en Google Play Store y App Store, así como con los principios generales del Reglamento General de Protección de Datos (GDPR) de la Unión Europea y la Ley Federal de Protección de Datos Personales en Posesión de los Particulares (LFPDPPP) de México.
