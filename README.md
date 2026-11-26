# Construction Wisdom Mobile Control — Projeto Nativo Android (Kotlin / APK)

Este diretório contém o projeto fonte completo em **Kotlin + Jetpack Compose** para a aplicação Android complementar (**Construction Wisdom Mobile Control**), preparado para abrir diretamente no **Android Studio** e compilar um ficheiro `.apk` ou `.aab` instalável.

> **Estado após transferência**: O ficheiro ZIP contém o **código-fonte Android Studio** completo. A compilação do `.apk` e a instalação no dispositivo ainda devem ser executadas localmente seguindo os passos abaixo.

## Como Compilar o APK no Android Studio

1. Extraia o ficheiro ZIP para uma pasta no seu computador.
2. Abra o **Android Studio** (Jellyfish / Koala / Ladybug ou superior) e selecione **Open** apontando para a pasta `android-mobile-control/`.
3. Aguarde a sincronização automática do Gradle (`gradle-wrapper.properties` configurado para Gradle **8.9**, AGP **8.7.2**, Kotlin **2.0.21**, Compile SDK **35**).
4. *(Opcional — para sincronização Firebase Auth / Firestore em nuvem)*: transfira o ficheiro `google-services.json` da sua consola Firebase para `app/google-services.json`. Se ainda não o tiver, o projeto compila normalmente sem erro graças à ativação condicional em `app/build.gradle.kts`.
5. No menu superior clique em **Build > Build Bundle(s) / APK(s) > Build APK(s)** (ou execute `./gradlew assembleDebug` / `./gradlew assembleRelease` via terminal).
6. Localize o `.apk` gerado em `app/build/outputs/apk/debug/app-debug.apk` (ou `release/`) e instale no telemóvel Android via USB (`adb install`) ou transferência direta.

## Estrutura Real Implementada

- `settings.gradle.kts`, `build.gradle.kts`, `gradle.properties` & `gradle/wrapper/gradle-wrapper.properties`: Configuração Gradle Kotlin DSL pronta para Android Studio.
- `app/build.gradle.kts`: Dependências Compose, Material 3, Coroutines, OkHttp, DocumentFile e Firebase BOM.
- `app/src/main/AndroidManifest.xml`: Permissões mínimas explícitas, `<queries>` e serviço `CwAccessibilityService`.
- `app/src/main/res/`: Recursos (`strings.xml`, `cw_accessibility_config.xml`, `@mipmap/ic_launcher`, `@mipmap/ic_launcher_round` e drawables vetoriais).
- `model/CommandModels.kt`: Estruturas do plano interpretado, permissões, fila Firestore e diagnóstico de hardware.
- `offline/OfflineCommandRouter.kt`: Roteador offline local (Apps, Câmara, Wi-Fi, Bluetooth, Volume, Brilho, Orientação, Acessibilidade, Bateria/Armazenamento, Pastas/Ficheiros SAF e bloqueio absoluto de senhas/espiagem).
- `security/PermissionManager.kt`: Permissões granulares revogáveis e guia de compatibilidade OEM (**Xiaomi / Redmi MIUI / HyperOS**, **Samsung One UI**, **Tecno HiOS**, **Infinix XOS**, Android 8.0–15).
- `accessibility/CwAccessibilityService.kt`: `AccessibilityService` oficial que bloqueia explicitamente `node.isPassword == true` e respeita o **Kill Switch**.
- `executor/CommandExecutor.kt`: Executor real via `PackageManager`, `Intent`, `Settings.Panel.ACTION_WIFI`, `AudioManager`, `BatteryManager`, `StatFs`, `ConnectivityManager` e Android SAF (`DocumentFile` / `DocumentsContract`).
- `engine/ActionEngine.kt`: Ciclo completo de 8 etapas do **Construction Wisdom Action Engine**.
- `comms/DeviceCommsClient.kt`: Sincronização Firestore em tempo real (`ownerId == auth.uid`) + chamadas HTTPS seguras a `/api/mobile-control/interpret`.
- `voice/VoiceBridge.kt`: Integração nativa com `SpeechRecognizer` e `TextToSpeech` do Android.
- `ui/MainActivity.kt`: Ecrã Jetpack Compose com consola de voz/texto, consentimento explícito, seleção SAF, diagnóstico de hardware e **Kill Switch**.
