
<h1 align="center">Sprint 2</h1>
<h2>1.	Introducción</h2>
Petinder es una aplicación enfocada al apareamiento de mascotas, en la que los usuarios interesados en que sus mascotas tengan camadas puedan ponerse en contacto a través de un sistema de ofertas de apareamiento y citas. Además, esta plataforma tiene también un sistema de compra/reserva de productos para mascotas, con opción a compra digital.</br>
<h2>2.	Implementación de entidades</h2>
<li><strong>1)	MatingOffer</strong> </li>
<p>Una matingOffer (u oferta de apareamiento) es la entidad encargada de mostrar el interés que tiene un usuario para que una mascota suya se aparee. En este sprint podremos ver, añadir y listar matingOffers.</p>
<li><strong>2)	Cita</strong> </li>
<p>Dentro de una MatingOffer podemos crear citas, en las que especificamos la mascota con la que queremos enlazar a la que se encuentra en la MatingOffer, el lugar y la fecha. En este sprint consideramos la posibilidad de crear, listar y ver una cita.</p>
<li><strong>3)	Product</strong> </li>
<p>Una entidad Product, que permita ver el nombre, una breve descripción, el precio, el stock disponible y una foto. En este sprint podremos listar, eliminar, ver y crear productos (la creación y la eliminación se le reserva al administrador). <p>
<li><strong>4)	Booking</strong> </li>
<p>Una entidad Booking, que permita realizar la reserva de un producto. Se pueden reservar una o varias unidades. En este sprint, consideramos las opciones de listar las reservas, reservar un producto (una o varias unidades) y eliminar una reserva. </p>
<li> <strong>5)	Factura</strong> </li>
<p>Una entidad Factura, en la que guardamos los datos del producto reservado, la cantidad y el precio. </p>
<h2> 3.	Nivel de Aspiración del Grupo </h2>
<p>El grupo aspiraba al nivel 8, en el que se ha logrado realizar la implementación de 13 tareas del Backlog de 23 (56%), se ha llevado a cabo la integración de travis pero debido a la situación actual de confinamiento, la dificultad añadida de integrarse con la pareja y el no poder solicitar tutorías de manera más sencilla, no hemos podido completar los tests de todos los métodos.   </p>

<h2> 4.	División del Trabajo e Implementación </h2>
<p>El trabajo fue realizado por los cuatro miembros integrantes realizando la siguiente división de tareas:<br>
<br>Luis Pardo López y José María Fernández Zambrano: <li>Realizarán las tareas para las entidades cita y matingOffer (incluyen los requisitos 1-12).</li> <li>Luis se encargará de las matingOffers y José María de las Citas.</li><br>Gonzalo Fernández de la Torre y Félix Jiménez González: <li>Realizarán las tareas para las entidades product y booking (requisitos 13-23).</li><br> <li>Félix se encargará de producto y Gonzalo de la implementación de las reservas.</li></p><br>

<h2>5. Requisitos</h2>

<p>A continuación, se hará una justificación de la realización de las tareas del sprint:</p>
<li>-Requisito 1: Como usuario de PeTinder, quiero poder crear una oferta de apareamiento para que otros usuarios puedan concertar una cita conmigo.</li>
<p>Este requisito ha sido logrado al implementar un servicio y una vista de creación de ofertas de apareamiento que junto al controlador y repositorio permiten crear nuevas ofertas que se muestran gracias al segundo requisito. </p>

<li>-Requisito 2: Como usuario de PeTinder, quiero una lista de resultados cuando acceda a la parte de ofertas de apareamiento, para ver los animales disponibles. </li>
<p>Este requisito ha sido logrado creando una vista de listado de ofertas de apareamiento, a la que se envían las nuevas ofertas creadas por los usuarios. En este listado se pueden observar todas las ofertas de apareamiento que han sido creadas y no borradas.  </p> 
<li>-Requisito 4: Como usuario de PeTinder, quiero ver la información completa relevante del animal que elija para determinar si es un buen candidato para mi mascota.</li>
<p>Este requisito se refiere al método “show” de la oferta de apareamiento. Ha sido logrado mediante la implementación de una vista específica que permite al usuario visualizar la información completa de una oferta para determinar si el animal en cuestión es una buena pareja para el cruce; además, esta vista cuenta con un botón de concertar cita, implementado gracias al siguiente requisito.</p>
<li>-Requisito 5: Como usuario de PeTinder, quiero un botón de concertar cita para poder notificar al dueño del animal en cuestión de que me interesa cruzar a nuestras mascotas.</li>
	<p>Este requisito ha sido logrado mediante la inclusión de un botón en la vista de oferta de apareamiento, el cual permite crear una cita entre 2 mascotas con el fin de cruzarlas. La vista de creación de cita incluye un campo para elegir el lugar, otro para elegir la fecha y un tercero para elegir qué mascota sería la que el usuario deseara cruzar con la de la oferta. </p>
<li>-Requisito 11: Como usuario de PeTinder, quiero que se vea reflejado el estado de una cita.</li>
	<p>Este requisito ha sido logrado añadiendo un campo llamado “status” a la entidad “cita”, el cual indica que, por el momento, la cita está pendiente de confirmación. En un sprint futuro sprint, el estado podrá cambiar. </p>
<li>-Requisito 13: Como usuario de PeTinder, quiero una lista de resultados cuando acceda a la parte de Tienda, para ver los productos disponibles.</li>
	<p>Este requisito ha sido logrado de la misma forma que el requisito 2, implementando una vista con un listado de todos los productos creados en la tienda.</p>
<li>-Requisito 14: Como usuario de PeTinder, quiero un botón de reservar producto para, en caso de que haya en stock, se me reserve una (o varias) unidad(es).</li>
	<p>Este requisito ha sido logrado añadiendo un botón de reserva a la vista del listado de productos. Este botón envía al usuario a un formulario que se ha podido implementar gracias al siguiente requisito.</p>
<li>-Requisito 15: Como usuario de PeTinder, quiero poder elegir la cantidad de productos que quiero reservar para poder elegir más de uno en caso necesario.</li>
	<p>Este requisito ha sido logrado implementando una vista en la cual el usuario puede elegir la cantidad de unidades del producto que ha elegido reservar.</p>
<li>-Requisito 16: Como usuario de PeTinder, quiero ver un listado de las reservas que he hecho.</li>
	<p>Este requisito ha sido logrado </p>
<li>-Requisito 17: Como usuario de PeTinder, quiero poder eliminar una reserva.</li>
	<p>Este requisito ha sido logrado</p>
<li>-Requisito 21: Como usuario de PeTinder, quiero poder acceder a una vista detallada de las características de un producto en concreto.</li>
	<p>Este requisito ha sido logrado</p>
<li>-Requisito 22: Como administrador de PetClinic, quiero un sistema que me permita crear productos.</li>
	<p>Este requisito ha sido logrado</p>
<li>-Requisito 23: Como administrador de PetClinic, quiero un sistema que me permita eliminar productos.</li>
	<p>Este requisito ha sido logrado</p>
<h2>5.	Retrospectiva del equipo </h2>
<p>El equipo ha trabajado bien, participando activamente en todos los aspectos con vistas a la elaboración del sistema, llevando la implementación del mismo a su totalidad.
Sin embargo, todos sentimos que nos hemos visto perjudicados por la situación del confinamiento en la que, sumándole el trabajo del resto de asignaturas, no hemos podido llevar los tests con completitud. Salieron dudas de última hora por las que fallaban los tests de matingOffer o cita, ya que al ser dos entidades muy relacionadas si una fallaba, la otra iba a fallar de igual manera.
Por el resto, existe un buen ambiente de trabajo y no ha habido problema entre las parejas ni a la hora de integrar cada uno su parte, ni a la hora de trabajar en equipo. 
Otro punto a destacar es que siempre ha habido mucha cooperatividad; si algún miembro tenía dudas, se ponía en común y siempre había alguien para echar una mano.
En la siguiente tabla se refleja el esfuerzo estimado de cada miembro del equipo (en horas):
Miembro	Horas</p>
<table>
  <tr>
    <th>Apellidos</th>
    <th>Nombre</th>
    <th>Horas</th>
  </tr>
  <tr>
    <td>Fernández Zambrano</td>
    <td>José María</td>
    <td>30</td>
  </tr>
<tr>
    <td>Pardo López</td>
    <td>Luis</td>
    <td>25</td>
  </tr>
<tr>
    <td>Fernández de la Torre</td>
    <td>Gonzalo</td>
    <td>30</td>
</tr>
<tr>
    <td>Jiménez González</td>
    <td>Félix</td>
    <td>30</td>
</tr>
</table>


<p>Esto es una estimación, ya que no sabíamos que teníamos que contabilizar las horas, es algo que se tendrá en cuenta para el próximo sprint.</p>
