# CHISPA
Generador de ingredientes para dibujo absurdo, ridículo, grotesco y macabro.

## Publicación
1. Crea un repositorio público llamado `chispa` en GitHub.
2. Extrae el ZIP y sube todos los archivos directamente a la raíz de la rama `main` (no subas el ZIP ni una carpeta exterior).
3. En Settings > Pages selecciona Deploy from a branch, main, /(root), Save.
4. Abre https://omogalag.github.io/chispa/ si tu usuario es omogalag.

## Uso
Elige un modo. Usa + y − para seleccionar entre cero y cuatro términos por categoría. Bloquea una categoría con el candado y regenera las demás. Cada modo salvo Caos pondera los términos etiquetados 7:1, conservando los demás para contrastes. El historial guarda hasta 100 generaciones completas. Favoritos e historial son locales al navegador. No hay servidor ni API. La instalación y uso sin conexión requieren un navegador compatible y una primera visita con internet. Para probar localmente usa `python -m http.server 8000` desde esta carpeta y abre http://localhost:8000/ (no abras el HTML directamente).

## Banco
`palabras.json` contiene 100 términos únicos por categoría. Las etiquetas son una primera curaduría editorial. Se reemplazó «verduguillo» por «bufón» para mantener la categoría de personajes. Si editas el banco, conserva la estructura JSON y actualiza la versión CACHE en sw.js al publicar cambios.
