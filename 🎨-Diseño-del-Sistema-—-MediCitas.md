# 🌐 Diagrama de Contexto

<html>
<body>
<!--StartFragment--><blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300"><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Esta vista muestra cómo se relaciona con el mundo exterior. El círculo del centro representa todo mi sistema — Spring Boot más Angular — como una sola caja negra, y lo que rodea ese círculo son los cinco actores que interactúan con él desde afuera.</p>
</blockquote>


</div>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">🔍 Descripción de cada actor</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>🧑‍🤝‍🧑 Paciente</strong> — Es el usuario final de la app. Él le entrega al sistema sus datos de registro, sus credenciales de login y la información cuando quiere agendar una cita. El sistema le responde con su token de seguridad, la lista de sus citas y las confirmaciones de lo que solicitó. Es la relación más frecuente — la que ocurre decenas de veces al día.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>🩺 Profesional de la Salud</strong> — Él no agenda, él atiende. Le envía al sistema sus horarios disponibles y los diagnósticos de sus pacientes. El sistema le devuelve su agenda del día y la lista de pacientes que tiene asignados. Es una relación bidireccional donde el médico informa y el sistema organiza.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>🛠️ Administrador</strong> — No interactúa con citas directamente — su trabajo es gestionar usuarios, asignar roles y manejar las especialidades del catálogo. El sistema le devuelve reportes y listados que le permiten tener visibilidad completa de todo lo que ocurre.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>🗄️ Base de Datos</strong> — Aparece como actor externo porque desde la perspectiva de esta vista, es un sistema separado. MediCitas le envía todo lo que necesita persistir — citas, horarios, refresh tokens — y le consulta esos mismos datos cuando los necesita. Es la memoria permanente del sistema.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>🔐 Servicio JWT</strong> — El guardián de seguridad, Cada vez que alguien inicia sesión, el sistema le pide que genere un token firmado. Cada vez que alguien hace una petición protegida, el sistema le pide que valide ese token. Es invisible para el usuario pero está presente en absolutamente cada interacción autenticada.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300">
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">💡 <strong>Conclusión:</strong>Lo que esta vista deja claro de un vistazo es que MediCitas no existe solo — vive en una red de relaciones donde cada actor tiene un rol preciso y diferente. Ningún actor hace lo que hace otro, y el sistema es el coordinador central que recibe, procesa y responde a todos ellos de forma ordenada.</p>
</blockquote>
<!--EndFragment-->
</body>
</html>

# 👁️ Vista De Contexto

<img width="921" height="410" alt="image" src="https://github.com/user-attachments/assets/07cbafaa-dff3-470c-a747-8d1648319b9c" />




#



# 🏗️ Vista Física


<html>
<body>
<!--StartFragment--><blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300"><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Esta vista muestra cómo está repartida la inteligencia del sistema por dentro. No se ve el código, no se ven las clases, no se ven las tablas — se ven los seis módulos funcionales que componen MediCitas y cómo conversan entre sí para hacer que todo funcione.</p>
</blockquote>

</div>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold"> # 🔍 Descripción de cada módulo</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>📅 Gestión de Citas y Agendas</strong> — El componente con más conexiones, y tiene todo el sentido. Agendar una cita no es simple: antes de confirmarla, el sistema necesita saber quién eres (Autenticación), qué perfil tienes (Gestión de Usuarios), cuándo atiende el médico (Gestión de Horarios) y en qué especialidad trabaja (Gestión de Especialidades). Solo con todas esas respuestas puede proceder. Es el <strong>coordinador central</strong> del negocio médico.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>🔐 Autenticación y Seguridad</strong> — El guardián de entrada. Antes de que cualquier operación sensible ocurra, este componente valida la identidad del usuario. No es cada módulo implementando su propia seguridad — hay una sola puerta y todos pasan por ella. Eso centraliza el control y evita que un módulo sea más permisivo que otro.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>👥 Gestión de Usuarios y Perfiles</strong> — Provee el contexto de la persona autenticada. Saber que alguien tiene un token válido no es suficiente — el sistema también necesita saber si es paciente, médico o administrador para decidir qué puede ver y hacer.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>🗓️ Gestión de Horarios</strong> — Expone los bloques de atención disponibles. Cuando un paciente elige un médico, este componente dice en qué momentos puede atenderlo. Es la <strong>fuente de verdad</strong> sobre la disponibilidad.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>🏥 Gestión de Especialidades</strong> — Actúa como el catálogo del sistema. Cuando alguien busca un médico, puede filtrar por especialidad — cardiología, pediatría, neurología. Mantiene ese árbol de categorías actualizado y lo pone a disposición de Gestión de Citas.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>🗄️ Persistencia de Datos</strong> — Intencionalmente el más silencioso. No toma decisiones ni aplica reglas — solo guarda y recupera. Todos los demás componentes le depositan información y le piden información, pero ninguno sabe cómo está almacenada por dentro. Esa separación es deliberada: si mañana se cambiara PostgreSQL por otra tecnología, <strong>este sería el único componente que se tocaría</strong>.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300">
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">💡 <strong>Conclusión:</strong> Lo que esta vista deja claro en conjunto es que MediCitas tiene una arquitectura donde cada módulo tiene una responsabilidad bien definida y diferente a la de los demás. Pueden evolucionar de forma independiente, pueden ser probados de forma independiente, y cuando algo falla es fácil identificar cuál de los seis es el responsable.</p></blockquote><!--EndFragment-->
</body>
</html>

# 👁️ Vista Fisica


<img width="921" height="500" alt="image" src="https://github.com/user-attachments/assets/106a5e01-0d15-433b-b09b-c46f2aa49a40" />


#


# 🧠 Vista Lógica



#




#




# ☁️ Vista de Despliegue

<html>
<body>
<!--StartFragment--><blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300"><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Esta vista muestra dónde vive realmente la aplicación cuando no está corriendo en una computadora local. Es el mapa de la <strong>infraestructura real</strong> que sostiene MediCitas en la nube.</p>
</blockquote>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">

<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">🔍 Recorrido de una Petición</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Paso 1 — 🎨 Capa de Presentación (Vercel)</strong>
El usuario abre la app desde su PC o celular. Se conecta a <strong>Vercel</strong> por HTTPS en el puerto 443, que entrega los archivos compilados de Angular — HTML, CSS y JavaScript listos para ejecutarse en el navegador. Hasta aquí no hay lógica de negocio, solo pantallas.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Paso 2 — ⚙️ Capa de Lógica (Render)</strong>
Cuando el usuario hace algo — iniciar sesión, agendar una cita, consultar horarios — Angular envía la petición a <strong>Render</strong>. Allí corre el JAR de Spring Boot dentro de un contenedor Docker, lo que garantiza que el entorno es siempre el mismo. Tomcat escucha internamente en el puerto 8081, pero Render pone un proxy enfrente que recibe en el 443 y redirige al 8081. Aquí también vive <strong>JwtUtil</strong>, que genera y valida los tokens de seguridad en cada petición.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Paso 3 — 🗄️ Capa de Datos (Supabase)</strong>
Cuando Spring Boot necesita guardar o consultar datos, se conecta a <strong>Supabase</strong> usando JDBC con SSL obligatorio. La conexión pasa primero por el Session Pooler en el puerto 6543, que administra las conexiones eficientemente para que la base de datos no se sature.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">📊 Tablas en la Base de Datos</h3>
<div class="overflow-x-auto w-full px-2 mb-6">
Tabla | Descripción
-- | --
usuarios | Pacientes, profesionales y administradores
citas | Registro de todas las citas del sistema
especialidades | Catálogo de especialidades médicas
horarios_disponibles | Bloques de atención por profesional
menu_especialidades | Árbol jerárquico de especialidades

</div>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300">
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">💡 <strong>Conclusión:</strong> Una arquitectura completamente en la nube donde nadie necesita tener nada instalado ni encendido para que la app funcione. Basta con compartir la URL de Vercel y cualquier persona puede usar MediCitas desde cualquier dispositivo.</p></blockquote><!--EndFragment-->
</body>
</html>

# # 👁️ Vista De Despliegue

<img width="921" height="606" alt="image" src="https://github.com/user-attachments/assets/9d37cb86-138b-42a2-94f0-27dfbd795e47" />


#