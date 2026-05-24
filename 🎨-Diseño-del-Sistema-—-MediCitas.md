<html>
<body>
<!--StartFragment--><h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">🌐 Diagrama de Contexto</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Esta vista muestra cómo el sistema se relaciona con el mundo exterior. El sistema (Spring Boot + Angular) actúa como una <strong>caja negra central</strong>, rodeada por cinco actores externos.</p>
<div class="overflow-x-auto w-full px-2 mb-6">
Actor | Interacción con el sistema
-- | --
🧑‍🤝‍🧑 Paciente | Envía datos de registro, credenciales y solicitudes de citas. Recibe tokens, citas y confirmaciones.
🩺 Profesional de la Salud | Envía horarios y diagnósticos. Recibe su agenda y listado de pacientes.
🛠️ Administrador | Gestiona usuarios, roles y especialidades. Recibe reportes y listados.
🗄️ Base de Datos | Persiste y devuelve citas, horarios y refresh tokens.
🔐 Servicio JWT | Genera y valida tokens en cada interacción autenticada.

</div>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300">
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">🌟 <strong>Resultado:</strong> Una arquitectura completamente en la nube donde basta compartir la URL de Vercel para que cualquier persona use MediCitas desde cualquier dispositivo.</p></blockquote><!--EndFragment-->
</body>
</html>