# Custom Engine (DirectX 11 / C++)

> **Direct3D 11과 Dear ImGui 기반의 자체 3D 게임 엔진 및 통합 에디터**  
> 씬 에디팅, 기즈모 조작, 컴포넌트 아키텍처, 스켈레탈 애니메이션 상태 머신, C++ 스크립트 핫 리로드(Hot Reload), UI 디자이너, `game.pak` 리소스 패킹, Windows(`.exe`)·WebGL2 빌드, CLI 자동 테스트까지 하나의 워크플로우로 통합한 엔진 프로젝트입니다.

<img width="1616" height="939" alt="engine_screenshot" src="https://github.com/user-attachments/assets/9a565417-d44a-4aca-aec5-a4dee8508273" />

---

## 1. 프로젝트 개요

- **엔진명**: `Custom Engine`
- **개발 언어**: C++17 (MSVC v143 / Visual Studio 2022)
- **그래픽스 API**: Direct3D 11, DXGI, DirectXMath, HLSL (`vs_5_0`/`ps_5_0`)
- **에디터 / 기즈모**: Dear ImGui 1.91.8, ImGuizmo (다크 테마, `malgun.ttf`/`malgunbd.ttf`)
- **모델 / 리소스 / 폰트**: Assimp (`assimp-vc142-mtd.dll`), `DDSTextureLoader`, WIC (`.png`/`.jpg`/`.tga`), GDI+, `.ttf`/`.otf`/`.ttc` 커스텀 UI 폰트
- **오디오**: DirectSound + `AudioSourceComponent` (`AudioPlay()`, `playOnStart`, 기본 음소거 옵션)
- **패키징**: 자체 `CEPK` 바이너리 아카이브(`game.pak`, 위치 기반 XOR 난독화 + 메모리 VFS 로더)
- **빌드 타겟**: `Framework.sln` (`Release|x86` 기본, `Debug|x86`) / WebGL2 빌드 지원

---

## 2. 디렉토리 구성

```text
Engine/
├── Framework.sln                        # Visual Studio 솔루션
├── tools/ai_test.ps1                    # 자동 컴파일·씬검증·프레임 테스트 스크립트
├── docs/                                # API_GUIDE.md, AI_CLI_GUIDE.md, WEBGL_PORTING_GUIDE.md
└── Framework/
    ├── main.cpp                         # WinMain 진입점, Standalone 모드 및 CLI 플래그 처리
    ├── systemclass.h/.cpp               # Win32 윈도우, standalone.cfg 연동(해상도/창모드/제목/버전/아이콘)
    ├── graphicsclass.h/.cpp             # D3D11 렌더 루프, FixedUpdate, Shadow/Bloom, game.pak 마운트
    ├── d3dclass.h/.cpp                  # SwapChain, D3D11 Device/Context, Depth/Rasterizer 관리
    ├── modelclass.h/.cpp                # Assimp 메시/스켈레톤 로딩(메모리 VFS 지원) 및 프리미티브
    ├── textureclass.h/.cpp              # DDS/WIC 메모리·파일 텍스처 로딩
    ├── Skybox.h/.cpp                    # 스카이박스 큐브맵 렌더링(메모리 셰이더 컴파일 지원)
    ├── lightshaderclass / BumpMapShaderClass  # HLSL 라이트/GPU 스키닝/노멀맵 셰이더 래퍼
    ├── data/                            # HLSL 셰이더, 스카이박스, 기본 씬/설정
    ├── Engine/                          # 코어 엔진 및 에디터 모듈
    │   ├── PakArchive.h/.cpp            # CEPK(.pak) 패커 & 지속 스트림 핸들 기반 메모리 VFS
    │   ├── PlatformRHI.h / PlatformMath.h # D3D11 ↔ WebGL2 크로스 플랫폼 RHI/수학 호환 계층
    │   ├── Scene.h/.cpp                 # O(1) ID/이름 캐시, UTF-8/UTF-16 한글 경로, BOM 제거, 프리팹·풀링
    │   ├── GameObject.h/.cpp            # Fluent Actor Builder(Add<T>/At/Rot/Sized) & 계층 변환
    │   ├── Component.h                  # 컴포넌트 베이스 인터페이스
    │   ├── ScriptBehaviour.h            # C++ V2 DSL(CooldownTimer, Every, HitStop, ShakeCamera, SpawnBurst 등)
    │   ├── ScriptRegistry.h             # GAME_SCRIPT / REGISTER_SCRIPT 자동 등록 매크로
    │   ├── EngineHost.h                 # EXE-DLL 경계 순수 가상 호스트 인터페이스 (IEngineHost)
    │   ├── HotReloadManager.h/.cpp      # /utf-8 컴파일, Debug/Release CRT 분리 캐시 DLL 핫 리로드
    │   ├── ProjectManager.h/.cpp        # Project Hub, UTF-16 한글 경로 프로젝트 관리, Save Project As
    │   ├── EditorUI.h/.cpp              # 통합 에디터, Hierarchy/Inspector/Asset/Console/UI Designer
    │   ├── EditorUI_Build.cpp           # Windows/WebGL 빌드, game.pak 패킹, GDI+ 128/256/512 아이콘 임베딩, 설정 저장
    │   ├── AudioEngine.h/.cpp           # WAV/내장 신스 SFX, 메모리 재생, 전역 음소거 토글
    │   ├── AudioSourceComponent.h/.cpp  # 오브젝트 부착형 오디오 컴포넌트(playOnStart, loop, AudioPlay())
    │   ├── MeshRenderer.h/.cpp          # 메시/텍스처/노멀맵 컴포넌트
    │   ├── CameraComponent.h/.cpp       # 메인 카메라, 추적, FOV
    │   ├── LightComponent.h/.cpp        # 포인트/스포트 라이트(미사용 슬롯 early-out 최적화)
    │   ├── ColliderComponent.h/.cpp     # AABB/Sphere 콜라이더 & XZ 공간분할 브로드페이즈
    │   ├── UIComponent.h/.cpp           # Panel/Bar/Text/Button/Image, 커스텀 폰트(.ttf/.otf) 및 UI 이미지
    │   ├── AnimatorComponent.h/.cpp     # 상태 머신 크로스페이드(비-플레이어 ~24Hz 평가 스로틀링)
    │   ├── AnimationSystem.h/.cpp       # Assimp 애니메이션 클립 캐시(메모리 VFS 지원)
    │   └── RenderEffects.h/.cpp         # Directional Shadow Map(20m 반경) & 1/4 해상도 HDR Bloom
    ├── WebGL/                           # WebGL2 빌드 지원
    ├── Assets/                          # 모델, 텍스처, 폰트(Cafe24PROUP.ttf), UI 이미지, 프리팹
    └── UserScripts/                     # 데모 게임 C++ 스크립트 (핫 리로드 대상)
```

---

## 3. 핵심 엔진 시스템

### 3.1 렌더링 & 성능 최적화
- **Direct3D 11 Forward + Post-Processing**:
  - `1024×1024` Directional Shadow Map (`20m` 반경, 적 오브젝트 그림자 제외 및 `16m` 밖 스키닝 스킵 최적화)
  - `1/4` 해상도 HDR Bloom + 3×3 PCF 섀도우 + Frustum Culling
  - `pointLightShader.hlsl` 미사용 라이트 슬롯(`diffuseColors[i].w < -0.5f`) 즉시 `break` 조기 종료
  - 비-플레이어 스켈레탈 애니메이션 평가 `~24Hz` 스로틀링
- **한글 경로 지원**: Scene/Prefab/Project/Asset/Build/DLL 빌드 전 구간에서 UTF-8 ↔ UTF-16 와이드 Win32 API 사용

### 3.2 리소스 패킹 (`game.pak` / CEPK VFS)
- **Windows 빌드 시 쌩 리소스 미노출**:
  - `Assets/`, `data/` 폴더를 그대로 복사하지 않고 단일 바이너리 **`game.pak`**(위치 기반 XOR 난독화)으로 패킹합니다.
  - 에디터 전용 파일(`.DS_Store`, `.pdf`, `.pdb`, `.obj`, `.lib`, `.cpp`, `.h`, `.vcxproj`, `_orig_textures_backup`, `build_web`) 자동 제외
  - 런타임(빌드 `.exe`)에서는 `AISkills`, `Assets`, `UserScripts`, `data\cache` 폴더나 `.md` 파일을 생성하지 않습니다.
  - `PakArchive`가 마운트 시 스트림 핸들을 유지(`m_stream`)해 반복 `seekg` 오버헤드를 줄였습니다.
  - 씬, 프리팹, 텍스처(DDS/WIC), 3D 모델/애니메이션(Assimp `ReadFileFromMemory`), UI 폰트(`AddFontFromMemoryTTF`), HLSL 셰이더(`D3DCompile`)가 모두 메모리에서 직접 로드됩니다.
- **WebGL2 빌드**: Emscripten 기반 웹 빌드 지원

### 3.3 통합 에디터 & 빌드 설정
- **Project Hub & 프로젝트 관리**: 초기 실행 시 빈 씬으로 시작하며, `File → Save Project As...`로 현재 프로젝트를 폴더 형태로 다른 이름 저장 가능
- **UI Designer & 커스텀 폰트/이미지**: `UIComponent`에서 `Panel`, `ProgressBar`, `Text`, `Button`, `Image` 타입, 캔버스 해상도/스케일, `.ttf`/`.otf` 폰트 및 투명 UI PNG 지정 지원
- **에셋 브라우저**: 들여쓰기된 폴더명 표시, 우클릭 `Rename Folder...`, 폴더 드래그 임포트, `.ttf`/`.otf`/`.ttc`/`.pdf`/`.DS_Store` 지원
- **빌드 & 익스포트 모달 (`EditorUI_Build.cpp`)**:
  - 플랫폼 선택: `Windows (.exe)` / `WebGL (HTML5 / WebGL2)`
  - 메타데이터: 실행 파일명, 창 제목, 회사명, 버전(`v1.0.0` 창 제목 표시)
  - 화면 설정: `Windowed` / `Fullscreen` / `Borderless Fullscreen`, 해상도 프리셋(`1280x720`~`2560x1440`), 창 크기 조절 허용
  - **커스텀 앱 아이콘 (`128x128` / `256x256` / `512x512`)**: GDI+ 리사이즈 후 `BeginUpdateResourceW`/`UpdateResourceW`(`RT_ICON`, `RT_GROUP_ICON`)로 `.exe` 자체에 직접 임베딩
  - **설정 자동 저장/복원**: `<프로젝트>/ProjectSettings/build.cfg` (프로젝트 미오픈 시 `data/build.cfg`)
- **모듈화 & 경고 정리**: `DxDefine.h`/`AlignedAllocationPolicy.h` UTF-8 변환 및 `IEngineHost` 선언 통일로 `C4828`·`C4099` 경고 제거

### 3.4 C++ 스크립팅 & AI CLI
- **핫 리로드 (`HotReloadManager`)**: `/utf-8` 플래그 적용, `Debug(/MDd)` / `Release(/MD)` CRT 일치 및 캐시 DLL 분리(`UserScripts_cached_debug.dll` / `UserScripts_cached_release.dll`)
- **V2 스크립트 API**: `CooldownTimer`, `Every`, `HitStop`, `ShakeCamera`, `SpawnBurst`, `SpawnPopup`, `SetTimeScale`, `SetUIColor`, `AudioSourceComponent::AudioPlay()` 등
- **AI CLI 자동화**:
  - `--compile-scripts`, `--validate-scene`, `--test-frames N`, `--scene <path>`, `--report <file>`
  - `tools/ai_test.ps1`로 외부 AI가 자동 빌드·검증·런타임 테스트 가능

---

## 4. 데모 게임 (`NEON SURVIVORS: OVERDRIVE`)

한글화된 3D 뱀서라이크 스타일 데모 게임이 `UserScripts/`에 구현되어 있습니다.

- **전투 & 성장**: 6종 무기 + 6종 패시브 + 3종 진화(`하이퍼 레일건`, `솔라 톱날폭풍`, `슈퍼노바 이지스`), 레벨업 3슬롯 랜덤 룰렛, `SHIFT` 대시, `SPACE/Q` EMP 궁극기, `P` 일시정지
- **적 & 보스**: 일반/러너/원거리/탱커/엘리트 + 중간 보스(`에이펙스 센티넬`, 60초) / 최종 보스(`오메가 코어`, 180초), `Robot 1.fbx` + `Mutant Walking.fbx` 애니메이션
- **비주얼 & 밸런스**: `Cafe24PROUP.ttf` 전용 폰트, 미니멀 투명 UI 이미지(`ui_panel.png`, `ui_button.png`), 경험치 밸런스(`140 + (Lv-1)*95 + (Lv-1)^2*14`), XP 젬 풀 제한(60개), 청크 반경 최적화(`5×5`)

---

## 5. 빌드 및 실행

1. `Framework.sln`을 Visual Studio 2022에서 열고 **`Release | x86`**으로 빌드합니다.
2. `Framework\Release\Framework.exe`를 실행합니다. (작업 디렉터리: `Framework\`)
3. 엔진 C++ 코드를 수정한 뒤에는 `Release | x86` 빌드(`Ctrl+Shift+B`) 1회, `UserScripts/`만 수정한 경우에는 에디터 내 **`Compile`** 버튼(핫 리로드)만 누르면 반영됩니다.
