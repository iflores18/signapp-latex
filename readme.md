# Plantilla LaTeX para trabajos de graduación

Esta plantilla es una contribución del **Laboratorio de Visión e Inteligencia Artificial (LabVIA)** para la **Facultad de Ingeniería de Sistemas Computacionales (FISC)** de la **Universidad Tecnológica de Panamá (UTP)**.

El proyecto proporciona una base reutilizable y adaptable para la elaboración de documentos correspondientes a las distintas modalidades de trabajo de graduación. Su estructura puede ajustarse a las necesidades particulares de cada investigación, proyecto o informe académico, manteniendo una organización clara y consistente.

## Fundamento normativo

La plantilla toma como referencia el **Reglamento para la Inscripción, Asesoría y Sustentación de los Trabajos de Graduación**, preparado en 2018 por la Comisión de Trabajo de Graduación y la Comisión de Asuntos Académicos de la Facultad de Ingeniería de Sistemas Computacionales.

El documento oficial puede consultarse en el siguiente enlace:

- [Reglamento de Trabajo de Graduación de la FISC — 2018](https://fisc.utp.ac.pa/sites/fisc.utp.ac.pa/files/documentos/2019/pdf/reglamento_trabajo_graduacion_2018_junta_facultad_12-11-2018.pdf)

Esta plantilla sirve como apoyo para aplicar los lineamientos de presentación y organización del trabajo escrito. No sustituye la consulta del reglamento oficial ni las indicaciones específicas de la Comisión de Trabajo de Graduación, el asesor o la coordinación académica correspondiente.

### Anexo 2: plan de contenido básico

Se recomienda revisar con especial atención el **Anexo 2, “Modelos de plan de contenido por modalidad de trabajo de graduación”**, incluido en el [Reglamento de Trabajo de Graduación de la FISC — 2018](https://fisc.utp.ac.pa/sites/fisc.utp.ac.pa/files/documentos/2019/pdf/reglamento_trabajo_graduacion_2018_junta_facultad_12-11-2018.pdf#page=31). Este anexo presenta estructuras de referencia para trabajos teóricos, teórico-prácticos y de práctica profesional.

Como adaptación orientativa del plan correspondiente a un trabajo teórico-práctico, esta plantilla puede organizarse de la siguiente manera:

1. **Páginas preliminares:** portada, dedicatoria, agradecimientos, índices, resumen, *abstract* e introducción.
2. **Capítulo I — Antecedentes del proyecto:** problemática, justificación, objetivo general, objetivos específicos, alcance y estructura del trabajo.
3. **Capítulo II — Metodología o concepción del trabajo:** metodología empleada y análisis del proyecto que se desarrollará.
4. **Capítulo III — Diseño del proyecto:** arquitectura, modelos, componentes y demás aspectos del diseño del sistema o solución.
5. **Capítulo IV — Desarrollo del proyecto:** implementación, codificación, instalación y etapas de construcción.
6. **Capítulo V — Pruebas y resultados:** pruebas, validación, presentación e interpretación de los resultados obtenidos.
7. **Consideraciones finales:** conclusiones, trabajos futuros, recomendaciones —incluidas las dirigidas a la Universidad cuando sean pertinentes—, referencias bibliográficas y anexos.

Esta organización constituye solamente una base. Deben agregarse, eliminarse o reorganizarse las secciones y subsecciones necesarias según la naturaleza, modalidad y alcance del trabajo, así como las indicaciones del asesor y de la Comisión de Trabajo de Graduación.

## Propósito formativo

Además de facilitar la preparación de trabajos de graduación, esta guía constituye una base para el aprendizaje de LaTeX. Los capítulos contienen ejemplos comentados de los elementos fundamentales utilizados en la escritura académica, entre ellos:

- capítulos, secciones y subsecciones;
- listas con viñetas, numeradas y descriptivas;
- figuras, tablas y referencias cruzadas;
- ecuaciones y citas bibliográficas;
- algoritmos y fragmentos de código;
- diagramas vectoriales creados con TikZ;
- anexos y listas de acrónimos.

Estos recursos también pueden adaptarse para la redacción de artículos científicos, informes técnicos y otros documentos académicos. De esta manera, la plantilla busca impulsar el aprendizaje de LaTeX, la investigación y la elaboración de trabajos con una presentación estructurada, reproducible y profesional.

## Gestión de referencias bibliográficas

Para organizar las fuentes consultadas y reducir errores en las citas, se recomienda utilizar un gestor de referencias bibliográficas como **Zotero**, **Mendeley** u otra herramienta equivalente. Estos programas permiten recopilar y clasificar documentos, conservar sus metadatos y exportar las referencias en formato BibLaTeX o BibTeX.

Las entradas exportadas deben incorporarse al archivo `references/references.bib`. Cada referencia posee una clave única que puede utilizarse dentro de los capítulos mediante comandos como `\cite{clave-de-la-referencia}`. Antes de entregar el documento, conviene revisar que los datos exportados —autor, título, año, editorial, DOI o URL— estén completos y correctamente escritos.

## Metadatos y archivo de estilo

El archivo `styles.tex` contiene la configuración visual y técnica general de la plantilla. No se recomienda modificar sus paquetes, márgenes, encabezados, tipografías ni reglas de formato, ya que estos cambios requieren conocimientos más avanzados de LaTeX y pueden afectar la compilación o la presentación de todo el documento.

Para personalizar la tesis, únicamente deben localizarse y sustituirse los siguientes metadatos:

```latex
\newcommand{\autor}{Nombre completo del autor}
\newcommand{\thesistitle}{Título de la tesis}
\newcommand{\thesisubject}{TRABAJO DE GRADUACIÓN PARA OPTAR POR EL TÍTULO DE --- }
```

El comando `\autor` define el nombre que aparecerá en las portadas y `\thesistitle` establece el título principal del trabajo. Debe conservarse la estructura de cada comando y reemplazarse solamente el texto contenido entre las llaves finales.

### Formato general del documento

Las principales reglas de presentación están ubicadas en las siguientes líneas de la versión actual de la plantilla:

| Elemento | Ubicación | Configuración actual |
| --- | --- | --- |
| Tipo de letra | [`styles.tex`, líneas 17--22](styles.tex#L17-L22) | Se cargan Latin Modern y Helvetica; `\familydefault` establece Helvetica, de tipo *sans serif*, como fuente predeterminada. |
| Tamaño base del texto | [`main.tex`, línea 7](main.tex#L7) | La clase `book` utiliza un tamaño base de `12pt`. |
| Márgenes y papel | [`styles.tex`, líneas 53--59](styles.tex#L53-L59) | Margen izquierdo de `3.81cm`; márgenes derecho, superior e inferior de `2.54cm`; papel carta de `8.5in` por `11in`. |
| Interlineado | [`styles.tex`, líneas 61--62](styles.tex#L61-L62) | El paquete `setspace` con la opción `onehalfspacing` aplica un interlineado de 1.5. |
| Títulos de capítulos | [`styles.tex`, líneas 151--177](styles.tex#L151-L177) | Los capítulos numerados utilizan `\huge` y los capítulos sin numeración utilizan `\Large`. |

Estas referencias de línea corresponden a la versión actual y pueden desplazarse si se agregan o eliminan instrucciones. No se recomienda alterar estos valores sin comprobar primero los requisitos institucionales y sin conocimientos suficientes de configuración tipográfica en LaTeX.

### Datos de la portada

También es necesario editar el archivo `chapters/01_portada.tex` y sustituir los datos de ejemplo que no se encuentran centralizados en `styles.tex`. Revise especialmente los siguientes campos en las dos portadas:

- `NOMBRE DEL ASESOR`, por el nombre completo del profesor asesor;
- `CIP: X--XXX--XXXX`, por el número de identificación correspondiente;
- `AÑO`, por el año de presentación del trabajo;
- `TEÓRICO--PRÁCTICO`, si la modalidad del trabajo de graduación es diferente.

Antes de compilar la versión final, verifique que ambas portadas contengan la misma información y que no permanezca ningún marcador de posición.

## Uso general

El contenido editable se encuentra principalmente en la carpeta `chapters/`. Cada archivo incluye explicaciones y ejemplos que pueden sustituirse por el contenido del trabajo. Las imágenes se almacenan en `imgs/` y las fuentes bibliográficas se administran desde `references/references.bib`.

Antes de entregar un documento, se recomienda verificar que su contenido, estructura y formato cumplan con la versión vigente de la normativa institucional y con las observaciones del asesor.

## Licencia

Este proyecto se distribuye bajo la [Licencia MIT](LICENSE). Se permite su uso, copia, modificación y distribución, siempre que se conserve el aviso de derechos de autor y el texto de la licencia.
