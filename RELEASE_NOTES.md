# MRmallak 4.0.4

Los planes ya tienen permisos diferentes:

- Básico: crear y editar proyectos propios, exportar informes.
- Plus: todo lo anterior y unirse como lector.
- Premium: todo lo anterior y compartir por enlace o QR.

La lectura compartida recibe cambios por eventos, sin descargar la misma curva cada 15 segundos. Las ediciones se agrupan durante 1,5 segundos; los borradores inválidos permanecen locales. La conexión se pausa en segundo plano y recupera la última revisión al volver. Se mantiene un pequeño tráfico de control; el consumo real de batería depende del teléfono y la red. No requiere Google Drive ni otra cuenta. Los lectores no modifican el original.

Android 10 o superior. APK firmado con el mismo certificado de las ediciones release anteriores. Conserva un respaldo JSON antes de cambiar de edición; el APK de pruebas tiene una firma diferente.

Límites de sincronización: 60 KB por trabajo, 10 enlaces por propietario y caducidad de lectura tras 7 días sin actualizar. La copia local permanece disponible ante fallos de red.
