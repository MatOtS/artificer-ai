# Artificer

**v0.5 (alpha)** · [Read in English](README.md)

Un framework para programar con IA sin perder el control del código. Nunca vibecoding.

En los mundos de fantasía, el artífice construye sus propias criaturas mecánicas y conoce cada pieza, así que nunca se vuelven contra él. Aquí la criatura es la IA: escribe rápido, y tú sigues siendo el arquitecto.

## Qué es, en corto
- **Para qué**: la IA escribe el código, pero tú decides qué se construye y las partes difíciles de deshacer del cómo, verificas que funciona y te mantienes afilado (o mejoras) mientras trabajas.
- **Cómo**: un ciclo corto por tarea, tres modos de trabajo para decidir quién escribe el código, verificación por comportamiento en lugar de leer diffs enormes y una capa de aprendizaje opcional que mide lo que sabes de verdad.
- **Dónde**: dentro de tu agente de código preferido: Claude Code, Codex, GitHub Copilot (VS Code) u OpenCode.

## Cómo funciona
**1. Un ciclo por tarea**

| Paso | Comando | Tú |
|---|---|---|
| Intención, reglas y ejemplos (Dado/Cuando/Entonces = la spec), en unos 25 minutos; el resto se aparca como preguntas | `/artificer-spec` | los defines |
| Explorar, decisiones difíciles de deshacer, mapa | `/artificer-map` | tomas las decisiones de diseño irreversibles y apruebas el mapa |
| Construir, tests primero | `/artificer-build` | lo que diga tu modo |
| Verificar y cerrar | `/artificer-verify` | lo pruebas con una guía corta y lees las zonas marcadas |

Cambios pequeños: `/artificer-quick`. Los documentos del proyecto (producto, principios, diseño, arquitectura) tienen sus propios comandos.

**2. Tus decisiones.** La IA plantea las decisiones de diseño (stack, estructura, patrones, datos, contratos) y nunca las responde. Las difíciles de deshacer se deciden antes de construir; las reversibles, cuando aparecen. Opciones solo si las pides, con pros y contras y sin recomendación. Nada irreversible se construye sin decidir.

**3. Tres modos de trabajo: quién escribe el código**

| | `golem` (por defecto) | `familiar` | `wand` |
|---|---|---|---|
| Idea | la IA trabaja sola y tú verificas | la IA escribe en pasos cortos y tú diriges | tú escribes la lógica y la IA navega |
| Quién escribe | la IA | la IA | tú la lógica y las aserciones de los tests, la IA el andamiaje |
| Conoces el código porque | lees las zonas peligrosas | viste cada paso nacer | lo escribiste tú |

**4. Verificación en tres capas.** Nadie sigue leyendo un diff de 1000 líneas, así que: (1) las máquinas ejecutan solo las comprobaciones que tu proyecto ya tiene, (2) tú pruebas el comportamiento con una guía de 2 a 5 minutos sacada de los escenarios, (3) lees solo las zonas peligrosas (auth, datos y borrados, migraciones, dinero, secretos, llamadas externas), cada una como `archivo:rango-de-líneas`. La IA interrumpe por su cuenta solo ante riesgos catastróficos y, por lo demás, te deja equivocarte.

**5. Aprendizaje, activado o no.** Activado: preguntas de calentamiento que señalan código real (`archivo:rango-de-líneas`), explicaciones cortas dentro de las preguntas cuando un concepto parece nuevo, repaso espaciado de tus errores, un codemap del código que conoces y una ficha de personaje honesta (`/artificer-stats`) donde los niveles solo suben superando pruebas.

**6. Git, siempre tuyo.** La IA solo propone rama, mensaje de commit y PR. Los ejecuta solo con tu orden expresa y nunca añade atribución a la IA.

## Instalación
Requiere Git y Python 3.8 o superior (en Linux y macOS el comando puede ser `python3`; en Windows, `python` o `py`).

```bash
git clone https://github.com/MatOtS/artificer-ai.git
cd artificer-ai
python install.py
```

El instalador pregunta qué agentes de código usas (`--tools claude-code,codex,copilot,opencode` evita la pregunta y `--dry-run` muestra qué cambiaría). Los archivos que reemplaza se guardan antes en `~/.artificer/backups/`.

| Herramienta | Dónde se instala | Cómo se llama un comando |
|---|---|---|
| Claude Code | `~/.claude/` (las reglas se importan desde un bloque marcado en `~/.claude/CLAUDE.md`) | `/artificer-map` |
| Codex | `~/.agents/skills/`, reglas en `~/.codex/AGENTS.md` | `$artificer-map` (o `/skills`) |
| GitHub Copilot (VS Code) | `~/.copilot/skills/`, reglas en `~/.copilot/instructions/` | `/artificer-map` en el chat |
| OpenCode | `~/.config/opencode/commands/`, `~/.agents/skills/`, reglas en `~/.config/opencode/AGENTS.md` | `/artificer-map` |

Después, en tu agente: `/artificer-onboard` (guía corta y tu perfil), y en un proyecto `/artificer-setup`. Reinicia la herramienta o abre un chat nuevo después de instalar.

- **Actualizar**: `git pull` y otra vez `python install.py`.
- **Quitar**: `python uninstall.py` (hace backup antes; tus datos en `data/` se conservan salvo que añadas `--purge`).
- **Modelo por comando**: en Claude Code cada comando y skill elige su modelo (uno potente para specs, mapas y verificación, uno ligero para consultas). En Codex, Copilot y OpenCode se configura en la propia herramienta (perfiles de Codex, selector de modelo o modo Auto de VS Code, una línea `model:` en los comandos de OpenCode vía `custom/overrides/`).
- El soporte de Codex y Copilot es nuevo: si algo no carga, abre un issue con la versión de tu herramienta.

## Tus datos y tus cambios
- **Datos** (perfil, ficha, progreso, codemaps): viven en `data/`, que git ignora. Para sincronizarlos entre PCs, ten tu propia copia privada de este repositorio y quita `data/` del `.gitignore`.
- **Personalizar** el tono, las reglas, los comandos o cualquier archivo: en `custom/` (ver [custom/README.md](custom/README.md)). Las actualizaciones nunca lo tocan. Editar `core/` también funciona, bajo tu responsabilidad al actualizar.

## Feedback
Abre un [issue](../../issues/new/choose): feedback de uso (qué funcionó, qué fue lento, dónde sentiste que perdías el control) o un bug.

## Hecho con IA
Artificer se construyó con un uso altísimo de IA: la mayor parte de su texto lo escribió un agente de código, en conversaciones largas donde el autor decidía qué construir y cómo. La misma idea que defiende el framework.

## Basado en
Desarrollo guiado por especificaciones y por comportamiento, desarrollo guiado por tests, revisiones pequeñas y enfocadas, e investigación sobre aprendizaje: Lead-and-Reveal (Kazemitabaar et al., IUI 2025), la ilusión de progreso en juniors que usan IA (Prather et al., ICER 2024), uso comprometido frente a uso ciego de la IA (Shen & Tamkin, 2026), recuperación espaciada y guía que se retira.

Más: el método en [core/skills/artificer/SKILL.md](core/skills/artificer/SKILL.md), los niveles en [core/skills/learn/learning-levels.md](core/skills/learn/learning-levels.md), ideas en [docs/BACKLOG.md](docs/BACKLOG.md) y el plan en [docs/ROADMAP.md](docs/ROADMAP.md) (en inglés).

## Licencia
[MIT](LICENSE) © Matias Otero Sarra
