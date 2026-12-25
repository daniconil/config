# Configuración personal de Pi y dotfiles

Este repositorio sincroniza la configuración que uso con **[Pi](https://pi.dev)** (agente de coding) y mi shell.  
Los archivos se copian desde sus ubicaciones originales en `$HOME` a este repo mediante `sync.sh`.

---

## Estructura del repositorio

```
config-sync/
├── .pi/
│   ├── fallback-chains.json        # Cadenas de fallo de modelos (pi-fallback-provider)
│   └── agent/
│       └── autorouter.json         # Reglas de enrutamiento automático (pi-litellm-autorouter)
├── .zshrc                          # Configuración de Zsh
└── sync.sh                         # Script de sincronización (copia → commit)
```

---

## Qué hace cada archivo

| Archivo | Propósito |
|---|---|
| `.pi/fallback-chains.json` | Define la cadena de respaldo `fallback/simple`. Si el primer modelo falla, el proveedor de fallback puede probar el siguiente según los errores que gestione. |
| `.pi/agent/autorouter.json` | Configura el **Autorouter** de Pi: clasifica las peticiones en tiers (`SIMPLE`, `MEDIUM`, `COMPLEX`, `REASONING`) mediante heurísticas y reglas por palabras clave. |
| `.zshrc` | Mi configuración personal de Zsh (aliases, funciones, prompt, etc.). |
| `sync.sh` | Copia los tres archivos de arriba desde `$HOME` a este repo, filtra determinadas variables sensibles de `.zshrc` y crea un commit si detecta cambios en archivos rastreados. |

---

## Modelos configurados en el Autorouter

La configuración actual está definida en [`.pi/agent/autorouter.json`](.pi/agent/autorouter.json) y [`.pi/fallback-chains.json`](.pi/fallback-chains.json). Estos JSON son la fuente de verdad.

- Clasificador: `heuristic`.
- Modelo predeterminado: `openai/gpt-6.2-sol` con razonamiento `high`.

| Tier | Modelo | Nivel de razonamiento |
|---|---|---|
| `SIMPLE` | `fallback/simple` | `off` |
| `MEDIUM` | `openai/gpt-6.2-sol` | `low` |
| `COMPLEX` | `openai/gpt-6.2-sol` | `high` |
| `REASONING` | `openai/gpt-6.2-sol` | `max` |

### Fallback del tier SIMPLE

Orden configurado en `fallback/simple`:

1. `nvidia/nvidia/nemotron-3.5-super-vl-120b-a12b`
2. `openai/gpt-6-luna`

NVIDIA es la primera opción para tareas sencillas; si el proveedor de fallback detecta un fallo que admite reintento, OpenAI GPT-6 Luna es la siguiente opción. El objetivo es aprovechar la cuota gratuita de NVIDIA y reservar la capacidad de OpenAI para tareas de mayor complejidad. Los identificadores anteriores son los de la configuración, no una garantía de disponibilidad o gratuidad de cada modelo.

### Reglas de selección y escalado

| Tier | Palabras clave configuradas |
|---|---|
| `SIMPLE` | `usa fallback simple`, `fallback/simple`, `rápido`, `velocidad`, `simple` |
| `MEDIUM` | `razonamiento medio`, `medium` |
| `COMPLEX` | `usa sol`, `gpt-6.2-sol`, `gpt-6.2 sol`, `usa gpt-6.2 sol`, `razonamiento alto`, `usa openai sol`, `high` |
| `REASONING` | `usa sol max`, `gpt-6.2-sol max`, `gpt-6.2 sol max`, `máxima potencia`, `razonamiento máximo`, `auditoría de seguridad`, `analiza exhaustivamente`, `legal`, `jurídico`, `max` |
| `COMPLEX` | `refactorización profunda` |

- Palabra clave de escalado: `PI ESCALATE`.
- `questionReply.enabled`: `true`.

El tier `MEDIUM` usa razonamiento `low`, aunque entre sus palabras clave figure «razonamiento medio». Algunas reglas se solapan (por ejemplo, «usa sol» y «usa sol max»); queda por comprobar cómo las prioriza la extensión instalada.

---

## Integración futura: Pi + T3 Code + GitHub Copilot Student

**Estado: propuesta pendiente de implementación y validación.** No se modifica la configuración vigente del Autorouter ni se añade Copilot a la cadena de fallback en esta fase.

El objetivo es aprovechar ChatGPT Plus/Codex como recurso principal de desarrollo, la API de NVIDIA para tareas auxiliares y la licencia GitHub Copilot Student como una capacidad adicional de revisión y mantenimiento, sin contratar otra suscripción.

### Distribución de responsabilidades

| Componente | Responsabilidad propuesta |
|---|---|
| Pi + Autorouter | Selección de modelos por complejidad y delegación de tareas especializadas. |
| T3 Code | Gestión de sesiones y agentes; integración con Copilot CLI si la versión instalada lo admite. |
| OpenAI / Codex | Desarrollo, arquitectura, refactorización y corrección de problemas complejos. |
| NVIDIA / fallback SIMPLE | Documentación, logs rutinarios, mensajes de commit, changelogs y tests sencillos. |
| GitHub Copilot Student / CLI | Segunda revisión independiente, QA, CI/CD y mantenimiento de repositorios. |
| GitHub CLI (`gh`) y Actions | Consulta de Pull Requests, logs de CI, validaciones y despliegues. |

Se mantendrá la clasificación actual por complejidad. La especialización por tipo de tarea será una capa separada: Copilot se invocará cuando aporte una segunda revisión o contexto del repositorio, y no por defecto para todas las peticiones simples. La ruta `REASONING` de Sol Max seguirá siendo la encargada del análisis exhaustivo y las auditorías de seguridad complejas.

### Automatizaciones prioritarias

| Automatización | Disparador propuesto | Agente o herramienta |
|---|---|---|
| Revisar cambios de Codex | Antes de abrir o fusionar una PR | Copilot CLI; revisión de diff sin modificar archivos. |
| Revisar una Pull Request | Bajo demanda o en PR seleccionadas | Copilot CLI o Code Review de GitHub, si está disponible. |
| Diagnosticar fallos de GitHub Actions | Pipeline fallido | `gh` para recuperar logs; Copilot para diagnóstico y propuesta de corrección. |
| Revisar Docker, Compose y Traefik | Cambios de infraestructura | Validadores y Copilot; Sol para cambios complejos. |
| Auditar seguridad y dependencias | Bajo demanda; periódicamente si la cuota lo permite | Herramientas deterministas, Copilot como segunda opinión y Sol Max para problemas complejos. |
| Generar tests y documentación | Cambios de funcionalidad | NVIDIA/Luna; Copilot para revisar los resultados relevantes. |
| Preparar releases | Antes de publicar una versión | NVIDIA para changelog; Copilot para revisión de cambios y riesgos. |

### Implementación prevista

- [ ] Instalar y autenticar Copilot CLI con la cuenta de estudiante.
- [ ] Comprobar los modelos disponibles, los créditos incluidos y las condiciones de uso programático de esa cuenta; no asumir que Copilot Student expone un modelo concreto como proveedor directo de Pi.
- [ ] Validar la integración de Copilot CLI con la versión instalada de T3 Code.
- [ ] Crear una extensión de Pi o scripts reutilizables para invocar Copilot como agente independiente, con permisos restringidos.
- [ ] Implementar primero revisión de diffs y diagnóstico de CI; añadir después dependencias, seguridad y releases.
- [ ] Medir consumo y establecer límites antes de activar ejecuciones desatendidas; evitar sobrecostes y disponer de un fallback manual a Codex/NVIDIA cuando se agote la cuota.
- [ ] Valorar agentes especializados de QA, DevOps, seguridad y releases, y temporizadores de systemd para auditorías selectivas.
- [ ] Aprovechar las prestaciones de GitHub Pro incluidas en Student Pack que estén activas en la cuenta (protecciones de ramas privadas, comprobaciones obligatorias y entornos de desarrollo). Mantener las validaciones de CI/CD independientes del agente de IA.

Comandos de Pi a desarrollar (nombres propuestos, todavía no disponibles): `/copilot-review`, `/copilot-pr`, `/copilot-ci`, `/copilot-security`, `/copilot-deps` y `/copilot-release`.

### Seguridad y control de consumo

- Empezar con invocaciones bajo demanda y de solo lectura; limitar herramientas y contexto.
- No enviar secretos, credenciales, logs sin revisar ni datos personales de clientes a proveedores externos. Mantener el código y los datos jurídicos sensibles fuera de auditorías externas salvo autorización expresa.
- No permitir que los agentes fusionen PR ni desplieguen a producción automáticamente. Usar revisiones humanas, tests y controles de CI como requisitos de publicación.
- No registrar tokens de proveedores ni autenticación de Copilot en este repositorio; revisar el diff antes de sincronizar. El filtrado de `.zshrc` existente no sustituye a un detector de secretos.
- No asumir que todas las funciones de otros planes de Copilot están incluidas en Student. Comprobar la cuenta en [GitHub Copilot](https://github.com/settings/copilot) y [Billing](https://github.com/settings/billing) antes de automatizar.

---

## Uso

### Sincronizar y subir (una sola orden)

```bash
bash ~/Code/config-sync/sync.sh && git -C ~/Code/config-sync push
```

### Desde una sesión de Pi

```bash
bash ~/Code/config-sync/sync.sh && git -C ~/Code/config-sync push
```

El script usa rutas absolutas, así que funciona desde cualquier directorio.

---

## Restaurar en otra máquina

```bash
git clone git@github.com:daniconil/config.git ~/Code/config-sync
cd ~/Code/config-sync
# Copia manual o adapta sync.sh a la nueva $HOME
cp .pi/fallback-chains.json ~/.pi/
cp .pi/agent/autorouter.json ~/.pi/agent/
cp .zshrc ~/
```

---

## Notas

- `sync.sh` comprueba cambios rastreados tanto en el árbol de trabajo como en el índice (`git diff --quiet` y `git diff --cached --quiet`). Si los detecta, ejecuta `git add -A`; conviene mantener el clon limpio y revisar los cambios antes de sincronizar.
- Los cambios en `autorouter.json` se aplican en Pi con `/reload` (sin reiniciar la sesión).
