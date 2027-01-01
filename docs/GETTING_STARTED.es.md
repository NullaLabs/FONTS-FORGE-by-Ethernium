# FONTS FORGE — Primeros pasos

FONTS FORGE convierte una lámina rasterizada de caracteres en una fuente tipográfica. Puedes utilizar el estudio visual para revisar y corregir las filas de glifos, o compilar de forma repetible mediante una configuración JSON.

## Requisitos

- Python 3.10 o superior.
- Una imagen de muestra con caracteres claramente separados.
- Windows, macOS o Linux con un entorno Python compatible.

Desde la raíz del repositorio, instala el paquete y sus dependencias declaradas:

```bash
python -m pip install --upgrade pip
python -m pip install -e ".[test]"
```

## Abrir el estudio visual

```bash
font-forge studio
```

El estudio se abrirá en el navegador en [http://127.0.0.1:8730](http://127.0.0.1:8730). Si no se abre automáticamente, introduce esa dirección manualmente.

En Windows también puedes ejecutar `INICIAR_FONT_FORGE.bat` desde la carpeta del repositorio.

## Preparar la lámina

Para obtener una detección fiable:

- Utiliza alto contraste entre los caracteres y el fondo.
- Separa los glifos y distribúyelos en filas claras.
- Evita que los caracteres se toquen o se superpongan.
- Mantén un orden de filas coherente.
- Identifica la secuencia exacta de caracteres que representa cada fila.

El estudio actual admite PNG, JPG, WEBP y BMP. Los alfabetos complejos pueden requerir asignaciones explícitas y revisión manual.

## Crear una fuente desde el estudio

1. Arrastra la imagen al área de trabajo.
2. Revisa las filas, los recuadros de glifos y las líneas base detectadas.
3. Introduce la secuencia exacta de caracteres de cada fila.
4. Corrige los límites o las líneas base cuando sea necesario.
5. Define los metadatos de la fuente y genera el resultado.
6. Revisa la vista previa y descarga los archivos.

El estudio guarda la configuración de compilación junto con los resultados. Conserva la imagen original y el JSON para poder reconstruir la fuente posteriormente.

## Compilar desde la terminal

Compilar la configuración incluida de Ethernium Sym:

```bash
font-forge build
```

Compilar una configuración propia:

```bash
font-forge build ruta/a/config.json
```

## Formatos de salida

El compilador puede generar:

- TrueType: `.ttf`
- Web Open Font Format: `.woff`
- Web Open Font Format 2: `.woff2`
- Configuración JSON para reconstrucciones repetibles

Antes de distribuir una fuente, comprueba la cobertura de caracteres, el espaciado, el kerning y el renderizado en las aplicaciones de destino.

## Ejecutar las pruebas

```bash
pytest
```

## Documentación adicional

- [README principal](../README.md)
- [Guía de uso avanzada](../USING_FONT_FORGE.md)
- [Guía de instalación de Ethernium Sym](../INSTALL.html)
- [Changelog](../CHANGELOG.md)
- [Roadmap](../ROADMAP.md)

## Licencia

La licencia actual es personalizada y no equivale a una licencia Open Source aprobada por OSI. Revisa [LICENSE.txt](../LICENSE.txt) antes de utilizar, modificar, redistribuir o integrar el software y los recursos tipográficos en un producto.
