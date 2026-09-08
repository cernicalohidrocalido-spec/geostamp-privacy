Política de Privacidad de Cámara GeoEstampa
Versión: 2026.05
Fecha de vigencia: 6 de mayo de 2026
Desarrollador: Chrysaetos Soluciones Ambientales
Contacto: flozanor@yahoo.com

1. Introducción
Cámara GeoEstampa es una aplicación de captura fotográfica con estampado de datos de geolocalización, diseñada para trabajo de campo profesional. Esta política describe cómo se recopilan, usan y protegen los datos del usuario.
Cámara GeoEstampa está diseñada con un principio fundamental: tus datos son tuyos. La aplicación funciona completamente sin conexión a internet (offline-first) y no transmite información personal a servidores externos.

2. Datos que la aplicación procesa
2.1 Datos de ubicación GPS

La aplicación accede a las coordenadas GPS del dispositivo (latitud, longitud, altitud y precisión) para estampar la ubicación en las fotografías.
Estos datos se procesan localmente en tu dispositivo y nunca se transmiten a servidores externos.
La ubicación se obtiene únicamente cuando la aplicación está en uso activo en primer plano.

2.2 Fotografías

Las fotografías se capturan a través de la cámara del dispositivo y se guardan en la galería local.
El estampado de datos (sello con coordenadas, fecha, hora y demás campos) se realiza localmente en el dispositivo.
Las imágenes no se suben a ningún servidor ni se comparten sin la acción explícita del usuario.

2.3 Bitácora de capturas

La aplicación mantiene una bitácora local con los registros de cada captura realizada, incluyendo coordenadas, fecha, hora, altitud y código de sello.
Esta bitácora se almacena exclusivamente en el almacenamiento interno del dispositivo.

2.4 Archivos de exportación

El usuario puede exportar la bitácora en formatos CSV, KML y GeoJSON.
Estos archivos se generan y guardan localmente. Su distribución posterior es decisión exclusiva del usuario.

2.5 Preferencias y configuración

Los ajustes de la aplicación (plantilla de sello, colores, formato de coordenadas, idioma, etc.) se guardan localmente usando SharedPreferences del dispositivo.
Ninguna preferencia del usuario se sincroniza con servidores externos.


3. Datos que la aplicación NO recopila
Cámara GeoEstampa no recopila, almacena ni transmite ninguno de los siguientes datos:

Nombre, correo electrónico ni información de identificación personal.
Identificadores de dispositivo (IMEI, Android ID, etc.).
Datos de uso, telemetría ni estadísticas de comportamiento.
Información de contactos, calendario ni otras apps instaladas.
Datos biométricos de ningún tipo.
Información de pago (los pagos se gestionan por canales externos).


4. Permisos del sistema requeridos
La aplicación solicita los siguientes permisos, exclusivamente para las funciones descritas:
PermisoUsoCAMERACapturar fotografíasACCESS_FINE_LOCATIONObtener coordenadas GPS precisas para el selloACCESS_COARSE_LOCATIONRespaldo cuando el GPS fino no está disponibleREAD_MEDIA_IMAGESSeleccionar fotos existentes de la galería para estamparWRITE_EXTERNAL_STORAGEGuardar fotografías estampadas en la galeríaINTERNETSincronización de hora NTP (verificación de timestamp) y geocodificación de direcciónFOREGROUND_SERVICEMantener el servicio de GPS activo mientras la cámara está en uso
El permiso de internet se usa únicamente para:

Consultar servidores NTP públicos (pool.ntp.org) para verificar la hora del sello.
Realizar geocodificación inversa (convertir coordenadas en dirección) usando el servicio del sistema operativo.

No se usa para enviar datos del usuario a terceros.

5. Compartir y terceros
5.1 Sin publicidad
Cámara GeoEstampa no contiene anuncios de ningún tipo. No está integrado con ninguna red publicitaria.
5.2 Sin SDKs de terceros de analítica
La aplicación no incluye SDKs de Facebook, Google Analytics, Firebase Analytics, Crashlytics ni ningún otro servicio de análisis de comportamiento del usuario.
5.3 Geocodificación
La conversión de coordenadas a dirección (nombre de calle, colonia, ciudad) utiliza el servicio de geocodificación del sistema operativo Android, que puede hacer consultas a los servidores de Google. Esta funcionalidad está sujeta a la política de privacidad de Google. La app no envía ningún identificador del usuario junto con estas consultas.
5.4 NTP
La verificación de hora usa servidores NTP públicos del pool pool.ntp.org. Solo se envía una consulta de tiempo estándar, sin ningún dato del usuario.

6. Almacenamiento y seguridad de datos

Todos los datos generados por la aplicación se almacenan localmente en el dispositivo del usuario.
No existe ningún servidor de Cámara GeoEstampa que almacene datos de usuarios.
La seguridad de los datos locales depende de la seguridad del propio dispositivo (pantalla de bloqueo, cifrado del dispositivo, etc.).
Al desinstalar la aplicación, todos los datos de configuración se eliminan automáticamente. Las fotografías guardadas en la galería permanecen hasta que el usuario las elimine manualmente.


7. Eliminación de datos
El usuario puede eliminar todos los datos de la aplicación en cualquier momento:

Bitácora completa: Ajustes → Privacidad y datos → Eliminar bitácora y datos locales.
Fotografías: Desde la galería del dispositivo.
Toda la configuración: Desinstalando la aplicación.


8. Usuarios menores de edad
Cámara GeoEstampa está diseñada para uso profesional y académico por personas adultas. No está dirigida a menores de 13 años. No recopilamos conscientemente datos de menores de edad.

9. Cambios a esta política
Cualquier actualización a esta política de privacidad se reflejará en la versión publicada dentro de la aplicación y en la tienda de aplicaciones. La fecha de vigencia se actualizará con cada revisión. El uso continuado de la aplicación después de una actualización constituye la aceptación de los cambios.

10. Contacto
Si tienes preguntas, comentarios o solicitudes relacionadas con esta política de privacidad o el manejo de tus datos, puedes contactarnos en:
Chrysaetos Soluciones Ambientales
Biólogo Luis Felipe Lozano Román
📧 flozanor@yahoo.com

Esta política de privacidad fue redactada para cumplir con los requisitos de publicación en Google Play Store y App Store, así como con los principios generales del Reglamento General de Protección de Datos (GDPR) de la Unión Europea y la Ley Federal de Protección de Datos Personales en Posesión de los Particulares (LFPDPPP) de México.
