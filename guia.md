# Guía de tmux para el mini-sat (para Daniel)

> Objetivo: que nunca pierdas una sesión de terminal, te muevas, se caiga el
> WiFi o se reinicie el mini. Y que sea fácil de usar.

---

## 1. ¿Qué problema resuelve?

Sin tmux: abres Termius, trabajas, se cae el WiFi → **pierdes todo**.

Con tmux: tu trabajo vive **dentro del mini**, no dentro de Termius. Si la
conexión se cae o cierras la app, todo **sigue corriendo allá**. Reconectas y
está intacto. Incluso sobrevive un reinicio del mini (gracias a un plugin).

---

## 2. El modelo mental (4 niveles)

```
SERVIDOR tmux   (uno solo, vive en el mini)
└── SESIÓN      (ej: "main", "gateway")  ← un espacio de trabajo
    └── VENTANA (como pestañas del navegador)
        └── PANE (divisiones dentro de una ventana)
```

Tú vives en una **sesión**. Cuando te conectas desde Termius, **caes
automáticamente en la sesión "main"** (lo configuré así en tu `.zshrc`).

---

## 3. La ÚNICA tecla que tienes que interiorizar: el *prefix*

El prefix es **Ctrl-b**. El patrón siempre es:

> presionas **Ctrl-b**, lo **sueltas**, y después presionas la tecla del comando.

En esta guía lo escribo como **`C-b X`**.

👉 En cualquier momento, **`C-b ?`** te abre una referencia rápida en pantalla (`q` para cerrar).

---

## 4. El flujo del día a día (lo que vas a hacer 90% del tiempo)

1. Abres Termius (o mosh) → **caes en "main"** automáticamente.
2. Trabajas normal.
3. Tienes que irte / se corta el WiFi / cierras la app:
   - Si quieres salir a propósito: **`C-b d`** (detach). Tu trabajo queda corriendo.
   - Si se corta solo: no pasa nada, queda corriendo igual.
4. Vuelves más tarde, te reconectas → **está todo exactamente como lo dejaste.**

Eso es el 90%. El resto son comodidades.

---

## 5. Comandos esenciales

### Ventanas (como pestañas)
| Tecla | Qué hace |
|---|---|
| `C-b c` | Nueva ventana |
| `C-b 1`…`9` | Saltar a la ventana N |
| `C-b n` / `C-b p` | Siguiente / anterior |
| `C-b ,` | Renombrar la ventana |
| `C-b w` | Lista visual de ventanas |

### Panes (dividir la pantalla)
| Tecla | Qué hace |
|---|---|
| `C-b \|` | Dividir **vertical** (lado a lado) |
| `C-b -` | Dividir **horizontal** (arriba/abajo) |
| `C-b ←↑↓→` | Moverte entre panes (o **click** con el mouse) |
| `C-b z` | **Zoom**: agranda el pane a pantalla completa (y de vuelta) |
| `C-b x` | Cerrar el pane |

### Sesiones (espacios de trabajo separados)

Una **sesión** es un espacio de trabajo aparte, con sus **propias** ventanas y
panes. **No tienes que vivir siempre en "main"**: puedes crear varias y saltar
entre ellas — ej. `main` para una cosa, `gateway` para Hermes, `trabajo` para un
proyecto. Cada una guarda su estado por separado.

**Desde la terminal (cuando NO estás en tmux):**
| Comando | Qué hace |
|---|---|
| `tmux new -s trabajo` | Crea una sesión nueva llamada "trabajo" (alias: `tn trabajo`) |
| `tmux ls` | Lista tus sesiones (alias: `tls`) |
| `tmux a` | Entra (attach) a la última |
| `ta trabajo` | Entra a "trabajo" por nombre |

**Desde dentro de tmux:**
| Tecla | Qué hace |
|---|---|
| `C-b d` | **Detach** (salir dejando todo corriendo) |
| `C-b s` | Lista de sesiones — saltar entre "main", "gateway", "trabajo"… |
| `C-b $` | Renombrar la sesión actual |

> Modelo mental: **sesiones** = espacios grandes · **ventanas** = pestañas dentro
> de cada espacio · **panes** = divisiones dentro de una ventana.

> Nota: al conectarte por SSH ya **no** caes automáticamente en "main" — abres tú
> la sesión que quieras (`tmux a`, `ta <nombre>`) o creas una nueva (`tn <nombre>`).

### Scroll y copiar
- **Rueda del mouse** → scrollear hacia arriba (lo más fácil).
- Seleccionar texto con el mouse → se copia al **portapapeles del Mac**.
- `C-b [` → modo scroll/copia con teclado (`q` para salir).

---

## 6. Desde la terminal (cuando NO estás dentro de tmux)

| Comando | Qué hace |
|---|---|
| `tmux ls` | Ver qué sesiones existen |
| `tmux a` | Reconectar a la última sesión |
| `ta gateway` | Attach a la sesión "gateway" (alias tuyo) |
| `tmux kill-session -t X` | Matar la sesión X |

---

## 7. Persistencia (por qué sobrevive reinicios)

Tienes 2 plugins:
- **resurrect** + **continuum**: guardan tus sesiones cada 15 min y las
  **restauran solas** cuando el mini se reinicia. Vuelven tus ventanas, panes
  y carpetas. (Los programas que estaban corriendo NO se reanudan solos —
  eso lo resolverá el comando `teleport` más adelante.)

---

## 8. Tips para el celular (Termius)

- Termius tiene una barra con teclas especiales: ahí está **Ctrl**. Para el
  prefix: toca `Ctrl`, suéltalo, toca `b`, suéltalo, toca el comando.
- Como caes en "main" automáticamente, no tienes que escribir nada.
- Si te pierdes, siempre: **`C-b ?`** para ver la referencia rápida.

---

## 9. Si algo se ve raro

- `C-b r` → recarga la config (después de que yo la edite).
- Sales de tmux del todo (sin matar nada): `C-b d`.
- ¿Perdiste el rumbo? `tmux ls` para ver dónde estás.

---

*Tip: este archivo está en `~/tmux-guia.md`. La referencia rápida en pantalla es `C-b ?`.*
