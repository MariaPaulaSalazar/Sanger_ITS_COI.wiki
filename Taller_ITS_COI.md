# Taller Sanger_ITS_COI
## Ensamblaje y consenso de las secuencias :wrench:
Para este taller se usaron 48 secuencias pertenecientes a los genes ITS (Espaciador Transcrito Interno) y COI (citocromo c oxidasa I) teniendo tanto la secuencia forward como reverse de cada una se realizó un consenso (filtrando aquellas con una muy baja calidad). Las secuencias consenso se pueden descargar [acá para ITS](https://github.com/MariaPaulaSalazar/Sanger_ITS_COI/blob/master/ITS.zip) y [acá para COI](https://github.com/MariaPaulaSalazar/Sanger_ITS_COI/blob/master/COI.zip).

## BLAST y alineamiento :chart_with_upwards_trend:
Una vez obtenidas las secuencias consenso se realizó un [BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi
) con algunas de ellas para encontrar outgroups reiterativos en cada uno de los dos genes y sus secuencias fasta se añadieron a las demás obtenidas anteriormente separando ITS y COI y de esa manera poder realizar dos alineamientos para generar los árboles filogenéticos.
###
Para este alineamiento se usaron dos tipos de algoritmo para alineamientos múltiples, CLUSTAL y MUSCLE, estos variaron en el porcentaje de emparejado y de columnas idénticas del alineamiento, siendo estos mayores en MUSCLE que en CLUSTAL, esto se pudo deber a que CLUSTAL implementa un algoritmo iterativo donde los errores que se pueden producir al comienzo del proceso de alineamiento no suelen ser corregidos después, pero es más rápido y funciona para alineamientos de cualquier tamaño, por otro lado, MUSCLE implementa un algoritmo progresivo lo que permite que las columnas que se van alineando se re-optimicen durante todo el proceso y sirve para alineamientos medianos o grandes.

## Filogenia y árboles filogenéticos :trident:
Para realizar la filogenia se uso la aplicación [IQTREE](http://www.iqtree.org/)  por medio del siguiente código para Windows:
`bin\iqtree -s <nombre del archivo>`
Luego se utilizó [FigTree](https://github.com/rambaut/figtree/releases) para la visualización e interpretación de los árboles.
###
La siguiente imagen es el árbol resultante del alineamiento de las secuencias del gen ITS por medio del logaritmo MUSCLE [PDF aquí](https://github.com/MariaPaulaSalazar/Sanger_ITS_COI/blob/master/Alineamiento_Muscle_ITS.fasta.treefile.pdf), como se observa los outgroups no quedaron externos a las secuencias, esto se podría deber a un alto grado de conservación de este gen lo que no permitiría diferenciar entre los outgroups y nuestras muestras.
![Árbol Muscle ITS](https://github.com/MariaPaulaSalazar/Sanger_ITS_COI/blob/master/Alineamiento_Muscle_ITS.fasta.treefile.png)

En la siguiente imagen, por otro lado, se observa el árbol resultante del alineamiento de las secuencias COI por medio del logaritmo MUSCLE [PDF aquí](https://github.com/MariaPaulaSalazar/Sanger_ITS_COI/blob/master/Alineamiento_Muscle_COI.fasta.treefile.pdf), los outgroups si quedaron externos a las secuencias lo que nos permite identificar dos grupos monofiléticos, uno de las muestras y otro de los outgroups.
![Árbol Muscle COI](https://github.com/MariaPaulaSalazar/Sanger_ITS_COI/blob/master/Alineamiento_Muscle_COI.fasta.treefile.png)
### Referencias
[Which multiple alignment algorithm should I use?](https://support.geneious.com/hc/en-us/articles/227535188-Which-multiple-alignment-algorithm-should-I-use-
)
### 
[Diferencias entre MUSCLE y CLUSTAL](https://www.researchgate.net/post/What_is_the_difference_between_MUSCLE_and_CLUSTALW_in_aligning_amino_acid_sequences
)
