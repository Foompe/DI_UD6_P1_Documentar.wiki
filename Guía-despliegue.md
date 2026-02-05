# Despliegue de Aplicaciones Flutter

## Preparación previa del proyecto
1. Configuración de la versión en `pubspec.yaml`
2. Dar nombre a la app en `build.gradle.kts`

## Lanzamiento de app en Android

### 1. Generar la Keystore
Entrar en la carpeta del JDK y desde ahí abrir la terminal y lanzar el comando para crear la keystore:
```bash
keytool -genkey -v -keystore tarea7-keystore.jks -keyalg RSA -keysize 2048 -validity 10000 -alias Ud7t1
```

### 2. Crear el archivo key.properties
Crear el archivo `key.properties` en la carpeta `android` con el siguiente contenido:
```properties
storePassword=tu_contraseña
keyPassword=tu_contraseña
keyAlias=Ud7t1
storeFile=ruta/a/tarea7-keystore.jks
```

### 3. Añadir al .gitignore
Añadir lo que no queremos subir al repositorio:
```
**/android/key.properties
**/*.jks
```

### 4. Editar build.gradle.kts
Añadir la configuración correspondiente a la firma en `android/app/build.gradle.kts`

### 5. Generar el archivo AAB firmado
Usar el comando:
```bash
flutter build appbundle --release
```

### 6. Subir a Google Play Console
Subir el archivo AAB generado a Google Play Console (se requiere cuenta de desarrollador)

## Despliegue de app en Vercel

### 1. Comprobar soporte web
Verificar que el proyecto tiene soporte web:
```bash
flutter devices
```

### 2. Generar la versión web
Compilar la aplicación para web:
```bash
flutter build web --release
```

### 3. Subir a GitHub
Subir a GitHub solo el contenido de `build/web`

### 4. Importar proyecto en Vercel
En Vercel, importar el proyecto desde GitHub:

![vercel importar](https://github.com/user-attachments/assets/f86d8407-ea4b-4e63-aa32-ffad44693aee)

### 5. Deploy
Una vez importado, pulsar el botón **Deploy**

### 6. ¡Listo!
Vercel proporcionará un link donde estará la aplicación desplegada

## Lanzamiento de app en iOS

### 1. Requisitos previos
- Mac con Xcode instalado
- Cuenta de Apple Developer

### 2. Generar el archivo IPA
Desde la terminal:
```bash
flutter build ipa --release
```

### 3. Subir a App Store Connect
- Seleccionar el archivo y clic en **Distribute App**


### 4. ¡Publicada!
Tras la aprobación de Apple (1-7 días), la app estará en App Store






