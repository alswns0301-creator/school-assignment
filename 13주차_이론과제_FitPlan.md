# 13주차 이론 과제 · FitPlan 위젯 동작 테스트

## 1. 적용 사례와 요구사항

FitPlan은 선택한 요일에 따라 운동일 또는 휴식일 화면을 보여 주고, 식단과 운동 항목의 완료 상태를 기록하는 Flutter 앱이다. 이번 사례는 **주간 일정에서 다른 요일을 선택했을 때 해당 날짜의 루틴이 화면에 반영되는 동작**으로 정했다.

앱의 [FitPlan PRD](https://github.com/alswns0301-creator/app_program_PRD/blob/kim/FitPlan_PRD_v1.1.md)에는 주간 일정에서 요일을 선택하고 해당 날짜의 루틴을 확인하며, 운동일과 휴식일을 구분해 보여 주는 요구사항이 있다. [화면 구현](https://github.com/alswns0301-creator/app_program_PRD/blob/kim/lib/main.dart)에서는 7개 요일 버튼의 `onTap`이 `selectedDay`를 변경하고 `_load(i)`를 호출한다. 로드된 프로필과 계획에 따라 운동일에는 `오늘의 루틴`과 운동 목록을, 휴식일에는 `공식 휴식일`과 휴식 안내를 표시한다.

## 2. 교재 16.2절: 테스트 범위 선택

| 테스트 종류 | 확인 범위 | 이번 사례에 대한 적합성 |
|---|---|---|
| 단위 테스트 | UI와 분리된 함수·계산 로직 | 날짜 계산이나 루틴 배정 함수만 검증할 때 적합하다. 현재 사례의 핵심인 탭 입력과 화면 갱신은 확인할 수 없다. |
| 위젯 테스트 | 개별 위젯과 사용자 상호작용 | **적합하다.** `HomeScreen`을 띄우고 요일을 탭한 뒤 제목과 운동/휴식 콘텐츠가 바뀌는지 검사할 수 있다. |
| 통합 테스트 | 여러 구성요소가 연결된 앱 흐름 | API 서버와 SQLite까지 포함한 저장·복구 흐름을 확인할 때 적합하지만, 요일 탭의 화면 반응만 확인하기에는 범위가 크다. |

따라서 이 사례의 자동화 검사 방법으로 위젯 테스트를 선택한다. 다만 현재 앱 코드 저장소의 `test/` 디렉터리에서는 테스트 파일을 확인하지 못했으며, 이번 과제 문서는 기존 테스트가 실행되었다고 주장하지 않는다.

## 3. 교재 16.3.1절: AAA 테스트 시나리오

### Arrange · 준비

- 대상: [`lib/main.dart`](https://github.com/alswns0301-creator/app_program_PRD/blob/kim/lib/main.dart)의 `HomeScreen`
- 앱을 위젯 테스트 환경에 띄우고 API 응답을 고정한 가짜 클라이언트를 주입한다.
- 초기 프로필의 운동 요일을 월·수·금으로 설정하고, 선택한 월요일 계획에는 운동 목록을, 화요일 계획에는 휴식 날짜를 반환하도록 준비한다.
- 시작 상태: 월요일이 선택되어 `오늘의 루틴`과 운동 항목이 표시된다.

### Act · 실행

- 주간 일정의 `화` 요일 버튼을 탭한다.
- 비동기 계획 로드가 끝날 때까지 위젯 프레임을 진행한다.

### Assert · 검증

- `공식 휴식일` 제목이 표시된다.
- 휴식 안내가 표시되고, 월요일 운동 목록은 표시되지 않는다.
- 선택 상태가 화요일로 바뀐다.
- 반대로 월요일을 다시 탭하면 `오늘의 루틴` 및 월요일 운동 항목이 다시 표시된다.

이 검증은 단순히 `화`라는 글자가 있는지만 확인하지 않는다. 요일 버튼은 화면에 계속 남아 있을 수 있으므로, **요일 탭 이후 화면 유형과 날짜별 콘텐츠가 함께 바뀌었는지** 확인해야 요구사항을 직접 검증할 수 있다.

## 4. 기대 결과와 확인 근거

| 확인 항목 | 기대 결과 | 현재 확보한 근거 | 판정 |
|---|---|---|---|
| 운동일 화면 | `오늘의 루틴`, 운동 목록 표시 | 실제 앱 화면 캡처에서 운동일 제목과 체스트 프레스·랫 풀 다운·러닝 확인 | **실행 확인** |
| 휴식일 전환 | 화요일 선택 후 휴식 화면, 휴식 안내 표시 및 운동 카드 숨김 | 실제 화면에서 화요일 선택 표시, `공식 휴식일`, 휴식 안내 확인. 브라우저 상태도 `mode=rest`, `restVisible=true`, `workoutHidden=true` | **실행 확인** |
| API 연결 | FitPlan API 응답 | `GET /api/health` 응답: `ok=true`, `service=fitmate-api`, `database=sqlite`; 앱 상태에 `DB 연결됨` 표시 | **실행 확인** |
| Flutter 자동 테스트 | 위젯 테스트 수행 | `flutter test`와 `flutter test --no-pub`을 실행했지만 각각 60초 이상, 30초 이상 출력 없이 대기해 중단. 앱 코드 저장소에 `test/` 디렉터리도 없음 | **자동 테스트 미완료** |

화면은 앱 README에서 안내하는 브라우저 앱을 실행해 캡처했다. API는 기존 사용자 DB를 변경하지 않도록 임시 SQLite DB와 3137 포트로 실행했다. 자동 Flutter 테스트 출력은 확보되지 않았으므로 통과로 기록하지 않았다.

### 실행 화면 캡처

**운동일 화면 — 월요일 선택, API 연결됨**

![FitPlan 운동일 화면](screenshots/fitplan-workout.png)

[운동일 캡처 파일 열기](screenshots/fitplan-workout.png)

**휴식일 화면 — 화요일 선택, API 연결됨**

![FitPlan 휴식일 화면](screenshots/fitplan-rest.png)

[휴식일 캡처 파일 열기](screenshots/fitplan-rest.png)

## 5. 실행 방법과 재현 절차

1. FitPlan 앱 저장소의 `kim` 브랜치를 내려받고 프로젝트 루트에서 API 서버를 실행한다. 이번 확인에서는 `PORT=3137`, 임시 `FITMATE_DB_PATH`를 사용했다. API 경로와 준비물은 [백엔드 안내](https://github.com/alswns0301-creator/app_program_PRD/blob/kim/ackend/README.md)를 참고한다.
2. `http://localhost:3137`에서 FitPlan 브라우저 앱을 연다. 앱 실행 방법은 [앱 안내](https://github.com/alswns0301-creator/app_program_PRD/blob/kim/README.md)에도 정리되어 있다.
3. 월요일 운동일 화면을 캡처하고, 화요일 버튼을 선택해 휴식 화면으로 전환되는지 확인했다.
4. REST 화면 상태에서 `공식 휴식일`, 휴식 카드 표시, 운동 카드 숨김을 확인하고 캡처했다.
5. Flutter 자동 테스트는 아래 명령으로 시도했다. 앱 코드 저장소에 `test/`가 없고, 실행이 출력 없이 대기해 완료하지 못했다.

```powershell
flutter test --no-pub
```

앱 화면과 API 응답은 실제 실행해 확인했으며 위 캡처를 첨부했다. Flutter 자동 테스트는 완료되지 않았다. 이를 재현하려면 프로젝트에서 테스트 파일을 먼저 추가하고 Flutter 명령이 정상 완료되는 환경에서 다시 실행해야 한다.

## 6. 검사 방법을 선택한 이유

대상 동작은 날짜 선택 입력, 비동기 계획 로딩, 조건부 UI 렌더링이 연결되어 있다. 날짜 계산 함수만 검사하는 단위 테스트로는 화면 변화가 빠질 수 있다. 위젯 테스트는 사용자 탭 이후 제목과 콘텐츠를 직접 확인하면서도 실제 DB를 준비할 필요가 없어 이 범위에 맞는다. 서버 응답 계약 및 SQLite 저장까지 함께 확인해야 하는 경우에는 별도의 통합 테스트를 추가한다.

현재 코드에서 `_load`는 HTTP API 응답을 사용하고, `HomeScreen` 안에서 API 클라이언트를 생성한다. 따라서 테스트가 외부 서버 상태에 흔들리지 않도록 생성자에서 API 인터페이스를 주입하거나 `http.Client`를 주입하는 구조가 적절하다. 이번 문서에서는 구현 변경은 하지 않았다.

## 7. 제출 메타데이터

- 대상 앱: [FitPlan 앱 코드 저장소](https://github.com/alswns0301-creator/app_program_PRD/tree/kim)
- 앱 요구사항: [FitPlan PRD](https://github.com/alswns0301-creator/app_program_PRD/blob/kim/FitPlan_PRD_v1.1.md)
- 화면 코드: [main.dart](https://github.com/alswns0301-creator/app_program_PRD/blob/kim/lib/main.dart)
- API 코드: [api_client.dart](https://github.com/alswns0301-creator/app_program_PRD/blob/kim/lib/api_client.dart), [backend/server.js](https://github.com/alswns0301-creator/app_program_PRD/blob/kim/ackend/server.js)
- 실행 안내: [앱 README](https://github.com/alswns0301-creator/app_program_PRD/blob/kim/README.md), [백엔드 README](https://github.com/alswns0301-creator/app_program_PRD/blob/kim/ackend/README.md)
- 과제 안내와 16장 예시: 과제에서 제공된 참고 문서이며 GitHub 저장소에는 포함되지 않음
- 테스트 개념 및 Flutter 테스트 실행 안내: [Flutter 공식 테스트 개요](https://docs.flutter.dev/testing/overview)
- 교재 참고: [《플러터 엔지니어링》 16장 · 플러터의 테스트](https://play.google.com/books/reader?id=BH6KEQAAQBAJ&pg=GBS.PA426)
- 스킬 경로: 과제 수행에 별도 Codex 스킬을 적용하지 않음
- 화면 캡처: [운동일](screenshots/fitplan-workout.png), [휴식일](screenshots/fitplan-rest.png)
- 자동 테스트: `flutter test --no-pub` 실행을 시도했으나 30초 이상 출력 없이 대기해 중단. 저장소에 `test/` 디렉터리 없음.
- 제출 저장소: [school-assignment](https://github.com/alswns0301-creator/school-assignment)
- 실행 기록: API health 응답 정상, DB 연결 표시, 운동일/휴식일 화면 전환을 실제 브라우저 실행으로 확인




