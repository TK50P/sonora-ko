> 🇰🇷 **안내:** 이 저장소는 원본 프로젝트([sonorahq/sonora](https://github.com/sonorahq/sonora))의 **한국어(`ko`) 번역 기여(PR) 및 현지화 품질 관리를 위한 작업 공간**입니다.
> * 별도의 릴리스(설치 파일)는 제공하지 않으며, 프로그램 다운로드는 아래 설치 안내 또는 원본 저장소를 이용해 주세요.
> * **한국어 오역, 한글 맞춤법, 외래어 표기 오류 제보**는 상단 **[Issues](https://github.com/TK50P/sonora-ko/issues)** 탭을 이용해 주세요.

## 한국어 현지화 목적 (Why)
한국은 전 세계가 주목하는 **K-팝과 K-컬처의 본고장**이자, 음악에 대한 애정과 감상 문화가 그 어느 나라보다 깊고 활발한 곳입니다. 이처럼 음악에 진심인 한국 사용자들이 언어의 장벽 없이 Sonora가 제공하는 네이티브 스트리밍 환경과 세밀한 오디오 기능들을 온전히 누릴 수 있도록 돕고자 한국어 지원을 시작했습니다.

## 한국어 현지화 목표 (Goal)

일부 언어 번역은 한 번 100%를 채운 뒤 업데이트가 멈추기도 하지만, **한국어(`ko`)만큼은 단 하나의 번역 누락(구멍)도 생기지 않도록 끝까지 책임지고 100% 커버리지를 유지하는 것**이 이 저장소의 목표입니다.
비록 지금은 학업과 병행하는 고등학교 2학년 학생이지만, 좋아하는 소프트웨어와 오픈소스 생태계에 직접 기여하며 최고의 한국어 사용자 경험을 만들어 내겠다는 각오로 꾸준히 관리하고 있습니다. 어색한 문장이나 작은 오탈자라도 발견하시면 언제든 편하게 제보해 주세요!

<div align="center">

<img src="./.github/readme-icon.svg" alt="" width="60" height="60">

<h1>Sonora</h1>

<p align="center">
  <a href="https://sonorahq.org/changelog">변경 내역</a>
  ·
  <a href="https://sonorahq.org/docs">문서</a>
  ·
  <a href="https://sonorahq.org/faq">자주 묻는 질문</a>
</p>

[![Build](https://img.shields.io/github/actions/workflow/status/sonorahq/sonora/release.yml?style=flat-square&label=build)](https://github.com/sonorahq/sonora/actions/workflows/release.yml)
[![License](https://img.shields.io/github/license/sonorahq/sonora?style=flat-square&label=license&cacheSeconds=3600)](./COPYING)
![Installs](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fsonora-stats.nolight.dev%2Fcount&query=%24.count&label=Installs&color=blue&style=flat-square)
\
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/a8N8Tx23rV)
[![Matrix](https://img.shields.io/badge/Matrix-000000?style=for-the-badge&logo=matrix&logoColor=white)](https://matrix.to/#/#sonora:nolight.dev)
[![Support us](https://img.shields.io/badge/Support_us-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/R5A72AGYNZ)

### 네이티브 환경에 녹아든 익숙한 음악 스트리밍 클라이언트

즐겨 쓰는 스트리밍 서비스와 로컬 음원 파일을 하나의 **네이티브** 앱에서 감상하세요.
</div>

<div align="center">
    <table>
      <tr>
        <td colspan="2">
          <img width="1660" height="1030" alt="The Emptiness Machine 전체 화면 가사" src="./.github/screenshots/now-playing.png" />
        </td>
      </tr>
      <tr>
        <td width="50%">
          <img width="1660" height="1030" alt="재생 대기열이 열린 The Eternal Blue 앨범 화면" src="./.github/screenshots/album.png" />
        </td>
        <td width="50%">
          <img width="1660" height="1030" alt="로마자 표기 가사가 표시된 Kinokoteikoku 아티스트 페이지" src="./.github/screenshots/artist.png" />
        </td>
      </tr>
    </table>
</div>
<div align="center">
    <sub>
      적응형 테마는 선택 사항입니다. 모든 요소는 사용자 맞춤 설정이 가능하며 앞으로도 계속 확장됩니다.
    </sub>
</div>

> [!IMPORTANT]
> **Sonora는 불법 복제(저작권 침해) 도구가 아닙니다.**
>
> Sonora는 저작권이 있는 자료를 무단으로 획득하거나 공유하기 위한 플랫폼이 아닙니다. 복호화된 스트림, DRM 라이선스, 콘텐츠 키를 추출하거나 보호된 스트림을 미디어 파일로 변환하는 기능은 구현하지 않습니다.
>
> Sonora는 음악 스트리밍 플랫폼의 구독 정책이나 각종 제한을 우회하도록 설계되지 않았습니다. 트랙을 재생하기 위해 유효한 구독권이 필요한 서비스라면 Sonora에서도 동일하게 요구합니다.
>
> 보호된 스트리밍 콘텐츠를 추출(Ripping), 다운로드, 배포하거나 무단 접근하려는 기능은 본 프로젝트의 범위에서 제외됩니다.

## 설치 방법

### macOS

[Brew](https://brew.sh/)를 통해 설치할 수 있습니다:

```sh
brew install --cask nolight132/tap/sonora
```

또는 자동 업데이트를 지원하는 [디스크 이미지(.dmg)](https://github.com/sonorahq/sonora/releases/latest)를 내려받아 설치하세요.

### Linux

> [!WARNING]
> **Linux 환경에서의 한글 깨짐(`□□`) 안내**
> 
> Sonora 앱 내부 화면에는 한국어 웹폰트(Pretendard)가 내장되어 있어 정상 표시되지만, **시스템 트레이(Tray) 메뉴**(`재생`, `다음 트랙`, `종료` 등)나 OS 기본 알림 영역은 리눅스 시스템 기본 폰트를 사용합니다.
> 
> 한글이 네모 박스(`□□`)로 깨져 보인다면 사용 중인 배포판의 패키지 관리자를 통해 `noto-fonts-cjk`(또는 `fonts-noto-cjk` 등) 한국어 지원 폰트 패키지를 설치해 주세요.

#### Arch

원하는 AUR 도구를 사용하여 AUR에서 설치하세요:

```sh
yay -S sonora-bin
```

또는:

```sh
yay -S sonora
```

#### Flatpak

```sh
flatpak install --user https://sonorahq.github.io/sonora/sonora.flatpakref
```

#### Snap

[Snap Store](https://snapcraft.io/sonora)에서 설치할 수 있습니다: 

```sh
sudo snap install sonora
```

#### AppImage

[최신 릴리스](https://github.com/sonorahq/sonora/releases/latest)에서 파일을 내려받은 뒤 실행 권한을 부여하고 실행하세요:

```sh
chmod +x sonora-*.AppImage
./sonora-*.AppImage
```

#### 기타 배포판

일부 배포판에서는 Sonora 패키지를 자체적으로 제공합니다. 전체 목록은 [Repology](https://repology.org/project/sonora/versions)에서 확인할 수 있습니다.

[![Packaging status](https://repology.org/badge/vertical-allrepos/sonora.svg)](https://repology.org/project/sonora/versions)

### Nix

입력 ref로 채널을 선택한 뒤 `inputs.sonora.packages.${system}.default`를 설치하세요:

```nix
inputs.sonora.url = "github:sonorahq/sonora/stable";   # 최신 안정화 릴리스
inputs.sonora.url = "github:sonorahq/sonora/nightly";  # 나이틀리 빌드
inputs.sonora.url = "github:sonorahq/sonora";          # main 브랜치
```

모든 채널은 `x86_64-linux` 및 `aarch64-linux`용으로 빌드되어 바이너리 캐시에 업로드되며, `stable` 채널은 빌드가 완료된 후에만 해당 릴리스로 이동합니다. 캐시를 신뢰하도록 설정하면 Nix가 직접 컴파일하는 대신 빌드된 Sonora를 내려받습니다:

```nix
nix.settings = {
  extra-substituters = [ "https://sonora.cachix.org" ];
  extra-trusted-public-keys = [ "sonora.cachix.org-1:qbPeDsvZPbwUWHpQS5Oe0bjz5oHAVscHem+MCzwrc9Q=" ];
};
```

macOS에서 소스 코드로부터 직접 빌드하려면 셰이더가 Apple의 Metal 컴파일러로 컴파일되므로 Nix 스토어에 Xcode가 추가되어 있어야 합니다.

NixOS 또는 Home Manager 환경 설정은 `programs.sonora` 모듈을 통해 제공됩니다.

```nix
{ inputs, ... }: {
  imports = [ inputs.sonora.nixosModules.default ]; # NixOS
  # imports = [ inputs.sonora.homeModules.default ]; # Home Manager
  programs.sonora = {
    enable = true;
    settings = {
      general.provider = "youtube";
      playback.gapless = true;
      appearance.theme = "dark";
    };
  };
}
```

### Windows

#### WinGet

Windows 10 및 11에 기본 포함된 [WinGet](https://github.com/microsoft/winget-cli)으로 설치할 수 있습니다:

```powershell
winget install SonoraHQ.Sonora
```

#### 설치 관리자 (Installer)

[설치 프로그램](https://github.com/sonorahq/sonora/releases/latest/download/Sonora-Setup.exe)을 내려받아 실행하세요.
Windows on ARM 환경에서는 [ARM 전용 설치 프로그램](https://github.com/sonorahq/sonora/releases/latest/download/Sonora-Setup-arm64.exe)을 사용하세요.

#### 포터블 (Portable)

[Releases](https://github.com/sonorahq/sonora/releases/latest) 페이지에서 사용 중인 아키텍처에 맞는 최신 `windows-msvc.exe` 파일을 내려받아 바로 실행하세요.

### 나이틀리 빌드 (Nightly)

최신 개발 버전인 [나이틀리 빌드](https://github.com/sonorahq/sonora/releases/tag/nightly-build)도 이용할 수 있습니다.

```sh
brew install --cask nolight132/tap/sonora-nightly
yay -S sonora-nightly-bin
nix run github:sonorahq/sonora/nightly
```

## 커뮤니티

공식 [Discord](https://discord.gg/a8N8Tx23rV) 서버와 [Matrix](https://matrix.to/#/#sonora:nolight.dev) 공간에 언제든 참여해 보세요.
주 소통 창구는 Discord이며 Matrix 브리지도 함께 운영되고 있습니다. *(※ 공식 커뮤니티 채널은 **영어(English)** 위주로 운영됩니다.)*

## 번역 현황

<!-- i18n:start -->

| Language | Translated | Coverage |
| --- | --- | --- |
| English (`en-US`) | 1756/1756 | 100% |
| Deutsch (`de`) | 1756/1756 | 100% |
| Español (`es`) | 1669/1756 | 95% |
| Català (`ca`) | 1429/1756 | 81% |
| Français (`fr`) | 1396/1756 | 79% |
| Italiano (`it`) | 1396/1756 | 79% |
| Bahasa Indonesia (`id`) | 1681/1756 | 96% |
| 日本語 (`ja`) | 1396/1756 | 79% |
| 한국어 (`ko`) | 1756/1756 | 100% |
| Русский (`ru`) | 1475/1756 | 84% |
| Українська (`uk`) | 1415/1756 | 81% |
| Polski (`pl`) | 1396/1756 | 79% |
| Čeština (`cs`) | 1496/1756 | 85% |
| Português (Brasil) (`pt-BR`) | 1396/1756 | 79% |
| Português (Portugal) (`pt-PT`) | 1396/1756 | 79% |
| 简体中文 (`zh-CN`) | 1396/1756 | 79% |
| 繁體中文 (`zh-TW`) | 1666/1756 | 95% |
| Türkçe (`tr`) | 1687/1756 | 96% |
| Shqip (`sq`) | 1396/1756 | 79% |
| Tiếng Việt (`vi`) | 1396/1756 | 79% |
| فارسی (`fa`) | 1681/1756 | 96% |

<!-- i18n:end -->

## Star 기록

<a href="https://www.star-history.com/?repos=sonorahq%2Fsonora&type=date&logscale=&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=sonorahq/sonora&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=sonorahq/sonora&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=sonorahq/sonora&type=date&legend=top-left" />
 </picture>
</a>

## 크레딧

Sonora는 다음과 같은 훌륭한 오픈소스 프로젝트들의 도움으로 제작되었습니다:

- [Zed](https://github.com/zed-industries/zed) — 모든 핵심 팀원이 애용하는 훌륭한 에디터이자, 네이티브 Rust 렌더링 스택인 `gpui`를 제공합니다.
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) — YouTube 관련 일부 아이디어가 [ytmusic-rs](https://github.com/sonorahq/ytmusic-rs)에 구현되었습니다 :)

## 코드 서명 정책

무료 코드 서명은 [SignPath.io](https://signpath.io)에서 제공하며, 인증서는 [SignPath Foundation](https://signpath.org)에서 발급합니다.

Windows 실행 파일 및 설치 프로그램은 이 저장소의 GitHub Actions를 통해 빌드되며 SignPath를 거쳐 서명됩니다. macOS 앱 및 디스크 이미지 역시 동일한 방식으로 빌드되며, Sonora의 Developer ID 인증서로 서명되고 Apple의 공증(Notarization)을 거칩니다.

- 검토자(Reviewers): sonorahq 멤버
- 승인자(Approvers): [@nolight132](https://github.com/nolight132)

Sonora가 네트워크를 통해 전송하는 데이터와 전송 대상에 대한 자세한 내용은 [개인정보 처리방침](docs/PRIVACY.md)에 명시되어 있습니다.

## 라이선스

Copyright (C) 2026 Sonora Contributors.

Sonora는 자유 소프트웨어이며, [GNU 일반 공중 사용 허가서(GPL) 버전 3 이상](COPYING)의 조건에 따라 배포됩니다.

Sonora는 비공식 클라이언트입니다.

바이너리에는 [Inter](https://github.com/rsms/inter) 서체(SIL Open Font License 1.1)와 교체 가능한 4가지 아이콘 세트가 포함되어 있습니다:
[Lucide](https://lucide.dev) (ISC), [Iconoir](https://iconoir.com) (MIT),
[Remix Icon](https://remixicon.com) 4.8.0 (Apache 2.0), 그리고 480 Design이 제작한
[Solar](https://www.figma.com/community/file/1166831539721848736) Linear 세트(CC BY 4.0)입니다. 각 아이콘 팩의 라이선스는 `assets/icons` 내 해당 파일 옆에 보관되어 있으며, 번들된 모든 종속성 목록은 [`docs/THIRD-PARTY.md`](docs/THIRD-PARTY.md)에서 확인할 수 있습니다.
