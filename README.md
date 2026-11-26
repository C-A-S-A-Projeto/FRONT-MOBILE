# Projeto C.A.S.A. — App Mobile Android (`FRONT-MOBILE`)

Aplicativo Android nativo (Kotlin) do **Projeto C.A.S.A.**, dedicado à Comunicação Alternativa e Aumentativa (CAA), com integração direta ao **Firebase** (Authentication, Cloud Firestore, Realtime Database, Cloud Storage e Cloud Messaging), pareamento **BLE** com hardware **ESP32-S3** e síntese de voz neural via **Microsoft Edge TTS**.

> O aplicativo opera de forma autônoma conectando-se diretamente ao Firebase, ao hardware ESP32-S3 (via BLE/RTDB/Firestore) e ao serviço de TTS via WebSocket — não requer servidor backend local para ser executado.

---

## 1. Stack e Especificações Técnicas

| Componente | Versão / Configuração |
| :--- | :--- |
| **Linguagem** | Kotlin `2.1.10` (JVM target `11`, `coreLibraryDesugaring 2.1.4`) |
| **Android Gradle Plugin** | `8.13.2` (`ViewBinding` habilitado) |
| **SDK Android** | `compileSdk 36` · `targetSdk 34` · `minSdk 24` (Android 7.0+) |
| **JDK para Build (Gradle)** | **JDK 17 a 21** (recomendado JDK 21; JDK 24/25 não é suportado pelo Gradle) |
| **Firebase** | BoM `33.9.0` (Auth, Firestore, Realtime Database, Storage, Messaging) |
| **UI e Gráficos** | Material Components, ConstraintLayout, Glide `4.16.0`, MPAndroidChart `3.1.0`, Android-Iconics `5.4.0` |
| **Rede / TTS** | OkHttp `4.12.0` (WebSocket direto para Microsoft Edge TTS) |
| **Application ID** | `fatec.labweb.projetocasa` |

---

## 2. Pré-requisitos e Configuração

1. **Android Studio** com **Android SDK 36** instalado.
2. **JDK 17–21** (ou o JBR embutido do Android Studio).
3. Arquivo `google-services.json` do projeto Firebase do C.A.S.A. (*Console Firebase → Configurações do Projeto → Seus aplicativos → App Android `fatec.labweb.projetocasa`*):
   ```text
   FRONT-MOBILE/app/google-services.json
   ```

---

## 3. Como Executar o Projeto

### Opção A — Inicialização Automática (Windows)

Execute `executar_projeto.bat` (ou `python setup_e_executar.py`) na raiz do repositório:

```powershell
.\executar_projeto.bat
```

O assistente automatiza o fluxo completo:
1. Detecta o Android SDK e configura `local.properties`.
2. Detecta um JDK 17–21 compatível (ou baixa o JDK 21 portátil em `.jdk/` automaticamente).
3. Compila o APK de debug (`gradlew.bat assembleDebug`).
4. Instala o APK via ADB no emulador ou celular conectado por USB e inicia a `MainActivity`.
5. Em dispositivos físicos via USB, inicia o espelhamento de tela automaticamente com `scrcpy`.

### Opção B — Android Studio ou Gradle CLI

- **Android Studio:** abra a pasta `FRONT-MOBILE`, aguarde o **Gradle Sync** e execute com **Run (`Shift + F10`)**.
- **Linha de comando:**
  ```powershell
  .\gradlew.bat assembleDebug
  ```
  O APK gerado fica em `app/build/outputs/apk/debug/app-debug.apk`.

### Testes Unitários

```powershell
.\gradlew.bat testDebugUnitTest
```

---

## 4. Arquitetura e Integrações

O aplicativo segue separação em camadas (**View → ViewModel / Repository / Service → Firebase, BLE e TTS**):

- **Firebase Authentication:** login, cadastro, validação de conta, redefinição de senha e exclusão de conta.
- **Cloud Firestore:** persistência principal (`/usuarios/{uid}`, `categorias`, `acionamentos`, `notificacoes`, `dispositivos`, `arquivos_midia` e `arquivos_esp` em modo desenvolvedor).
- **Firebase Realtime Database (RTDB):** flags de sincronização instantânea com o hardware (`/dispositivo/controle/{MAC}` e `/dispositivo/controle`).
- **Firebase Cloud Storage:** armazenamento e recuperação de mídias auxiliares (`StorageService`).
- **Firebase Cloud Messaging (FCM):** notificações push e registro de token do dispositivo.
- **BLE (Bluetooth Low Energy):** descoberta, leitura de PIN/MAC/chave e provisionamento cifrado (AES-256-GCM) de redes Wi-Fi para o **ESP32-S3**.
- **Áudio e Voz (Pré-definido + Edge TTS):** catálogo local de MP3s pré-definidos em `assets/predefinidos/audios/` (variantes neutra, feminina e masculina), gravação de áudio customizado e síntese neural via WebSocket do Microsoft Edge TTS com fallback para Android TTS.
- **Regras da Prancha de Comunicação:** estrutura fixa de **3 categorias** com **5 ações por categoria**. Ações pré-definidas do catálogo do sistema (`b1`–`b15`) são **somente leitura (imutáveis)**; ações personalizadas possuem CRUD completo (título, imagem, desenho, gravação ou TTS).

---

## 5. Estrutura do Projeto (`app/src/main/`)

```text
app/src/main/
├── AndroidManifest.xml                  # Permissões (BLE, Áudio, Câmera, Notificações), Activities, FileProvider e FCM
├── assets/
│   └── predefinidos/audios/             # Áudios MP3 pré-definidos (neutro, feminino e masculino)
├── java/fatec/labweb/projetocasa/
│   ├── CasaApplication.kt               # Inicialização global (Dark Mode, assets locais, SoundManager)
│   ├── view/                            # Activities, Dialogs, Modais e Views customizadas
│   ├── viewmodel/                       # Estado reativo (StateFlow / ViewModel)
│   ├── repository/                      # Regras de domínio e persistência (CategoriaRepository)
│   ├── service/                         # Firebase, BLE, ESP32 Sync, Edge TTS, Analytics e Notificações
│   ├── model/                           # Modelos de dados espelhados com Firestore e ecossistema Web
│   ├── adapter/                         # Adapters de RecyclerView
│   ├── util/                            # AES-GCM, DSP de áudio, voz/TTS, animações de UI, som e cache local
│   └── dao/                             # Camada auxiliar de acesso a dispositivo (DispositivoDao)
└── res/
    ├── layout/                          # Layouts XML de telas, modais, diálogos e itens de lista
    ├── values/                          # Paleta tema claro, dimensões, strings e estilos MaterialComponents
    ├── values-night/                    # Paleta semântica do Modo Escuro
    ├── drawable/                        # Ícones, ilustrações pré-definidas e fundos
    ├── menu/                            # Menus do Drawer lateral e popup de perfil
    ├── raw/                             # Efeitos sonoros de feedback (sound_click.wav)
    └── xml/                             # Regras de backup e FileProvider (compartilhamento de PDF)
```

---

## 6. Descrição dos Principais Módulos

### Ponto de Entrada e Navegação Base
- **`CasaApplication.kt`**: aplica preferências globais na inicialização (tema escuro, som de clique e inicialização de recursos locais).
- **`view/BaseDrawerActivity.kt`**: classe-base das telas autenticadas; gerencia Toolbar, menu lateral (Drawer responsivo em tela cheia), escala de fonte, Dark Mode, avatar do usuário, badge de notificações e permissão `POST_NOTIFICATIONS` (Android 13+).

### Telas e Componentes (`view/`)
- **Autenticação e Entrada:** `MainActivity.kt` (roteamento inicial), `BemVindoActivity.kt`, `LoginActivity.kt`, `CadastroActivity.kt`, `ValidarContaActivity.kt`, `RedefinirSenhaActivity.kt`, `DesconectarActivity.kt` (`DesconectarContaActivity`).
- **Home e Dispositivo ESP32:** `HomeActivity.kt` (status do ESP32, bateria, Wi-Fi, volume e pareamento BLE/PIN) e `DispositivoActivity.kt` (gerenciamento de dispositivos vinculados).
- **Prancha de Comunicação:** `CategoriaGeralActivity.kt` (3 categorias), `CategoriaBotaoActivity.kt` (5 botões/pictogramas por categoria, disparo de áudio e edição de ações personalizadas) e `CategoriaItemActivity.kt`.
- **Analytics e Histórico:**
  - `DesempenhoActivity.kt`: dashboard com filtro de período (`Hoje`, `7 dias`, `30 dias`, `Todos`), grid 2×2 de KPIs, resumo inteligente (urgência, vocabulário, telemetria MAC), 4 gráficos **MPAndroidChart** e exportação de relatório em **PDF** (via `FileProvider`).
  - `HistoricoActivity.kt`: histórico de acionamentos com busca, filtro por período e exclusão.
- **Notificações, Perfil e Configurações:**
  - `NotificacoesActivity.kt`: central de alertas em tempo real (bateria baixa/crítica, desconexão, Wi-Fi, pareamento e resumo diário) com filtros por categoria.
  - `PerfilActivity.kt` e `ExcluirContaActivity.kt`: edição de nome, recorte/upload de foto de perfil e exclusão de conta.
  - `ConfiguracoesActivity.kt`: Dark Mode, escala de fonte, feedback auditivo e notificações push (FCM).
- **Modais, Diálogos e Views Customizadas:** `ModalEdicaoBotao.kt`, `ModalGravadorAudio.kt` + `AudioWaveformView.kt`, `ModalRecorteAvatar.kt` + `AvatarCropView.kt`, `DialogGerenciarWifi.kt`, `DialogSeletorDesenhos.kt`.

### ViewModels (`viewmodel/`)
- **`CategoriaViewModel.kt`**: estado reativo das categorias e botões da prancha.
- **`DesempenhoViewModel.kt`**: gerencia `StateFlow<DesempenhoUiState>` do dashboard de Analytics, recalculando métricas e insights em background ao alternar períodos.

### Repositório e Serviços (`repository/` e `service/`)
- **Prancha e Mídia:** `CategoriaRepository.kt` (regras de imutabilidade das ações pré-definidas, CRUD de ações customizadas e `config_versao`), `CategoriaService.kt`, `StorageService.kt`, `PerfilService.kt`.
- **Hardware ESP32-S3:**
  - `Esp32BleManager.kt`: scan e comunicação BLE para provisionamento Wi-Fi e leitura de PIN/MAC/chave.
  - `DispositivoService.kt`: pareamento por PIN, gestão de redes Wi-Fi cifradas, nome/volume, desvinculação e sincronização.
  - `Esp32TriggerService.kt`: aciona `/dispositivo/controle/{MAC} = { atualizar: true }` no RTDB.
  - `Esp32ImageProcessor.kt` e `Esp32MediaSyncService.kt`: conversão/redimensionamento de imagens (240×240) e divisão de mídias em blocos Base64 (`/arquivos_midia`) para o ESP32.
  - `DevHardwareSyncService.kt`: sincronização direta em Modo Desenvolvedor via coleção `arquivos_esp` (`foto1..5`, `som1..5`) + gatilho RTDB.
- **Síntese de Voz (TTS):** `DirectEdgeTtsService.kt` + `EdgeDrm.kt` (conexão WebSocket direta com Microsoft Edge TTS).
- **Analytics, Histórico e Notificações:**
  - `HistoricoService.kt` e `DesempehoService.kt`: leitura/escrita de `/usuarios/{uid}/acionamentos`.
  - `DesempenhoAggregator.kt`: agregador puro de métricas (UTC → fuso local, KPIs, variação percentual, turnos e detecção de urgência `>= 3x` em `<= 120s`).
  - `NotificacaoMonitor.kt`: monitora telemetria dos dispositivos e emite alertas com deduplicação por transição de estado.
  - `NotifcacaoService.kt` (`NotificacaoService`): serviço `FirebaseMessagingService` para recebimento de push e persistência do token FCM.

### Modelos, Adapters e Utilitários (`model/`, `adapter/`, `util/`)
- **Models:** `Usuario.kt`, `Categoria.kt`, `DadosDispositivo.kt`, `Acionamento.kt`, `AnalyticsModels.kt`, `Notificacao.kt`, `RedeWifiItem.kt`, `Midia.kt`, `DesenhoBotao.kt`.
- **Adapters:** `CategoriaAdapter.kt`, `CategoriaGeralAdapter.kt`, `ItemBotaoAdapter.kt`, `HistoricoAdapter.kt`, `NotificacoesAdapter.kt`, `BleDeviceAdapter.kt`.
- **Utilitários:**
  - `WifiCryptoHelper.kt`: criptografia **AES-256-GCM** para credenciais Wi-Fi.
  - `AudioDspHelper.kt`: processamento de ganho/compressão e roteamento para alto-falante.
  - `AudioPredefinidoHelper.kt`: resolução de áudios pré-definidos e seleção de gênero/pitch/velocidade em motores TTS.
  - `SoundManager.kt`: feedback sonoro de acessibilidade.
  - `MidiaLocalHelper.kt`: cache local de mídias em `filesDir`.
  - `DeviceUiAnimator.kt`: estilização de modais e animações de alerta de pendência.

### Testes Unitários (`app/src/test/java/fatec/labweb/projetocasa/`)
- **`AlinhamentoMobileTest.kt`**: valida alinhamento de modelos e contratos entre mobile e ecossistema C.A.S.A.
- **`service/DesempenhoAggregatorTest.kt`**: valida conversão UTC → fuso local, janela de urgência (`<= 120s`), variação percentual, origem hardware vs app e diversidade de vocabulário.
- **`service/DirectEdgeTtsTest.kt`**: valida montagem e comportamento da síntese via Edge TTS.
- **`util/EdgeDrmTest.kt`**: valida geração de tokens/assinaturas DRM do Edge TTS.
- **`util/WifiCryptoHelperTest.kt`**: valida cifragem/decifragem AES-256-GCM de credenciais Wi-Fi.
