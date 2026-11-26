# Projeto C.A.S.A. — App Mobile Android (`FRONT-MOBILE`)

Aplicativo Android (Kotlin) do **Projeto C.A.S.A.**, integrado ao Firebase (Authentication + Cloud Firestore) e à API compartilhada (`CASA-API`).

---

## 1. Estrutura de Pastas (Repositórios Lado a Lado)

Mantenha os repositórios clonados **lado a lado** dentro da mesma pasta raiz:

```text
CASA/
├── CASA-API/        # Backend compartilhado (FastAPI — porta 8000)
├── ProjetoCasa/     # Frontend Web (Next.js — porta 3000)
└── FRONT-MOBILE/    # Este repositório (App Android Kotlin)
```

---

## 2. Como Baixar e Iniciar a `CASA-API` (Backend)

1. Na pasta raiz (ao lado de `FRONT-MOBILE`), clone o repositório da API:
   ```bash
   git clone https://github.com/Projeto-C-A-S-A/CASA-API.git
   ```
2. Entre na pasta `CASA-API/backend`, crie o ambiente virtual e instale as dependências:
   ```powershell
   cd CASA-API/backend
   python -m venv venv
   venv\Scripts\activate
   python -m pip install -r requirements.txt
   ```
3. Adicione o arquivo `firebase-credentials.json` do projeto Firebase em `CASA-API/backend/` e crie o `.env`:
   ```powershell
   copy .env.example .env
   ```
4. Inicie o servidor FastAPI na porta `8000`:
   ```powershell
   python -m uvicorn main:app --reload --port 8000
   ```

---

## 3. Como Configurar e Iniciar o App Mobile (`FRONT-MOBILE`)

### Pré-requisitos
- **Android Studio** (Ladybug ou superior) com **JDK 11+** e Android SDK 37
- Arquivo `google-services.json` do mesmo projeto Firebase usado pela `CASA-API`

### Passo a passo
1. Baixe o arquivo `google-services.json` no Console do Firebase (*Configurações do Projeto → Seus aplicativos → App Android `fatec.labweb.projetocasa`*) e coloque-o em:
   ```text
   FRONT-MOBILE/app/google-services.json
   ```
2. Abra a pasta `FRONT-MOBILE` no **Android Studio** e aguarde o **Gradle Sync** finalizar.
3. Certifique-se de que a `CASA-API` está rodando na porta `8000`.
   - **No Emulador Android:** o app já aponta automaticamente para `http://10.0.2.2:8000` (que mapeia para o `localhost:8000` do seu computador).
   - **Em Celular Físico (via USB/Wi-Fi):** caso rode em um aparelho físico na mesma rede Wi-Fi, passe o IP da sua máquina no `gradle.properties` (ex.: `CASA_API_URL=http://192.168.0.10:8000`).
4. Clique em **Run (`Shift + F10`)** no Android Studio para instalar e abrir o app no emulador ou dispositivo.

---

## 4. Arquitetura e Estrutura Interna do Projeto

O aplicativo é desenvolvido em **Android Nativo (Kotlin + XML + Material Components)** seguindo separação em camadas (**View → ViewModel / Service / Repository → Firebase & BLE**):

- **Firebase Auth:** login, cadastro, validação e redefinição de senha.
- **Cloud Firestore:** banco principal (`/usuarios/{uid}`, `categorias`, `acionamentos`, `notificacoes`, `dispositivos`, `arquivos_midia`).
- **Firebase Realtime Database (RTDB):** flags de sincronização instantânea com o hardware (`/dispositivo/controle/{MAC}`).
- **Firebase Cloud Messaging (FCM):** notificações push.
- **BLE (Bluetooth Low Energy):** pareamento inicial e envio seguro de credenciais Wi-Fi para o **ESP32-S3**.

### Mapa de Pastas (`app/src/main/`)

```text
app/src/main/
├── AndroidManifest.xml                  # Permissões (BLE, Áudio, Câmera, Notificações), Activities, FileProvider e FCM
├── java/fatec/labweb/projetocasa/
│   ├── CasaApplication.kt               # Inicialização global (Dark Mode, logo local, SoundManager)
│   ├── view/                            # Activities, Modais e Views customizadas
│   ├── viewmodel/                       # Gerenciamento de estado reativo (StateFlow / ViewModel)
│   ├── service/                         # Regras de negócio, Firebase, BLE, TTS, Analytics e Notificações
│   ├── repository/                      # Repositórios de persistência (CategoriaRepository)
│   ├── model/                           # Modelos de dados espelhados com Firestore e API Web
│   ├── adapter/                         # Adapters de RecyclerView
│   └── util/                            # Criptografia AES-GCM, DSP de áudio, som de acessibilidade e cache local
└── res/
    ├── layout/                          # Layouts XML de telas, modais e itens de lista
    ├── values/                          # Cores (tema claro), estilos/temas (MaterialComponents) e strings
    ├── values-night/                    # Paleta semântica do Modo Escuro
    └── drawable/                        # Ícones, placeholders e fundos
```

### Descrição dos Principais Arquivos

#### Ponto de Entrada e Base
- **`CasaApplication.kt`**: carrega preferências globais ao iniciar o app (tema escuro, som de clique e assets locais).
- **`view/BaseDrawerActivity.kt`**: classe-pai das telas internas; gerencia a Toolbar, o menu lateral (Drawer), escala de fonte, Dark Mode, avatar do usuário, badge de notificações e permissão `POST_NOTIFICATIONS` (Android 13+).

#### Telas (`view/`)
- **Entrada e Autenticação:** `MainActivity.kt` (roteamento inicial), `BemVindoActivity.kt`, `LoginActivity.kt`, `CadastroActivity.kt`, `ValidarContaActivity.kt`, `RedefinirSenhaActivity.kt`, `DesconectarActivity.kt`.
- **Dashboard e Dispositivo:** `HomeActivity.kt` (status do ESP32, bateria, Wi-Fi, volume e pareamento BLE/PIN).
- **Prancha de Comunicação:** `CategoriaGeralActivity.kt` (gerencia até 3 categorias), `CategoriaBotaoActivity.kt` (gerencia até 5 botões/pictogramas por categoria e disparo de áudio). `DispositivoActivity.kt` e `CategoriaItemActivity.kt` integram/estendem esse fluxo.
- **Performance e Histórico:**
  - `DesempenhoActivity.kt`: dashboard de Analytics com filtro de período (`Hoje`, `7 dias`, `30 dias`, `Todos`), Grid 2x2 de KPIs, Resumo Inteligente (urgência, vocabulário, telemetria MAC), 4 gráficos **MPAndroidChart** (Donut, Barras Horizontais Top 5, Linha Diária + média, Turnos) e exportação de relatório **PDF**.
  - `HistoricoActivity.kt`: histórico completo de acionamentos individuais com busca, filtro por período e exclusão.
- **Notificações, Perfil e Ajustes:**
  - `NotificacoesActivity.kt`: central de alertas em tempo real (bateria baixa/crítica, desconexão, erro/sinal Wi-Fi, pareamento e resumo diário) com filtros por categoria.
  - `PerfilActivity.kt` e `ExcluirContaActivity.kt`: edição de nome, foto de perfil e exclusão de conta.
  - `ConfiguracoesActivity.kt`: Dark Mode, escala de fonte, feedback auditivo (audio cues) e notificações push (FCM).
- **Modais e Componentes Customizados:** `ModalEdicaoBotao.kt`, `ModalGravadorAudio.kt` + `AudioWaveformView.kt`, `ModalRecorteAvatar.kt` + `AvatarCropView.kt`, `DialogGerenciarWifi.kt`, `DialogSeletorDesenhos.kt`.

#### ViewModels (`viewmodel/`)
- **`CategoriaViewModel.kt`**: estado reativo das categorias e botões.
- **`DesempenhoViewModel.kt`**: gerencia `StateFlow<DesempenhoUiState>` do dashboard de Analytics, recalculando métricas e insights em background ao trocar o período.

#### Serviços e Regras de Negócio (`service/` e `repository/`)
- **Prancha e Mídia:** `CategoriaService.kt` e `CategoriaRepository.kt` (CRUD no Firestore + incremento de `config_versao`), `StorageService.kt`, `PerfilService.kt`.
- **Hardware ESP32-S3:**
  - `Esp32BleManager.kt`: scan e comunicação Bluetooth Low Energy para provisionamento Wi-Fi e leitura de PIN/MAC/chave.
  - `DispositivoService.kt`: pareamento por PIN, redes Wi-Fi cifradas, nome/volume, desvinculação e sincronização.
  - `Esp32TriggerService.kt`: dispara a flag `/dispositivo/controle/{MAC} = { atualizar: true }` no RTDB.
  - `Esp32ImageProcessor.kt` e `Esp32MediaSyncService.kt`: processamento e divisão de mídias em blocos Base64 de 192 KB (`/arquivos_midia`) para o ESP32.
- **Voz (TTS Neural):** `DirectEdgeTtsService.kt` + `EdgeDrm.kt` (síntese de voz humanizada via WebSocket do Microsoft Edge TTS, sem servidor intermediário).
- **Analytics, Histórico e Notificações:**
  - `HistoricoService.kt` e `DesempehoService.kt`: leitura e escrita de `/usuarios/{uid}/acionamentos`.
  - `DesempenhoAggregator.kt`: agregador puro de métricas (conversão UTC → fuso local, KPIs, variação %, turnos e detecção de urgência `>= 3x` em `<= 120s`).
  - `NotificacaoMonitor.kt`: monitora telemetria dos dispositivos e dispara alertas in-app e locais (com deduplicação por transição de estado).
  - `NotifcacaoService.kt`: receptor de mensagens push via Firebase Cloud Messaging (FCM).

#### Modelos (`model/`), Adapters (`adapter/`) e Utilitários (`util/`)
- **Models:** `Usuario.kt`, `Categoria.kt`, `DadosDispositivo.kt`, `Acionamento.kt`, `AnalyticsModels.kt`, `Notificacao.kt`, `RedeWifiItem.kt`, `Midia.kt`, `DesenhoBotao.kt`.
- **Adapters (`RecyclerView`):** `CategoriaGeralAdapter.kt`, `ItemBotaoAdapter.kt`, `HistoricoAdapter.kt`, `NotificacoesAdapter.kt`, `BleDeviceAdapter.kt`.
- **Utilitários:** `WifiCryptoHelper.kt` (criptografia **AES-256-GCM** das senhas Wi-Fi), `AudioDspHelper.kt` (ganho/compressão e saída pelo alto-falante), `SoundManager.kt` (feedback sonoro de acessibilidade), `MidiaLocalHelper.kt` (cache local em `filesDir`).
- **Testes Unitários (`app/src/test/`):** `DesempenhoAggregatorTest.kt` (valida fuso UTC → local, janela de urgência `<= 120s`, variação %, hardware vs app e diversidade de vocabulário).
