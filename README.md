# Pseudoroid

실시간 AI 보이스 체인저. 내 목소리를 다른 목소리로 바꿔 Discord · OBS · Zoom 등에 내보냅니다.

**[⬇ 최신 버전 받기 (Releases)](https://github.com/mikatz1/pseudoroid-releases/releases/latest)**

---

## 요구 사항

| | |
|---|---|
| OS | Windows 10 / 11 (64비트) |
| 실시간 AI 보이스 | NVIDIA RTX 20 · GTX 16 이상, 드라이버 580 이상 |
| GPU 없음 | 음성변조 · 로봇 · 오토튠 카드와 글 읽기(TTS)는 CPU로도 됩니다 |
| 설치 | 인터넷 필요 (Python · AI 모델 약 2~4 GB 다운로드) |

## 설치

1. `PseudoroidSetup-x.y.z.exe` 를 받아 실행합니다.
   - SmartScreen 경고가 뜨면 **추가 정보 → 실행** (코드 서명 전이라 뜹니다).
2. 설치 방식은 PC 사양에 맞춰 자동으로 골라집니다.
   - **고성능** (VRAM 6 GB+) · **중간** (VRAM 3.5~6 GB) · **가벼움** (CPU)
3. 가상 마이크(VB-CABLE)가 없으면 함께 설치됩니다. Windows 관리자 확인 창에서 **예**를 누르세요.

## 처음 쓰기 — 앱에 가상 마이크 연결

Discord · OBS 등의 **마이크(입력 장치)를 `Pseudo Virtual Voice` 로** 바꾸면 끝입니다.

| Discord | OBS |
|---|---|
| 설정 → 음성 및 비디오 → 마이크 | 설정 → 오디오 → 마이크/Aux 오디오 |
| ![Discord](docs/discord_mic.gif) | ![OBS](docs/obs_audio.gif) |

> 스피커 · 출력 목록에 보이는 `Pseudoroid 전용 · 고르지 마세요` 는 고르지 마세요 (앱 내부용 입구).

## 보이스 — 실시간 변조

![보이스](docs/app_voice.gif)

- **성별 · 나이대**를 고르고 **[시작]** (`Ctrl+Space`).
- 아래 카드로 **로봇 · 음성변조 · 오토튠**으로 바로 바꿀 수 있습니다.
- 송출 중에 목소리 · 카드를 바꿔도 끊기지 않습니다.

## TTS — 글 읽어 주기

![TTS](docs/app_tts.gif)

1. 글을 쓰고 **[생성]** → 만들어진 부분부터 글자가 밝아집니다.
2. **[미리듣기]** 는 내 스피커로, **[송출]** 은 가상 마이크로 (`Ctrl+Enter`). 송출하는 동안 내 마이크는 막힙니다.
3. 말투(예: 밝고 빠르게)와 **시드**로 목소리를 고정하고, **[이 목소리 저장]** 으로 체인저에서 다시 씁니다.

> 읽기 모델은 처음 쓸 때 한 번 받습니다 (설치 방식에 따라 0.4~5 GB).

## 체인저 — 원하는 목소리로

![체인저](docs/app_changer.gif)

- **[파일 추가]** 또는 끌어다 놓기로 음원(mp3 · wav · mp4 · m4a 등)을 넣습니다. 한 사람이 또렷하게 말한 5~15초가 좋습니다.
- **[이 목소리로 시작]** → 그 목소리로 실시간 변환. 아래 칸에 글을 쓰면 그 목소리로 읽어 줍니다.
- 본인 목소리이거나 허락받은 목소리만 써 주세요 (이용약관).

## 안전장치 (익명성)

- **원래 목소리가 나갈 수 있는 조작**(원음 송출 · Windows 기본 마이크를 실제 마이크로 되돌리기 · 변조가 거의 없는 설정)은 항상 확인 창을 거칩니다. Enter · Esc 는 언제나 안전한 쪽입니다.
- **마이크 끄기**: 마이크 장치를 아예 열지 않고 글(TTS)만 송출합니다.
- 가장 안전한 방법은 Discord 등에서 마이크를 '기본값' 대신 **`Pseudo Virtual Voice` 로 직접 고르는 것**입니다.

## 업데이트 · 제거

- 새 버전이 나오면 앱이 물어봅니다 → **[업데이트]**. 설치 방식 · 받은 모델 · 샘플 · 설정은 그대로 남습니다. (장치 탭 → **업데이트 확인**)
- 제거: 시작 메뉴 → **Pseudoroid - 제거**. 설치 때 함께 깔린 VB-CABLE 은 지울지 묻습니다.

## 문제 해결

| 증상 | 해결 |
|---|---|
| 상대가 내 목소리를 못 들음 | 그 앱의 마이크가 `Pseudo Virtual Voice` 인지, Pseudoroid 가 **송출 중**인지 확인 |
| "GPU 필요" · AI 보이스가 꺼져 있음 | NVIDIA RTX 20 · GTX 16 이상 + 드라이버 580 이상이 필요합니다. 카드 목소리 · TTS 는 그대로 쓸 수 있습니다 |
| 끊김 · 지연 | 게임 · 녹화 등 다른 GPU 작업을 줄여 보세요 |
| 설치 실패 | `%LOCALAPPDATA%\Programs\Pseudoroid\logs\install.log` 확인 → 시작 메뉴 **Pseudoroid - 설치 다시 하기** |

---

<details>
<summary>English (short)</summary>

Pseudoroid is a real-time AI voice changer for Discord, OBS, Zoom and more.

- **Requires** Windows 10/11 64-bit. Real-time AI voice needs an NVIDIA RTX 20 / GTX 16 or newer with driver 580+. Without one, the voice changer, robot and autotune cards and text-to-speech still work on CPU.
- **Install**: run `PseudoroidSetup-x.y.z.exe` (SmartScreen: *More info → Run anyway*). It picks High / Balanced / Light for your PC and installs the VB-CABLE virtual mic if needed.
- **Use**: in Discord/OBS set the microphone to **`Pseudo Virtual Voice`**, then press **Start** (`Ctrl+Space`) in Pseudoroid.
- **TTS**: write text → **Generate** → **Preview** (your speakers) or **Send** (virtual mic; your mic is muted meanwhile).
- **Changer**: add an audio file (mp3, wav, mp4, m4a…) of a voice you have permission to use, then start with that voice.
- **Safety**: anything that could send your real voice asks first. **Mic off** never opens your microphone.
- **Updates**: the app asks when a new version is out. Settings and models are kept.

</details>

오픈소스 고지: 설치 폴더의 `THIRD_PARTY_NOTICES.txt` · 변환 엔진(Seed-VC, GPL-3.0) 소스: 설치 폴더의 `pseudoroid_engine`
가상 마이크: [VB-CABLE](https://vb-audio.com/Cable/) by VB-Audio (donationware)
