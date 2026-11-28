# <img src="docs/logos/png/nodered.png" alt="Node-RED" width="40" align="absmiddle"> HomeLab Node-RED

Flujos Node-RED para leer datos del inversor Ingecon por Modbus TCP y exponerlos al observability stack.

## Contenido

- `flows.json`: flujos exportados.
- `settings.js`: configuración segura, puerto y autenticación.
- `package.json` y `package-lock.json`: dependencias contrib.
- `systemd/node-red.service`: unidad systemd.

## Conexión Modbus

- Host: `10.48.1.173`
- Puerto: `502`
- Unit ID: `1`
- Tipo: `InputRegister`
- Inicio: `0`
- Cantidad: `81 registros`

Node-RED expone los datos por:

```text
http://localhost:1880/metricas
```

## Dependencias

Las dependencias principales incluyen:

- `node-red-contrib-buffer-parser`
- `node-red-contrib-modbus`
- `node-red-contrib-modbus-tcp-ip`
- `node-red-contrib-modbustcp`
- `node-red-contrib-prometheus-exporter`

Instalación:

```bash
cd /home/prometheus/.node-red
npm ci
```

## Servicio

```bash
sudo cp systemd/node-red.service /etc/systemd/system/node-red.service
sudo systemctl daemon-reload
sudo systemctl enable --now node-red
sudo systemctl status node-red --no-pager
```

El secreto de credenciales debe estar en:

```text
/etc/default/node-red-secrets
```

No guardar usuarios, hashes ni contraseñas dentro del repositorio.
