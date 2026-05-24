<html>
<body>
<!--StartFragment--><h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">🛡️ RNF01 — Seguridad</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Las contraseñas deben almacenarse <strong>hasheadas con BCrypt</strong>. La comunicación debe protegerse con <strong>JWT firmado</strong>. Las rutas privadas deben validar <strong>token y rol</strong> en cada petición.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">⚡ RNF02 — Rendimiento</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">El sistema debe responder a las peticiones de agendamiento y consulta de slots en <strong>menos de 2 segundos</strong> bajo carga normal.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">🖥️ RNF03 — Usabilidad</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">La interfaz debe ser <strong>responsive, intuitiva y accesible</strong> desde navegadores modernos sin instalación adicional.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">🟢 RNF04 — Disponibilidad</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">El sistema debe estar disponible al menos el <strong>99% del tiempo</strong> en horario de atención.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">🧱 RNF05 — Mantenibilidad</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">El código debe seguir <strong>principios SOLID</strong> con separación clara en capas:</p>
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
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_10ocf_9 _ghost_10ocf_96" type="button" aria-label="Copiar al portapapeles" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;"><span><span>controller → service → repository → dto</span></span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Esto facilita modificaciones sin afectar otras capas.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">📈 RNF06 — Escalabilidad</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">La arquitectura debe permitir <strong>agregar nuevos tipos de profesionales y especialidades</strong> sin cambios estructurales en el modelo de herencia.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">🔗 RNF07 — Integridad de Datos</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">El sistema debe <strong>evitar conflictos de horario</strong>: no se puede agendar dos citas al mismo profesional en el mismo slot.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">🌐 RNF08 — Compatibilidad</h2>
<div class="overflow-x-auto w-full px-2 mb-6">

Capa | Tecnología
-- | --
🎨 Frontend | Chrome, Firefox y Edge (versiones actuales)
⚙️ Backend | Java 21
🗄️ Base de datos | PostgreSQL 14+

<html>
<body>
<!--StartFragment--><h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">🌳 RNF09 — Recursividad Real</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">El sistema debe implementar <strong>recursividad real</strong> tanto en:</p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>Backend:</strong> construcción del árbol en memoria con condición de rompimiento explícita</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>Frontend:</strong> renderizado del árbol con <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">ng-template</code> auto-referencial</li>
</ul>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">La profundidad del árbol debe ser <strong>ilimitada sin cambios de código</strong>.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">📌 Resumen</h2>
<div class="overflow-x-auto w-full px-2 mb-6">

ID | Atributo | Descripción corta
-- | -- | --
RNF01 | 🛡️ Seguridad | BCrypt + JWT firmado
RNF02 | ⚡ Rendimiento | Respuesta < 2 segundos
RNF03 | 🖥️ Usabilidad | Interfaz responsive e intuitiva
RNF04 | 🟢 Disponibilidad | 99% uptime en horario de atención
RNF05 | 🧱 Mantenibilidad | Principios SOLID, capas separadas
RNF06 | 📈 Escalabilidad | Nuevos roles/especialidades sin cambios estructurales
RNF07 | 🔗 Integridad | Sin conflictos de horario
RNF08 | 🌐 Compatibilidad | Java 21 + PostgreSQL 14+ + navegadores modernos
RNF09 | 🌳 Recursividad | Árbol ilimitado sin cambios de código


</body>
</html>


</body>
</html>