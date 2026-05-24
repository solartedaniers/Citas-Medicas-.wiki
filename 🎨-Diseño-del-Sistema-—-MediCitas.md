# 🌐 Diagrama de Contexto

<html>
<body>
<!--StartFragment--><blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300"><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Esta vista muestra cómo MediCitas se relaciona con el mundo exterior. El sistema — <strong>Spring Boot + Angular</strong> — actúa como una caja negra central, rodeada por cinco actores que interactúan con él desde afuera.</p>
</blockquote>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">👥 Actores del Sistema</h3>
<div class="overflow-x-auto w-full px-2 mb-6">
Actor | Qué le envía al sistema | Qué recibe del sistema
-- | -- | --
🧑‍🤝‍🧑 Paciente | Datos de registro, credenciales, solicitudes de citas | Token de seguridad, lista de citas, confirmaciones
🩺 Profesional de la Salud | Horarios disponibles, diagnósticos | Agenda del día, lista de pacientes asignados
🛠️ Administrador | Gestión de usuarios, roles y especialidades | Reportes y listados completos del sistema
🗄️ Base de Datos | Responde consultas de datos | Recibe y persiste citas, horarios y refresh tokens
🔐 Servicio JWT | Valida tokens en cada petición protegida | Genera tokens firmados al iniciar sesión

</div>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">🔍 Descripción de cada actor</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>🧑‍🤝‍🧑 Paciente</strong> — Es el usuario final de la app y la relación más frecuente del sistema, ocurriendo decenas de veces al día. Le entrega sus datos de registro, credenciales de login e información para agendar citas. El sistema le responde con su token, la lista de citas y las confirmaciones de lo solicitado.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>🩺 Profesional de la Salud</strong> — No agenda, él atiende. Le envía al sistema sus horarios disponibles y los diagnósticos de sus pacientes. El sistema le devuelve su agenda del día y la lista de pacientes asignados. Es una relación bidireccional donde el médico informa y el sistema organiza.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>🛠️ Administrador</strong> — Controla el tablero de mandos. No interactúa con citas directamente — gestiona usuarios, asigna roles y maneja las especialidades del catálogo. Recibe reportes y listados que le dan visibilidad completa de todo lo que ocurre.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>🗄️ Base de Datos</strong> — Aparece como actor externo porque desde esta perspectiva es un sistema separado. MediCitas le envía todo lo que necesita persistir y le consulta esos datos cuando los necesita. Es la <strong>memoria permanente</strong> del sistema.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>🔐 Servicio JWT</strong> — El guardián de seguridad, invisible para el usuario pero presente en cada interacción autenticada. Al iniciar sesión genera un token firmado; en cada petición protegida valida ese token.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300">
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">💡 <strong>Conclusión:</strong> MediCitas no existe solo — vive en una red de relaciones donde cada actor tiene un rol preciso y diferente. Ningún actor hace lo que hace otro, y el sistema es el coordinador central que recibe, procesa y responde a todos ellos de forma ordenada.</p>
</blockquote>
<!--EndFragment-->
</body>
</html>
#

<img width="921" height="410" alt="image" src="https://github.com/user-attachments/assets/07cbafaa-dff3-470c-a747-8d1648319b9c" />




#



# 🏗️ Vista Física (Componentes Internos)


<html>
<body>
<!--StartFragment--><blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300"><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Esta vista muestra cómo está repartida la inteligencia del sistema por dentro. No se ve el código ni las tablas — se ven los <strong>seis módulos funcionales</strong> que componen MediCitas y cómo conversan entre sí.</p>
</blockquote>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">🧩 Los Seis Módulos</h3>
<div class="overflow-x-auto w-full px-2 mb-6">
Módulo | Responsabilidad
-- | --
📅 Gestión de Citas y Agendas | Coordinador central del negocio médico
🔐 Autenticación y Seguridad | Guardián de entrada — valida identidad antes de cualquier operación sensible
👥 Gestión de Usuarios y Perfiles | Provee el contexto del rol: paciente, médico o administrador
🗓️ Gestión de Horarios | Expone los bloques de atención disponibles por profesional
🏥 Gestión de Especialidades | Mantiene el catálogo/árbol de categorías médicas
🗄️ Persistencia de Datos | Solo guarda y recupera — no toma decisiones ni aplica reglas

</div>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">🔍 Descripción de cada módulo</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>📅 Gestión de Citas y Agendas</strong> — El componente con más conexiones, y tiene todo el sentido. Agendar una cita no es simple: antes de confirmarla, el sistema necesita saber quién eres (Autenticación), qué perfil tienes (Gestión de Usuarios), cuándo atiende el médico (Gestión de Horarios) y en qué especialidad trabaja (Gestión de Especialidades). Solo con todas esas respuestas puede proceder. Es el <strong>coordinador central</strong> del negocio médico.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>🔐 Autenticación y Seguridad</strong> — El guardián de entrada. Antes de que cualquier operación sensible ocurra, este componente valida la identidad del usuario. No es cada módulo implementando su propia seguridad — hay una sola puerta y todos pasan por ella. Eso centraliza el control y evita que un módulo sea más permisivo que otro.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>👥 Gestión de Usuarios y Perfiles</strong> — Provee el contexto de la persona autenticada. Saber que alguien tiene un token válido no es suficiente — el sistema también necesita saber si es paciente, médico o administrador para decidir qué puede ver y hacer.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>🗓️ Gestión de Horarios</strong> — Expone los bloques de atención disponibles. Cuando un paciente elige un médico, este componente dice en qué momentos puede atenderlo. Es la <strong>fuente de verdad</strong> sobre la disponibilidad.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>🏥 Gestión de Especialidades</strong> — Actúa como el catálogo del sistema. Cuando alguien busca un médico, puede filtrar por especialidad — cardiología, pediatría, neurología. Mantiene ese árbol de categorías actualizado y lo pone a disposición de Gestión de Citas.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>🗄️ Persistencia de Datos</strong> — Intencionalmente el más silencioso. No toma decisiones ni aplica reglas — solo guarda y recupera. Todos los demás componentes le depositan información y le piden información, pero ninguno sabe cómo está almacenada por dentro. Esa separación es deliberada: si mañana se cambiara PostgreSQL por otra tecnología, <strong>este sería el único componente que se tocaría</strong>.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300">
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">💡 <strong>Conclusión:</strong> MediCitas tiene una arquitectura donde cada módulo tiene una responsabilidad bien definida y diferente a la de los demás. Pueden evolucionar de forma independiente, pueden ser probados de forma independiente, y cuando algo falla es fácil identificar cuál de los seis es el responsable.</p></blockquote><!--EndFragment-->
</body>
</html>

#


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
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">🗺️ Capas de Infraestructura</h3>
<div role="group" aria-label="Código" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_10ocf_9 _ghost_10ocf_96" type="button" aria-label="Copiar al portapapeles" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;"><span><span>👤 Usuario (PC / Celular)
</span></span><span>        ↓ HTTPS :443
</span><span>┌─────────────────────────────┐
</span><span>│  🎨 VERCEL                  │
</span><span>│  Angular (compilado)        │
</span><span>│  Sirve HTML + CSS + JS      │
</span><span>└─────────────────────────────┘
</span><span>        ↓ HTTPS :443
</span><span>┌─────────────────────────────┐
</span><span>│  ⚙️ RENDER                  │
</span><span>│  Docker → Spring Boot JAR   │
</span><span>│  Tomcat interno :8081       │
</span><span>│  🔐 JwtUtil (tokens)        │
</span><span>└─────────────────────────────┘
</span><span>        ↓ JDBC + SSL :6543
</span><span>┌─────────────────────────────┐
</span><span>│  🗄️ SUPABASE                │
</span><span>│  Session Pooler             │
</span><span>│  PostgreSQL                 │
</span><span>│  5 tablas del sistema       │
</span><span>└─────────────────────────────┘</span></code></pre></div></div>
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

#

<img width="921" height="606" alt="image" src="https://github.com/user-attachments/assets/9d37cb86-138b-42a2-94f0-27dfbd795e47" />


#