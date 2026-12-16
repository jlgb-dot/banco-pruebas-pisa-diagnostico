# Estándar de resolución paso a paso y reglas mnemotécnicas (v1)

Este documento fija **el patrón exacto** que se usa para añadir soluciones explicadas a las pruebas interactivas del banco. Cualquier archivo que se trabaje en adelante debe aplicarlo tal cual, para que todo el repositorio tenga el mismo aspecto y funcione igual.

- **Piloto de referencia:** [`Diagnostico/02_Matematicas/Matematicas_2024-25.html`](Diagnostico/02_Matematicas/Matematicas_2024-25.html) (48 preguntas).
- **Seguimiento:** [`PROGRESO.md`](PROGRESO.md).
- **Versión del estándar:** `resolucion-v1` (va en el atributo `data-estandar` de cada bloque).

---

## 1. Cómo funcionan los archivos (no romper esto)

Las 81 pruebas son HTML autocontenidos generados con la misma plantilla:

| Pieza | Qué es | Regla |
|---|---|---|
| `<style>` del `<head>` | Estilos con variables `--bg`, `--card`, `--text`, `--muted`, `--line`, `--accent`, `--sel`, `--ok`, `--okbg`, `--bad`, `--badbg`, `--warn`, `--warnbg`. El modo oscuro redefine esas variables en `[data-theme=dark]`. | Usa **solo esas variables** (así el modo oscuro funciona solo). Añade el CSS del estándar al **final del primer** `</style>` (el del `<head>`). Hay otro `</style>` dentro del JavaScript (informe imprimible): no lo toques. |
| `<article class="card" ...>` | Una pregunta. Atributos clave: `data-num`, `data-tipo` (`mc`, `multi`, `open`, `nokey`), `data-ans` (clave), `data-max`, `data-bloque`, `data-version`. | **No cambies estos atributos**, salvo que hayas comprobado un error en la clave (ver §5). |
| `<p class="feedback" hidden>` | Mensaje ✔/✘ que rellena el JS al pulsar **Corregir**. | No tocar. |
| `<div class="expl" hidden>` | Explicación que el JS muestra al corregir (`$('.expl',c).hidden=false`) y oculta al **Reiniciar**. | Es el **contenedor de la resolución**. Mantén siempre la clase `expl` y el atributo `hidden`. |
| `<script>` final | Corrige, puntúa, genera el informe. | **No se modifica.** |

Consecuencia: la resolución solo aparece después de que el alumno pulse **Corregir**, así no le da la respuesta antes de intentarlo.

## 2. CSS que hay que añadir (copiar tal cual)

Pegar justo antes del primer `</style>` del `<head>`:

```css
/* === Estándar de resolución v1 (ver ESTANDAR_RESOLUCION.md) === */
.sol h4{margin:10px 0 4px;font-size:.95rem}
.sol .sol-resp{margin:0 0 6px}
.sol ol{margin:0;padding-left:1.4em}
.sol ol li{margin:3px 0}
.sol ol ul{margin:2px 0;padding-left:1.2em}
.sol-aviso{background:var(--warnbg);border-left:4px solid var(--warn);border-radius:6px;padding:6px 10px;margin:6px 0}
.sol-aviso strong{color:var(--warn)}
.sol-truco{background:var(--card);border:1px dashed var(--accent);border-radius:8px;padding:6px 10px;margin:10px 0 4px}
.sol-truco h4{margin:0 0 4px;color:var(--accent)}
.sol-truco p{margin:0}
.sol-truco.sol-estrategia{border-color:var(--muted)}
.sol-truco.sol-estrategia h4{color:var(--muted)}
/* === fin estándar de resolución v1 === */
```

## 3. Patrón HTML de cada pregunta

Sustituye el `<div class="expl" hidden>…</div>` original (el antiguo «¿Por qué?») por este bloque. Si la pregunta no tenía `.expl` (tipo `nokey`), inserta el bloque **justo después** de `<p class="feedback" hidden></p>`, dentro del `<article>`.

```html
<div class="expl sol" hidden data-estandar="resolucion-v1">
  <p class="sol-resp"><strong>✅ Respuesta correcta:</strong> LETRA(S) · resultado en palabras</p>

  <!-- OPCIONAL: solo si hay un error o incoherencia en el enunciado o la clave -->
  <p class="sol-aviso"><strong>⚠️ Aviso sobre el enunciado:</strong> qué falla y cómo afecta a la respuesta.</p>

  <div class="sol-pasos">
    <h4>🧭 Resolución paso a paso</h4>
    <ol>
      <li><b>Datos:</b> …</li>
      <li><b>Planteamiento:</b> … (fórmula o ecuación)</li>
      <li><b>Cálculo:</b> …</li>
      <li><b>Comprobación / Descartes:</b> … (por qué fallan las otras opciones)</li>
    </ol>
  </div>

  <!-- A) Cuando una regla mnemotécnica aporta valor: -->
  <div class="sol-truco">
    <h4>🧠 Regla mnemotécnica / Truco clave</h4>
    <p><b>«Frase corta y fácil de recordar»</b>: explicación de una línea.</p>
  </div>

  <!-- B) Cuando NO aporta valor (sustituye a A): -->
  <div class="sol-truco sol-estrategia">
    <h4>🎯 Pista de estrategia (aquí no aporta una regla mnemotécnica)</h4>
    <p>Consejo de método para preguntas parecidas.</p>
  </div>

  <span class="src">(redacción propia; no figura en la fuente oficial)</span>
</div>
```

En el archivo final todo va en una sola línea (como el resto de la plantilla), sin comentarios. Ejemplo real (pregunta 6 del piloto):

```html
<div class="expl sol" hidden data-estandar="resolucion-v1"><p class="sol-resp"><strong>✅ Respuesta correcta:</strong> B · 16,5 m</p><div class="sol-pasos"><h4>🧭 Resolución paso a paso</h4><ol><li><b>Datos:</b> la zona de penalti es un rectángulo de 660 m² de superficie y uno de sus lados mide 40 m.</li><li><b>Fórmula:</b> Área = base · altura → 660 = ancho · 40.</li><li><b>Despejamos:</b> ancho = 660 ÷ 40 = 16,5 m.</li><li><b>Comprobación:</b> 16,5 · 40 = 660 ✓.</li></ol></div><div class="sol-truco"><h4>🧠 Regla mnemotécnica / Truco clave</h4><p><b>«Si te falta un lado, divide»</b>: lado que falta = área ÷ lado conocido. Tapa con el dedo lo que buscas en A = b · h y verás la operación.</p></div><span class="src">(redacción propia; no figura en la fuente oficial)</span></div>
```

### Variantes según el tipo de pregunta

| `data-tipo` | Etiqueta de `sol-resp` | Fuente (`span.src`) |
|---|---|---|
| `mc`, `multi` (con clave oficial) | `✅ Respuesta correcta:` | `(redacción propia; no figura en la fuente oficial)` |
| `open` (abierta, con criterio oficial) | `✅ Respuesta modelo:` (resumen de una respuesta de máxima puntuación según el criterio) | `(redacción propia a partir de la pauta oficial)` |
| `nokey` (sin clave oficial) | `💡 Respuesta propuesta (sin clave oficial):` | `(redacción propia; no hay clave oficial publicada)` |

En las preguntas `open` **no se borra** el bloque `.crit` (criterio oficial) ni los botones de autoevaluación `.sa`. En las `nokey` no se añade `data-ans`: la autoevaluación sigue siendo la que puntúa.

## 4. Reglas de redacción

1. **Idioma y nivel:** español, frases cortas, para alumnado de 2.º–4.º de ESO. Rigor matemático sin jerga innecesaria.
2. **Pasos:** de 2 a 6 elementos `<li>`. Cada uno empieza con una etiqueta en negrita (`<b>Datos:</b>`, `<b>Planteamiento:</b>`, `<b>Fórmula:</b>`, `<b>Cálculo:</b>`, `<b>Despejamos:</b>`, `<b>Comprobación:</b>`, `<b>Descartes:</b>`, `<b>Conclusión:</b>`…).
3. **Notación:** coma decimal (`16,5`), producto con `·`, división con `÷`, unidades con espacio (`660 m²`, `30 €`), ✓ y ✗ para comprobar opciones. Para enumerar casos dentro de un paso se puede usar una lista `<ul>` anidada en el `<li>`.
4. **Usa los datos y las letras del propio enunciado** (por ejemplo, si la pregunta define `g`, `e`, `p` o `x`, `y`, úsalos).
5. **Descartes:** en preguntas de opción múltiple, explica brevemente por qué fallan las otras opciones (es donde se aprende el error típico).
6. **Regla mnemotécnica:** una frase entre comillas españolas «…» en negrita, de 3 a 10 palabras, seguida de una explicación de una línea. Debe servir para **otros problemas del mismo tipo**, no solo para este. Ejemplos del piloto: «3-1-0, como una cuenta atrás», «Postes y huecos», «La circunferencia es el aro; el círculo es la pizza», «Por ciento = por cada 100».
7. **Si la regla no aporta valor real** (problemas de probar escenarios, leer gráficos, comprobar opciones), usa la variante `sol-estrategia` con una pista de método.
8. **Nada de copiar textos oficiales largos** en la resolución; la redacción es propia.

## 5. Verificación de la clave (obligatoria en cada pregunta)

1. Resuelve la pregunta **desde cero** con los datos del estímulo (imagen) y del enunciado, sin mirar `data-ans`.
2. Compara con `data-ans`. En preguntas `multi`, comprueba también que las dos opciones sean equivalentes o ambas válidas.
3. Si hay discrepancia:
   - **Error claro en la clave:** no cambies `data-ans` sin avisar. Añade un `sol-aviso` explicando el error y regístralo en `PROGRESO.md` y en la descripción de la pull request para que el responsable decida.
   - **Incoherencia en el enunciado** (dato que no cuadra, pero la clave es la intención evidente): mantén la clave y añade un `sol-aviso`.
4. Anota el resultado en la columna «Incidencias» de `PROGRESO.md` (o «Ninguna»).

## 6. Otros cambios que acompañan a cada archivo

1. En la caja de la introducción (`<div class="warn">` dentro de `section.intro`), sustituye la frase sobre las explicaciones «¿Por qué?» por:
   `Cada pregunta incluye, al corregir, una <strong>resolución paso a paso</strong> y una <strong>regla mnemotécnica o pista de estrategia</strong> de redacción propia…`
   - Si la intro **no tiene** esa frase (pruebas con preguntas abiertas), añade justo después de `<p class="meta">…</p>`:
     `<div class="warn">Cada pregunta incluye, al corregir, una <strong>resolución paso a paso</strong> y una <strong>regla mnemotécnica o pista de estrategia</strong> de redacción propia, que completa el criterio oficial de corrección.</div>`
   - Si la intro dice que la página **no indica respuestas correctas** (pruebas sin clave), cámbialo para explicar que la puntuación sigue siendo por autoevaluación y que la respuesta que se muestra es una **propuesta no oficial**.
   - Si una prueba repite las mismas preguntas en dos cuadernillos (ordinario y adaptado) con los mismos datos, comprueba que los estímulos coinciden y reutiliza la misma resolución en ambas.
2. En `index.html`, en la tarjeta del archivo:
   - añade `<span class="b sol">Resolución paso a paso</span>` al final de `<span class="meta">`;
   - añade ` resolución paso a paso mnemotecnia` al final del atributo `data-s` (para el buscador).
   (La regla CSS `.b.sol` ya está en `index.html`.)
3. Actualiza `PROGRESO.md` (estado ✅, fecha, incidencias y el resumen).

## 7. Comprobación antes de entregar

- Abrir el archivo en el navegador: sin errores en la consola.
- Antes de corregir, todas las `.expl.sol` deben estar ocultas; tras **Corregir**, visibles; tras **Reiniciar**, ocultas otra vez.
- La puntuación y el informe deben seguir funcionando igual.
- Revisar el aspecto en **modo claro y oscuro**.
- Comprobar que el número de `<article class="card">` y de bloques `data-estandar="resolucion-v1"` coincide.
