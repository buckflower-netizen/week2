# week2
2022134032 천유빈
# 앱프로그래밍기초 2주차 완전 원고

## 2. Chapter 1: 프로그래밍에서 엔지니어링으로

교재는 Flutter 프로그래밍을 문법과 위젯 사용법에 한정하지 않는다. 소프트웨어 엔지니어링은 설계, 개발, 테스트, 배포, 유지보수를 포함하는 생애주기 활동이다. 첫 화면이 뜨는 것은 중요한 출발점이지만, 다른 사람이 같은 환경에서 다시 실행하고 오류를 진단할 수 있어야 제품 개발의 기준선이 된다.

### Shift-left

결함은 늦게 발견할수록 수정 비용과 영향 범위가 커진다. 그래서 정적 분석, 코드 리뷰, 테스트, 환경 진단 같은 검증 활동을 개발 앞쪽으로 옮긴다. 오늘의 `flutter doctor`는 실행 전에 SDK·경로·플랫폼 의존성을 확인하는 조기 검증기다. 첫 commit은 정상적으로 실행된 상태를 되돌아볼 수 있는 기준선이다.

### Verification과 Validation

- Verification: 제대로 만들고 있는가? SDK가 연결됐는가, 빌드와 실행이 통과하는가, 변경이 반영됐는가?
- Validation: 필요한 것을 만들고 있는가? 학습 목표와 과제 완료조건을 충족하는가, 사용자에게 필요한 화면인가?

두 질문은 대체 관계가 아니다. 실행에 성공해도 과제 증거가 부족할 수 있고, 요구에 맞는 화면처럼 보여도 실제 빌드가 실패할 수 있다.

## 3. Chapter 2: Flutter를 이해하는 내부 지도

### 반응형·선언형 UI

명령형 UI는 화면 객체를 어떤 순서로 바꿀지 지시한다. 선언형 UI는 현재 상태에서 원하는 화면 구성을 반환한다. Flutter에서는 상태가 바뀌면 `build`가 새로운 Widget 구성을 만들고, Framework가 이전 구성과 비교해 필요한 부분을 갱신한다.

### Everything is a Widget

Widget은 화면 픽셀 자체가 아니라 불변의 구성 정보다. `Text('Hello')`는 무엇을 표시할지 담은 설계도이며, 상태가 바뀔 때 새로운 Widget 객체가 만들어질 수 있다.

### 세 개의 트리

| 트리 | 핵심 질문 | 책임 | 성격 |
|---|---|---|---|
| Widget Tree | 무엇을 만들까? | UI 구성 정보 | 불변, 짧은 생명 |
| Element Tree | 무엇이 같은가? | 위치·정체성·상태·Widget 연결 | 가변, 더 긴 생명 |
| RenderObject Tree | 어떻게 그릴까? | layout·paint·hit test | 실제 렌더링 작업 |

### 계층 구조

- Framework(Dart): Widgets, Material/Cupertino, Rendering, Foundation. 앱 개발자가 가장 많이 다루는 층이다.
- Engine(C/C++): Dart runtime, 텍스트, compositor, rasterizer 등을 맡는다.
- Embedder(플랫폼): 창, 입력, 앱 생명주기, 그래픽 surface를 Android·Windows 같은 운영체제와 연결한다.

### 렌더링 파이프라인

교재 그림 2-8은 Widget Tree에서 RenderObject, 표시 목록, 래스터라이저, GPU와 화면까지 이어지는 전체 경로를 보여 준다. 한 프레임은 사용자 입력, 애니메이션, build, layout, paint, composition, rasterization, GPU 처리로 이어진다. Flutter는 모든 것을 처음부터 반복하지 않고 dirty로 표시된 필요한 부분을 갱신한다.

### StatefulWidget 생명주기

교재 그림 2-12는 초기 상태에서 `didChangeDependencies`, `build`, `didUpdateWidget`이 있는 상태 영역으로 들어가고, `setState`가 다시 build 흐름을 예약하며, 비활성화 뒤 재삽입되면 활성화되고 그렇지 않으면 제거되는 관계를 보여 준다. 본문은 이 그림 밖의 `createState`, `initState`, `deactivate`, `dispose` 같은 콜백도 함께 설명한다. 2주차에는 전체 콜백을 암기하지 않고 “상태 객체가 트리에 존재하는 동안 갱신되고, 빠졌다가 돌아오거나 영구 제거될 수 있다”는 구조를 이해한다.

### 애플리케이션 생명주기

교재 2.6.2의 애플리케이션 생명주기는 위젯 상태 생명주기와 별개다. 앱은 `detached`, `resumed`, `inactive`, `hidden`, `paused` 상태를 오가며 `onStart`, `onInactive`, `onResume`, `onHide`, `onShow`, `onPause`, `onRestart` 콜백으로 전이를 관찰할 수 있다. 위젯 하나가 다시 build되는 문제와 앱 전체가 화면 앞·뒤로 이동하는 문제를 혼동하지 않는다.

## 4. 개발환경 도구 지도

| 도구 | 역할 | 대표 확인 |
|---|---|---|
| Dart | 언어·타입·비동기·앱 로직 | `dart --version` |
| Flutter SDK | Framework·Engine·CLI·빌드 조율 | `flutter --version` |
| VS Code | 편집·확장·디버깅 작업대 | Flutter/Dart 확장 |
| Android SDK | Android 빌드·emulator·ADB | doctor Android 항목 |
| Git | 변경 이력·복구·협업 기준선 | `git --version` |

IDE는 SDK가 아니다. SDK 파일이 존재해도 PATH와 Android toolchain이 연결되지 않으면 실행할 수 없다.

## 5. 설치·진단·실행을 구분한다

1. 설치: 파일과 프로그램이 존재한다.
2. 진단: SDK, PATH, license, device 같은 의존성이 연결된다.
3. 실행: 선택한 대상 기기에서 앱이 실제로 동작한다.

Windows에서는 Flutter SDK를 공백·특수문자·관리자 권한이 필요하지 않은 단순한 경로에 둔다. 예: `C:\dev\flutter`. `C:\Program Files` 같은 경로는 피한다. PATH를 바꾼 뒤에는 기존 PowerShell과 IDE를 닫고 다시 연다.

## 6. 실습 1: 환경 Preflight와 doctor

```powershell
git --version
flutter --version
flutter devices
flutter doctor -v
```

`✓`는 해당 기능이 준비됐음을, `!`는 경고나 제한이 있음을, `✗`는 해당 기능을 현재 사용할 수 없음을 뜻한다. 총점처럼 세지 말고 오늘의 목표 플랫폼에 필요한 항목부터 본다. Android 앱을 실행한다면 Android toolchain과 connected device가 핵심이다.

오류는 다음 순서로 좁힌다.

1. 오늘 사용할 플랫폼과 관련된 오류인가?
2. 연결 사슬에서 가장 먼저 실패한 지점은 어디인가?
3. 수정 전·후에 같은 명령으로 변화가 확인되는가?

무작정 재설치하지 않는다. 한 원인을 좁혀 한 행동을 하고 같은 진단을 반복한다.

## 7. 실습 2: 첫 앱 생성과 실행

```powershell
cd P:\FlutterLabs
flutter create --empty week2_first_app
cd week2_first_app
code .
flutter devices
flutter run -d <DEVICE_ID>
```

프로젝트 이름은 `lowercase_with_underscores` 규칙을 따른다. 앱 폴더는 `flutter create`가 만들므로 같은 이름의 빈 폴더를 미리 만들지 않는다.

오늘 읽을 핵심 위치는 네 곳이다.

- `lib/main.dart`: 앱 진입점과 Widget Tree
- `pubspec.yaml`: 프로젝트 이름, SDK, 의존성, assets의 선언
- `test/`: 자동 검증 코드
- `android/`: Android 플랫폼 빌드와 설정

최소 앱의 구조는 `main → runApp → MaterialApp → Scaffold → Center → Text`다. 중첩된 Widget 생성자가 화면의 구성 트리를 표현한다.

첫 Android 빌드는 Gradle과 의존성 다운로드 때문에 오래 걸릴 수 있다. 로그가 갱신되고 있다면 진행 중이다. 완료 증거는 앱 화면, 실행 명령과 device id, 오류 없는 최종 로그를 함께 남긴다.

## 8. 실습 3: Hot reload 관찰

Hot reload는 변경한 Dart 코드를 실행 중인 VM에 주입하고 Widget Tree의 rebuild를 유도한다. 현재 상태를 보존하며 `main()`과 `initState()`를 다시 실행하지 않는다. 명령행의 `flutter run` 세션에서는 `r`을 입력한다.

| 동작 | 상태 | main/initState | 대표 상황 |
|---|---|---|---|
| Hot reload | 보존 | 재실행하지 않음 | UI·함수 변경 |
| Hot restart | 초기화 | 재실행 | 초기화 코드·상태 구조 변경 |
| Full restart | 초기화 | 재실행, 플랫폼 코드 재빌드 | native·plugin 변경 |

관찰 실험:

1. 실행 중인 앱의 카운터를 3까지 올린다.
2. 제목이나 색상, 문구를 수정한다.
3. Hot reload 후 카운터 상태가 유지되는지 본다.
4. Hot restart 후 상태가 초기화되는지 본다.
5. “무엇은 유지됐고 무엇은 다시 실행됐으므로 어떤 동작을 선택한다” 형식으로 기록한다.

`setState`와 hot reload는 다르다. `setState`는 앱 실행 중 상태 변화가 다음 build를 예약하는 런타임 API다. Hot reload는 개발자가 수정한 코드를 실행 중 앱에 넣는 개발 도구다.

## 9. 첫 Git 기준선

```powershell
git status
git add .
git commit -m "chore: verify first Flutter run"
git log --oneline -1
```

먼저 `status`로 기록 범위를 확인한다. commit 메시지는 “first commit”보다 무엇을 완료하고 확인했는지 말해 주어야 한다. `log`에서 실제 commit id가 생겼는지 확인한다.

## 10. 과제 증거 묶음

1. 개발환경 체크리스트와 `flutter doctor -v` 전체 결과
2. 첫 앱 실행 화면, 사용한 device, 실행 명령
3. 본인 GitHub 저장소 링크와 첫 commit id
4. 목표·관찰·원인·행동·결과·다음 단계 학습기록

실행에 실패했더라도 마지막 오류만 제출하지 않는다. 가장 먼저 실패한 연결, 시도한 한 행동, 다시 실행한 진단 결과를 남긴다.

## 11. 출처

- 마지드 하지안 저, 한국 플러터 커뮤니티 역, 《플러터 엔지니어링》, Chapter 1–2, 특히 그림 2-8(93쪽), 그림 2-12(107쪽), 애플리케이션 생명주기(115쪽), 한빛미디어.
- [Flutter 공식 Windows Android 설정](https://docs.flutter.dev/get-started/install/windows/mobile)
- [Flutter CLI 공식 문서](https://docs.flutter.dev/reference/flutter-cli)
- [Flutter 앱 생성 공식 문서](https://docs.flutter.dev/reference/create-new-app)
- [Flutter Hot reload 공식 문서](https://docs.flutter.dev/tools/hot-reload)
- [Git 공식 문서](https://git-scm.com/docs)
