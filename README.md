# Chuleta Check Point

Comandos, guías paso a paso y tareas de Check Point en una sola página, en español.
Página no oficial. Los comandos no se han probado en equipos reales: revísalos antes de usarlos.

## Instalar

Necesitas Git y Docker con Compose.

```bash
git clone git@github.com:Fredjoya456/chuleta-checkpoint.git
cd chuleta-checkpoint
docker compose up -d
```

Ábrela en `http://IP_DEL_SERVIDOR:4500`. Para usar otro puerto, cambia `4500` en `compose.yaml`.

Sin Docker: copia `web/index.html` a cualquier servidor web o ábrelo en el navegador.

## Actualizar

```bash
git pull
```

Después, recarga la página. No hace falta reiniciar el contenedor.

## Ten en cuenta

- La página no tiene contraseña. No la publiques en internet sin protegerla.
- Las notas se guardan en el navegador de cada persona, no en el servidor.
