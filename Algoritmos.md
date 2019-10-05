**Algoritmos desarrollados**

getURL(std::string url):

Este método de parsear el html, encontrar el url de la imagen de la película y lo retorna. Este método funciona gracias a la lectura del csv que busca en cada línea que termina en un salto de línea, obteniendo cada valor de esa línea hasta que se lee una coma, así es como se obtiene el url.

download(std::string url, int num):

Este método se encarga de descargar imágenes apartir de un URL y guardarlas en una carpeta.