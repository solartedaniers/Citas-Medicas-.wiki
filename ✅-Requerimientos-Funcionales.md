Funcionalidades concretas que el sistema debe realizar para satisfacer las necesidades de los usuarios.
<html>
<body>
<!--StartFragment--><h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">👤 RF01 — Registro de Paciente</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">El sistema debe permitir que un nuevo usuario se registre como paciente proporcionando <strong>nombre, correo, contraseña, género, tipo de documento, número de documento, teléfono y edad.</strong></p>
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">🔐 RF02 — Autenticación con JWT</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">El sistema debe autenticar usuarios mediante correo y contraseña, generando un <strong>token JWT de acceso (1h)</strong> y un <strong>refresh token (24h).</strong></p>
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">🏥 RF03 — Gestión de Especialidades (Admin)</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">El sistema debe permitir al administrador <strong>crear, editar y eliminar</strong> especialidades médicas.</p>
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">👥 RF04 — Gestión de Usuarios (Admin)</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">El sistema debe permitir al administrador <strong>asignar roles</strong> a usuarios, <strong>cambiar su estado</strong> (activo/inactivo) y <strong>eliminarlos.</strong></p>
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">🩺 RF05 — Asignación de Especialidad a Profesional</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">El sistema debe permitir al administrador <strong>asignar una especialidad</strong> a un profesional.</p>
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">🗓️ RF06 — Horarios de Disponibilidad</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">El sistema debe permitir al profesional <strong>definir sus horarios de disponibilidad</strong> por día de semana con hora de inicio y fin.</p>
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">📅 RF07 — Agendar Cita Médica</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">El sistema debe permitir al paciente <strong>agendar una cita</strong> seleccionando especialidad, profesional, fecha y un <strong>slot disponible de 15 minutos.</strong></p>
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">🔄 RF08 — Cancelar o Reprogramar Cita (Paciente)</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">El sistema debe permitir al paciente <strong>cancelar o reprogramar</strong> sus propias citas pendientes.</p>
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">📝 RF09 — Completar Cita con Diagnóstico</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">El sistema debe permitir al profesional <strong>completar una cita registrando un diagnóstico</strong>, o reprogramarla con una justificación obligatoria.</p>
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">📊 RF10 — Visualización de Todas las Citas (Admin)</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">El sistema debe permitir al administrador <strong>visualizar todas las citas</strong> del sistema filtradas por estado.</p>
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">🙍 RF11 — Actualización de Perfil</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">El sistema debe permitir a cualquier usuario <strong>actualizar su información de perfil</strong> (nombre, foto, género y teléfono si es paciente).</p>
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">♻️ RF12 — Renovación Automática de Token</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">El sistema debe <strong>renovar automáticamente el token</strong> de acceso usando el refresh token cuando expire, y cerrar sesión si el refresh también expira.</p>
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">🌳 RF13 — Árbol Jerárquico de Especialidades</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">El sistema debe permitir al administrador gestionar un <strong>árbol de especialidades médicas con niveles jerárquicos ilimitados</strong> (raíz → hijo → nieto), reorganizable mediante arrastrar y soltar. Solo los nodos activos son visibles para los pacientes.</p>
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">📋 RF14 — Historial de Citas del Profesional</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">El sistema debe permitir al profesional <strong>visualizar su historial de citas completadas</strong>, agrupadas por paciente, mostrando fecha, motivo y diagnóstico registrado. Este historial es de solo lectura.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">📌 Resumen</h2>
<div class="overflow-x-auto w-full px-2 mb-6">
ID | Requisito | Actor
-- | -- | --
RF01 | Registro de paciente | 🧑‍🤝‍🧑 Paciente
RF02 | Autenticación JWT | 👥 Todos
RF03 | Gestión de especialidades | 🛠️ Admin
RF04 | Gestión de usuarios | 🛠️ Admin
RF05 | Asignar especialidad a profesional | 🛠️ Admin
RF06 | Definir horarios de disponibilidad | 🩺 Profesional
RF07 | Agendar cita médica | 🧑‍🤝‍🧑 Paciente
RF08 | Cancelar o reprogramar cita | 🧑‍🤝‍🧑 Paciente
RF09 | Completar cita con diagnóstico | 🩺 Profesional
RF10 | Visualizar todas las citas | 🛠️ Admin
RF11 | Actualizar perfil | 👥 Todos
RF12 | Renovación automática de token | ⚙️ Sistema
RF13 | Árbol jerárquico de especialidades | 🛠️ Admin
RF14 | Historial de citas completadas | 🩺 Profesional

</div><!--EndFragment-->
</body>
</html>