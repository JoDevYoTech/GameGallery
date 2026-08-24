# Contribuir a GameGallery

GameGallery se desarrolla como software libre bajo la licencia MIT. Al contribuir, aceptas que tu aportación se distribuya bajo esa misma licencia.

## Versionado

- La rama principal es `main` y debe mantenerse utilizable.
- Las versiones publicadas siguen Semantic Versioning: `MAJOR.MINOR.PATCH`.
- Mientras el producto sea inestable se usarán versiones `0.x.y`.
- Cada versión se etiqueta como `vMAJOR.MINOR.PATCH` y debe incluir sus cambios en `CHANGELOG.md`.
- Los cambios todavía no publicados se registran bajo `Unreleased`.

## Commits

- Cada commit debe representar un cambio coherente y revisable.
- El mensaje debe ser breve, imperativo y describir el resultado.
- No se deben incluir credenciales, tokens, bases de datos personales ni configuraciones reales de los launchers.
- Los fixtures procedentes del equipo de prueba deben anonimizarse antes de añadirse al repositorio.

## Cierre de sesión

Al finalizar cada sesión de trabajo:

1. Revisar `git status` y el diff completo.
2. Ejecutar las pruebas, validaciones y formateadores disponibles.
3. Actualizar `README.md`, documentación y `CHANGELOG.md` si corresponde.
4. Confirmar que no hay secretos, datos personales ni fixtures sin anonimizar.
5. Crear un commit únicamente con los cambios de la sesión.
6. Subir la rama a GitHub si las comprobaciones pasan y el remoto está configurado.
7. Informar claramente si no se pudo probar, confirmar o subir algún cambio.

No se forzarán subidas, no se omitirán hooks y no se publicarán cambios rotos solo para cumplir el cierre de sesión.
