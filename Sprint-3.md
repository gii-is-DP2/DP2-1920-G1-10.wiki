<h1 align="center">Sprint 3</h1>
<h2>Introducción</h2>
Este Sprint corresponde con las pruebas de Integración y las pruebas E2E de la aplicación, entre otras. Para el desarrollo de dichas pruebas se ha necesitado primeramente completar en su totalidad cuatro de las cinco entidades a implementar.<br><br>Además se ha seguido trabajando con la misma asignación de historias de usuario que se tenían implementadas en la página principal de la wiki, con la misma asignación de Entidades-Alumnos. Por ello, los grupos de trabajo siguen siendo:<br><br><li>José María Fernández Zambrano y Luis Pardo López</li>
<li>Gonzalo Fernández de la Torre y Félix Jiménez González</li>
<h2>Nivel de Aspiración del Grupo </h2>
El grupo aspira a una aplicación de nivel 2, con 5 entidades (la quinta será desarrollada en el último sprint) y 20 historias de usuario, de las cuales 12 engloban a dos entidades (reserva/producto y matingOffer/pet) y al menos una engloba a tres entidades (cita/matingOffer/pet).
<h2>Justificación</h2>
<strong><li>Nivel hasta 6 puntos. Debe incluir:</strong></li><ul>
<br><li><strong>Al menos un escenario positivo y un escenario negativo definidos por cada historia de usuario.</strong></li>
Los cuales están definidos en la wiki principal del repositorio.
<li><strong>Desarrollo de pruebas de integración con la base de datos.<strong></li>
Para el desarrollo de estas pruebas implementamos las pruebas de servicio y las pruebas de repositorio para querys customizadas (es decir, aquellas clases que contengan la anotación @DataJpaTest). <br>Además se modifican los ficheros application.properties, application-mysql.properties y el pom para integrar la base de datos mysql. Para ejecutar estos tests se utilizará una nueva "Run Configuration" que integre la base de datos.
<li><strong>Desarrollo de pruebas de interfaz de usuario para al menos 6 de las historias de usuario definidas para el proyecto, cubriendo todos los escenarios definidos para ellas<strong></li>
Explicado en el Nivel hasta 8 puntos.
</ul>
<strong><li>Nivel hasta 8 puntos. Debe incluir:</strong></li><ul>
<br><li><strong>Todos los requisitos del nivel hasta 6 puntos</strong></li>
Se encuentran definidos arriba.
<li><strong>Desarrollo de pruebas de interfaz de usuario para al menos 9 de las historias de usuario definidas para el proyecto, cubriendo todos los escenarios definidos para ellas.<strong></li>
Se han realizado las pruebas para 8 historias de usuario, que es el <strong>88.9%</strong> del total.
<li><strong>Desarrollo de pruebas end-to-end en los controladores de la aplicación.<strong></li>
Se han realizado las pruebas e2e de las cuatro entidades que se están implementando en el momento. Para ello, hemos utilizados las anotaciones necesarias para instanciar el contexto de la aplicación sin lanzar Tomcat, así como usando los roles que serían necesarios para que funcionen los métodos. Estas anotaciones son:
<br><br>@ExtendWith(SpringExtension.class)
<br>@SpringBootTest(webEnvironment=SpringBootTest.WebEnvironment.MOCK)
<br>@AutoConfigureMockMvc
<br>@Transactional
<br>@WithMockUser(username="admin1",authorities= {"admin"})
</ul>
Además, se ha intentado integrar travis, agregando un archivo application-mysql-travis.properties y modificando el travis.yml.
<h2>Retrospectiva del equipo</h2>
<table>
  <tr>
    <th>Apellidos</th>
    <th>Nombre</th>
    <th>Horas</th>
  </tr>
  <tr>
    <td>Fernández Zambrano</td>
    <td>José María</td>
    <td>48.8</td>
  </tr>
<tr>
    <td>Pardo López</td>
    <td>Luis</td>
    <td>51.2</td>
  </tr>
<tr>
    <td>Fernández de la Torre</td>
    <td>Gonzalo</td>
    <td>48.4</td>
</tr>
<tr>
    <td>Jiménez González</td>
    <td>Félix</td>
    <td>53.7</td>
</tr>
</table>

En este sprint se ha podido completar todas las partes que teníamos previstas, no obstante el único problema que no hemos sabido gestionar ha sido la integración continua con Travis, ya que al ejecutar los test muchos fallaban, aun ejecutándose satisfactoriamente con la configuración añadida para integrar la aplicación con MySQL. </br>

Mientras que la mayoría de los test eran fáciles de realizar y no han dado mucha problemática, notamos que hemos tenido que pausarnos bastante con los test de Integración. Por otro lado los test de Interfaz de Usuarios, que creíamos que iban a ser los más tediosos, resultaron ser los primeros en ser completados. </br>

El trabajo que se ha llevado a cabo y el demandado por la asignatura es el siguiente:
<li><strong>85% de las historias de usuario implementadas</strong></li>
Se han llevado a cabo el 90% (18/20).
<li><strong>Pruebas unitarias implementadas para todas esas historias de usuario</strong></li>
Realizadas
<li><strong>Pruebas de integración implementadas</strong></li>
Realizadas
<li><strong>85% de las pruebas de interfaz de usuario implementadas</strong></li>
Se ha realizado el 88'88% (8/9). </br></br>
En general la comunicación del grupo ha sido excelente y ha habido mucho apoyo a los demás compañeros. Creemos que esto ha sido fundamental para completar a tiempo este Sprint. </br>




