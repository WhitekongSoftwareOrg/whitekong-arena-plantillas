# Formato y compatibilidad del catálogo

## CAT-V1 · Distribuciones en metros

**Formato vigente · Documentado el 22 de diciembre de 2026.** Cada diseño es un JSON de tipo `whitekong.arena.layout`, versión 1 y unidades `m`. Incluye nombre, dimensiones y objetos con identificador de recurso, posición, rotación y escala. Los modelos se cargan en el juego. Así el diseño puede reutilizarse en espacios distintos.

## CAT-RAIZ · Publicación para el lector de Arena 210

**Vigente para esta versión del lector.** El juego lee los JSON de la raíz de `main`. Guarda allí los diseños que deban aparecer en el visor. El lector admite hasta 64 archivos, hasta 128 KiB por JSON, nombres de diseño de 1 a 96 caracteres y de 1 a 160 objetos por diseño. Comprueba también que el juego disponga de los recursos usados.

Para una revisión de formato, indica qué lectores pueden usarla y comprueba que las plantillas anteriores se siguen abriendo. Registra cada publicación en la [bitácora](bitacora.md).
