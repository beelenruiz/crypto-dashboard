# <div align="center"> ✧ Crypto Dashboard – MING Stack ✧  </div>
### <div align="center"> - Belén Ruiz Morales - </div>
<div align="center"><img width="625" height="260" alt="Captura de pantalla 2025-11-17 173131" src="https://github.com/user-attachments/assets/7e5c890d-f7c0-43c9-8d08-fb63b001509e" /></div>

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
<img width="918" height="352" alt="Captura de pantalla 2025-11-17 175311" src="https://github.com/user-attachments/assets/fac805c7-ac8c-4cf5-a108-a0b3862e5421" />
<img width="1848" height="876" alt="Captura de pantalla 2025-11-17 190002" src="https://github.com/user-attachments/assets/42ad7a56-2108-4eab-a4c5-884dcf015b14" />
<img width="1809" height="404" alt="Captura de pantalla 2025-11-17 190034" src="https://github.com/user-attachments/assets/2d1b4d4c-6d63-4638-8bd3-32b4c07cec91" />

## 👥 Autora
**Belén Ruiz Morales**,  Estudiante de IA y Big Data.

### ✉ Contacto
- belenrumo2005@gmail.com
- [mi perfil de linkedin](https://www.linkedin.com/in/belen-ruiz-499b8b275/)
