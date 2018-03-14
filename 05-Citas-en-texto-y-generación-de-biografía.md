# Gestores de referencias

Existen muchos gestores de referencias, como **EndNote**, **Refworks**, **Zotero**, **Mendeley**. Muchos de ellos están listos para utilizar en editores comunes de texto. Casi todos manejan rutinas de compatibilidad, porque cada programa guarda sus archivos de una manera específica.

Uno de los archivos comunes a todas estas plataformas, es un archivo `.bib`, que funciona con **Latex** (BibTeX, o BibLaTeX).  Este archivo funciona muy bien con **R Markdown**, y es el que usaremos por defecto en el curso.

Casi todos estos gestores pueden generar referencias en `.bib`; pero, **Mendeley** es especialmente útil, ya que nos permite copiar un documento bibliográfico con este formato en pocos pasos. Por esto, vamos a utilizar [**Mendeley**](https://www.mendeley.com/) en el curso.

## Configurar el Mendeley

Lo primero que hacemos es añadir una **Clave de autor**. Esta es una palabra que identifica una referencia bibliográfica. Usaremos esta palabra como un *gancho* para que en nuestro PDF, o documento final, nos quede una cita formateada según la revista que escojamos.

Para ello abrimos **Mendeley**, y vamos a `Tools-->Options`. Escogemos la pestaña *Document Details*, y para cada tipo de documento, nos aseguramos de que el campo de *Citation Key* esté marcado.

![Configuración de *Citation Key*](https://github.com/dawidh15/dinPob/blob/master/figuras/MendeleyCitatioKey.png)

Posteriormente, ubicamos la pestaña *BibTeX*, y marcamos la opción 'Escape Latex special characters'. Podemos sincronizar nuestros documentos, carpetas o toda la base de datos de referencias bibliográficas con BibTeX, si habilitamos la opción que se muestra en la Figura 2.

![Configuración de BibTeX](https://github.com/dawidh15/dinPob/blob/master/figuras/MendeleyBibTeX.png)

Esto es la configuración que haremos en Mendeley.

## El archivo `.bib`

Al abrir un nuevo proyecto en **RStudio**, crearemos un nuevo archivo de texto. Para ello vamos a `File-->New File-->Text File`.  Le pondremos el nombre que queramos, **pero debemos cambiar manualmente la extensión del archivo**. Para ello, vamos a `Save As` y escribimos el nombre del archivo con la extensión `.bib`. Por ejemplo:  `mi_bibliografia.bib`

Una vez creado el archivo `.bib`, podemos ir a Mendeley, y escoger las referencias que queremos citar. Para ello ubicamos el puntero sobre la cita, damos click derecho y copiamos la referencia como un archivo de **BibTeX**, y la pegamos en el archivo que recién hemos creado. 

![Copiar una cita como *BibTeX*](https://github.com/dawidh15/dinPob/blob/master/figuras/MendeleyCopyAs.png)


Las referencias en un archivo `.bib` se ven así:

***

```
@book{dataManagmentBES,
abstract = {An overview of data management, from planning through to checklists and best practices to ensure adequate documentation and safe storage.},
address = {London, UK},
author = {{British Ecological Society}},
editor = {Harrison, Kate},
file = {:C$\backslash$:/Drive/LIbros/Publ{\_}Data-Management-Booklet{\_}MUY BUENO.pdf:pdf},
keywords = {data management,guide,metadata,overview},
pages = {1--36},
publisher = {British Ecological Society},
title = {{A Guide to Data Management in Ecology and Evolution}},
url = {http://www.britishecologicalsociety.org/publications/journals/},
year = {2014}
}


@book{reprodCodeBES,
abstract = {The way we do science is changing — data are getting bigger, analyses are getting more complex, and governments, funding agencies and the scientific method itself demand more transparency and accountability in research. One way to deal with these changes is to make our research more reproducible, especially our code. Although most of us now write code to perform our analyses, it is often not very reproducible. We have all come back to a piece of work we have not looked at for a while and had no idea what our code was doing or which of the many "final{\_} analysis" scripts truly was the final analysis! Unfortunately, the number of tools for reproducibility and all the jargon can leave new users feeling overwhelmed, with no idea how to start making their code more reproducible. So, we have put together this guide to help.},
address = {London, UK},
author = {Croucher, Mike and Graham, Laura and James, Tamora and Krystalli, Anna and Michonneau, Francois},
booktitle = {BES Guides to Better Science},
editor = {Cooper, Natalie and Hsing, Pen-Yuan},
file = {:C$\backslash$:/Drive/LIbros/Guide to reproducible Code{\_}MUY BUENO.pdf:pdf},
pages = {1--42},
publisher = {British Ecological Society},
title = {{A guide to reproducible code in ecology and evolution}},
year = {2017}
}

```
***

Algunas tienen más detalle que otras. Pero esta es la estructura típica. En el ejemplo anterior vemos dos referencias. Siempre empiezan precedidas de una `@`. Después de ésta, viene el tipo de referencia (libro, artículo, reporte, etc.).  Luego, entre llaves (`{}`) está todo el cuerpo del archivo.  Vemos que **en la primer línea, justo al lado de la llave izquierda, se encuentra la Clave de Autor**.

El último paso es añadir una línea a nuestro encabezado YAML, en el archivo **R Markdown**. Esta línea debe decir `bibliography: <mi_archivo>.bib`

Por ejemplo

```
title: "Título"
output: pdf_document
bibliography: referenciasClase01.bib
```

## Citar en texto

Siempre debemos guardar el archivo `.bib`, para asegurarnos de que **R Markdown** encontrará la información que necesita para dar formato a las citas.  Una vez en nuestro archivo ** R Markdown** (con extensión `.Rmd`), podemos citar de dos maneras diferentes. 

La primera de ellas, es una cita en texto sin paréntesis (solo el año de la publicación). Este primer tipo nos sirve para escribir con el siguiente estilo:  *Según Martínez (2018), debemos usar R Markdown en el curso de Ecología de Poblaciones*.  Para ello, en nuestro archivo **R Markdown** escribimos `Según @Martinez2018, debemos usar R Markdown en el curso de Ecología de Poblaciones`. Vemos que el uso de la *clave de autor* debe ir precedida de una @.

El segundo estilo consiste en el siguiente tipo de redacción:  *Debemos usar R Markdown en el curso de Ecología de Poblaciones (Martínez 2018)*. En nuestro documento fuente escribimos esta línea de la siguiente forma: `Debemos usar R Markdown en el curso de Ecología de Poblaciones [@Martinez2018]`.  La única diferencia radica en los paréntesis cuadrados. 

Si queremos varias citas dentro de un paréntesis, usamos `[@Cita1; @Cita2; @CitaN]`. Debemos tener el cuidado de usar `;`. Y de dejar un espacio entre el punto y coma, y la @.  También podemos hacer anotaciones dentro de los paréntesis. Por ejemplo: `[@Cita1 ver sección 1.1; @Cita2]` que en el caso de usar APA, nos genera un resultado como *(Sagan, 2000, ver sección 1.1; Hawkings y DeGrasse, 2016)*.


# Formato de estilo

Cuando queremos publicar nuestro trabajo, generalmente buscamos más de un publicador. Cada uno tiene diferentes estilos, y generalmente, reacomodar las referencias y citas era un trabajo muy tedioso. **R Markdown** nos da algunas opciones para cambiar el estilo automáticamente.

## Archivo .csl

Estos son archivos de estilo, y un buen repositorio de archivos de estilo para muchas revistas se encuentra en el [Repositorio de Estilos de Zotero](https://www.zotero.org/styles).  


Para ello, debemos añadir al encabezado YAML de nuestro archivo **R Markdown**, la siguiente línea:

```
title: "Título"
output: pdf_document
bibliography: archivo.bib
csl: archivo.csl
```

Donde **reemplazamos** `archivo.csl` por nuestro archivo de estilo. Por ejemplo, para el formato APA se usa el archivo `apa.csl`

## Archivo .bst

Esta es otra opción que hace lo mismo: formatea el documento según el estilo de una revista, el cual se encuentra en un archivo de estilo de extesión `.bst` . Existen sitios en Internet, especialmente en los sitios de la revista misma, donde uno puede bajar o solicitar un archivo de este tipo. Este sólo funciona para PDF.



Su uso es similar al anterior. Con la excepción de que no se incluye la extensión del archivo, solo su nombre.  Es decir, si el archivo de estilo se llama `ESTILO.bst`, solo escribimos `ESTILO` en el encabezado YAML.

```
title: "Título"
output: pdf_document
bibliography: archivo.bib
biblio-style: ESTILO
```