# GameGallery

Launcher unificado de juegos para Linux.

**Estado:** borrador de alcance y producto

**Contexto objetivo:** KDE Plasma sobre CachyOS

**Propósito:** acordar qué problema resuelve el proyecto antes de comprometer tecnología, diseño o integraciones.

GameGallery es software libre publicado bajo la [licencia MIT](LICENSE).

## 1. Visión

Crear una aplicación de escritorio para Linux que reúna en una única biblioteca los juegos **instalados** mediante Steam, Heroic y Lutris. La aplicación permitirá organizarlos con categorías y etiquetas personales, consultar su estado y lanzarlos delegando siempre la ejecución a su plataforma de origen.

No pretende sustituir Steam, Heroic ni Lutris: será una capa personal de biblioteca y organización por encima de ellos.

## 2. Problema que resuelve

Una biblioteca repartida entre varios lanzadores obliga a recordar dónde está cada juego y dificulta organizarla de forma personal. Los filtros de cada plataforma no se comparten, los juegos duplicados confunden y las listas como "pendientes", "jugando" o "cooperativo" terminan dispersas.

La aplicación debe ofrecer una vista coherente de lo ya instalado, sin duplicar instalaciones ni modificar la configuración de los launchers salvo que el usuario lo autorice expresamente en el futuro.

## 3. Objetivo y criterios de éxito

### Objetivo principal

Poder abrir la aplicación y, desde una sola pantalla, ver los juegos instalados de las fuentes compatibles; encontrarlos por búsqueda o filtro; clasificarlos a gusto del usuario; y ejecutarlos con un clic. El MVP cubrirá Steam, Lutris y Heroic/Epic; el resto de servicios de Heroic se incorporará después de validarlo con muestras reales.

### Criterios de éxito del MVP

- Detecta los juegos esperados en el conjunto de fixtures de Steam y Lutris sin mostrar runtimes ni redistribuibles conocidos; los casos de tipo desconocido se señalan para revisión en vez de descartarse.
- Incluye una prueba funcional de Heroic/Epic; GOG y Amazon pasan a V1 hasta disponer de muestras locales representativas.
- Muestra nombre, plataforma de origen y estado de disponibilidad; el arte es opcional en el MVP.
- Permite crear etiquetas, fijarlas como accesos de navegación, marcar favoritos y asignar un estado personal.
- Lanza el juego usando el launcher propietario correspondiente. El MVP no se considera completo hasta validar este flujo en una sesión de escritorio para cada fuente compatible.
- Conserva la organización personal aunque se vuelva a sincronizar la biblioteca.
- No requiere importar manualmente cada juego ni reinstalarlo.

## 4. Alcance inicial

### Incluido

- Biblioteca local de juegos instalados.
- Integraciones de solo lectura con Steam, Heroic y Lutris para descubrir instalaciones.
- Organización local: etiquetas múltiples, categorías, favoritos y estado personal.
- Búsqueda, filtros y ordenación básicos.
- Lanzamiento delegado a Steam, Heroic o Lutris.
- Sincronización manual en el MVP; detección ligera al abrir en V1.
- Carátulas y metadatos enriquecidos, con fuentes locales primero y una API externa gratuita opcional.
- Resolución asistida de duplicados.

### Fuera de alcance, por ahora

- Instalar, actualizar, reparar o desinstalar juegos.
- Gestionar cuentas, credenciales, compras o DRM.
- Reemplazar Wine, Proton, runners, scripts o configuraciones de los launchers.
- Sincronización en la nube o uso desde varios equipos.
- Estadísticas de juego universales y logros unificados.
- Soporte móvil o web.

## 5. Experiencia de usuario deseada

La pantalla principal debe sentirse como una biblioteca personal, no como un panel técnico. Debería incluir:

- Una barra lateral con vistas: **Todos**, **Favoritos**, **Jugando**, **Pendientes**, **Terminados** y etiquetas creadas por el usuario.
- Un buscador visible y filtros por plataforma, etiqueta, estado y disponibilidad.
- Una cuadrícula o lista de juegos con carátula, nombre, plataforma y señales discretas de estado.
- Una ficha del juego con portada, galería de capturas, descripción, géneros, datos editoriales, etiquetas, estado, notas opcionales, origen, ruta detectada y botón **Jugar**.
- Un flujo simple de sincronización: "Actualizar biblioteca", resumen de cambios y revisión de coincidencias dudosas.

La aplicación debe mostrar con transparencia el origen de cada dato. Por ejemplo: "instalado detectado por Steam" frente a "estado Jugando definido por ti".

## 6. Fuentes de juegos y lanzamiento

| Fuente | Datos a detectar inicialmente | Lanzamiento | Observaciones |
| --- | --- | --- | --- |
| Steam | App ID, nombre, ruta de instalación e iconos/cápsulas locales | URI o comando oficial de Steam con App ID | Prioridad alta; se deben filtrar runtimes y redistribuibles. |
| Heroic | Título, servicio de origen, identificador, instalación y arte disponible | Mecanismo/URI documentado por Heroic o comando compatible | Epic en el MVP; GOG y Amazon en V1 tras validar muestras. |
| Lutris | Nombre, slug/ID, ruta, runner y configuración de juego | Comando/URI de Lutris para ejecutar el juego registrado | Prioridad alta; no se debe alterar la configuración del runner. |

El lanzamiento será delegado: la aplicación no abrirá ejecutables del juego directamente salvo una futura función avanzada y explícitamente configurada. Si no puede lanzar un juego, mostrará la causa y ofrecerá abrir el launcher de origen.

Los datos de lanzamiento se almacenarán de forma estructurada (`provider`, identificador y variante de servicio), nunca como comandos libres obtenidos de los archivos importados.

## 7. Organización personal

### Estados propuestos

- Pendiente
- Jugando
- En pausa
- Terminado
- Abandonado

El estado es opcional, editable por el usuario y distinto del estado de instalación.

### Categorías y etiquetas

Las etiquetas son múltiples y libres: por ejemplo, `RPG`, `cooperativo`, `mando`, `corto`, `Steam Deck`, `para rejugar`. En el MVP, una categoría de navegación es simplemente una etiqueta fijada en la barra lateral. Las vistas inteligentes y categorías predefinidas quedan fuera del MVP. No se impondrá una taxonomía de géneros.

También habrá un indicador de **favorito** independiente de las etiquetas y los estados. Todas estas decisiones se guardarán en la base de datos local de la aplicación, no dentro de Steam, Heroic o Lutris.

## 8. Detección y sincronización

1. Al iniciar, la aplicación carga su catálogo local sin bloquearse en una sincronización.
2. En el MVP, el usuario inicia la sincronización manual desde la interfaz.
3. Se incorporan instalaciones nuevas y se actualiza su disponibilidad.
4. Un juego que ya no aparece en el registro del launcher se marca como **no detectado**; no se borra ni pierde su organización.
5. Las modificaciones personales nunca se sobrescriben durante la sincronización.
6. En V1 se podrá ejecutar una sincronización automática ligera por intervalo o cambios detectados.

Cada instalación tendrá uno de estos estados detectados: **disponible** (registrada y ruta accesible), **ruta no disponible** (registrada pero inaccesible), **no detectada** (ya no figura en la fuente) o **estado desconocido** (la fuente falló o no pudo interpretarse). Una descarga parcial no se marcará disponible.

Que una ruta no esté montada se tratará como indisponibilidad temporal. La aplicación no concluirá que un juego fue desinstalado hasta que su launcher deje de registrarlo o el usuario lo confirme.

## 9. Metadatos y carátulas

Prioridad de datos:

1. Datos y arte ya disponibles en el launcher local.
2. Datos confirmados por el usuario.
3. Fuente externa opcional, con caché local y atribución/respeto de sus condiciones de uso.

Para cada juego se manejarán, como mínimo: título mostrado, nombre detectado, plataforma/origen, identificador externo, ruta de instalación, estado de detección, etiquetas, estado personal, favorito y fecha de última sincronización. La carátula es opcional en el MVP.

La aplicación debe permitir corregir manualmente título y carátula cuando una coincidencia automática sea errónea. No debe depender de Internet para abrir la biblioteca o lanzar juegos ya detectados.

### API externa opcional

La interfaz podrá consultar una API gratuita de información de videojuegos para enriquecer la ficha con:

- Portada, fondos y galería de capturas o diapositivas.
- Descripción y géneros.
- Fecha de lanzamiento, desarrollador y distribuidor.
- Plataformas, modos de juego y características disponibles cuando la fuente las proporcione.
- Enlaces oficiales y otros datos editoriales útiles.

La integración se implementará mediante un `MetadataProvider` desacoplado para poder cambiar de servicio sin afectar al catálogo ni a los conectores de los launchers. La fuente concreta se elegirá después de comparar cobertura, calidad, licencia, atribución, límites de uso, estabilidad y condiciones para aplicaciones de escritorio.

Las consultas externas estarán desactivadas hasta que el usuario las autorice, mostrarán qué servicio se usa y se almacenarán en caché. Un fallo, límite de peticiones o ausencia de Internet no impedirá abrir la biblioteca ni lanzar juegos. Las claves de API, si fueran necesarias, se guardarán mediante un mecanismo seguro del escritorio y nunca se incluirán en el código o la base de datos sin protección.

## 10. Gestión de duplicados

Un mismo juego puede estar instalado mediante más de una plataforma, o bien aparecer con nombres distintos. El modelo debe distinguir:

- **Juego canónico:** la entrada de biblioteca que el usuario organiza ("The Witcher 3").
- **Instalación/origen:** cada copia concreta detectada ("Steam", "GOG mediante Heroic", "Lutris").

Las coincidencias automáticas deben ser conservadoras, usando identificadores fiables cuando existan y una combinación de nombre normalizado + metadatos solo como sugerencia. La interfaz ofrecerá:

- "Unir como el mismo juego".
- "Mantener como juegos distintos".
- Elegir instalación predeterminada al pulsar **Jugar**.
- Cambiar o deshacer la decisión posteriormente.

Nunca se eliminará una instalación ni se fusionarán registros de forma irreversible sin confirmación.

Una entrada de Lutris vinculada a Steam mediante `service_id` generará una coincidencia técnica de alta confianza. El MVP puede mostrarla como referencia de lanzamiento asociada, pero no fusionará automáticamente los juegos canónicos; el usuario podrá confirmar o rechazar la sugerencia en V1.

## 11. Requisitos funcionales del producto

Esta lista describe el producto objetivo hasta V1. La sección 14 es la fuente de verdad para decidir qué entra en el MVP.

1. Configurar o detectar rutas de Steam, Heroic y Lutris.
2. Importar y mostrar instalaciones detectadas con su plataforma de origen.
3. Buscar por nombre y filtrar por fuente, instalado/no detectado, etiquetas, estado y favorito.
4. Crear, editar, asignar y eliminar etiquetas sin afectar al juego original.
5. Asignar un estado personal y favorito.
6. Abrir la ficha del juego y lanzar su instalación elegida.
7. Sincronizar manualmente y ver qué se añadió, actualizó o dejó de detectarse.
8. Detectar y permitir resolver posibles duplicados.
9. Editar manualmente metadatos locales y restaurar valores detectados cuando sea oportuno.
10. Exportar e importar, al menos, la organización personal como copia de seguridad legible.

## 12. Requisitos no funcionales

- **Linux primero:** integración apropiada con KDE Plasma, escritorio Linux y rutas configurables; CachyOS será el entorno inicial de prueba, no una dependencia exclusiva.
- **Privacidad:** funcionamiento local por defecto; cualquier consulta externa de metadatos debe ser optativa y visible.
- **Seguridad:** no almacenar contraseñas ni tokens de las plataformas; no ejecutar comandos arbitrarios recibidos desde metadatos.
- **Fiabilidad:** una fuente que falle no debe impedir usar el resto de la biblioteca.
- **Rendimiento:** mostrar el catálogo local en menos de 2 segundos con 2.000 juegos en el equipo de referencia; sincronizar fuera del hilo de interfaz.
- **Resiliencia:** conservar la organización del usuario aunque una plataforma se actualice, cambie de ruta o no esté instalada temporalmente.
- **Accesibilidad:** navegación por teclado, texto legible, iconos con etiquetas y contraste suficiente.
- **Mantenibilidad:** conectores por plataforma aislados, pruebas sobre muestras de archivos reales anonimizadas y registro de errores comprensible.

## 13. Arquitectura preliminar (a validar)

Propuesta inicial, no decisión irreversible:

```text
Interfaz de escritorio
        |
Servicios de biblioteca y sincronización
        |
 +------+---------------+
SteamProvider  HeroicProvider  LutrisProvider
        |
Repositorio local (catálogo, preferencias, caché)
        |
Adaptadores de lanzamiento y MetadataProvider externo
```

Una opción razonable para un primer prototipo es **Python + PySide6/Qt6 + SQLite**: permite una interfaz nativa en KDE/Qt, desarrollo rápido y una base local simple. Antes de fijarla se validarán:

- Acceso estable a los formatos de Steam, Heroic y Lutris.
- Calidad de integración con KDE (temas, portales, apertura de URIs y empaquetado).
- Facilidad de distribuir y actualizar la aplicación en CachyOS/Arch y otras distribuciones.
- Alternativas si el prototipo revela una ventaja clara (por ejemplo, Qt/C++ o Rust + Qt).

Principios que sí deben mantenerse, independientemente del lenguaje: conectores desacoplados, modelo "juego canónico / instalación", base de datos local propia y operaciones de lanzamiento separadas de la importación.

## 14. MVP, V1 y evolución

### MVP: validar el valor central

- Biblioteca local y UI básica.
- Detección de Steam y Lutris; importación funcional de Heroic/Epic como prueba de viabilidad.
- Nombre, origen, instalación, búsqueda y filtros básicos.
- Etiquetas, estado personal y favorito.
- Lanzamiento delegado.
- Sincronización manual y persistencia en SQLite o equivalente local.
- Duplicados como aviso manual, sin fusión automática.
- Categorías de navegación implementadas como etiquetas fijadas; no habrá un segundo sistema de clasificación en el MVP.
- Sin tiempo jugado, notas ni edición de carátulas en el MVP.
- Sin fusión de juegos, copia de seguridad ni edición avanzada de metadatos en el MVP.

**Pregunta que responde:** "¿puedo encontrar, ordenar y lanzar desde una sola biblioteca mis juegos instalados en las fuentes compatibles con el MVP, sin perder control?"

### V1: producto usable diariamente

- Conectores Heroic para GOG y Amazon, sujetos a validar muestras reales, y manejo de rutas configurables.
- Carátulas locales y recuperación externa opcional.
- Fichas enriquecidas con capturas, descripción, géneros y datos editoriales obtenidos mediante una API gratuita seleccionada.
- Ficha de juego más completa, notas personales y elección de instalación predeterminada.
- Reglas de deduplicación asistidas, con deshacer.
- Sincronización automática ligera, historial/resumen de cambios y copias de seguridad de datos personales.
- Empaquetado e instalación documentados para CachyOS/Arch; pruebas básicas en otra distribución KDE.

### Fases futuras posibles

- Colecciones inteligentes ("menos de 10 horas", "cooperativo pendiente", etc.).
- Importación de bibliotecas no instaladas, claramente separadas de la vista principal.
- Tiempo jugado agregado cuando los datos estén disponibles y su significado sea compatible.
- Perfiles, sincronización cifrada opcional o copia en la nube elegida por el usuario.
- Soporte de emuladores u otros launchers mediante nuevos conectores.
- Integración con GameMode, Steam Deck o acciones contextuales, tras validar su utilidad.

## 15. Preguntas abiertas para la siguiente sesión

1. ¿La biblioteca inicial mostrará solo juegos instalados, o también los poseídos pero no instalados en una vista separada?
2. ¿Qué debe ocurrir por defecto cuando el mismo juego está instalado por dos plataformas: pedir siempre, usar una preferida global o recordar por juego?
3. ¿Qué fuente externa de carátulas/metadatos resulta aceptable en términos de calidad, privacidad y licencia?
4. ¿Qué versiones concretas de Heroic y Lutris hay instaladas en el equipo de prueba?
5. ¿Qué regla o fuente local clasificará las aplicaciones de Steam para separar juegos, herramientas y contenido auxiliar?
6. ¿Cuánto tiempo debe conservarse una instalación no detectada antes de sugerir archivarla?

## 16. Investigación local realizada

La primera inspección técnica está documentada en [`docs/investigacion-local.md`](docs/investigacion-local.md). Confirma la viabilidad de leer las tres fuentes y concreta riesgos de filtrado, subfuentes de Heroic y referencias Steam dentro de Lutris.

## 17. Próximo paso recomendado

Construir un importador de consola de solo lectura para Steam y Lutris, más una prueba de Heroic/Epic. Debe producir un modelo normalizado sin escribir todavía en los launchers ni implementar la interfaz. En una sesión de escritorio se validarán aparte los URI/comandos de lanzamiento y se crearán fixtures anonimizados para pruebas automatizadas.

## 18. Desarrollo abierto y versiones

El código se gestiona con Git, usando `main` como rama principal, Semantic Versioning para las publicaciones y `CHANGELOG.md` para registrar cambios. El repositorio se aloja públicamente en GitHub y se distribuye bajo la licencia MIT.

Al final de cada sesión se revisarán cambios y posibles secretos, se ejecutarán las comprobaciones disponibles, se actualizará la documentación cuando corresponda y se creará un commit coherente. Los cambios se subirán a GitHub solo si las verificaciones pasan y el remoto está configurado. El procedimiento completo está en [`CONTRIBUTING.md`](CONTRIBUTING.md).
