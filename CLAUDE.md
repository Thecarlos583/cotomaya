# cotomaya

La web de la clienta **Cotomaya Venezuela** (Sra. María), en su dominio propio https://cotomayaturismo.com. Acuerdos y pagos: solo en `agencia-carlos\contexto\clientes.md` (este repo es público).

**No se edita a mano.** La fuente es `contexto-claude-code\paginas\cotomaya` (datos en `datos\*.json`) y el generador `contexto-claude-code\_generadores\cotomaya.py`. Para publicar, desde `contexto-claude-code`:

```
python _generadores\cotomaya.py
python _generadores\cotomaya_copiar.py
```

y luego, en esta carpeta: `git add -A`, `git commit`, `git pull --rebase`, `git push`. Si solo cambió un `datos\*.json` (por ejemplo un enlace de Estei), basta el segundo comando. Si cambian `sitio.js` o `estilos.css`, subir `VERSION` en el generador.

La copia vieja `Paginas_webs/cotomaya` ya no es la web: sus páginas redirigen aquí. No volver a publicar allá.

Estado, pendientes y decisiones: `ESTADO.md` (actualízalo al terminar cada tarea).
