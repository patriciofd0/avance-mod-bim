# Avance Modelador BIM — Interhaus

Panel de una sola página con el avance del modelador BIM: cronograma de actividades,
cumplimiento por proyecto y enlaces a las láminas y planillas de cada entrega.

- Fuente de los datos: pestaña **Cronograma** de la planilla *Tareas Modelador BIM*.
- Corte actual: **29 de diciembre de 2026** (52 actividades desde el 2 de septiembre).
- Elaborado por Patricio Farías · Revisa Carlos Gonzalez.

## Cómo actualizarlo

`index.html` es autocontenido: todo el estilo y los datos van dentro del archivo.
Las actividades están en el arreglo `R` y los archivos vinculados en el objeto `F`,
dentro del `<script>` al final. Al editar y hacer push a `main`, Vercel despliega solo.
