# BioKnee

**Prototipo de aplicación móvil para el análisis de imágenes de rodilla mediante inteligencia artificial y visión por computadora.**

<p align="center">
  <img src="assets/bioknee_logo.png" alt="Logo de BioKnee" width="180">
</p>

BioKnee integra una aplicación móvil, una API de gestión de usuarios y un servicio de procesamiento de imágenes. Su objetivo es facilitar la organización de pacientes y la exploración de mediciones anatómicas obtenidas a partir de imágenes de resonancia magnética (RM) de rodilla.

El proyecto combina segmentación semántica con una red neuronal **U-Net**, operaciones morfológicas y cálculo vectorial para identificar estructuras de interés y visualizar una estimación angular basada en sus puntos de referencia.

> **Estado del proyecto:** prototipo de investigación y desarrollo. Las estimaciones generadas requieren validación técnica y clínica; no constituyen un diagnóstico ni sustituyen la evaluación de un profesional de la salud. Utilizar únicamente imágenes de prueba o debidamente desidentificadas.

## Funcionalidades

- Registro e inicio de sesión de médicos mediante autenticación JWT.
- Registro de pacientes y consulta de los pacientes asociados al médico autenticado.
- Selección y envío de imágenes desde la galería del dispositivo.
- Segmentación de fémur, tibia y rótula mediante un modelo U-Net.
- Posprocesamiento de máscaras con OpenCV y localización de puntos de referencia.
- Estimación angular y visualización de la imagen original, la máscara segmentada y la imagen anotada.
- Recuperación local de la última imagen y sus resultados por paciente mediante AsyncStorage.

## Arquitectura del sistema

```mermaid
flowchart LR
    A["Aplicación móvil<br/>React Native · Expo"] -->|"REST / JSON · JWT"| U["API de usuarios<br/>Node.js · Express"]
    A -->|"Imagen · multipart/form-data"| S["API de segmentación<br/>Python · Flask"]
    U -->|"Usuarios y pacientes"| M[("MongoDB")]
    M -->|"Modelo TFLite · GridFS"| S
    S -->|"Inferencia y posprocesamiento"| P["U-Net · OpenCV"]
    P --> S
    S -->|"Máscara, puntos y ángulo · JSON"| A
```

| Componente | Tecnologías | Responsabilidad |
|---|---|---|
| Aplicación móvil | React Native 0.76, Expo SDK 52, React Navigation, AsyncStorage | Interfaz, gestión de pacientes, carga de imágenes y visualización de resultados. |
| API de usuarios | Node.js, Express, Mongoose, JWT, bcryptjs | Registro, autenticación, perfil y consulta de pacientes. |
| API de segmentación | Python, Flask, TensorFlow 2.14, TensorFlow Lite, OpenCV, NumPy, Pillow | Inferencia del modelo, posprocesamiento y generación de resultados. |
| Persistencia | MongoDB, GridFS | Almacenamiento de usuarios y del modelo TFLite. |
| Infraestructura | Docker y Docker Compose | Definición de los tres servicios y su red de desarrollo. |

## Procesamiento de imágenes

El servicio de segmentación implementa el siguiente pipeline:

1. **Preprocesamiento:** conversión a escala de grises, redimensionamiento a 320 × 224 píxeles (alto × ancho) y normalización de intensidades a `[0, 1]`.
2. **Inferencia:** ejecución del modelo U-Net convertido a TensorFlow Lite. Se obtiene una máscara con cuatro clases: fondo, fémur, tibia y rótula.
3. **Posprocesamiento:** erosión de las regiones anatómicas por separado con un kernel elíptico de 3 × 3 y dos iteraciones.
4. **Puntos de referencia:** aplicación de la transformada de distancia para seleccionar el punto más interior de cada región (denominado centroide en el código).
5. **Estimación angular:** cálculo del ángulo entre los vectores que parten del punto de la rótula hacia los puntos del fémur y la tibia.
6. **Visualización:** generación de la máscara e imagen anotada con los puntos, líneas y valor angular, cuando es posible calcularlo.

La estimación se devuelve en grados mediante la fórmula del producto punto:

```text
v1 = punto_fémur - punto_rótula
v2 = punto_tibia - punto_rótula

θ = arccos((v1 · v2) / (||v1|| · ||v2||)) × 180 / π
```

El código identifica este resultado como `angle_q`. Es una **estimación geométrica experimental**: su equivalencia con la medición clínica del ángulo Q no está demostrada en esta rama. El servicio devuelve `null` cuando faltan puntos o alguno de los vectores tiene norma cero.

## Organización del repositorio

| Rama | Contenido |
|---|---|
| [`master`](https://github.com/FernandoRizo/BioKnee/tree/master) | Aplicación móvil, microservicios, modelo entrenado e integración del sistema. |
| [`main`](https://github.com/FernandoRizo/BioKnee/tree/main) | Notebooks de entrenamiento U-Net y scripts auxiliares de investigación. |

Para trabajar con la aplicación y el backend, utilizar **`master`**. La rama predeterminada del repositorio es `main`.

```text
BioKnee/
├── App.js                       # Navegación de la aplicación
├── index.js                     # Punto de entrada de Expo
├── app.json                     # Configuración de la aplicación
├── LoginScreen.js
├── DoctorRegisterScreen.js
├── DoctorHomeScreen.js
├── RegisterPatientScreen.js
├── PatientListScreen.js
├── PatientDetailScreen.js       # Carga de imágenes e integración con la API
├── PatientModel.js
├── DoctorModel.js
├── assets/                      # Recursos gráficos
├── userservice/
│   ├── Server_users.js          # API de gestión de usuarios
│   ├── package.json
│   ├── package-lock.json
│   └── Dockerfile
├── segmenter/
│   ├── server_segmentation.py   # API de inferencia y posprocesamiento
│   ├── requirements.txt
│   └── Dockerfile
├── KneePipeline.py              # Pipeline experimental independiente
├── AnguloQ.py
├── Centroide.py
├── Erosion.py
├── upload_model.py              # Conversión de H5 a TFLite y carga en GridFS
├── U-Net_entrenada_DA_45e_GPU.h5
├── Server_tasks.py              # Servicio experimental no incluido en Compose
└── docker-compose.yml
```

## Instalación y configuración de desarrollo

### Requisitos

- Git.
- Node.js y npm (el contenedor de usuarios utiliza Node.js 18).
- Python y pip (el contenedor de segmentación utiliza Python 3.9).
- Docker y Docker Compose.
- Dispositivo o emulador compatible con el entorno de desarrollo de Expo.

### 1. Clonar la rama de la aplicación

```bash
git clone --branch master https://github.com/FernandoRizo/BioKnee.git
cd BioKnee
```

### 2. Preparar el backend

La configuración de esta rama aún necesita ajustes antes de ejecutar los tres servicios juntos:

- Colocar `PatientModel.js` y `DoctorModel.js` dentro de `userservice/` para que los imports relativos de `Server_users.js` y el contexto de construcción de Docker puedan encontrarlos.
- Corregir el nombre de archivo en el comando `CMD` de `userservice/Dockerfile` para que coincida con `Server_users.js` (las mayúsculas importan en Linux).
- En `segmenter/server_segmentation.py`, leer `MONGO_URL` desde las variables de entorno y utilizar el host `mongo` al ejecutar dentro de Docker. Actualmente el cliente MongoDB apunta a `localhost`.
- Configurar una clave JWT propia y restringir los servicios a un entorno de desarrollo controlado.

Los puertos definidos en `docker-compose.yml` son:

| Servicio | Puerto | Base de datos |
|---|---:|---|
| MongoDB | 27017 | — |
| Usuarios | 3000 | `users` |
| Segmentación | 5000 | `rodilla_tasks` |

### 3. Preparar el modelo entrenado

El repositorio incluye el modelo Keras `U-Net_entrenada_DA_45e_GPU.h5`. El servicio Flask espera encontrar su versión TFLite en GridFS bajo el nombre `U-Net_entrenada_DA_45e_GPU.tflite`.

Iniciar primero MongoDB y esperar a que esté disponible:

```bash
docker compose up -d mongo
```

Desde un entorno Python de desarrollo en el equipo anfitrión, instalar las dependencias y ejecutar el script de carga:

```bash
python -m pip install -r segmenter/requirements.txt
python upload_model.py
```

El script convierte el modelo H5 a TFLite y lo almacena en GridFS dentro de `rodilla_tasks`. Reemplaza cualquier versión previa con el mismo nombre.

Después de preparar el modelo y realizar los ajustes del paso 2, construir e iniciar las APIs:

```bash
docker compose up --build -d userservice segmenter
docker compose ps
```

### 4. Preparar la aplicación móvil

Actualmente el manifiesto de dependencias está dentro de `userservice/`, mientras que el punto de entrada de Expo está en la raíz. Para una prueba local, copiar ambos archivos de dependencias a la raíz (comandos para Bash o Git Bash):

```bash
cp userservice/package.json .
cp userservice/package-lock.json .
npm ci
```

Configurar las direcciones de las APIs en las pantallas que realizan solicitudes. Desde un dispositivo físico, deben apuntar a la dirección accesible del equipo que ejecuta los servidores, no a su propio `localhost`.

```bash
npx expo start
```

Las instrucciones anteriores describen la preparación necesaria según el código y los manifiestos actuales. El despliegue integrado todavía requiere verificación.

## API REST

### Usuarios — puerto 3000

| Método | Ruta | Autenticación | Descripción |
|---|---|---|---|
| POST | `/register-doctor` | No | Registrar un médico. |
| POST | `/login` | No | Autenticar un usuario y obtener un JWT. |
| POST | `/register-patient` | JWT | Registrar un paciente asociado a la cuenta autenticada. |
| GET | `/patients` | JWT | Consultar los pacientes asociados al identificador autenticado. |
| GET | `/profile` | JWT | Obtener el perfil de la cuenta autenticada. |

Las rutas protegidas requieren el encabezado:

```http
Authorization: Bearer <token>
```

### Segmentación — puerto 5000

`POST /segment`

Recibe una imagen mediante `multipart/form-data` en el campo `image`. Ejemplo de prueba con una imagen local desidentificada:

```bash
curl -X POST http://localhost:5000/segment \
  -F "image=@imagen_prueba.png"
```

| Campo de respuesta | Descripción |
|---|---|
| `mask_png_b64` | Máscara de segmentación PNG codificada en Base64. |
| `overlay_png_b64` | Imagen anotada con los puntos de referencia y la estimación angular, si está disponible. |
| `angle_q` | Valor angular en grados o `null`. |
| `centroids` | Coordenadas de los puntos detectados, organizadas por etiqueta anatómica. |

## Estado y trabajo pendiente

- Completar el flujo de acceso y registro de pacientes como usuarios independientes; el foco actual de la aplicación es la interfaz del médico.
- Unificar la estructura de dependencias y la configuración de red para lograr un despliegue reproducible.
- Definir controles de acceso y protección de datos, incluyendo almacenamiento seguro, cifrado en tránsito y gestión de credenciales, antes de usar información real.
- Incorporar pruebas automatizadas de las APIs y del flujo de la aplicación.
- Documentar el conjunto de datos, las métricas de segmentación y la validación de las mediciones angulares.

## Licencia

La rama [`main`](https://github.com/FernandoRizo/BioKnee/blob/main/LICENSE) contiene una licencia MIT. Esta rama (`master`) todavía no incluye una copia del archivo de licencia; queda pendiente unificarlo antes de redistribuir el proyecto.
