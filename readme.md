Actividad: Gestión de Biblioteca con XML y DTD
Una biblioteca escolar quiere digitalizar su catálogo de libros.
Necesita guardar la información de cada libro y asegurarse de que todos los datos estén correctamente escritos.
Tú serás el técnico encargado de diseñar el sistema usando XML + DTD.

Parte 1 – Crear el XML
    Archivo: biblioteca.xml
    Debes guardar 3 libros con la siguiente información:
        • título
        • autor
        • editorial
        • año
        • categoría

    Estructura base:

    <biblioteca>
        <libro>
            <titulo>El Quijote</titulo>
            <author>Cervantes</author>
            <editorial>Planeta</editorial>
            <anio>1605</anio>
            <categoria>novela</categoria>
        </libro>
    </biblioteca>

Tarea
Añade 2 libros más inventados por ti.

Parte 2 – Dibujar el árbol XML
    Representa la estructura jerárquica:
    biblioteca
    └── libro
        ├── titulo
        ├── autor
        ├── editorial
        ├── anio
        └── categoria

Parte 3 – Crear la DTD
    Archivo: biblioteca.dtd

    <!ELEMENT biblioteca (libro+)>
    <!ELEMENT libro (titulo,autor,editorial,anio,categoria)>
    <!ELEMENT titulo (#PCDATA)>
    <!ELEMENT autor (#PCDATA)>
    <!ELEMENT editorial (#PCDATA)>
    <!ELEMENT anio (#PCDATA)>
    <!ELEMENT categoria (#PCDATA)>

Parte 4 – Enlazar XML con DTD
    Añade al XML:
    <!DOCTYPE biblioteca SYSTEM "biblioteca.dtd">

Parte 5 – Pruebas de validación
    Realiza estas pruebas:
    Prueba A
    Ejecutalo y valida que esta todo bien.
    Prueba B

    Borra <editorial> de un libro.
    👉 Valida
    Prueba C
    Cambia el orden:
    <autor>...</autor>
    <titulo>...</titulo>
    👉 ¿Valida?
    Prueba D
    Añade otro libro completo.
    👉	 ¿Valida?


Parte 6 – Mejora profesional (atributos)
    Modifica cada libro para añadir atributo isbn
    <libro isbn="A12345">
    Pregunta:
    ¿Es mejor usar ISBN como atributo o como etiqueta? Explica por qué.

Parte 7 – Corrección de errores
    Corrige este XML:
    <libro>
    <titulo>Harry Potter<titulo>
    <autor>Rowling</autor>
    </libro>

Entrega final
Debes entregar:
    ✅ biblioteca.xml
    ✅ biblioteca.dtd
    ✅ árbol XML
    ✅ pruebas realizadas
    ✅ respuestas finales

📌Validar biblioteca.xml con biblioteca.dtd en Visual Studio Code

    1. Instalo XML Language Support by Red Hat
    2. Creo biblioteca.xml
    3. Creo biblioteca.dtd
    4. Enlazo el DTD con:
        <!DOCTYPE biblioteca SYSTEM "biblioteca.dtd">
    5. Guardo el XML con Ctrl + S
        Reviso errores