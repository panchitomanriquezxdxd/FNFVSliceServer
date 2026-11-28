# FNFVSliceServer

Servidor para el mod **FNF Online** (FNF V-Slice, protocolo 24). Node.js >= 18, **sin dependencias**.

## Ejecutar
    node server.js                # puerto 7777
    PORT=8080 OWNER_NAME=TuNombre node server.js

Variables: `PORT`, `DATA_DIR` (donde se guarda `db.json`), `OWNER_NAME` (cuenta admin; si no se pone, la primera cuenta creada).
Prueba: `GET /health`. Test automatico: `node test.js`.

## Conectar el mod
En `mods/FNFOnline/scripts/modules/FNFOnline.hxc` cambia la linea `var HOST:String = "..."` por la URL de tu servidor:
- Local: `http://127.0.0.1:7777` (o `http://IP-LAN:7777` para jugar en la misma red)
- Hosting con HTTPS: `https://tu-servidor.onrender.com`
Todos los jugadores deben tener el mod con ese mismo HOST.

## Hosting
- **Render (gratis)**: sube esta carpeta a tu repo de GitHub, "New > Blueprint" (usa render.yaml). Ojo: el plan gratis se duerme y no conserva disco (se pierden cuentas al reiniciar). Para persistir, usa disco persistente o Fly/Railway/VPS.
- **Docker**: `docker build -t fnf . && docker run -p 7777:7777 -v fnfdata:/data -e OWNER_NAME=TuNombre fnf`
- **VPS**: `node server.js` con pm2/systemd detras de nginx/Caddy (HTTPS).

## Notas
Registro automatico: un nombre nuevo + password (6+ caracteres) crea la cuenta. Soporta cola 1v1 (normal/bo3 con ELO y rangos), party de 3-4, salas privadas con reglas, amigos, chat global y privado, perfil, ranking, espectar, panel owner y transferencia de mods entre jugadores. `/modprep` (descarga desde GameBanana por el servidor) no esta implementado: el cliente usa su descarga directa.
