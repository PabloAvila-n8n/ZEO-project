ZEO — Plataforma de Gestión de Proyectos Subvencionados
Plataforma web desarrollada a medida para CEOE Ávila que centraliza la gestión integral de proyectos subvencionados: desde la fase de licitación hasta la justificación final ante el organismo financiador.

¿Qué es ZEO?
ZEO cubre el ciclo de vida completo de los proyectos subvencionados que gestiona CEOE Ávila, incluyendo programas de tipo OAP (talleres de orientación), PROA (itinerarios de inserción) y proyectos europeos con Work Packages.
La plataforma permite a cuatro perfiles de usuario —Gerencia, Project Manager, Técnico y Controller— colaborar en un entorno seguro, multi-tenant y con permisos estrictamente definidos por rol.
Funcionalidades principales

Licitación y checklist documental — seguimiento de requisitos y documentación para cada convocatoria, con escáner IA de pliegos.
Gestión del equipo y horas — imputación de horas por actividad/itinerario/WP, con control de límites salariales y prorrateo automático.
Gastos y facturas — registro, categorización y validación de gastos elegibles por proyecto.
Actividades, itinerarios y Work Packages — módulos específicos por tipo de programa con seguimiento de participantes y asistencia.
Bridge de justificación — generación automática del paquete de justificación (CSVs + evidencias renombradas) listo para entrega.
Analítica de Gerencia — visión consolidada del estado financiero y de ejecución de todos los proyectos.
Servicios a socios — registro de mentorías y formaciones vinculadas a proyectos.


Stack tecnológico
CapaTecnologíaFrontendReact + Vite + TypeScriptUIshadcn/ui + Tailwind CSSBackend / DBSupabase (Postgres 15 + RLS)AuthSupabase Auth (invite-only)StorageSupabase StorageEdge FunctionsDeno + TypeScriptIAGemini 1.5 Pro (solo desde servidor)ValidaciónZod
La arquitectura es multi-tenant con Row Level Security activo en todas las tablas. Ninguna consulta puede cruzar datos entre organizaciones.

Entorno de desarrollo
Este repositorio está conectado con Lovable como entorno principal de desarrollo. El código generado por Lovable se sincroniza aquí automáticamente. Las Edge Functions complejas y optimizaciones técnicas se desarrollan con Claude Code directamente sobre este repo.
Flujo de trabajo

Los prompts de construcción se redactan en el entorno de PM (Claude Cowork).
Lovable ejecuta el prompt y genera/modifica el código → sincroniza con este repo.
Las Edge Functions o lógica compleja se implementan con Claude Code.
Cada módulo se verifica con los cuatro roles antes de cerrar.
