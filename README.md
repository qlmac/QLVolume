<div align="center">
  <img src="./screenshots/app-icon.png" width="80" height="80" alt="QLVolume" />
  <h1>轻量调音台 · QLVolume</h1>
  <p><strong>Mac 菜单栏逐应用音量调节、独立音频输出、外接屏亮度与系统声音混录工具 / Per-App Volume & Audio Control for Mac</strong></p>
  <p>
    <a href="https://www.qlmf.com/qlvolume/">官方网站 (中文)</a> ·
    <a href="https://www.qlmf.com/qlvolume/en/">Official Website (EN)</a> ·
    <a href="https://github.com/qlmac/QLVolume/releases/latest">下载最新版 / Latest Release</a> ·
    <a href="https://www.qlmf.com/qlvolume/help/">使用帮助 / Help</a> ·
    <a href="https://www.qlmf.com/qlvolume/faq/">常见问题 / FAQ</a>
  </p>
  <p><code>macOS 14.2+ · Apple Silicon & Intel Universal · Apple Notarized · 9 Languages</code></p>
  <p>
    <a href="#lang-zh-hans">简体中文</a> ·
    <a href="#lang-en">English</a> ·
    <a href="#lang-zh-hant">繁體中文</a> ·
    <a href="#lang-ja">日本語</a> ·
    <a href="#lang-ko">한국어</a> ·
    <a href="#lang-de">Deutsch</a> ·
    <a href="#lang-es">Español</a> ·
    <a href="#lang-fr">Français</a> ·
    <a href="#lang-pt-br">Português (Brasil)</a>
  </p>
</div>

---

<a id="lang-zh-hans"></a>

## 简体中文 — 轻量调音台（QLVolume）

**轻量调音台（QLVolume）** 驻留在 Mac 顶部菜单栏，让你把每个应用的音量和播放设备分开管：开会时单独调低背景音乐，视频走耳机、会议走音箱，兼容的外接显示器亮度也能在同一个面板里顺手调节。

### 核心功能与产品亮点

- **逐应用音量与静音控制**：在菜单栏列表直接拖动单个应用的音量滑杆或一键静音，互不干扰其他应用播放。
- **为单个应用指定输出设备**：单独指定某个应用走耳机、音箱或跟随系统默认输出，多设备协作更清晰。
- **系统主设备与提示音快速切换**：在面板顶部一键切换麦克风输入、主输出扬声器与系统提示音设备，并可接管键盘/鼠标音量键。
- **外接显示器亮度调节**：为每台兼容 DDC 协议的外接显示器提供独立亮度滑杆，休眠唤醒或重连后自动同步读取。
- **音频与亮度场景预设**：把常用的设备选择、应用音量与屏幕亮度存为场景（如「会议」「听歌」），随时从菜单或快捷键一键切换。
- **系统声音与麦克风混录（QLVolume Input）**：在录音或会议软件中选择 QLVolume Input，即可同步录下系统声音与麦克风；音频全程在本机处理，不保存也不上传。

### 版本说明与系统要求

- **系统要求**：macOS 14.2（Sonoma 14.2）及以上，支持 Apple Silicon 与 Intel Mac（Universal 通用安装包），支持 9 种界面语言。
- **授权与版本**：官网直装版推广期三年内免费使用（免注册在本机一键激活 VIP）；同时提供 Mac App Store 版本。
- **签名与隐私**：官方直装包均经 Apple Developer ID 签名并通过苹果公证（Notarization），数据默认在本机处理。

### 真实使用截图

#### 菜单栏逐应用音量、设备与亮度主面板

![菜单栏逐应用音量、设备与亮度主面板](./screenshots/01-overview.jpg)

#### 各应用独立音量滑杆与静音控制

![各应用独立音量滑杆与静音控制](./screenshots/02-devices.jpg)

#### 为单个应用独立选择音频输出设备

![为单个应用独立选择音频输出设备](./screenshots/03-app-output.png)

#### 同面板调节多台外接显示器亮度

![同面板调节多台外接显示器亮度](./screenshots/04-display-brightness.png)

#### 音频设备设置与系统音混录开关

![音频设备设置与系统音混录开关](./screenshots/05-recording-mix.png)

### 官方安装包、校验与自动升级说明

本仓库是 **轻量调音台（QLVolume）** 的官方 macOS 直装安装包与 Sparkle 自动升级分发源（仅包含发布说明、安装包资产与 `appcast.xml`，不包含应用源代码）。镜像仓库：[Gitee](https://gitee.com/qlmac/QLVolume)。

- 最新安装包下载：[Releases](https://github.com/qlmac/QLVolume/releases/latest)
- Sparkle 自动更新清单：[`appcast.xml`](https://raw.githubusercontent.com/qlmac/QLVolume/main/appcast.xml)
- 下载后可在终端校验哈希与 Apple 官方签名：

```bash
shasum -a 256 <下载的安装包.dmg>
codesign --verify --deep --strict --verbose=2 "/Applications/QLVolume Pro.app"
spctl -a -vv "/Applications/QLVolume Pro.app"
```

---

<a id="lang-en"></a>

## English — QLVolume

**QLVolume** lives in your macOS menu bar so you can adjust each app's volume and audio output independently. Lower music during a call, route video to headphones while meetings stay on speakers, and adjust compatible external display brightness from the same panel.

### Key Features & Highlights

- **Per-App Volume & Mute**: Control the volume slider or mute state of individual apps without affecting other playing audio.
- **Per-App Output Routing**: Assign specific apps to headphones, speakers, or follow the Mac default output.
- **Quick Device & Alert Switching**: Switch primary output, microphone input, and alert sound devices directly at the top of the menu bar panel.
- **External Display Brightness (DDC)**: Adjust brightness sliders for each compatible external monitor alongside audio controls.
- **Reusable Audio & Brightness Scenes**: Save device routing, app volumes, and display brightness as named scenes and recall them via menu or custom shortcuts.
- **System Audio + Mic Mix Recording**: Select QLVolume Input in your recording app to capture system audio and microphone together—processed locally with no audio saved or uploaded.

### System Requirements & Licensing

- **Requirements**: macOS 14.2 (Sonoma 14.2) or later. Universal binary for Apple Silicon and Intel Macs, available in 9 languages.
- **Editions & Licensing**: Direct download edition includes a 3-year promotional VIP license (one-click local activation, no account required). Also available on the Mac App Store.
- **Security & Privacy**: Signed with an Apple Developer ID certificate and notarized by Apple. Processing stays on your Mac by default.

### Screenshots

| Feature | Preview |
| :--- | :---: |
| **Menu Bar Per-App Volume, Devices & Brightness Panel** | <img src="./screenshots/01-overview.jpg" width="460" alt="Menu Bar Per-App Volume, Devices & Brightness Panel" /> |
| **Independent App Volume Sliders & Mute Controls** | <img src="./screenshots/02-devices.jpg" width="460" alt="Independent App Volume Sliders & Mute Controls" /> |
| **Per-App Audio Output Device Routing** | <img src="./screenshots/03-app-output.png" width="460" alt="Per-App Audio Output Device Routing" /> |
| **Multi-Monitor DDC Brightness Controls** | <img src="./screenshots/04-display-brightness.png" width="460" alt="Multi-Monitor DDC Brightness Controls" /> |
| **Audio Devices & System Audio Mix Recording** | <img src="./screenshots/05-recording-mix.png" width="460" alt="Audio Devices & System Audio Mix Recording" /> |

### Releases, Verification & Auto-Updates

This repository hosts official macOS direct-download releases and the Sparkle `appcast.xml` feed for **QLVolume** (binary distribution only; source code is not included). Mirror: [Gitee](https://gitee.com/qlmac/QLVolume).

- Latest installer: [Releases](https://github.com/qlmac/QLVolume/releases/latest) · [Website](https://www.qlmf.com/qlvolume/en/) · [Help](https://www.qlmf.com/qlvolume/help/) · [FAQ](https://www.qlmf.com/qlvolume/faq/)
- Sparkle update feed: [`appcast.xml`](https://raw.githubusercontent.com/qlmac/QLVolume/main/appcast.xml)

---

<a id="lang-zh-hant"></a>

## 繁體中文

**輕量調音台（QLVolume）** — 駐留於 Mac 選單列的逐應用音量與音訊控制工具，同時整合外接顯示器亮度與系統音混錄。

- 獨立調整每個應用程式的音量滑桿或一鍵靜音，不影響其他應用播放。
- 為單一應用指定耳機、喇叭或跟隨系統預設輸出裝置。
- 於面板上方快速切換麥克風、主輸出與系統提示音裝置。
- 支援透過 DDC 調節多台相容外接顯示器的亮度。
- 將裝置、音量與亮度存成場景一鍵切換，並支援透過 QLVolume Input 同步錄製系統聲與麥克風。

支援 macOS 14.2 以上（Apple Silicon 與 Intel 通用，經 Apple 公證） · [官方網站](https://www.qlmf.com/qlvolume/) · [下載最新版](https://github.com/qlmac/QLVolume/releases/latest)

---

<a id="lang-ja"></a>

## 日本語

**QLVolume（軽量ミキサー）** — Mac のメニューバーからアプリごとの音量・出力先・外部ディスプレイ輝度をまとめて調整できるオーディオ管理ツールです。

- アプリ単位の音量調整とミュート：会議中に音楽アプリだけ音量を下げるといった操作が簡単に行えます。
- アプリ別の出力先指定：動画はヘッドホン、通話アプリはスピーカーなど個別に振り分け可能です。
- マイク・スピーカー・通知音デバイスの切り替えをパネル上部で素早く実行できます。
- DDC 対応の外部ディスプレイ輝度を同じメニューバーパネルから調整できます。
- 音量・出力先・輝度の組み合わせをシーンとして保存でき、QLVolume Input によるシステム音声＋マイクの同時録音にも対応します。

対応環境：macOS 14.2 以降（Apple Silicon / Intel ユニバーサル、Apple 公証済み） · [公式サイト](https://www.qlmf.com/qlvolume/en/) · [最新版をダウンロード](https://github.com/qlmac/QLVolume/releases/latest)

---

<a id="lang-ko"></a>

## 한국어

**QLVolume** — Mac 메뉴 막대에서 앱별 음량, 개별 오디오 출력 장치, 외부 모니터 밝기까지 한 번에 조절하는 오디오 컨트롤러입니다.

- 앱별 독립 음량 조절 및 음소거로 다른 앱에 영향을 주지 않고 소리를 세밀하게 맞춥니다.
- 특정 앱만 헤드폰이나 스피커로 출력하도록 오디오 장치를 개별 지정할 수 있습니다.
- 메뉴 패널 상단에서 마이크, 주 출력, 알림음 장치를 빠르게 전환합니다.
- DDC 호환 외부 모니터의 밝기를 오디오 패널에서 함께 조절할 수 있습니다.
- 장치·음량·밝기 구성을 씬으로 저장해 단축키로 전환하고, QLVolume Input으로 시스템 소리와 마이크를 함께 녹음합니다.

시스템 요구 사항: macOS 14.2 이상 (Apple Silicon 및 Intel 유니버설, Apple 공증 완료) · [공식 웹사이트](https://www.qlmf.com/qlvolume/en/) · [최신 버전 다운로드](https://github.com/qlmac/QLVolume/releases/latest)

---

<a id="lang-de"></a>

## Deutsch

**QLVolume** — Menüleisten-Mixer für macOS zur individuellen Lautstärke- und Ausgabesteuerung pro App inklusive Monitor-Helligkeit und Systemton-Mix.

- Lautstärke und Stummschaltung für jede laufende App separat steuern.
- Einzelnen Apps gezielt Kopfhörer, Lautsprecher oder die Systemausgabe zuweisen.
- Mikrofon, Hauptausgabe und Hinweistöne direkt oben im Menü wechseln.
- Helligkeit kompatibler externer Monitore (DDC) bequem im selben Panel regeln.
- Szenen für Meetings oder Musik speichern und über QLVolume Input Systemton zusammen mit dem Mikrofon aufnehmen.

Erfordert macOS 14.2 oder neuer (Universal für Apple Silicon & Intel, von Apple notarisiert) · [Offizielle Website](https://www.qlmf.com/qlvolume/en/) · [Neueste Version](https://github.com/qlmac/QLVolume/releases/latest)

---

<a id="lang-es"></a>

## Español

**QLVolume** — Controla el volumen y la salida de audio de cada aplicación en Mac desde la barra de menús, junto con el brillo de monitores externos.

- Ajusta el volumen o silencia cada aplicación de forma independiente sin afectar a las demás.
- Asigna auriculares o altavoces específicos a cada app o déjala seguir la salida del sistema.
- Cambia rápidamente de micrófono, altavoz principal y dispositivo de alertas desde el panel superior.
- Regula el brillo de pantallas externas compatibles con DDC en el mismo panel.
- Guarda escenas de audio y brillo, y mezcla sonido del sistema y micrófono mediante QLVolume Input.

Requiere macOS 14.2 o posterior (Universal Apple Silicon e Intel, notarizado por Apple) · [Sitio oficial](https://www.qlmf.com/qlvolume/en/) · [Última versión](https://github.com/qlmac/QLVolume/releases/latest)

---

<a id="lang-fr"></a>

## Français

**QLVolume** — Contrôlez le volume et la sortie audio de chaque application sur Mac depuis la barre des menus, avec réglage de luminosité externe.

- Réglez le volume ou coupez le son de chaque application séparément.
- Dirigez une application vers un casque ou des haut-parleurs précis indépendamment du reste du système.
- Basculez rapidement de microphone, de sortie principale et de périphérique d'alerte.
- Ajustez la luminosité des écrans externes compatibles DDC depuis le même panneau.
- Enregistrez des scènes audio/luminosité et capturez le son système avec votre micro via QLVolume Input.

Nécessite macOS 14.2 ou ultérieur (Universel Apple Silicon et Intel, notarié par Apple) · [Site officiel](https://www.qlmf.com/qlvolume/en/) · [Dernière version](https://github.com/qlmac/QLVolume/releases/latest)

---

<a id="lang-pt-br"></a>

## Português (Brasil)

**QLVolume** — Controle o volume e o dispositivo de saída de cada aplicativo no Mac direto pela barra de menus, além do brilho de monitores externos.

- Ajuste o volume ou silencie aplicativos individuais sem interferir nos demais sons.
- Escolha fones ou alto-falantes específicos para cada app ou siga a saída padrão do Mac.
- Alterne rapidamente microfone, saída principal e dispositivo de alertas no topo do painel.
- Controle o brilho de monitores externos compatíveis com DDC no mesmo lugar.
- Salve cenas de áudio e brilho com atalhos e grave som do sistema junto com o microfone usando QLVolume Input.

Requer macOS 14.2 ou superior (Universal Apple Silicon e Intel, autenticado pela Apple) · [Site oficial](https://www.qlmf.com/qlvolume/en/) · [Versão mais recente](https://github.com/qlmac/QLVolume/releases/latest)

---

<div align="center">
  <sub>© QuickLight Mac (qlmf.com) · <a href="https://www.qlmf.com/qlvolume/">中文官网</a> · <a href="https://www.qlmf.com/qlvolume/en/">English</a> · <a href="https://www.qlmf.com/qlvolume/help/">Help</a> · <a href="https://www.qlmf.com/qlvolume/faq/">FAQ</a></sub>
</div>
