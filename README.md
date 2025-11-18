# <div align="center"> ✧ Crypto Dashboard – MING Stack ✧  </div>
### <div align="center"> - Belén Ruiz Morales - </div>
<div align="center"><img width="625" height="260" alt="image" src="https://github.com/user-attachments/assets/1fbdf838-6db4-43d5-b798-f40e2a243a61" /></div>

## 📝 Descripción del Proyecto
Este proyecto implementa un stack MING ligero (Mosquitto, Node-RED, InfluxDB, Grafana) para capturar y visualizar el precio de Bitcoin (BTC) usando la API pública de CoinGecko.

Los objetivos son el despliegue de un stack de observabilidad en Docker, la ingesta de datos usando Node-RED, el almacen de series temporales en InfluxDB y la construccion de un dashboard en Grafana.
<br><br>

## 🔐 Usuarios / Credenciales por defecto
| Servicio  | Usuario | Contraseña    |
| --------- | ------- | ------------- |
| Grafana   | admin   | admin         |
| InfluxDB  | admin   | Alandalus2526 |
<br>

## 🛠️ Lenguajes y Tecnologías
- **Docker & Docker Compose:** Para levantar el stack completo.
- **Node-RED:** Flujo de ingesta de datos REST → InfluxDB.
- **InfluxDB v2:** Base de datos de series temporales.
- **Grafana:** Dashboard para visualización.
<br>

## 🔃 Flujo de trabajo
### Node-RED
- Consume la API de CoinGecko cada 10 minutos.
- Formatea los datos y los envía a InfluxDB.

### InfluxDB
- Almacena los datos con esquema:
  - measurement: crypto_price
  - fields: price, change_24h, timestamp

### Grafana
- Muestra resultados.
  - Precio actual
  - Gráfica última hora
  - Tendencia 24 h
<br>

## 📖 Instalación y Configuración
```
# Clonar repositorio
git clone https://github.com/beelenruiz/crypto-dashboard.git
cd crypto-dashboard

# Copiar y configurar variables de entorno
cp .env.example .env

# Levantar el stack
docker-compose up -d
```
- Node-RED: http://localhost:1880
- Grafana: http://localhost:3000
- InfluxDB: http://localhost:8086
<br>

## 📸 Imágenes
<img width="918" height="352" alt="image" src="https://github.com/user-attachments/assets/e15a8c85-5e73-464c-96d4-617c8dbd484c" />
<img width="1848" height="876" alt="image" src="https://github.com/user-attachments/assets/0710f245-a9e0-4955-866c-762a091d5f3e" />
<img width="1809" height="404" alt="image" src="https://github.com/user-attachments/assets/da778ff8-0b32-49fe-97e1-075eea0054a9" />


## 👥 Autora
**Belén Ruiz Morales**,  Estudiante de IA y Big Data.

### ✉ Contacto
- belenrumo2005@gmail.com
- [mi perfil de linkedin](https://www.linkedin.com/in/belen-ruiz-499b8b275/)
