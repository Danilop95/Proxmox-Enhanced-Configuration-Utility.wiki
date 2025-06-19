<h2>Conjunto oficial de etiquetas de canal (<code inline="">PECU-Channel</code>)</h2>

Canal | Uso recomendado | Color en el menú
-- | -- | --
Stable | Versión probada para entornos de producción. | Verde
Beta | Candidata a Stable; casi lista, puede tener fallos. | Magenta
Preview | Avance de características; feedback temprano. | Cian
Experimental | Funciones en fase de prueba, riesgo alto. | Amarillo
Nightly | Compilación automática diaria; sin testeo. | Azul
Legacy | Versión estable antigua (LTS) mantenida para hardware o flujos de trabajo que no pueden actualizarse. | Amarillo

Las releases cuyo cuerpo contenga “Deprecated / Obsolete / Retired” se ignoran y no aparecen en el menú, pero no se trata de un nuevo canal.



<blockquote>
<p><strong>Cómo documentarlo en cada release</strong><br>
Incluye al principio del cuerpo de la release el bloque HTML —solo un ejemplo:</p>
<pre><code class="language-html">&lt;!--
PECU-Channel: Stable
PECU-Title:   Small bug-fix roll-up
PECU-Desc:    Recommended for all users
--&gt;
</code></pre>
</blockquote>
<p>El selector filtra automáticamente según estas etiquetas, aplica el color correspondiente y <strong>excluye</strong> cualquier release marcada como <code inline="">Deprecated</code>, <code inline="">Obsolete</code> o <code inline="">Retired</code>.