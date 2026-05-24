<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Requerimientos Funcionales y No Funcionales — MediCitas</h1>
<h2>Problema General</h2>
<p>Actualmente, muchos centros de salud gestionan las citas médicas de forma manual o con sistemas poco eficientes, lo que genera:</p>
<ul>
<li>Pérdida de tiempo en la asignación de citas</li>
<li>Dificultad para organizar agendas</li>
<li>Falta de control sobre disponibilidad de profesionales</li>
<li>Errores en la programación (citas duplicadas o mal asignadas)</li>
</ul>
<p><strong>Pregunta problema:</strong></p>
<blockquote>
<p>¿Cómo desarrollar una aplicación web que permita gestionar de manera eficiente la reserva, cancelación y administración de citas médicas entre pacientes y profesionales de salud?</p>
</blockquote>
<p><strong>Actores del sistema:</strong></p>
<ul>
<li>Pacientes</li>
<li>Profesionales de la salud</li>
<li>Administrador</li>
</ul>
<hr>
<h2>Requerimientos Funcionales</h2>

ID | Requisito
-- | --
RF01 | El sistema debe permitir que un nuevo usuario se registre como paciente proporcionando nombre, correo, contraseña, género, tipo de documento, número de documento, teléfono y edad.
RF02 | El sistema debe autenticar usuarios mediante correo y contraseña, generando un token JWT de acceso (1h) y un refresh token (24h).
RF03 | El sistema debe permitir al administrador crear, editar y eliminar especialidades médicas.
RF04 | El sistema debe permitir al administrador asignar roles a usuarios, cambiar su estado (activo/inactivo) y eliminarlos.
RF05 | El sistema debe permitir al administrador asignar una especialidad a un profesional.
RF06 | El sistema debe permitir al profesional definir sus horarios de disponibilidad por día de semana con hora de inicio y fin.
RF07 | El sistema debe permitir al paciente agendar una cita seleccionando especialidad, profesional, fecha y un slot disponible de 15 minutos.
RF08 | El sistema debe permitir al paciente cancelar o reprogramar sus propias citas pendientes.
RF09 | El sistema debe permitir al profesional completar una cita registrando un diagnóstico, o reprogramarla con una justificación obligatoria.
RF10 | El sistema debe permitir al administrador visualizar todas las citas del sistema filtradas por estado.
RF11 | El sistema debe permitir a cualquier usuario actualizar su información de perfil (nombre, foto, género y teléfono si es paciente).
RF12 | El sistema debe renovar automáticamente el token de acceso usando el refresh token cuando expire, y cerrar sesión si el refresh también expira.
RF13 | El sistema debe permitir al administrador gestionar un árbol de especialidades médicas con niveles jerárquicos ilimitados (raíz → hijo → nieto), donde cada nodo puede tener un padre del mismo tipo (relación recursiva). El árbol debe poder ser reorganizado mediante arrastrar y soltar, y solo los nodos activos deben ser visibles para los pacientes.
RF14 | El sistema debe permitir al profesional visualizar su historial de citas completadas, agrupadas por paciente, mostrando fecha, motivo y diagnóstico registrado. Este historial es de solo lectura.


<p><strong>Flujo de una petición:</strong></p>
<ol>
<li>El usuario abre la app desde el navegador → se conecta a <strong>Vercel</strong></li>
<li>Realiza una acción (login, agendar cita) → Angular llama a la API en <strong>Render</strong></li>
<li>Spring Boot procesa la lógica y consulta/guarda datos en <strong>Supabase</strong> vía JDBC + SSL</li>
</ol></body></html><!--EndFragment-->
</body>
</html>