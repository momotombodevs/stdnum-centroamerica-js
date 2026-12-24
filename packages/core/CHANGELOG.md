# Changelog

## [Unreleased]

## [0.1.1] - 2026-12-24

### Corregido
- `mrz.td1`, `mrz.td2` y `mrz.td3` aceptan una fecha de nacimiento conocida solo en parte, con `<<` en el año, el mes o el día que falta (`7408<<`), como dice ICAO Doc 9303-3, 4.8; antes solo admitían la fecha completa o toda desconocida. `parse()` la devuelve tal como aparece, así que `birthDate` puede traer `<<`: compruébelo antes de convertirla en una fecha.

## [0.1.0] - 2026-11-05

Primera versión publicada.

### Agregado
- 18 documentos: `gt.nit`, `gt.dpi`, `sv.dui`, `sv.nit`, `sv.nrc`, `hn.identidad`, `hn.rtn`, `ni.cedula`, `ni.ruc`, `cr.cedula_fisica`, `cr.cedula_juridica`, `cr.dimex`, `cr.nite`, `pa.cedula`, `pa.ruc`, `mrz.td1`, `mrz.td2` y `mrz.td3`.
- `Registry` con `make`, `validate`, `isValid`, `generate`, `parse`, `keys`, `describe` y `register`; los errores de uso lanzan `InvalidArgumentError`, las opciones son un objeto (`{ strictLetter: true }`) y el tipo de `make()` y `parse()` depende de la clave.
- ESM y CommonJS con tipos para cada uno, sin dependencias ni APIs de Node; un archivo por módulo para que los bundlers eliminen los documentos que no se usan.
