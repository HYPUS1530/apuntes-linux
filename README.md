ls- consultar archivos
ls -la : consulta archivos, su tipo, bytes y si esta oculto
cat : para leer los archivos " usar ./ para los . y -- así evitar errores"
find: buscar un archivo en el servidor [find / -type f -user nombre_usuario -group nombre_grupo -size 1033c ! -executable 2>/dev/null], [2>/dev/null], oculta los errores de permiso denegado.
grep: buscar un dato en cualquier archivo de texto plano ; grep "palabra" [nombre archivo]
sort: permite organizar los datos , si quiero eliminar los valores repetidos se puede hacer ; sort [nombre] | uniq -u 
strings: extrae secuencias de texto legible, se puede usar con un pipe y grep para filtrar caracteres
base64: se puede decodificar de base64 a legible como;  base64 -d [archivo]
uniq -u : elimina los repetidos y deja una sola copia , siempre y cuando el archivo este organizado
Pipes: las tuberías permiten hace operaciones anidadas entre otras, como ejemplo esta el codigo
sort[nombre] | uniq -u , el simbolo " | "es una tuberia
