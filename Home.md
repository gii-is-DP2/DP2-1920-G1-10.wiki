<h1 align="center">Índice</h1>
1. Introducción<br>
2. Miembros del Equipo G1-10<br>
3. Entidades a añadir<br>
4. Historias de Usuario<br>
<h1 align="center">1. Introducción</h1>
<p>PeTinder es una extensión de la plataforma Petclinic, que se centra en el cruce de mascotas en la que los usuarios pueden concertar citas.<br>En la misma aplicación, se realiza un sistema de tienda, que permite catalogar los productos disponibles en la tienda y realizar reservas de los mismos.</p>
<h1 align="center">2. Miembros del Equipo G1-10</h1>
<table>
  <tr>
    <th>Apellidos</th>
    <th>Nombre</th>
  </tr>
  <tr>
    <td>Fernández Zambrano</td>
    <td>José María</td>
  </tr>
<tr>
    <td>Pardo López</td>
    <td>Luis</td>
  </tr>
<tr>
    <td>Fernández de la Torre</td>
    <td>Gonzalo</td>
</tr>
<tr>
    <td>Jiménez González</td>
    <td>Félix</td>
</tr>
</table>

<h1 align="center">3. Entidades a añadir</h1>
<ul>
    <li>Producto</li>
        <p>La entidad de producto representa los productos que se encuentran disponibles en la tienda. Si no están disponibles, se podrán realizar reservas.</p>
    <li>MatingOffer</li>
        <p>La entidad matingOffer será la responsable de ofertas de apareamiento de una mascota. Gracias a estas se podrán concertar citas con vistas al apareamiento.</p>
    <li>Cita</li>
        <p>Esta entidad se encargará de concertar los encuentros entre las mascotas, especificando datos como la fecha o el lugar entre otros.</p>
    <li>Booking</li>
        <p>La entidad de reservas es responsable de realizar la reserva del/de los objetos pertinentes a reservar por un cliente.</p>
    <li>Factura</li>
        <p style:"margin-top:5%">La función principal de la factura es la entrega de un recibo de una reserva.</p>
</ul>
<h1 align="center">4. Historias de Usuario</h1>
    <h2><a href = "https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/1">task-001</a></h2>
        <p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> poder crear una oferta de apareamiento 
        <strong>para</strong> que otros usuarios puedan concertar una cita conmigo.</p>
        <ul>
            <li><h3>Casos Positivos</h3></li>
                <p>Intento crear una oferta de apareamiento y la creo sin problemas.</p>
<table>
  <tr>
    <th><strong>Mating Offer</strong></th>
    <th>Datos de Entrada</th>
    <th>Salida</th>
  </tr>
<tr>
    <td>Nombre de la mascota</td>
    <td>pruebaFem</td>
    <td>pruebaFem</td>
  </tr>
<tr>
    <td>Descripción de la oferta</td>
    <td>New Offer Success</td>
    <td>New Offer Success</td>
  </tr>
</table>
            <li><h3>Casos Negativos</h3></li>
                <p>Intento crear una oferta de apareamiento y no me deja porque no tengo mascotas registradas.</<p>   
<table>
  <tr>
    <th><strong>Mating Offer</strong></th>
    <th>Datos de Entrada</th>
    <th>Salida</th>
  </tr>
<tr>
    <td>Nombre de la mascota</td>
    <td>pruebaFem</td>
    <td>-</td>
  </tr>
<tr>
    <td>Descripción de la oferta</td>
    <td>New Offer Success</td>
    <td>-</td>
  </tr>
</table>
</ul>
    <h2><a href = "https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/2">task-002</a></h2>
        <p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> una lista de resultados cuando acceda a la 
        <strong>parte</strong> de ofertas de apareamiento, para ver los animales disponibles.</p>
        <ul>
            <li><h3>Casos Positivos</h3></li>
                <p>Accedo al apartado de ofertas y veo las del gato Leo, el hamster Basil, la perra Rosy, el pájaro Lucky, la perra Jewel y el gato pruebaMasc</<p>
<table>
  <tr>
    <th><strong>Mating Offer y Mascota</strong></th>
    <th>Datos de Entrada</th>
    <th>Salida</th>
  </tr>
<tr>
    <td>Nombre de la mascota</td>
    <td>-</td>
    <td>{Leo, Basil, Rosy, Lucky, Jewel, pruebaMasc}</td>
  </tr>
<tr>
    <td>Descripción de la oferta</td>
    <td>-</td>
    <td>{Pequeño y peludo, Le gustan las pipas, Es muy seria, Huele a tabaco y berenjenas, Bombástica, Muy manso}</td>
  </tr>
<tr>
    <td>Tipo de la mascota</td>
    <td>-</td>
    <td>{cat, hamster, dog, bird, dog, cat}</td>
  </tr>
<tr>
    <td>Actions</td>
    <td>-</td>
    <td>{delete}</td>
  </tr>
<tr>
    <td>Detalles</td>
    <td>-</td>
    <td>{entrar}</td>
  </tr>
</table>
            <li><h3>Casos Negativos</h3></li>
                <p>Accedo al apartado de ofertas y me redirige a la página de Login, puesto que no he iniciado sesión.</p>
<table>
  <tr>
    <th><strong>Mating Offer</strong></th>
    <th>Datos de Entrada</th>
    <th>Salida</th>
  </tr>
<tr>
    <td>Nombre de la mascota</td>
    <td>-</td>
    <td>-</td>
  </tr>
<tr>
    <td>Descripción de la oferta</td>
    <td>-</td>
    <td>-</td>
  </tr>
<tr>
    <td>Tipo de la mascota</td>
    <td>-</td>
    <td>-</td>
  </tr>
<tr>
    <td>Actions</td>
    <td>-</td>
    <td>-</td>
  </tr>
<tr>
    <td>Detalles</td>
    <td>-</td>
    <td>-</td>
  </tr>
</table>
        </ul>
    <h2><a href = "https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/3">task-003</a></h2>
        <p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> una opción de eliminar mi oferta de                 
        apareamiento <strong>para</strong> que deje de estar disponible cuando ya no quiera cruzar a mi mascota.</p>
        <ul>
            <li><h3>Casos Positivos</h3></li>
                <p>Elimino la oferta de apareamiento sin problemas.</<p>
<table>
  <tr>
    <th><strong>Mating Offer</strong></th>
    <th>Datos de Entrada</th>
    <th>Salida</th>
  </tr>
<tr>
    <td>Nombre de la mascota</td>
    <td>pruebaMasc</td>
    <td>null</td>
  </tr>
<tr>
    <td>Descripción de la oferta</td>
    <td>Muy manso</td>
    <td>null</td>
  </tr>
<tr>
    <td>Tipo de la mascota</td>
    <td>cat</td>
    <td>null</td>
  </tr>
<tr>
    <td>Actions</td>
    <td>Delete</td>
    <td>null</td>
  </tr>
<tr>
    <td>Detalles</td>
    <td>Entrar</td>
    <td>null</td>
  </tr>
</table>
            <li><h3>Casos Negativos</h3></li>
                <p>Intento eliminar una oferta de apareamiento pero no puedo porque no es mía.</<p>
<table>
  <tr>
    <th><strong>Mating Offer</strong></th>
    <th>Datos de Entrada</th>
    <th>Salida</th>
  </tr>
<tr>
    <td>Nombre de la mascota</td>
    <td>pruebaMasc</td>
    <td>pruebaMasc</td>
  </tr>
<tr>
    <td>Descripción de la oferta</td>
    <td>Muy manso</td>
    <td>Muy manso</td>
  </tr>
<tr>
    <td>Tipo de la mascota</td>
    <td>cat</td>
    <td>cat</td>
  </tr>
<tr>
    <td>Actions</td>
    <td>Delete</td>
    <td>Delete</td>
  </tr>
<tr>
    <td>Detalles</td>
    <td>Entrar</td>
    <td>Entrar</td>
  </tr>
</table>
        </ul>
    <h2><a href = "https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/4">task-004</a></h2>
        <p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> ver la información completa relevante del 
        animal que elija <strong>para</strong> determinar si es un buen candidato para mi mascota.</p>
        <ul>
            <li><h3>Casos Positivos</h3></li>
                <p>Accedo a la información de una mascota y veo toda su información.</<p>
<table>
  <tr>
    <th><strong>Mating Offer, Cita y Mascota</strong></th>
    <th>Datos de Entrada</th>
    <th>Salida</th>
  </tr>
<tr>
    <td>Nombre de la mascota</td>
    <td>Leo</td>
    <td>Leo</td>
  </tr>
<tr>
    <td>Descripción de la oferta</td>
    <td>Pequeño y Peludo</td>
    <td>Pequeño y Peludo</td>
  </tr>
<tr>
    <td>Citas</td>
    <td>-</td>
    <td>Listado de Citas, con información de la mascota</td>
  </tr>
</table>
            <li><h3>Casos Negativos</h3></li>
                <p>Como usuario sin iniciar sesión, intento acceder a una mascota en el apartado de las ofertas y no me deja ver ningún resultado.</<p>
<table>
  <tr>
    <th><strong>Mating Offer, Cita y Mascota</strong></th>
    <th>Datos de Entrada</th>
    <th>Salida</th>
  </tr>
<tr>
    <td>Nombre de la mascota</td>
    <td>-</td>
    <td>-</td>
  </tr>
<tr>
    <td>Descripción de la oferta</td>
    <td>-</td>
    <td>-</td>
  </tr>
<tr>
    <td>Citas</td>
    <td>-</td>
    <td>-</td>
  </tr>
</table>
        </ul>
    <h2><a href = "https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/5">task-005</a></h2>
        <p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> un botón de concertar cita 
        <strong>para</strong> poder notificar al dueño del animal en cuestión de que me interesa cruzar a nuestras 
        mascotas.</p>
        <ul>
            <li><h3>Casos Positivos</h3></li>
                <p>Elijo la opción de concertar una cita y me deja elegir una lista de mis mascotas para elegir la que quiero cruzar.</<p>
            <li><h3>Casos Negativos</h3></li>
                <p>Elijo la opción de concertar cita y no me deja porque intento concertar una cita con una mascota propia.</<p>
        </ul>
    <h2><a href = "https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/6">task-006</a></h2>
        <p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> que salga una lista de mis mascotas 
        compatibles con la que he elegido <strong>para</strong> determinar cuál quiero cruzar.</p>
        <ul>
            <li><h3>Casos Positivos</h3></li>
                <p>Elijo una mascota para concertar una cita y me sale la lista para elegir la mía, con mis mascotas compatibles.</<p>
            <li><h3>Casos Negativos</h3></li>
                <p>Elijo una mascota para concertar una cita y no me deja elegir ninguna porque son todas demasiado mayores.</<p>
        </ul>
    <h2><a href = "https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/7">task-007</a></h2>
        <p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> un botón de aceptar en una cita 
        <strong>para</strong> poder cerrar el trato y cruzar las mascotas.</p>
        <ul>
            <li><h3>Casos Positivos</h3></li>
                <p>Pulso el botón de aceptar y la cita queda establecida.</<p>
            <li><h3>Casos Negativos</h3></li>
                <p>Pulso el botón de aceptar y me sale error, porque he elegido una fecha en el pasado.</<p>
        </ul>
    <h2><a href = "https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/8">task-008</a></h2>
        <p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> un botón de rechazar en una cita 
        <strong>para</strong> poder decidir si no es adecuada para mi mascota.</p>
        <ul>
            <li><h3>Casos Positivos</h3></li>
                <p>Rechazo la cita y el sistema me la deja de mostrar.</<p>
            <li><h3>Casos Negativos</h3></li>
                <p>Rechazo la cita y el sistema la sigue mostrando como pendiente.</<p>
        </ul>
    <h2><a href = "https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/9">task-009</a></h2>
        <p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> que se vea reflejado el estado de una cita 
        <strong>para</strong> saber si ha sido aceptada, rechazada o sigue en pendiente.</p>
        <ul>
            <li><h3>Casos Positivos</h3></li>
                <p>Miro una cita aceptada y el sistema me indica que está aceptada.</<p>
            <li><h3>Casos Negativos</h3></li>
                <p>Miro una cita aceptada y el sistema no me dice que esté aceptada ni pendiente.</<p>
        </ul>
    <h2><a href = "https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/10">task-010</a></h2>
        <p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> una lista de resultados cuando acceda a la 
        parte de Tienda, <strong>para</strong> ver los productos disponibles.</p>
        <ul>
            <li><h3>Casos Positivos</h3></li>
                <p>Accedo a la tienda y veo los productos disponibles.</<p>
<table>
  <tr>
    <th><strong>Producto y Booking</strong></th>
    <th>Datos de Entrada</th>
    <th>Salida</th>
  </tr>
<tr>
    <td>Nombre del producto</td>
    <td>-</td>
    <td>{Champú para perros, Arnés Challenger Roca, Benevo Para Gatos y Perros, Funda Para Cama de Perro, Kong Papi S}</td>
  </tr>
<tr>
    <td>Descripción del producto</td>
    <td>-</td>
    <td>{Champú para perros esencia de aloe, Diseñado para trabajos verticales y en altura, Lata de comida vegana y saludable para gatos y perros, Características de la Funda para cama de perro o animal domestico:Alto: 7 cm ± 1 cm., 	Diseñado para introducir comida en el interior y la mascota se entretenga sacándola}</td>
  </tr>
<tr>
    <td>Precio del producto</td>
    <td>-</td>
    <td>{9.6, 138.25, 4.29, 19.0, 4.49}</td>
  </tr>
<tr>
    <td>Stock</td>
    <td>-</td>
    <td>{30,20,200,45,60}</td>
  </tr>
<tr>
    <td>Enlace a reserva</td>
    <td>-</td>
    <td>{Book}</td>
  </tr>
<tr>
    <td>Delete</td>
    <td>-</td>
    <td>{Delete}</td>
  </tr>
</table>
            <li><h3>Casos Negativos</h3></li>
                <p>Accedo a la tienda y me redirige a la página de Login, puesto que no estoy logueado</<p>
<table>
  <tr>
    <th><strong>Producto y Booking</strong></th>
    <th>Datos de Entrada</th>
    <th>Salida</th>
  </tr>
<tr>
    <td>Nombre del producto</td>
    <td>-</td>
    <td>-</td>
  </tr>
<tr>
    <td>Descripción del producto</td>
    <td>-</td>
    <td>-</td>
  </tr>
<tr>
    <td>Precio del producto</td>
    <td>-</td>
    <td>-</td>
  </tr>
<tr>
    <td>Stock</td>
    <td>-</td>
    <td>-</td>
  </tr>
<tr>
    <td>Enlace a reserva</td>
    <td>-</td>
    <td>-</td>
  </tr>
<tr>
    <td>Delete</td>
    <td>-</td>
    <td>-</td>
  </tr>
</table>
        </ul>
    <h2><a href = "https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/11">task-011</a></h2>
        <p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> un botón de reservar producto 
        <strong>para</strong>, en caso de que haya en stock, se me reserve una (o varias) unidad(es).</p>
        <ul>
            <li><h3>Casos Positivos</h3></li>
                <p>Reservo un producto y luego procedo a su adquisición.</<p>
            <li><h3>Casos Negativos</h3></li>
                <p>He solicitado un producto pero no me deja adquirirlo porque he excedido las existencias.</<p>
        </ul>
    <h2><a href = "https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/12">task-012</a></h2>
        <p><strong>Como</strong> usuario de petinder, <strong>quiero</strong> que se pueda ver de una forma más visual cuando un producto se ha agotado y no se pueda reservar <strong>para</strong> que no me deje reservar un producto que no se encuentra disponible.</p>
        <ul>
            <li><h3>Casos Positivos</h3></li>
                <p>El stock del producto está a cero, y no se puede reservar, además que se visualiza en color rojo el stock y el botón de "Sold out".</<p>
            <li><h3>Casos Negativos</h3></li>
                <p>El stock es mayor que cero, por lo que se puede reservar.</<p>
        </ul>
    <h2><a href = "https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/13">task-013</a></h2>
        <p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> ver un listado de las reservas que he hecho <strong>para</strong> llevar un historial de las mismas.</p>
        <ul>
            <li><h3>Casos Positivos</h3></li>
                <p>Accedo a mi listado de reservas y veo 3 reservas que he hecho, que son champú, una correa y spray antipulgas.</<p>
            <li><h3>Casos Negativos</h3></li>
                <p>Accedo a mi listado de reservas y no muestra nada porque no he hecho reservas.</<p>
        </ul>
    <h2><a href = "https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/14">task-014</a></h2>
        <p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> poder eliminar una reserva <strong>para</strong> poder ver con claridad las actuales.</p>
        <ul>
            <li><h3>Casos Positivos</h3></li>
                <p>Elimino la reserva del champú.</<p>
            <li><h3>Casos Negativos</h3></li>
                <p>No me deja eliminar una reserva porque no estoy logueado.</<p>
        </ul>
    <h2><a href = "https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/15">task-015</a></h2>
        <p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> actualizar mis reservas.</p>
        <ul>
            <li><h3>Casos Positivos</h3></li>
                <p>Actualizo sin problema la reserva</<p>
            <li><h3>Casos Negativos</h3></li>
                <p>No se realiza la actualización porque se incrementa el número de productos reservados y no hay existencias.</<p>
        </ul>
    <h2><a href = "https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/16">task-016</a></h2>
        <p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> poder acceder a una vista detallada de las características de un producto en concreto <strong>para</strong> tener una idea visual del producto que voy a reservar.</p>
        <ul>
            <li><h3>Casos Positivos</h3></li>
                <p>Accedo a la vista de un producto y veo sus características.</<p>
<table>
  <tr>
    <th><strong>Producto</strong></th>
    <th>Datos de Entrada</th>
    <th>Salida</th>
  </tr>
<tr>
    <td>Nombre del producto</td>
    <td>-</td>
    <td>Champú Para Perros</td>
  </tr>
<tr>
    <td>Descripción del producto</td>
    <td>Champú para perros esencia de aloe</td>
    <td>Champú para perros esencia de aloe</td>
  </tr>
<tr>
    <td>Precio del producto</td>
    <td>9.6</td>
    <td>9.6</td>
  </tr>
<tr>
    <td>Stock</td>
    <td>30</td>
    <td>30</td>
  </tr>
<tr>
    <td>Imagen</td>
    <td>-</td>
    <td>https://www.tupienso.com/image/data/satisfaction/satisfaction-adult-medium.jpg</td>
  </tr>
</table>
            <li><h3>Casos Negativos</h3></li>
                <p>No puedo acceder ya que no estoy logueado</<p>
        </ul>
    <h2><a href = "https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/17">task-017</a></h2>
        <p><strong>Como</strong> administrador de PetClinic, <strong>quiero</strong> una funcionalidad que me permita crear productos <strong>para</strong> dar a conocer el stock al público.</p>
        <ul>
            <li><h3>Casos Positivos</h3></li>
                <p>Creo un producto exitosamente.</<p>
<table>
  <tr>
    <th><strong>Producto</strong></th>
    <th>Datos de Entrada</th>
    <th>Salida</th>
  </tr>
<tr>
    <td>Nombre del producto</td>
    <td>Comida para perros</td>
    <td>Comida para perros</td>
  </tr>
<tr>
    <td>Descripción del producto</td>
    <td>Nutrientes necesarios para tu mascota</td>
    <td>Nutrientes necesarios para tu mascota</td>
  </tr>
<tr>
    <td>Precio del producto</td>
    <td>15</td>
    <td>15</td>
  </tr>
<tr>
    <td>Stock</td>
    <td>30</td>
    <td>30</td>
  </tr>
<tr>
    <td>Url de la imagen</td>
    <td>https://www.tupienso.com/image/data/satisfaction/satisfaction-adult-medium.jpg</td>
    <td>https://www.tupienso.com/image/data/satisfaction/satisfaction-adult-medium.jpg</td>
  </tr>
</table>
            <li><h3>Casos Negativos</h3></li>
                <p>No puedo crear un producto porque no soy administrador.</<p>
<table>
  <tr>
    <th><strong>Producto</strong></th>
    <th>Datos de Entrada</th>
    <th>Salida</th>
  </tr>
<tr>
    <td>Nombre del producto</td>
    <td>-</td>
    <td>-</td>
  </tr>
<tr>
    <td>Descripción del producto</td>
    <td>-</td>
    <td>-</td>
  </tr>
<tr>
    <td>Precio del producto</td>
    <td>-</td>
    <td>-</td>
  </tr>
<tr>
    <td>Stock</td>
    <td>-</td>
    <td>-</td>
  </tr>
<tr>
    <td>Url de la imagen</td>
    <td>-</td>
    <td>-</td>
  </tr>
</table>
        </ul>
    <h2><a href = "https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/18">task-018</a></h2>
        <p><strong>Como</strong> administrador de PetClinic, <strong>quiero</strong> una funcionalidad que me permita eliminar productos <strong>para</strong> deshacerme de ellos si fuese necesario.</p>
        <ul>
            <li><h3>Casos Positivos</h3></li>
                <p>Elimino un producto exitosamente.</<p>
<table>
  <tr>
    <th><strong>Producto y Booking</strong></th>
    <th>Datos de Entrada</th>
    <th>Salida</th>
  </tr>
<tr>
    <td>Nombre del producto</td>
    <td>Champú Para Perros</td>
    <td>null</td>
  </tr>
<tr>
    <td>Descripción del producto</td>
    <td>Champú para perros esencia de aloe</td>
    <td>null</td>
  </tr>
<tr>
    <td>Precio del producto</td>
    <td>9.6</td>
    <td>null</td>
  </tr>
<tr>
    <td>Stock</td>
    <td>30</td>
    <td>null</td>
  </tr>
<tr>
    <td>Enlace a reserva</td>
    <td>Book</td>
    <td>null</td>
  </tr>
<tr>
    <td>Delete</td>
    <td>Delete</td>
    <td>null</td>
  </tr>
</table>
            <li><h3>Casos Negativos</h3></li>
                <p>No puedo eliminar un producto porque no soy administrador.</<p>
        </ul>
<table>
  <tr>
    <th><strong>Producto y Booking</strong></th>
    <th>Datos de Entrada</th>
    <th>Salida</th>
  </tr>
<tr>
    <td>Nombre del producto</td>
    <td>Champú Para Perros</td>
    <td>Champú Para Perros</td>
  </tr>
<tr>
    <td>Descripción del producto</td>
    <td>Champú para perros esencia de aloe</td>
    <td>Champú para perros esencia de aloe</td>
  </tr>
<tr>
    <td>Precio del producto</td>
    <td>9.6</td>
    <td>9.6</td>
  </tr>
<tr>
    <td>Stock</td>
    <td>30</td>
    <td>30</td>
  </tr>
<tr>
    <td>Enlace a reserva</td>
    <td>Book</td>
    <td>Book</td>
  </tr>
<tr>
    <td>Delete</td>
    <td>Delete</td>
    <td>Delete</td>
  </tr>
</table>
 <h2><a href = "https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/19">task-018</a></h2>
        <p><strong>Como</strong> usuario de PetClinic, <strong>quiero</strong> una funcionalidad que me permita crear comentarios <strong>para</strong> poder contactar con el administrador de la tienda para obtener información.</p>
        <ul>
            <li><h3>Casos Positivos</h3></li>
                <p>Se crea satisfactoriamente.</<p>
            <li><h3>Casos Negativos</h3></li>
                <p>No se crea satisfactoriamente debido a que sobrepasa el límite</<p>
 <h2><a href = "https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/20">task-018</a></h2>
        <p><strong>Como</strong> administrador de PetClinic, <strong>quiero</strong> una funcionalidad que me permita eliminar comentarios <strong>para</strong> poder eliminar aquellas peticiones ya atendidas.</p>
        <ul>
            <li><h3>Casos Positivos</h3></li>
                <p>Se elimina la petición satisfactoriamente.</<p>
            <li><h3>Casos Negativos</h3></li>
                <p>Un usuario no puede eliminar la petición ya que no es administrador.</<p>
<table>
<h1 align="center">Sprint 1</h1>
<h2>1.	Introducción</h2>
Petinder es una aplicación enfocada al apareamiento de mascotas, en la que los usuarios interesados en que sus mascotas tengan camadas puedan ponerse en contacto a través de un sistema de ofertas de apareamiento y citas. Además, esta plataforma tiene también un sistema de compra/reserva de productos para mascotas, con opción a compra digital.</br>
<h2>2.	Implementación de entidades</h2>
<li>1)	MatingOffer </li>
<p>Una matingOffer (u oferta de apareamiento) es la entidad encargada de mostrar el interés que tiene un usuario para que una mascota suya se aparee. En este sprint podremos ver, añadir y listar matingOffers.</p>
<li>2)	Cita </l1>
<p>Dentro de una MatingOffer podemos crear citas, en las que especificamos la mascota con la que queremos enlazar a la que se encuentra en la MatingOffer, el lugar y la fecha. En este sprint consideramos la posibilidad de crear, listar y ver una cita.</p>
<li>3)	Product </li>
<p>Una entidad Product, que permita ver el nombre, una breve descripción, el precio, el stock disponible y una foto. En este sprint podremos listar, eliminar, ver y crear productos (la creación y la eliminación se le reserva al administrador). <p>
<li>4)	Booking </li>
<p>Una entidad Booking, que permita realizar la reserva de un producto. Se pueden reservar una o varias unidades. En este sprint, consideramos las opciones de listar las reservas, reservar un producto (una o varias unidades) y eliminar una reserva. </p>
<li> 5)	Factura </li>
<p>Una entidad Factura, en la que guardamos los datos del producto reservado, la cantidad y el precio. </p>
<li> 3.	Nivel de Aspiración del Grupo </li>
<p>El grupo aspiraba al nivel 8, en el que se ha logrado realizar la implementación de 13 tareas del Backlog de 23 (56%), se ha llevado a cabo la integración de travis pero debido a la situación actual de confinamiento, la dificultad añadida de integrarse con la pareja y el no poder solicitar tutorías de manera más sencilla, no hemos podido completar los tests de todos los métodos.   </p>

<h2> 4.	División del Trabajo e Implementación </h2>
<p>El trabajo fue realizado por los cuatro miembros integrantes realizando la siguiente división de tareas:
Luis Pardo López y José María Fernández Zambrano : Realizarán las tareas para las entidades cita y matingOffer (incluyen los requisitos 1-12). Luis se encargará de las matingOffers y José María de las Citas.	Gonzalo Fernández de la Torre y Félix Jiménez González Realizarán las tareas para las entidades product y booking (requisitos 13-23), encargándose Félix de los productos y Gonzalo de la implementación de las reservas.</p>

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

<h1 align="center">Sprint 2</h1>
<h1 align="center">Sprint 3</h1>