# Guía de Despliegue - AppBar

Esta guía describe el proceso de despliegue de la aplicación **AppBar** en las diferentes plataformas soportadas por Flutter.

---

## Tabla de Contenidos

1. [Requisitos Previos](#requisitos-previos)
2. [Despliegue en Android](#despliegue-en-android)
3. [Despliegue en iOS](#despliegue-en-ios)
4. [Despliegue en Web](#despliegue-en-web)
5. [Despliegue en Windows](#despliegue-en-windows)
6. [Despliegue en macOS](#despliegue-en-macos)
7. [Despliegue en Linux](#despliegue-en-linux)
8. [Notas Adicionales](#notas-adicionales)

---

## Requisitos Previos

Antes de comenzar el despliegue, asegúrese de tener instalado:

- **Flutter SDK** (versión 3.10.1 o superior)
- **Dart SDK** (incluido con Flutter)
- Las herramientas específicas de cada plataforma (detalladas en cada sección)

Verificar la instalación de Flutter:

Obtener las dependencias del proyecto:

```bash
flutter pub get
```

---

## Despliegue en Android

### Requisitos Específicos

- **Android Studio** con SDK de Android instalado
- **Java Development Kit (JDK)** 17 o superior
- Dispositivo Android físico o emulador configurado

### Pasos para Generar APK (Debug)

```bash
flutter build apk --debug
```

La APK se generará en: `build/app/outputs/flutter-apk/app-debug.apk`

### Pasos para Generar APK (Release)

1. **Crear un keystore** (solo la primera vez):

```bash
keytool -genkey -v -keystore ~/upload-keystore.jks -keyalg RSA -keysize 2048 -validity 10000 -alias upload
```

2. **Configurar el archivo `android/key.properties`**:

```properties
storePassword=<contraseña_del_keystore>
keyPassword=<contraseña_de_la_clave>
keyAlias=upload
storeFile=<ruta_al_keystore>/upload-keystore.jks
```

3. **Construir la APK de release**:

```bash
flutter build apk --release
```

La APK se generará en: `build/app/outputs/flutter-apk/app-release.apk`

### Pasos para Generar App Bundle (Para Google Play Store)

```bash
flutter build appbundle --release
```

El bundle se generará en: `build/app/outputs/bundle/release/app-release.aab`

---

## Despliegue en iOS

### Requisitos Específicos

- **macOS** con Xcode instalado (versión 14 o superior)
- Cuenta de desarrollador de Apple (Apple Developer Program)
- **CocoaPods** instalado

```bash
sudo gem install cocoapods
```

### Configuración Inicial

1. **Abrir el proyecto en Xcode**:

```bash
cd ios
pod install
open Runner.xcworkspace
```

2. **Configurar el Bundle Identifier** en Xcode:
   - Seleccionar el target `Runner`
   - En "Signing & Capabilities", configurar el Team y Bundle Identifier

### Pasos para Compilar (Release)

```bash
flutter build ios --release
```

## Despliegue en Web

### Requisitos Específicos

- Servidor web o servicio de hosting (Firebase Hosting, GitHub Pages, Vercel, etc.)

### Pasos para Compilar

```bash
flutter build web --release
```

Los archivos se generarán en: `build/web/`

### Opciones de Renderizado

```bash
# Usar CanvasKit (mejor rendimiento gráfico)
flutter build web --web-renderer canvaskit

# Usar HTML (menor tamaño, mejor compatibilidad)
flutter build web --web-renderer html
```

### Despliegue con Firebase Hosting

1. **Instalar Firebase CLI**:

```bash
npm install -g firebase-tools
```

2. **Inicializar Firebase**:

```bash
firebase login
firebase init hosting
```

3. **Configurar el directorio público como `build/web`**

4. **Desplegar**:

```bash
flutter build web --release
firebase deploy
```

### Despliegue con GitHub Pages

1. Crear un repositorio en GitHub
2. Añadir el contenido de `build/web/` a la rama `gh-pages`
3. Configurar GitHub Pages en Settings > Pages

### Despliegue con Vercel

1. Conectar el repositorio a [Vercel](https://vercel.com)
2. Configurar el comando de build: `flutter build web --release`
3. Configurar el directorio de salida: `build/web`

---

## Despliegue en Windows

### Requisitos Específicos

- **Windows 10** o superior
- **Visual Studio 2022** con el workload "Desarrollo para escritorio con C++"
- Extensión de Visual Studio para el desarrollo de Windows Desktop

### Pasos para Compilar

```bash
# Compilación en modo debug
flutter build windows --debug

# Compilación en modo release
flutter build windows --release
```

Los archivos se generarán en: `build/windows/x64/runner/Release/`

### Crear Instalador con Inno Setup

1. **Descargar e instalar** [Inno Setup](https://jrsoftware.org/isinfo.php)

2. **Crear script de instalación** (`installer.iss`):

```iss
[Setup]
AppName=AppBar
AppVersion=1.0.0
DefaultDirName={pf}\AppBar
DefaultGroupName=AppBar
OutputBaseFilename=AppBar_Setup
Compression=lzma
SolidCompression=yes

[Files]
Source: "build\windows\x64\runner\Release\*"; DestDir: "{app}"; Flags: recursesubdirs

[Icons]
Name: "{group}\AppBar"; Filename: "{app}\bar.exe"
Name: "{commondesktop}\AppBar"; Filename: "{app}\bar.exe"
```

3. **Compilar el instalador** con Inno Setup

### Crear Instalador con MSIX

```bash
# Instalar el paquete msix
flutter pub add msix --dev

# Crear el instalador MSIX
flutter pub run msix:create
```

---

## Despliegue en macOS

### Requisitos Específicos

- **macOS** con Xcode instalado
- Cuenta de desarrollador de Apple (para distribución en App Store)

### Pasos para Compilar

```bash
# Compilación en modo debug
flutter build macos --debug

# Compilación en modo release
flutter build macos --release
```

La aplicación se generará en: `build/macos/Build/Products/Release/bar.app`

### Crear DMG para Distribución

1. **Instalar create-dmg**:

```bash
brew install create-dmg
```

2. **Crear el DMG**:

```bash
create-dmg \
  --volname "AppBar" \
  --window-pos 200 120 \
  --window-size 600 400 \
  --icon-size 100 \
  --icon "bar.app" 175 120 \
  --app-drop-link 425 120 \
  "AppBar.dmg" \
  "build/macos/Build/Products/Release/bar.app"
```

### Publicación en Mac App Store

1. Configurar signing y capabilities en Xcode
2. Crear archive desde Xcode
3. Subir a App Store Connect
4. Completar información y enviar para revisión

---

## Despliegue en Linux

### Requisitos Específicos

- **Linux** (Ubuntu recomendado)
- Dependencias de desarrollo:

```bash
sudo apt-get install clang cmake ninja-build pkg-config libgtk-3-dev liblzma-dev libstdc++-12-dev
```

### Pasos para Compilar

```bash
# Compilación en modo debug
flutter build linux --debug

# Compilación en modo release
flutter build linux --release
```

Los archivos se generarán en: `build/linux/x64/release/bundle/`

### Crear AppImage

1. **Instalar appimagetool**:

```bash
wget https://github.com/AppImage/AppImageKit/releases/download/continuous/appimagetool-x86_64.AppImage
chmod +x appimagetool-x86_64.AppImage
```

2. **Crear estructura de AppImage**:

```bash
mkdir -p AppDir/usr/bin
cp -r build/linux/x64/release/bundle/* AppDir/usr/bin/
```

3. **Crear archivo `.desktop`** en `AppDir/`:

```desktop
[Desktop Entry]
Name=AppBar
Exec=bar
Icon=bar
Type=Application
Categories=Utility;
```

4. **Generar el AppImage**:

```bash
./appimagetool-x86_64.AppImage AppDir AppBar.AppImage
```

### Crear paquete Snap

```bash
# Instalar snapcraft
sudo snap install snapcraft --classic

# Crear snapcraft.yaml y empaquetar
snapcraft
```

### Crear paquete Debian (.deb)

```bash
# Instalar flutter_distributor
dart pub global activate flutter_distributor

# Crear configuración y generar paquete
flutter_distributor release --name production --jobs linux-deb
```

---

*Última actualización: Enero 2026*
