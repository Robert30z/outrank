# Fuentes del sitio

| Archivo | Familia | Uso | Peso |
|---|---|---|---|
| `worksans-var.woff2` | Work Sans Variable | Todo el sitio | 100 a 900 |

**Es variable**: un solo archivo cubre todos los pesos, y pesa **40 KB**.

## Por que esta y no otra

Es la misma fuente de la marca. Las 33 tarjetas de Instagram que genera
`generar-posts.js` usan Work Sans, y el sitio tiene que ser la misma marca que
los perfiles. Si aqui se cambia la fuente, hay que cambiarla alla tambien.

Una sola familia para titular y cuerpo normalmente se ve a ajuste de fabrica.
Aqui no, porque los dos roles se tratan distinto: el display va en peso 600 con
el tracking cerrado (-.03em) y los rotulos van en mayusculas con el tracking
muy abierto (.22em). El eje variable hace la separacion, no una segunda fuente.

## Auto-hospedada, sin CDN

Se sirve desde el mismo dominio. No hay peticion a terceros, no se puede caer,
y no hay nada que pedirle permiso a nadie para cargar.

## De donde salio

Del `.ttf` variable de la marca, en
`HQ\OUTRANK\marca\direccion-c\fuente\WorkSans-var.ttf` (353 KB).

Se recorto a los caracteres que el sitio usa (latin + acentos del espanol +
comillas, guiones y simbolos) y se comprimio a woff2. **De 353 KB a 40 KB, y el
eje de peso 100-900 sigue vivo.** Para rehacerlo:

    python -m fontTools.subset WorkSans-var.ttf ^
      --output-file=worksans-var.woff2 --flavor=woff2 ^
      --layout-features="kern,liga,calt,tnum" ^
      --unicodes="U+0000-00FF,U+0131,U+0152-0153,U+02BB-02BC,U+02C6,U+02DA,U+02DC,U+2013-2014,U+2018-201A,U+201C-201E,U+2020-2022,U+2026,U+2030,U+2039-203A,U+2044,U+2060,U+20AC,U+2122,U+2191,U+2193,U+2212,U+2215,U+FEFF,U+FFFD"

Hace falta `pip install fonttools brotli`.

⚠️ **`tnum` no se puede quitar del recorte**: la tira de datos, los precios y la
nota del informe usan `font-variant-numeric: tabular-nums` para que las cifras
no bailen. Sin esa caracteristica la regla no hace nada y no da error.

## Licencia

SIL Open Font License 1.1, copia completa en `LICENSE-WorkSans.txt`. Se puede
usar y auto-hospedar. No se puede vender por separado y hay que conservar el
aviso de copyright, cosa que ese archivo hace.
