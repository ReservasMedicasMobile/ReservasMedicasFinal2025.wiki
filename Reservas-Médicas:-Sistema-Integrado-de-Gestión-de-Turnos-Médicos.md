<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Proyecto Reservas Médicas</h1>
<h2>Introducción</h2>
<p>El sistema Reservas Médicas nació como respuesta a la creciente necesidad de centros médicos por digitalizar sus servicios de gestión de turnos. Desarrollado inicialmente como proyecto académico, la plataforma ha evolucionado hasta convertirse en una solución dual (web y móvil) que permite a pacientes gestionar sus consultas médicas de forma remota y a los profesionales organizar mejor su agenda.</p>
<p>La principal motivación detrás del desarrollo fue abordar las dificultades que enfrentan tanto pacientes como personal médico en el proceso tradicional de reserva de turnos: largos tiempos de espera telefónica, desorganización en agendas, y falta de seguimiento centralizado de historiales clínicos.</p>
<h2>Arquitectura del Sistema</h2>
<p>Actualmente, el proyecto se divide en dos componentes principales interconectados mediante un backend compartido:</p>
<h3>Reservas Médicas Web</h3>
<p><strong>Repositorio</strong>: https://github.com/ReservasMedicasMobile/ReservasMedicasWeb</p>
<p><strong>Stack tecnológico</strong>:</p>
<ul>
<li><strong>Frontend</strong>: HTML5, CSS3, JavaScript con framework Bootstrap</li>
<li><strong>Backend</strong>: Django con Django REST Framework</li>
<li><strong>Base de datos</strong>: Gestionada mediante el ORM de Django</li>
<li><strong>Pagos</strong>: Integración con Stripe mediante microservicio en Node.js</li>
</ul>
<h3>Reservas Médicas Mobile</h3>
<p><strong>Repositorio</strong>: https://github.com/ReservasMedicasMobile/ReservasMedicasMobile</p>
<p><strong>Stack tecnológico</strong>:</p>
<ul>
<li><strong>Desarrollo</strong>: Android Studio</li>
<li><strong>Lenguaje principal</strong>: Java</li>
<li><strong>Comunicación API</strong>: Biblioteca Volley</li>
<li><strong>Auth</strong>: Tokens JWT</li>
<li><strong>UI</strong>: XML siguiendo principios de Material Design</li>
</ul>
<h2>Funcionalidades Implementadas</h2>
<h3>Plataforma Web</h3>
<p>La versión web del sistema permite:</p>
<ul>
<li><strong>Autenticación multirrol</strong>: Registro e inicio de sesión diferenciado para pacientes, profesionales y administradores</li>
<li><strong>Gestión de turnos</strong>: Búsqueda y visualización de disponibilidad</li>
<li><strong>Sistema básico de carrito</strong>: Permite seleccionar varios turnos antes de finalizar</li>
<li><strong>Perfil de usuario</strong>: Visualización y edición de datos personales</li>
<li><strong>Procesamiento de pagos</strong>: Integración con pasarela Stripe</li>
</ul>
<h3>Aplicación Móvil</h3>
<p>La versión Android ofrece:</p>
<ul>
<li><strong>Autenticación de pacientes</strong>: Registro e inicio de sesión exclusivo para usuarios-pacientes</li>
<li><strong>Reserva simplificada</strong>: Proceso directo de selección y confirmación de turnos</li>
<li><strong>Seguimiento de consultas</strong>: Panel de visualización de turnos confirmados y pasados</li>
<li><strong>Historial clínico</strong>: Acceso a información médica del paciente</li>
<li><strong>Perfil personal</strong>: Visualización y modificación de datos del usuario</li>
</ul>
<h2>Estado Actual y Puntos de Mejora</h2>
<p>Durante las pruebas de uso y evaluación del proyecto, identificamos varios aspectos que requieren atención en la próxima fase de desarrollo:</p>

Componente | Estado Actual | Propuesta de Mejora
-- | -- | --
Carrito de compras | Implementación básica en web, inexistente en móvil | Desarrollar versión robusta en web e incorporar funcionalidad en móvil
Historial clínico | Disponible solo en versión móvil | Extender funcionalidad a plataforma web
Pagos | Funcional en web mediante Stripe | Incorporar pasarela de pagos en la app móvil
Persistencia de datos | Carrito temporal por sesión | Implementar persistencia asociada a cuenta de usuario
Experiencia de usuario | Diferenciada entre plataformas | Unificar flujos de trabajo y diseño visual


<h2>Hoja de Ruta</h2>
<p>Para la próxima versión del sistema, hemos establecido las siguientes prioridades:</p>
<ol>
<li>
<p><strong>Rediseño del carrito de compras</strong>:</p>
<ul>
<li>Persistencia asociada a usuario registrado</li>
<li>Sincronización entre dispositivos y plataformas</li>
<li>Mejora visual del proceso de checkout</li>
</ul>
</li>
<li>
<p><strong>Uniformidad de experiencia</strong>:</p>
<ul>
<li>Implementar historial clínico en versión web</li>
<li>Estandarizar flujos de reserva entre plataformas</li>
</ul>
</li>
<li>
<p><strong>Integración completa de pagos</strong>:</p>
<ul>
<li>Incorporar pasarela de pagos nativa en la app móvil</li>
<li>Mejorar validaciones y seguridad en transacciones</li>
</ul>
</li>
<li>
<p><strong>Posibles expansiones futuras</strong>:</p>
<ul>
<li>Evaluación de incorporación de productos relacionados (medicamentos, servicios adicionales)</li>
<li>Implementación de sistema de recordatorios y notificaciones</li>
<li>Desarrollo de estadísticas e informes para profesionales</li>
</ul>
</li>
</ol>
<h2>Conclusiones</h2>
<p>El proyecto Reservas Médicas ha demostrado ser una solución viable para la digitalización de servicios de salud en entornos académicos y podría expandirse hacia implementaciones profesionales con las mejoras propuestas.</p>
<p>Los desafíos principales encontrados durante el desarrollo incluyeron la sincronización de datos entre plataformas y la gestión segura de información médica sensible, aspectos que continuarán siendo prioritarios en futuras iteraciones.</p>
<p>El código fuente está disponible en los repositorios vinculados anteriormente, donde se aceptan contribuciones que se alineen con los objetivos del proyecto y los estándares establecidos por el equipo de desarrollo.</p></body></html><!--EndFragment-->
</body>
</html>