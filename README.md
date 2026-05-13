Una arquitectura AWS que permite gestionar reservas, pedidos, mesas, 
inventario y empleados de un restaurante a través de una aplicación web/móvil accesible desde cualquier dispositivo. 
La solución combina EC2, RDS, S3, VPC e IAM para garantizar disponibilidad 24/7, seguridad profesional y escalabilidad automática.
2. Estructura del proyecto

├── infra/
│   ├── terraform/          # Configuración IaC (VPC, subnets, EC2, RDS, S3, IAM)
│   └── cloudformation/     # Plantillas opcionales
├── app/
│   ├── backend/            # API REST (Node.js / Python / Java…)
│   ├── frontend/           # SPA React/Vue (páginas de reserva y administración)
│   └── docker-compose.yml  # Desarrollo local
├── docs/
│   ├─ architecture.drawio   # Diagrama de red
│   └─ database_schema.sql   # Esquema principal
└── README.md               # Este archivo
