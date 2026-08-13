# Fix: Vacaciones desaparecen después de 1-2 segundos

## Problema
El Google Sheet API sobreescribe los datos hardcodeados cuando responde con datos vacíos.

## Solución
Se modificó `loadData()` para que el Sheet solo AGREGUE datos nuevos, no reemplace los hardcodeados.

## Cómo aplicar
1. Sube el archivo `index.html` de esta carpeta al repo: https://github.com/Alfonso-Santillan/vacaciones-qa
2. Haz commit en la rama `main`
3. En 1-2 minutos GitHub Pages se actualiza

## Alternativa rápida (desde GitHub)
1. Ve a https://github.com/Alfonso-Santillan/vacaciones-qa/blob/main/index.html
2. Click en el lápiz (Edit)
3. Busca la función `processRows` y reemplaza según el fix
4. Commit
