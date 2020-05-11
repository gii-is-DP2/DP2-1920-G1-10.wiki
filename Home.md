<h1 align="center">Índice</h1>
1. Introducción<br>
2. Miembros del Equipo G1-10<br>
3. Entidades a añadir<br>
4. Historias de Usuario<br>
<h1 align="center">1. Introducción</h1>
<p>PeTinder es una extensión de la plataforma Petclinic, que se centra en el cruce de mascotas en la que los usuarios
    pueden concertar citas.<br>En la misma aplicación, se realiza un sistema de tienda, que permite catalogar los
    productos disponibles en la tienda y realizar reservas de los mismos.</p>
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
    <p>La entidad de producto representa los productos que se encuentran disponibles en la tienda. Si no están
        disponibles, se podrán realizar reservas.</p>
    <li>MatingOffer</li>
    <p>La entidad matingOffer será la responsable de ofertas de apareamiento de una mascota. Gracias a estas se podrán
        concertar citas con vistas al apareamiento.</p>
    <li>Cita</li>
    <p>Esta entidad se encargará de concertar los encuentros entre las mascotas, especificando datos como la fecha o el
        lugar entre otros.</p>
    <li>Booking</li>
    <p>La entidad de reservas es responsable de realizar la reserva del/de los objetos pertinentes a reservar por un
        cliente.</p>
    <li>Comentarios</li>
    <p style:"margin-top:5%">La función principal de peticiones/comentarios es que el usuario tenga la posibilidad de
        realizar peticiones al administrador.</p>
</ul>
<h1 align="center">4. Historias de Usuario</h1>
<h2><a href="https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/1">task-001</a></h2>
<p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> poder crear una oferta de apareamiento
    <strong>para</strong> que otros usuarios puedan concertar una cita conmigo.</p>
<ul>
    <li>
        <h3>Casos Positivos</h3>
    </li>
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
    <li>
        <h3>Casos Negativos</h3>
    </li>
    <p>Intento crear una oferta de apareamiento y no me deja porque no tengo mascotas registradas.</p>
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
            <td>New Offer Success</td>
            <td>Offert cant create whithout pet</td>
        </tr>
    </table>
</ul>
<h2><a href="https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/2">task-002</a></h2>
<p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> una lista de resultados cuando acceda a la
    <strong>parte</strong> de ofertas de apareamiento, para ver los animales disponibles.</p>
<ul>
    <li>
        <h3>Casos Positivos</h3>
    </li>
    <p>Accedo al apartado de ofertas y veo las del gato Leo, el hamster Basil, la perra Rosy, el pájaro Lucky, la perra
        Jewel y el gato pruebaMasc</<p>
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
                <td>{Pequeño y peludo, Le gustan las pipas, Es muy seria, Huele a tabaco y berenjenas, Bombástica, Muy
                    manso}</td>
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
        <li>
            <h3>Casos Negativos</h3>
        </li>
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
<h2><a href="https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/3">task-003</a></h2>
<p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> una opción de eliminar mi oferta de
    apareamiento <strong>para</strong> que deje de estar disponible cuando ya no quiera cruzar a mi mascota.</p>
<ul>
    <li>
        <h3>Casos Positivos</h3>
    </li>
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
        <li>
            <h3>Casos Negativos</h3>
        </li>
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
<h2><a href="https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/4">task-004</a></h2>
<p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> ver la información completa relevante del
    animal que elija <strong>para</strong> determinar si es un buen candidato para mi mascota.</p>
<ul>
    <li>
        <h3>Casos Positivos</h3>
    </li>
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
        <li>
            <h3>Casos Negativos</h3>
        </li>
        <p>Como usuario sin iniciar sesión, intento acceder a una mascota en el apartado de las ofertas y no me deja ver
            ningún resultado.</<p>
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
<h2><a href="https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/5">task-005</a></h2>
<p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> un botón de concertar cita
    <strong>para</strong> poder notificar al dueño del animal en cuestión de que me interesa cruzar a nuestras
    mascotas.</p>
<ul>
    <li>
        <h3>Casos Positivos</h3>
    </li>
    <p>Elijo la opción de concertar una cita y me deja elegir una lista de mis mascotas para elegir la que quiero
        cruzar.</<p>
        <table>
            <tr>
                <th><strong>Cita</strong></th>
                <th>Datos de Entrada</th>
                <th>Salida</th>
            </tr>
            <tr>
                <td>Nombre de la mascota</td>
                <td>pruebaFem</td>
                <td>pruebaFem</td>
            </tr>
            <tr>
                <td>sSegunda mascota</td>
                <td>leo</td>
                <td>leo</td>
            </tr>
            <tr>
                <td>Descripción de la oferta</td>
                <td>New cita Success</td>
                <td>New cita Success</td>
            </tr>

        </table>
        <h3>
            <li>Casos Negativos
        </h3>
        </li>
        <p>Elijo la opción de concertar cita y no me deja porque intento concertar una cita con una mascota propia.</<p>
            <table>
                <tr>
                    <th><strong>Cita</strong></th>
                    <th>Datos de Entrada</th>
                    <th>Salida</th>
                </tr>
                <tr>
                    <td>Nombre de la mascota</td>
                    <td>pruebaFem</td>
                    <td>-</td>
                </tr>
                <tr>
                    <td>sSegunda mascota</td>
                    <td>pruebaFem</td>
                    <td>-</td>
                </tr>

                <tr>
                    <td>Descripción de la oferta</td>
                    <td>New cita Success</td>
                    <td>-</td>
                </tr>
            </table>
</ul>
<h2><a href="https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/6">task-006</a></h2>
<p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> que salga una lista de mis mascotas
    compatibles con la que he elegido <strong>para</strong> determinar cuál quiero cruzar.</p>
<ul>
    <li>
        <h3>Casos Positivos</h3>
    </li>
    <p>Elijo una mascota para concertar una cita y me sale la lista para elegir la mía, con mis mascotas compatibles.
    </p>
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
            <td>Actions</td>
            <td>-</td>
            <td>{crear}</td>
        </tr>
    </table>
    <li>
        <h3>Casos Negativos</h3>
    </li>
    <p>Elijo una mascota para concertar una cita y no me deja elegir ninguna porque son todas demasiado mayores.</p>
    <table>
        <tr>
            <th><strong>Mating Offer y Mascota</strong></th>
            <th>Datos de Entrada</th>
            <th>Salida</th>
        </tr>
        <tr>
            <td>Nombre de la mascota</td>
            <td>-</td>
            <td>{}</td>
        </tr>

        <tr>
            <td>Actions</td>
            <td>-</td>
            <td>{crear}</td>
        </tr>

    </table>
</ul>
<h2><a href="https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/7">task-007</a></h2>
<p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> un botón de aceptar en una cita
    <strong>para</strong> poder cerrar el trato y cruzar las mascotas.</p>
<ul>
    <li>
        <h3>Casos Positivos</h3>
    </li>
    <p>Pulso el botón de aceptar y la cita queda establecida.</<p>
        <table>
            <tr>
                <th><strong>Cita</strong></th>
                <th>Datos de Entrada</th>
                <th>Salida</th>
            </tr>
            <tr>
                <td>Nombre de la mascota</td>
                <td>pruebaFem</td>
                <td>pruebafem</td>
            </tr>
            <tr>
                <td>sSegunda mascota</td>
                <td>leo</td>
                <td>leo</td>
            </tr>

            <tr>
                <td>Boton</td>
                <td>Aceptar</td>
                <td>aceptar</td>
            </tr>
            <tr>
                <td>Status</td>
                <td>Acepted</td>
                <td>Acepted</td>
            </tr>
        </table>
        <li>
            <h3>Casos Negativos</h3>
        </li>
        <p>Pulso el botón de aceptar y me sale error, porque he elegido una fecha en el pasado.</<p>
            <table>
                <tr>
                    <th><strong>Cita</strong></th>
                    <th>Datos de Entrada</th>
                    <th>Salida</th>
                </tr>
                <tr>
                    <td>Nombre de la mascota</td>
                    <td>pruebaFem</td>
                    <td>pruebafem</td>
                </tr>
                <tr>
                    <td>sSegunda mascota</td>
                    <td>leo</td>
                    <td>leo</td>
                </tr>

                <tr>
                    <td>Boton</td>
                    <td>Aceptar</td>
                    <td>-</td>
                </tr>
                <tr>
                    <td>Status</td>
                    <td>pending</td>
                    <td>Error, fecha no valida</td>
                </tr>
            </table>
</ul>
<h2><a href="https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/8">task-008</a></h2>
<p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> un botón de rechazar en una cita
    <strong>para</strong> poder decidir si no es adecuada para mi mascota.</p>
<ul>
    <li>
        <h3>Casos Positivos</h3>
    </li>
    <p>Rechazo la cita y el sistema me la deja de mostrar.</<p>
        <table>
            <tr>
                <th><strong>Cita</strong></th>
                <th>Datos de Entrada</th>
                <th>Salida</th>
            </tr>
            <tr>
                <td>Nombre de la mascota</td>
                <td>pruebaFem</td>
                <td>pruebafem</td>
            </tr>
            <tr>
                <td>sSegunda mascota</td>
                <td>leo</td>
                <td>leo</td>
            </tr>


            <tr>
                <td>Status</td>
                <td>Acepted</td>
                <td>Acepted</td>
            </tr>
        </table>
        <li>
            <h3>Casos Negativos</h3>
        </li>
        <p>Rechazo la cita y el sistema la sigue mostrando como pendiente.</<p>
            <table>
                <tr>
                    <th><strong>Cita</strong></th>
                    <th>Datos de Entrada</th>
                    <th>Salida</th>
                </tr>
                <tr>
                    <td>Nombre de la mascota</td>
                    <td>pruebaFem</td>
                    <td>pruebafem</td>
                </tr>
                <tr>
                    <td>sSegunda mascota</td>
                    <td>leo</td>
                    <td>leo</td>
                </tr>

                <tr>
                    <td>Boton</td>
                    <td>rechazar</td>
                    <td>rechazar</td>
                </tr>
                <tr>
                    <td>Status</td>
                    <td>Pending</td>
                    <td>pending</td>
                </tr>
            </table>
</ul>
<h2><a href="https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/9">task-009</a></h2>
<p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> que se vea reflejado el estado de una cita
    <strong>para</strong> saber si ha sido aceptada, rechazada o sigue en pendiente.</p>
<ul>
    <li>
        <h3>Casos Positivos</h3>
    </li>
    <p>Miro una cita aceptada y el sistema me indica que está aceptada.</<p>
        <li>
            <h3>Casos Negativos</h3>
        </li>
        <p>Miro una cita aceptada y el sistema no me dice que esté aceptada ni pendiente.</<p>
</ul>
<h2><a href="https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/10">task-010</a></h2>
<p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> una lista de resultados cuando acceda a la
    parte de Tienda, <strong>para</strong> ver los productos disponibles.</p>
<ul>
    <li>
        <h3>Casos Positivos</h3>
    </li>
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
                <td>{Champú para perros, Arnés Challenger Roca, Benevo Para Gatos y Perros, Funda Para Cama de Perro,
                    Kong Papi S}</td>
            </tr>
            <tr>
                <td>Descripción del producto</td>
                <td>-</td>
                <td>{Champú para perros esencia de aloe, Diseñado para trabajos verticales y en altura, Lata de comida
                    vegana y saludable para gatos y perros, Características de la Funda para cama de perro o animal
                    domestico:Alto: 7 cm ± 1 cm., Diseñado para introducir comida en el interior y la mascota se
                    entretenga sacándola}</td>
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
        <li>
            <h3>Casos Negativos</h3>
        </li>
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
<h2><a href="https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/11">task-011</a></h2>
<p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> un botón de reservar producto
    <strong>para</strong>, en caso de que haya en stock, se me reserve una (o varias) unidad(es).</p>
<ul>
    <li>
        <h3>Casos Positivos</h3>
    </li>
    <p>Reservo un producto y luego procedo a su adquisición.</<p>
        <table>
            <tr>
                <th><strong>Booking</strong></th>
                <th>Datos de Entrada</th>
                <th>Salida</th>

            </tr>
            <tr>
                <td>Producto</td>
                <td>-</td>
                <td>Champu para perros</td>
            </tr>
            <tr>
                <td>Numero de productos</td>
                <td>-</td>
                <td>4</td>
            </tr>
            <tr>
                <td>Fecha</td>
                <td>-</td>
                <td>23-05-2019</td>
            </tr>
            <tr>
                <td>Actions</td>
                <td>-</td>
                <td>Delete</td>
            </tr>

        </table>
        <li>
            <h3>Casos Negativos</h3>
        </li>
        <p>He solicitado un producto pero no me deja adquirirlo porque he excedido las existencias.</p>
        <table>
            <tr>
                <th><strong>Booking</strong></th>
                <th>Datos de Entrada</th>
                <th>Salida</th>

            </tr>
            <tr>
                <td>Producto</td>
                <td>-</td>
                <td>-</td>
            </tr>
            <tr>
                <td>Numero de productos</td>
                <td>-</td>
                <td>-</td>
            </tr>
            <tr>
                <td>Fecha</td>
                <td>-</td>
                <td>-</td>
            </tr>
            <tr>
                <td>Actions</td>
                <td>-</td>
                <td>-</td>
            </tr>

        </table>
</ul>
<h2><a href="https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/12">task-012</a></h2>
<p><strong>Como</strong> usuario de petinder, <strong>quiero</strong> que se pueda ver de una forma más visual cuando un
    producto se ha agotado y no se pueda reservar <strong>para</strong> que no me deje reservar un producto que no se
    encuentra disponible.</p>
<ul>
    <li>
        <h3>Casos Positivos</h3>
    </li>
    <p>El stock del producto está a cero, y no se puede reservar, además que se visualiza en color rojo el stock y el
        botón de "Sold out".</p>
    <table>
        <tr>
            <th><strong>Productos y Booking</strong></th>
            <th>Datos de Entrada</th>
            <th>Salida</th>

        </tr>
        <tr>
            <td>Nombre del Producto</td>
            <td>Champu para perros</td>
            <td>Champu para perros</td>
        </tr>
        <tr>
            <td>Descripción del producto</td>
            <td>Champú para perros esencia de aloe</td>
            <td>Champú para perros esencia de aloe</td>
        </tr>

        <tr>
            <td>Precio</td>
            <td>9.6</td>
            <td>9.6</td>
        </tr>
        <tr>
            <td>Stock</td>
            <td>30</td>
            <td>0</td>
        </tr>
        <tr>
            <td>Actions</td>
            <td>Book</td>
            <td>Sold Out</td>
        </tr>
        <tr>
            <td>Actions</td>
            <td>-</td>
            <td>Delete</td>
        </tr>

    </table>
    <li>
        <h3>Casos Negativos</h3>
    </li>
    <p>El stock es mayor que cero, por lo que se puede reservar.</p>
    <table>
        <tr>
            <th><strong>Productos y Booking</strong></th>
            <th>Datos de Entrada</th>
            <th>Salida</th>

        </tr>
        <tr>
            <td>Nombre del Producto</td>
            <td>Champu para perros</td>
            <td>Champu para perros</td>
        </tr>
        <tr>
            <td>Descripción del producto</td>
            <td>Champú para perros esencia de aloe</td>
            <td>Champú para perros esencia de aloe</td>
        </tr>

        <tr>
            <td>Precio</td>
            <td>9.6</td>
            <td>9.6</td>
        </tr>
        <tr>
            <td>Stock</td>
            <td>30</td>
            <td>20</td>
        </tr>
        <tr>
            <td>Actions</td>
            <td>Book</td>
            <td>Book</td>
        </tr>
        <tr>
            <td>Actions</td>
            <td>Delete</td>
            <td>Delete</td>
        </tr>

    </table>
</ul>
<h2><a href="https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/13">task-013</a></h2>
<p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> ver un listado de las reservas que he hecho
    <strong>para</strong> llevar un historial de las mismas.</p>
<ul>
    <li>
        <h3>Casos Positivos</h3>
    </li>
    <p>Accedo a mi listado de reservas y veo 3 reservas que he hecho, que son champú, una correa y benevo.</p>
    <table>
        <tr>
            <th><strong>Booking</strong></th>
            <th>Datos de Entrada</th>
            <th>Salida</th>

        </tr>
        <tr>
            <td>Producto</td>
            <td>-</td>
            <td>{Champú para perros, Arnés Challenger Roca, Benevo Para Gatos}</td>
        </tr>
        <tr>
            <td>Numero de productos</td>
            <td>-</td>
            <td>{4,10,8}</td>
        </tr>
        <tr>
            <td>Fecha</td>
            <td>-</td>
            <td>{2013-05-1,2013-05-2,2013-05-3}</td>
        </tr>
        <tr>
            <td>Actions</td>
            <td>-</td>
            <td>{Delete, Delete, Delete}</td>
        </tr>

    </table>
    <li>
        <h3>Casos Negativos</h3>
    </li>
    <p>Accedo a mi listado de reservas y no muestra nada porque no he hecho reservas.</p>
    <table>
        <tr>
            <th><strong>Booking</strong></th>
            <th>Datos de Entrada</th>
            <th>Salida</th>

        </tr>
        <tr>
            <td>Producto</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>Numero de productos</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>Fecha</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>Actions</td>
            <td>-</td>
            <td>-</td>
        </tr>

    </table>
</ul>
<h2><a href="https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/14">task-014</a></h2>
<p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> poder eliminar una reserva <strong>para</strong>
    poder ver con claridad las actuales.</p>
<ul>
    <li>
        <h3>Casos Positivos</h3>
    </li>
    <p>Elimino la reserva del champú.</p>
    <table>
        <tr>
            <th><strong>Booking</strong></th>
            <th>Datos de Entrada</th>
            <th>Salida</th>

        </tr>
        <tr>
            <td>Producto</td>
            <td>Champú para perros</td>
            <td>-</td>
        </tr>
        <tr>
            <td>Numero de productos</td>
            <td>4</td>
            <td>-</td>
        </tr>
        <tr>
            <td>Fecha</td>
            <td>2020-05-1</td>
            <td>-</td>
        </tr>
        <tr>
            <td>Actions</td>
            <td>Delete</td>
            <td>-</td>
        </tr>

    </table>
    <li>
        <h3>Casos Negativos</h3>
    </li>
    <p>No me deja eliminar una reserva porque no estoy logueado.</p>
    <table>
        <tr>
            <th><strong>Booking</strong></th>
            <th>Datos de Entrada</th>
            <th>Salida</th>

        </tr>
        <tr>
            <td>Producto</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>Numero de productos</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>Fecha</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>Actions</td>
            <td>-</td>
            <td>-</td>
        </tr>

    </table>
</ul>
<h2><a href="https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/15">task-015</a></h2>
<p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> actualizar mis reservas.</p>
<ul>
    <li>
        <h3>Casos Positivos</h3>
    </li>
    <p>Actualizo sin problema la reserva</<p>
        <table>
            <tr>
                <th><strong>Booking</strong></th>
                <th>Datos de Entrada</th>
                <th>Salida</th>

            </tr>
            <tr>
                <td>Producto</td>
                <td>Champú para perros</td>
                <td>Champú para perros</td>
            </tr>
            <tr>
                <td>Numero de productos</td>
                <td>4</td>
                <td>8</td>
            </tr>
            <tr>
                <td>Fecha</td>
                <td>2020-05-1</td>
                <td>2020-05-3</td>
            </tr>
            <tr>
                <td>Actions</td>
                <td>Delete</td>
                <td>Delete</td>
            </tr>

        </table>

        <li>
            <h3>Casos Negativos</h3>
        </li>
        <p>No se realiza la actualización porque se incrementa el número de productos reservados y no hay existencias.
        </p>
        <table>
            <tr>
                <th><strong>Booking</strong></th>
                <th>Datos de Entrada</th>
                <th>Salida</th>

            </tr>
            <tr>
                <td>Producto</td>
                <td>Champú para perros</td>
                <td>Champú para perros</td>
            </tr>
            <tr>
                <td>Numero de productos</td>
                <td>4</td>
                <td>4</td>
            </tr>
            <tr>
                <td>Fecha</td>
                <td>2020-05-1</td>
                <td>2020-05-1</td>
            </tr>
            <tr>
                <td>Actions</td>
                <td>Delete</td>
                <td>Delete</td>
            </tr>

        </table>
</ul>
<h2><a href="https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/16">task-016</a></h2>
<p><strong>Como</strong> usuario de PeTinder, <strong>quiero</strong> poder acceder a una vista detallada de las
    características de un producto en concreto <strong>para</strong> tener una idea visual del producto que voy a
    reservar.</p>
<ul>
    <li>
        <h3>Casos Positivos</h3>
    </li>
    <p>Accedo a la vista de un producto y veo sus características.</p>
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
    <li>
        <h3>Casos Negativos</h3>
    </li>
    <p>No puedo acceder ya que no estoy logueado</p>
</ul>
<h2><a href="https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/17">task-017</a></h2>
<p><strong>Como</strong> administrador de PetClinic, <strong>quiero</strong> una funcionalidad que me permita crear
    productos <strong>para</strong> dar a conocer el stock al público.</p>
<ul>
    <li>
        <h3>Casos Positivos</h3>
    </li>
    <p>Creo un producto exitosamente.</p>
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
    <li>
        <h3>Casos Negativos</h3>
    </li>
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
<h2><a href="https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/18">task-018</a></h2>
<p><strong>Como</strong> administrador de PetClinic, <strong>quiero</strong> una funcionalidad que me permita eliminar
    productos <strong>para</strong> deshacerme de ellos si fuese necesario.</p>
<ul>
    <li>
        <h3>Casos Positivos</h3>
    </li>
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
        <li>
            <h3>Casos Negativos</h3>
        </li>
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
<h2><a href="https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/19">task-019</a></h2>
<p><strong>Como</strong> usuario de PetClinic, <strong>quiero</strong> una funcionalidad que me permita crear
    comentarios <strong>para</strong> poder contactar con el administrador de la tienda para obtener información.</p>
<ul>
    <li>
        <h3>Casos Positivos</h3>
    </li>
    <p>Se crea satisfactoriamente.</<p>
        <li>
            <h3>Casos Negativos</h3>
        </li>
        <p>No se crea satisfactoriamente debido a que sobrepasa el límite</<p>
</ul>
<h2><a href="https://github.com/gii-is-DP2/DP2-1920-G1-10/issues/20">task-020</a></h2>
<p><strong>Como</strong> administrador de PetClinic, <strong>quiero</strong> una funcionalidad que me permita eliminar
    comentarios <strong>para</strong> poder eliminar aquellas peticiones ya atendidas.</p>
<ul>
    <li>
        <h3>Casos Positivos</h3>
    </li>
    <p>Se elimina la petición satisfactoriamente.</<p>
        <li>
            <h3>Casos Negativos</h3>
        </li>
        <p>Un usuario no puede eliminar la petición ya que no es administrador.</<p>
</ul>
<table>