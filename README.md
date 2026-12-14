# ILLIT

**Integrated Logs, Linked In Time** — 차량의 CAN, LIN, Ethernet, DLT 로그와 텍스트 로그를 한 시간축에 맞춰 비교하는 데스크톱 도구입니다.
A desktop tool to compare a vehicle's CAN, LIN, Ethernet, DLT and text logs on one timeline.

이 저장소는 실행 파일 배포용입니다. 소스 코드는 공개하지 않습니다.
This repository only distributes the executable; the source code is not public.

## 내려받기 (Download)

[Releases](../../releases/latest)에서 `illit-<버전>-windows-x64-portable.zip`을 내려받습니다.
Download `illit-<version>-windows-x64-portable.zip` from [Releases](../../releases/latest).

## 실행 (Run)

1. 폴더째 압축을 풉니다. 설치할 것은 없습니다. / Unpack the whole folder; nothing needs installing.
2. `illit.exe`를 실행합니다. 처음 실행하면 사이드바의 **Quick Start**가 단계별로 안내합니다. 도움말 > 샘플 프로젝트 열기로 예제를 볼 수 있습니다.
   Run `illit.exe`. The side bar's **Quick Start** leads through the first steps; Help > Open Sample Project opens an example.

- 필요한 것: Windows 10 이상(64비트). Visual C++ 재배포 패키지는 필요 없습니다.
  Needs Windows 10 or later (64-bit); no Visual C++ Redistributable.
- 설정과 로그 캐시는 실행 파일 옆 `illit-data`에 저장되어 폴더째 옮겨집니다.
  Settings and the log cache stay in `illit-data` next to the executable.
- 실시간 수집은 직접 설치한 드라이버를 씁니다(Vector 장치는 Vector XL Driver Library, Ethernet은 Npcap).
  Live capture uses drivers you install yourself (Vector XL Driver Library, Npcap).
- 압축을 풀면 `README.txt`에 자세한 사용법이 있습니다. / More in `README.txt` inside the package.

## 문의 (Feedback)

버그와 제안은 [Issues](../../issues)에 남겨 주세요. / Report bugs and ideas in [Issues](../../issues).

## 이용 조건 (Terms)

무료로 사용할 수 있으며, 재배포와 수정은 허용하지 않습니다. 자세한 내용은 [LICENSE.md](LICENSE.md)를 보세요.
Free to use; no redistribution or modification. See [LICENSE.md](LICENSE.md).
