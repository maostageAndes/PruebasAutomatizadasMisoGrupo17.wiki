- Integrantes del grupo 17:

| Nombre y apellido  | Correo electrónico |
| Mauricio Castro | m.castror2@uniandes.edu.co |

| Martin Flores  | r.floresa@uniandes.edu.co |

| Ángel Camacho  | am.camachog1@uniandes.edu.co  |



| First Header  | Second Header |
| ------------- | m.castror2@uniandes.edu.co |
| Content Cell  | r.floresa@uniandes.edu.co  |
| Content Cell  | am.camachog1@uniandes.edu.co  |


- Funcionalidades bajos pruebas:

| Funcionalidad  | Detalle |
| Creación de Pagina  | como usuario logueado quiero poder crear una pagina desde las opciones que tiene ghost  |
| Creación de Post  | como usuario logueado quiero poder crear un post desde las opciones que tiene ghost  |
| Creación de Tag  | como usuario logueado quiero poder crear un tag desde las opciones que tiene ghost |
| Editar Pagina  | como usuario logueado quiero poder modificar el titulo de una pagina previamente creada  |
| Editar Post  | como usuario logueado quiero poder modificar el subtitulo de un post en la pagina ghost  |
| Editar Tag  | como usuario logueado quiero poder modificar un el name de un tag en la pagina de ghost  |
| Borrar Pagina  | como usuario logueado quiero poder eliminar una pagina previamente creada  |
| Borrar Post  | como usuario logueado quiero poder eliminar un post en la pagina ghost  |
| Borrar Tag  | como usuario logueado quiero poder eliminar un tag en la pagina de ghost  |
| Editar en Sitio Web  | como usuario logueado quiero modificar el nombre desde la pagina de ghost  |
| Duplicar Pagina  | como usuario logueado quiero poder duplicar una pagina que acabo de crear  |
| Añadir un estado a la Pagina  | como usuario logueado agregar el estado de "Feature" a una pagina que acabo de crear  |
| Duplicar Post | como usuario logueado quiero poder duplicar un post que acabo de crear  |
| Modificar acceso Post | como usuario logueado quiero poder modificar el estado de acceso del que tenia a uno diferente  |

- Modificaciones de Estrategias 1 y 2:

1. Para esta entrega se ha realizado modificaciones donde las pruebas a ejecutar de reconocimiento se han sustituido por pruebas E2E con cypress.

3. Se ha añadido una nueva herramienta llamada Kraken por lo que implica una instalación y configuración de la herramienta.

4. No se ha visto impactado la planificación debido a que se sigue tomando los mismo valores para ambas estrategias con respecto a la semana pasada.


- Escenarios:

Escenario_01

Scenario: Como usuario quiero hacer una nueva pagina con el titulo "ES01 Ghost Page" y publicarla

Given navegar a la web admin de ghost
When agregar  mi email en el login page
And agregar  mi password en el login page
And hacer click en sign in
And hacer click en Pages
And hacer click en New page
And agregar el page title "ES01 Ghost page" para la pagina
And agregar el page body "contenido ES01" para la pagina
And hacer click en Publish
And hacer click en Continue final review
And hacer click en Publish page, rigth now
And hacer click en Back to dashboard
And hacer click en Pages
Then confirmar que hay una página publicada con el title "ES01 Ghost page"

Escenario_02

Scenario: Como usuario quiero editar el titulo de una página que he creado con el nuevo titulo "ES02 Ghost Page edit" y publicarla

Given navegar a la web admin de ghost
When agregar  mi email en el login page
And agregar  mi password en el login page
And hacer click en sign in
And hago click en Pages
And hago click en New page
And agrego el page title " ES02 Ghost Page edit " para la pagina
And agregó el page body "contenido inicial ES02" para la pagina
And hacer click en Publish
And hacer click en Continue final review
And hacer click en Publish page, rigth now
And hacer click en Back to dashboard
And hacer click en Pages
And hacer click en Go to Edit de la página " ES02 Ghost Page edit "
And cambiar el page title por  " ES02 Ghost Page edit new "
Then confirmar que hay una pagina publicada con el title " ES02 Ghost Page edit new "


Escenario 03

Scenario: Como usuario quiero borrar una pagina de mi lista de paginas

Given navegar a la web admin de ghost
When agregar  mi email en el login page
And agregar  mi password en el login page
And hacer click en sign in
And hacer click en Pages
And hacer click en New page
And agrego el page title "ES03 Ghost page borrar" para la pagina
And agrego el page body "contenido ES03" para la pagina
And hacer click en Publish
And hacer click en Continue final review
And hacerclick en Publish page, rigth now
And hacer click en Back to dashboard
And hacer click en Pages
And encontrar la página "ES03 Ghost page borrar" 
And hacer click derecho sobre la página "ES03 Ghost page borrar" 
And seleccionar la opción Delete
And hacer click izquierdo en el botón Delete
Then confirmar en la lista de páginas no existe la pagina "ES03 Ghost page borrar"

Escenario 04

Scenario: Como usuario quiero agregar el estado de "Feature" a una pagina que acabo de crear

Given navegar a la web admin de ghost
When agregar  mi email en el login page
And agregar  mi password en el login page
And hacer click en sign in
Andhacer click en Pages
And hacer click en New page
And agrego el page title "ES04 Ghost page add Feature" para la pagina
And agrebo el page body "contenido ES04" para la pagina
And hacer click en Publish
And hacer click en Continue final review
And hacer click en Publish page, rigth now
And hacer click en Back to dashboard
And hacer click en Pages
And encontrar la pagina "ES05 Ghost page add Feature" 
And hacer click derecho sobre la pagina "ES04 Ghost page add Feature" 
And seleccionar la opción Feature
Then confirmar que la pagina "ES04 Ghost page add Feature" tiene la característica de feature activada

Escenario 05

Scenario: Como usuario quiero duplicar a una pagina que acabo de crear

Given navegar a la web admin de ghost
When agregar  mi email en el login page
And agregar  mi password en el login page
And hacer click en sign in
And hacer click en Pages
And hacer click en New page
And agregar el page title "ES05 Ghost page add Feature" para la pagina
And agregar el page body "contenido ES04" para la pagina
And hacer click en Publish
And hacer click en Continue final review
And hacer click en Publish page, rigth now
And hacer click en Back to dashboard
And hacer click en Pages
And encuentro la pagina "ES05 Ghost page add Feature" 
And hacer click derecho sobre la página "ES05 Ghost page add Feature" 
And seleccionar Feature
Then confirmar que la página "ES05 Ghost page add Feature" tiene la característica de feature activada






Escenario 06

Scenario: Como usuario quiero hacer una nuevo post con el titulo "ES01 Ghost Post" y publicarla

Given navegar a la web admin de ghost
When agregar  mi email en el login page
And agregar  mi password en el login page
And hacer click en sign in
And hacer click en Post
And hacer click en New post
And agrego el page title "ES01 Ghost Post" para el post
And agregó el page body "contenido ES06" para el post
And hacer click en el botón Publish
And hacer click en el botón Continue final review
And hacer click en el botón Publish & send,  rigth now
And hacer click en el botón Back to dashboard
And hacer click en la opción Posts.
Then confirmó que hay una post publicada con el title "ES06 Ghost Post"

Escenario 07

Scenario: Como usuario quiero editar el titulo de un Post que he creado con el titulo "ES07 Ghost Post edit" y publicarla

Given navegar a la web admin de ghost
When agregar  mi email en el login page
And agregar  mi password en el login page
And hacer click en sign in
And hacer click en Post
And hacer click en New post
And agrego el page title "ES07 Ghost Post" para el post
And agregó el page body "contenido ES07" para el post
And hacer click en el botón Publish
And hacer click en el botón Continue final review
And hacer click en el botón Publish & send,  rigth now
And hacer click en el botón Back to dashboard
And hacer click en la opción Post.
And click en en el post “ES07 Ghost Post”
And agregar el page title " ES07 Ghost Post Editado " para el post
And agregar el page body "contenido inicial ES07 Editado" para el post
And hacer click en el botón Publish
And hacer click en el botón Continue final review
And hacer click en el botón Publish & send, rigth now
And hacer click en el botón Back to dashboard
Then confirmar que hay un post nuevo publicado con el título " ES07 Ghost Post Editado "
Escenario 08

Scenario: Como usuario quiero borrar un post de mi lista de paginas

Given navegar a la web admin de ghost
When agregar  mi email en el login page
And agregar  mi password en el login page
And hacer click en sign in
And hacer click en Post
And hacer click en New post
And agrego el page title "ES08 Ghost Post" para el post
And agregó el page body "contenido ES08" para el post
And hacer click en el botón Publish
And hacer click en el botón Continue final review
And hacer click en el botón Publish & send, rigth now
And hacer click en el botón Back to dashboard
And hacer click en la opción Post.
And encontrar  el post "ES08 Ghost Post" 
And hacer click derecho sobre la página "ES08 Ghost Post" 
And hacer click sobre la opción Delete
And hacer click izquierdo sobre el botón Delete
Then confirmar en la lista de post que no existe la página "ES08 Ghost Post"

Escenario 09

Scenario: Como usuario quiero agregar un Tag a un post que acabo de crear

Given navegar a la web admin de ghost
When agregar  mi email en el login page
And agregar  mi password en el login page
And hacer click en sign in
And hacer click en sign in
And hacer click en Post
And hacer click en New post
And agregar el page title "ES09 Ghost Post" para el post
And agregar el page body "contenido ES09" para el post
And hacer click en el botón Publish
And hacer click en el botón Continue final review
And hacer click en el botón Publish & send, rigth now
And hacer click en el botón Back to dashboard
And hacer click en la opción Post.
encontrar  el post "ES09 Ghost Post" 
And hacer click derecho sobre la página "ES08 Ghost Post" 
And hacer click sobre la opción Add a tag
And hacer click izquierdo sobre el botón desplegable
And seleccionar un tag
And hacer click en el botón save
And hacer click en el botón settings
Then confirmar en la lista de post que no existe la página "ES08 Ghost Post"

Escenario 10

Scenario: Como usuario quiero duplicar a una post que acabo de crear

Given navegar a la web admin de ghost
When agregar  mi email en el login page
And agregar  mi password en el login page
And hacer click en sign in
And hacer click en Post
And hacer click en New post.
And agregar el page title "ES10 Ghost" para el post
And agregar el page body "contenido ES10" para el post
And hacer click en el botón Publish
And hacer click en el botón Continue final review
And hacer click en el botón Publish & send, rigth now
And hacer click en el botón Back to dashboard
And hacer click en Post
And encontrar la página "ES10 Ghost" 
And hacer click derecho sobre la página "ES10 Ghost" 
And seleccionar la opción Duplicate.
Then confirmó que la página "ES10 Ghost page" se ha duplicado con el nombre "ES10 Ghost page Copy"

Escenario 11

Scenario: Como usuario quiero change access a un post de mi lista de post

Given navegar a la web admin de ghost
When agregar  mi email en el login page
And agregar  mi password en el login page
And hacer click en sign in
And hacer click en Post
And hacer click en New post.
And agregar el page title "ES11 Ghost" para el post
And agregar el page body "contenido ES11" para el post
And hacer click en el botón Publish
And hacer click en el botón Continue final review
And hacer click en el botón Publish & send, rigth now
And hacer click en el botón Back to dashboard
And hacer click en Post
And encontrar la página "ES11 Ghost" 
And hacer click derecho sobre la página "ES11 Ghost" 
And seleccionar la opción Change access.
And hacer click en el desplegable
And seleccionar una de las opciones
And hacer click en el botón save
And 
Then confirmó que la página "ES10 Ghost page" se ha duplicado con el nombre "ES10 Ghost page Copy"

Escenario 12

Scenario: Como usuario quiero crear un nuevo Tag con el name "ES12 tag" y publicarla

Given navegar a la web admin de ghost
When agregar  mi email en el login page
And agregar  mi password en el login page
And hacer click en sign in
And hago click en Tags
And hago click en New tag
And agregar el Name el título "ES12 tag"
And hago click en el botón Save
And hago click en el botón Tags
Then confirmar que se ha creado un nuevo Tag llamado “ES12 tag”

Escenario 13

Scenario: Como usuario quiero editar el name de un tag que he creado con el nuevo name "ES13 tag Editado" y publicarla

Given navegar a la web admin de ghost
When agregar  mi email en el login page
And agregar  mi password en el login page
And hacer click en sign in
And hacer click en la opción Tags
And hacer click en new tag
And agregar el name “ES13 tag”
And hacer click en el botón Save
And hacer click en el botón Tags
And hacer click en la opción Tag “ES13 tag”
And modificar el campo name “Alerta2” por “ES13 tag Editado”
Then confirmar que se ha editado el Tag llamado “ES13 tag Editado”





Escenario 14

Scenario: Como usuario quiero borrar un tag "ES14 tag borrar" de mi lista de tags

Given navegar a la web admin de ghost
When agregar  mi email en el login page
And agregar  mi password en el login page
And hacer click en sign in
And hacer click en la opción Tags
And hacer click en new tag
And agregar el name “Es14 borrar”
And hacer click en el botón Save
And hacer click en el botón Tags
And hacer click en la opción Tag “ES14 tag borrar”
And hacer click en el botón Delete tag.
And hacer click en el botón Delete del pop up
Then confirmar que se ha eliminado el Tag llamado “ES14 tag borrar”

Escenario_15

Scenario: Como usuario quiero cambiar el site title por  “ES15 Proyecto Miso grupo 17”

Given navegar al web admin de ghost
When agregar mi email en el login page
And agregar mi password en el login page
And hacer click en sign in
And hacer click en Settings
And hacer click en Edit de Title & description
And agregar el site title "ES15 Proyecto Miso grupo 17”
And hacer click en Save
And hacer click en Close
Then confirmar que hay una pagina publicada con el title "ES01 Ghost page"




PROS y CONTRAS

Cypress

Pros:
Más fuentes para consulta de información que facilita la curva de aprendizaje.
Instalación más sencilla.
interfaz gráfica que facilita la interacción con el framework.
Cypress utiliza un navegador real para ejecutar sus pruebas por lo que nos proporciona resultados muy idénticos a los que podrían experimentar usuarios.

Contras:
Dificultad para encontrar los elementos en las páginas.
Requiere de un ordenador bastante potente para poder ejecutarlo con fluidez.
Necesidad de conocer JavaScript.

Kraken

Pros:
Más facilidad para encontrar elementos en la página.
La visualización a nivel informativo de la posibilidad de ejecutar pruebas tanto en dispositivos móviles y web.
Está estructurado con base a  gherkin y cucumber.

Contras:
Tutoriales desactualizados para instalación de framework y la propia herramienta kraken, se tuvo que recurrir a la poca experiencia de terceros para poder instalar esta herramienta.
Pocas fuentes de información hace mas difícil la curva de aprendizaje y ejecución de las pruebas
El despliegue de Ghost para cada prueba toma mucho tiempo.
Hay sistemas operativos que no soportan la ejecución secuencial de features como windows
