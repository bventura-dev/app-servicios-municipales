# App de Reportes Ciudadanos para un Gobierno Municipal

Sistema para que la ciudadanía reporte problemas de su ciudad, como baches, alumbrado, fugas o basura, y para que el personal de cada área los atienda. Incluye una app Android, un panel web de administración y una app de escritorio para Windows.

> **Código fuente privado.** El proyecto pertenece a una institución pública, así que su código no es público. Aquí se presentan sus funcionalidades y su arquitectura. Puedo hacer una demostración en vivo si me la solicitan.

## Componentes

| Componente | Para quién | Tecnología |
| --- | --- | --- |
| App Android | Ciudadanía y personal de campo | Kotlin |
| Panel web y API | Personal de cada área y dirección | PHP 8.2, MySQL |
| App de escritorio | Personal administrativo en Windows | Electron |

## Funcionalidades

| Módulo | Qué hace |
| --- | --- |
| Reportes ciudadanos | Reportes con fotos y ubicación GPS en mapa; se pueden levantar sin internet y se sincronizan solos al recuperar la conexión |
| Reportes cercanos | Detecta si alguien ya reportó el mismo problema cerca (de 30 a 60 m según el tipo), también sin conexión, y permite apoyar ese reporte en lugar de duplicarlo |
| Panel por área | Cada área ve y atiende solo sus reportes |
| Roles | Súper usuario, presidente, administrador, capturista y ciudadano, cada uno con permisos propios |
| Avisos en tiempo real | Notificaciones y actualización automática en la app y en el panel |
| Noticias | Publicaciones oficiales del ayuntamiento guardadas en el teléfono para consultarlas sin internet |
| Participación ciudadana | Sistema de niveles que reconoce a los ciudadanos más activos |
| Auditoría | Bitácora de las acciones del personal |
| Experiencia de uso | Recorridos guiados dentro de la app y actualizaciones desde la propia app |

## Tecnologías

| Área | Tecnologías |
| --- | --- |
| App Android | Kotlin, Room (SQLite), WorkManager, OkHttp, Gson, Glide, Material Design |
| Mapas y ubicación | OpenStreetMap (osmdroid), Google Play Services Location |
| Seguridad en el dispositivo | AndroidX Security (almacenamiento cifrado de la sesión) |
| Servidor y panel | PHP 8.2, MySQL |
| Escritorio | Electron |
| Compatibilidad | Android 7.0 o superior |

## Arquitectura

```
App Android (Kotlin)                 Panel web / App de escritorio
  ├── Room: reportes guardados          │
  │   sin conexión                      │
  ├── WorkManager: sincronización       │
  │   en segundo plano                  │
  └── OkHttp ─────── API (PHP 8.2)     ┘
                          │
                        MySQL
```

La app guarda cada reporte primero en el teléfono. Así el ciudadano puede reportar aunque no tenga señal; al recuperar internet, la sincronización en segundo plano lo envía al servidor.

## Mi rol

Diseño y desarrollo completo del sistema: app Android, API y panel web, base de datos y app de escritorio, además de la coordinación con las áreas del ayuntamiento que atienden los reportes.

## Contacto

Brian Esaú Ventura Herrera · bventura998877@gmail.com
