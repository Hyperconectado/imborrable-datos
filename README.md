# Imborrable: trinos recuperados de la cuenta borrada de @omarbula

Datos en bruto, sin limpiar, de los trinos de la cuenta de X @omarbula
(Omar Bula Escobar, designado canciller de Colombia el 8 de julio de 2026),
recuperados de las copias guardadas en Internet Archive (Wayback Machine)
mediante su interfaz pública CDX.

Buscador público: https://imborrable.pages.dev

## Archivos
- trinos_omarbula.db.gz: base SQLite completa. Tabla `trinos` (un trino por fila)
  y tabla `originales` (JSON o HTML original comprimido de cada trino, como evidencia).
- trinos_omarbula.json.gz: todos los trinos con sus campos, en JSON.
- trinos_omarbula_texto.csv.gz: los mismos datos en tabla CSV.
- SHA256SUMS.txt: huellas SHA-256 para verificar la integridad de los archivos.

## Campos principales
tweet_id, fecha_publicacion (UTC), texto, tipo (propio / retuit / respuesta / cita),
ref_autor y texto_original_rt (trino retuiteado o citado), menciones, hashtags,
enlaces, url_wayback (copia en Internet Archive), fecha_captura, digest_ia
(SHA-1 de Internet Archive) y sha256 (huella calculada al recuperar el trino).

## Cobertura y limitaciones
- 117.996 trinos procesados; 115.548 con texto.
- Casi todos son de julio de 2024 a octubre de 2026. Las copias de 2013 a 2022
  no fueron recuperadas. El último trino archivado es del 5 de octubre de 2026.
- Solo está lo que Internet Archive guardó: que algo no aparezca no prueba que
  no se haya publicado.
- Las fechas están en UTC (en el buscador se muestran en hora de Colombia, UTC-5).
- Un retuit es un texto de otra cuenta que el titular decidió difundir; no es
  una frase de su autoría.

## Derechos
La compilación se publica con fines periodísticos y de interés público.
El texto de cada trino pertenece a su autor.

Contacto: hyperconectado@proton.me
