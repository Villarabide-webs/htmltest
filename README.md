 CHULETA DE COMANDOS HTML + CÓMO ABRIR HTML DESDE TERMINAL (macOS)

Cómo abrir un archivo HTML desde la terminal en Mac:
1. Entra en la carpeta donde está tu archivo:
cd ruta/de/tu/carpeta

Ejemplo:
cd ~/html-boilerplate

2. Abre el archivo HTML en el navegador:
open index.html

----------------------------------------

COMANDOS HTML BÁSICOS

1. Crear un párrafo:
<p>Este es un párrafo.</p>

2. Encabezados (títulos):
<h1>Título principal</h1>
<h2>Subtítulo</h2>
<h3>Sección</h3>
<h4>Subsección</h4>
<h5>Título menor</h5>
<h6>El título más pequeño</h6>

3. Texto en negrita (importante):
<strong>Texto importante</strong>

4. Texto en cursiva (énfasis):
<em>Texto enfatizado</em>

5. Comentarios HTML:
<!-- Esto es un comentario -->

6. División de contenido:
<div>Contenido de un bloque</div>

7. Separador horizontal:
<hr>

8. Salto de línea:
<br>

9. Enlaces:
<a href="https://google.com">Ir a Google</a>

10. Imágenes:
<img src="imagen.jpg" alt="Descripción de la imagen">

11. Lista ordenada:
<ol>
  <li>Primer ítem</li>
  <li>Segundo ítem</li>
</ol>

12. Lista desordenada:
<ul>
  <li>Ítem 1</li>
  <li>Ítem 2</li>
</ul>

13. Boilerplate HTML básico:
<!DOCTYPE html>
<html lang="es">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mi página</title>
  </head>
  <body>
  </body>
</html>

14. Citas:
<blockquote>Cita larga.</blockquote>
<q>Cita corta.</q>
<cite>Autor</cite>

15. Código y texto preformateado:
<code>console.log("Hola");</code>
<pre>
  Texto preservando espacios
  y saltos de línea.
</pre> 

16 Enlaces y imagenes 
3. Conceptos importantes usados

• <a> → Crear enlaces
• href="" → Destino del enlace
• target="_blank" → Abrir en nueva pestaña
• rel="noreferrer" → Seguridad y privacidad
• Enlaces absolutos → URLs de otros sitios <a href="https://www.google.com" target="_blank" rel="noreferrer">Ir a Google</a>
• Enlaces relativos → Archivos dentro del proyecto<a href="about.html">Contacto</a>//
<a href="./pages/about.html">Ir a About</a> a una subcarpeta pages
<a href="./pages/about.html" target="_blank" rel="noreferrer">Ir a About (nueva pestaña)</a> a nueva pestaña con seguridad
• <img> → Mostrar imágenes <img src="./images/Marian.jpg" width="300" height="300" alt="Marian sonriendo">
• src="" → Ruta de la imagen
• alt="" → Texto alternativo
• width / height → Tamaño recomendado
• ../ → Subir al directorio padre <img src="./images/Marian.jpg" width="300" height="300" alt="Marian sonriendo">


ENLACE SOBRE UNA IMAGEN (click en la imagen)
Desde index.html, clic en la imagen para abrir About:
<a href="./pages/about.html">
    <img src="./images/Marian.jpg" width="200" height="200" alt="Marian">
</a>