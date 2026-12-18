# Jarvey para Windows

Distribución oficial de instaladores y avisos de actualización de Jarvey.

## Descargar

[Descargar Jarvey 1.0.32 para Windows](https://github.com/JarveyM/Jarvey-Releases/releases/download/v1.0.32/Jarvey-Setup-1.0.32-win-x64.exe?download=1)

[Notas de la versión 1.0.32](https://github.com/JarveyM/Jarvey-Releases/releases/tag/v1.0.32) · [Todas las versiones](https://github.com/JarveyM/Jarvey-Releases/releases)

Jarvey 1.0.32 está disponible en los canales estable y de pruebas. Permite generar incidencias desde una selección de interferencias, continuar con Jarvey minimizado y completar pines e imágenes pendientes al volver a sincronizar. El doble clic en una incidencia de interferencia selecciona los dos objetos cuando están disponibles.

## Actualizar

- Se requiere Windows 10 21H1 o Windows 11 de 64 bits. El complemento opcional funciona con Revit 2026.5 o posterior dentro de la serie 2026.
- A partir de 1.0.0-rc.2, abre **Ayuda → Buscar actualizaciones** o espera el aviso automático de Jarvey. En versiones anteriores, instala manualmente una vez.
- Termina de sincronizar, guarda tu trabajo y cierra Revit antes de instalar. El instalador conserva tus proyectos locales, la bandeja de entrada y las preferencias.
- Si el instalador indica que Jarvey sigue abierto, cancela la instalación, termina la sincronización y cierra Jarvey normalmente. Espera unos segundos y vuelve a ejecutar el instalador descargado. No hace falta desinstalar ni borrar los proyectos.

Se conserva la identificación por GUID de los parámetros compartidos introducida en 1.0.24. Si faltan esos identificadores en publicaciones antiguas, vuelve a publicar los modelos con el complemento actualizado. Para usar la identidad unificada en condiciones numéricas antiguas, vuelve a elegir la propiedad.

## Canales

El canal estable usa `updates/stable.xml` para versiones de uso general. El canal de prueba usa `updates/preview.xml` y también puede ofrecer versiones candidatas. Puedes cambiar de canal desde **Ayuda**. El cambio se aplica al reiniciar Jarvey.

## Verificación

Jarvey verifica la firma Ed25519 de las actualizaciones antes de ejecutarlas con esta clave pública.

```text
keA1/LvkCxnAlfdGawTwVuUJG079Y2/c7XnWKBdYuuU=
```

Cada versión incluye su SHA-256 y su firma Ed25519. El instalador 1.0.32 carece de certificado Windows Authenticode, por lo que Windows puede mostrar «Editor desconocido» y pedir permisos de administrador. No compartas contraseñas ni claves para instalar Jarvey.
