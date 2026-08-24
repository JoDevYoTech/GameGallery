# Investigación técnica local

**Fecha:** 2026-08-24

**Entorno observado:** CachyOS/KDE del equipo de prueba

**Alcance:** inspección de solo lectura; no se modificó ningún launcher.

## Resumen

Los tres launchers dejan datos locales suficientes para construir un primer importador. Steam y Lutris ofrecen la ruta más clara para el MVP. Heroic también es viable, pero cada tienda usa un inventario distinto y debe tratarse como varios adaptadores bajo un mismo proveedor.

La sesión de desarrollo puede leer los datos del usuario, pero no expone los binarios del sistema ni la biblioteca montada en `/games`. Por ello se verificaron formatos y registros, pero quedan pendientes las pruebas reales de comandos de lanzamiento y la comprobación de existencia de instalaciones alojadas en `/games`.

## Steam

### Ubicaciones observadas

- Raíz: `~/.local/share/Steam`.
- Bibliotecas: `~/.local/share/Steam/steamapps/libraryfolders.vdf`.
- Manifiestos: `<biblioteca>/steamapps/appmanifest_<appid>.acf`.
- Contenido: `<biblioteca>/steamapps/common/<installdir>`.

`libraryfolders.vdf` enumera una biblioteca interna y otra en `/games/Libraries/Steam`. Cada biblioteca incluye un mapa de App IDs. Los manifiestos ACF aportan al menos `appid`, `name`, `installdir`, `StateFlags`, `SizeOnDisk`, `LastUpdated` y `LastPlayed`.

### Implicaciones

- La detección debe comenzar por `libraryfolders.vdf` y resolver los manifiestos dentro de cada biblioteca.
- No todo manifiesto representa un juego. En la muestra aparecen Steam Linux Runtime y Steamworks Common Redistributables; el importador necesita una clasificación o lista de exclusión conservadora.
- `LastPlayed` no equivale a tiempo jugado. El tiempo total, si se incorpora, requiere otra fuente y queda fuera del MVP.
- La ruta detectada se obtiene combinando la biblioteca, `steamapps/common` e `installdir`; debe normalizarse sin exigir que esté montada durante cada arranque.

### Lanzamiento por validar

- URI candidata: `steam://rungameid/<appid>`.
- Alternativa de proceso: cliente Steam con la URI anterior.

La prueba real queda pendiente porque el binario no está disponible dentro de esta sesión aislada.

## Heroic

### Ubicaciones observadas

- Configuración: `~/.config/heroic`.
- Epic/Legendary: `legendaryConfig/legendary/installed.json`.
- GOG: `gogdlConfig/heroic_gogdl/`.
- Amazon/Nile: `nile_config/nile/installed.json`.
- Ajustes por juego: `GamesConfig/<id>.json`.
- Arte local: `icons/` e `images-cache/`.

La muestra de Epic contiene `app_name`, `title`, `install_path`, `install_size`, `platform`, `executable`, `version` y banderas de estado. `GamesConfig` añade runner, prefijo Wine y opciones de ejecución, pero no debe usarse para construir comandos arbitrarios.

### Implicaciones

- Heroic debe modelarse como un proveedor con subfuentes `epic`, `gog` y `amazon`.
- El inventario de cada subfuente debe tener un lector independiente y tolerante a archivos ausentes.
- Para el MVP basta con Epic/Legendary si es la única muestra real disponible; GOG y Amazon no deben declararse completos sin fixtures instalados.
- Los archivos de usuario, cookies y credenciales quedan explícitamente fuera del área de lectura del conector.

### Lanzamiento por validar

El URI y la sintaxis CLI exactos deben comprobarse con la versión instalada de Heroic. GameGallery solo deberá construir argumentos a partir de proveedor e ID validados, nunca ejecutar campos importados como una línea de comandos.

## Lutris

### Ubicaciones observadas

- Catálogo: `~/.local/share/lutris/pga.db`.
- Configuración por juego: `~/.local/share/lutris/games/<configpath>.yml`.
- Arte: `~/.local/share/lutris/banners` y `~/.local/share/lutris/coverart`.
- Runners: `~/.local/share/lutris/runners`.

La tabla `games` de SQLite contiene, entre otros, `id`, `name`, `slug`, `platform`, `runner`, `directory`, `installed`, `configpath`, `playtime`, `service` y `service_id`. Los YAML son heterogéneos: un juego Wine puede incluir ejecutable, prefijo y tareas del instalador, mientras una entrada Steam puede contener únicamente su App ID.

### Implicaciones

- `pga.db` debe ser la fuente primaria del catálogo; el YAML es información complementaria.
- `installed = 1` indica que Lutris la considera instalada, pero la disponibilidad requiere además que su ruta sea accesible; si no puede comprobarse, queda en estado desconocido o con ruta no disponible.
- Los YAML deben tratarse como datos no confiables y nunca como comandos para ejecutar directamente.
- Lutris puede registrar juegos cuyo servicio real es Steam (`service = steam`, `service_id = <appid>`). Esas filas son referencias al mismo App ID, no necesariamente instalaciones nuevas. La sincronización debe proponer el enlace técnico y conservar que Lutris también puede iniciarlas, sin fusionar automáticamente juegos canónicos.

### Lanzamiento por validar

- URI candidata por slug: `lutris:rungame/<slug>`.
- URI candidata por ID local: `lutris:rungameid/<id>`.

Se debe confirmar cuál permanece estable en la versión instalada antes de fijar el adaptador.

## Modelo mínimo recomendado

### Juego

- `id` interno estable generado por GameGallery y nunca derivado del nombre o la ruta.
- Título detectado y título personalizado opcional.
- Estado personal, favorito y notas opcionales.
- Relación persistente con una o más instalaciones; una instalación no detectada conserva esta relación.

### Instalación

- `id` interno estable.
- `provider`: `steam`, `heroic` o `lutris`.
- `service`: por ejemplo `steam`, `epic`, `gog`, `amazon` o `lutris`.
- `external_id` y clave única `(provider, service, external_id)`.
- Nombre, ruta detectada, disponibilidad y fecha de última detección.
- Datos de lanzamiento estructurados y validados, no un comando libre.
- Referencia opcional a otra instalación cuando Lutris representa un juego de Steam.

Los datos personales pertenecen al juego; los datos detectados y de lanzamiento pertenecen a la instalación. Una sincronización actualiza estos últimos sin reemplazar ediciones personales.

Unir juegos canónicos será una operación explícita y reversible: se conserva un ID principal, se reasignan las instalaciones y se registra el ID absorbido para poder deshacer o restaurar copias. Separarlos crea un nuevo ID interno sin cambiar la identidad externa de cada instalación.

## Riesgos y pruebas necesarias

1. Probar comandos reales de lanzamiento con los tres clientes desde una sesión de escritorio.
2. Recopilar muestras anonimizadas de Steam en bibliotecas secundarias y con estados de descarga parcial.
3. Obtener muestras Heroic de GOG y Amazon antes de prometer soporte completo.
4. Verificar cambios de esquema en varias versiones de Lutris y Heroic.
5. Definir cómo excluir herramientas, runtimes, demos y redistribuibles de Steam sin ocultar juegos válidos.
6. Comprobar comportamiento cuando `/games` no está montado: debe marcarse temporalmente no disponible, no desinstalado de forma definitiva.
7. Comparar APIs gratuitas de videojuegos por cobertura, licencia, atribución, límites, disponibilidad de portadas y capturas, y facilidad de emparejamiento mediante IDs o títulos.

## Investigación pendiente de metadatos externos

La API externa no debe formar parte de los conectores Steam, Heroic o Lutris. Un `MetadataProvider` recibirá una identidad normalizada del juego, devolverá candidatos y permitirá que el usuario confirme coincidencias dudosas. Los resultados aceptados se almacenarán con el identificador externo, la fuente, la fecha de consulta y los requisitos de atribución.

Antes de elegir proveedor se preparará una comparación reproducible con una muestra de juegos de las tres fuentes. Como mínimo se medirá:

- Porcentaje de coincidencias correctas por identificador y por título.
- Disponibilidad y resolución de portadas, fondos y capturas.
- Cobertura de descripción, géneros, fechas, desarrollador, distribuidor y plataformas.
- Límites de peticiones, necesidad de clave y condiciones de uso comercial o no comercial.
- Requisitos de atribución, persistencia de imágenes y redistribución de la caché.
- Calidad de los resultados para ediciones, remasters y títulos con nombres similares.

La elección se mantendrá abierta hasta completar esta prueba. Así se evita acoplar el modelo y la interfaz a una API que después limite la distribución de GameGallery.

## Decisión recomendada

Mantener **Python + PySide6 + SQLite** para el prototipo. La investigación no revela una limitación que justifique cambiar de tecnología: Python dispone de parsers VDF/YAML/JSON y SQLite, mientras Qt encaja con KDE. La decisión debe reevaluarse después de un importador de consola de solo lectura y una prueba de empaquetado, no antes.
