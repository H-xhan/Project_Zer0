# Project_Zer0 작업 지침

작업 전에 이 문서를 읽는다. 사용자의 명시적인 요청이 이 문서와 충돌하면 사용자 요청을 우선한다.

## 1. 프로젝트 정보

| 항목 | 내용 |
| --- | --- |
| 게임 | Project Zer0 — 한국형 사이버펑크 3D 액션 RPG, 시간이 곧 생명이자 자원인 Time Economy |
| 엔진 | Unity 6 (6000.0.x), URP |
| Unity 프로젝트 루트 | `Unity_Zero/` (저장소 루트가 아님) |
| 주 테스트 씬 | `Assets/Scenes/PlayerTest.unity` (빌드 설정에 등록된 유일한 씬) |
| 네트워크 | 없음 |
| 코딩 규칙 원본 | `Docs/DevRules_ProjectZero.md` (`origin/refactor/global-audit-v1` 브랜치) |

- 정확한 버전, 패키지, 설정은 이 문서로 단정하지 않고 작업 시 `ProjectSettings/`, `Packages/manifest.json`, 관련 코드를 확인한다.
- 프로젝트 정보가 바뀌거나 새로 확인되면 이 문서를 갱신한다.

## 2. 작업 범위

- 요청을 충족하는 최소한의 변경만 한다. 오버엔지니어링 금지.
- 새 로직 구현과 기존 로직 변경은 명시적으로 요청받은 경우에만 한다.
- 조사·검토 요청에서는 명시적으로 허용받기 전까지 파일을 수정하지 않는다.
- 요청받지 않은 리팩터링, 구조 변경, 이름 변경, API 변경, 관련 없는 정리를 하지 않는다.
- 문제를 발견해도 임의로 고치지 않는다. 범위 밖 문제는 Risk 또는 Follow-up으로 보고한다.
- 큰 구조 개선보다 현재 빌드를 안정적으로 완성하는 것을 우선한다.

## 3. 구조 보존 (DevRules 요약)

- PlayerController와 각 모듈(MovementModule, CameraRigMouseLookTPS, PlayerAnimModule, EfficiencyModule, TimeSystemController 등)의 이름, 역할, public API를 바꾸지 않는다.
- 폴더 구조와 스크립트 파일 위치를 바꾸지 않는다. 신규 기능은 기존 구조를 유지한 채 확장한다.
- 기존 public API, serialized field, 파일명, 클래스명, 메서드명, 현재 게임플레이 흐름과 감각(속도, 점프 타이밍 등)을 유지한다.
- 시간 차감은 TimeSystemController만 수행한다. 시간 비용 수치는 ScriptableObject 또는 데이터 테이블에서 관리하고 코드에 Magic Number를 두지 않는다.
- Inspector 노출 필드에는 `[Tooltip]`을 붙인다.
- 로그 형식은 `Debug.Log("[SystemName] 메시지")`.
- 리팩터링은 한 번에 한 파일씩 한다.

## 4. C# 작성

- 기존 파일의 스타일을 우선하고, 서식 변경은 작업 범위 안에서만 한다.
- 의도가 드러나는 이름을 쓰고, 불필요한 약어를 피한다. 메서드는 하나의 책임만 갖는다.
- 접근 제한자를 명시하고, 제어문에도 중괄호를 쓴다.
- private 필드를 Inspector에 노출할 때는 `[SerializeField]`를 쓴다.
- 가능성만 있는 실패에 대비한 null 체크, try-catch, fallback을 덧붙이지 않는다. 필요한 곳에서만 검증한다.
- serialized field 이름을 바꿔야 하면 씬과 프리팹 데이터를 확인하고 `FormerlySerializedAs`를 쓴다.
- 새 주석은 요청받은 경우나 구조 이해에 꼭 필요한 최소한만 쓴다.

## 5. Unity 에셋과 에디터

- Scene, Prefab, `.meta`, ProjectSettings, Packages는 필요 없이 변경하지 않는다.
- Unity 에디터 실행과 조작(Play Mode, batch mode, 임시 프로젝트 포함)은 사용자가 요청한 경우에만 한다.
- 프리팹과 필드의 참조 연결은 기본적으로 사용자가 에디터에서 한다. 에이전트는 연결할 오브젝트, 필드, 대상 에셋을 안내한다.
- 씬·프리팹 YAML 직접 편집은 사용자가 명시적으로 승인한 경우에만 한다. 이때는 다음을 지킨다.
  - 에디터 종료 확인(`Temp/UnityLockfile`, Unity 프로세스)
  - 저장소 밖 백업과 전후 SHA-256 기록
  - fileID는 근거(임포트 캐시 등)로 확인한 값만 쓰고 추측하지 않는다
  - 줄바꿈과 인코딩 유지, 수정 후 중복 fileID와 끊어진 참조 검사

## 6. Git

- 작업 전에 현재 branch, HEAD, `git status`, 기존 변경사항을 확인한다. 사용자의 기존 작업을 덮어쓰거나 되돌리지 않는다.
- 미커밋 변경이 있는 상태에서는 롤백에 `git checkout`이나 `git reset`을 쓰지 않는다. 백업 파일로 되돌린다.
- commit은 사용자가 요청하거나 작업 범위상 명확하게 허용된 경우에만 한다. push는 요청받은 경우에만 하고, main에 직접 push하지 않는다.
- 리팩터링은 별도 브랜치에서 한다.
- 커밋 전에 `git status`와 diff를 확인하고, 작업 범위에 해당하는 파일만 스테이징한다. 기존 미커밋 변경은 사용자가 지시하지 않으면 포함하지 않는다.
- 씬·프리팹이 참조하는 에셋이 untracked이거나 삭제 상태이면 커밋 전에 보고하고, 함께 커밋할지 사용자에게 확인한다.
- 커밋은 목적 하나 단위로 묶고, Unity 에셋의 추가·이동·삭제에는 대응하는 `.meta`를 함께 포함한다.
- 커밋 제목은 기존 기록과 같은 `[Type] 변경 내용` 형식으로 쓴다. 대괄호 뒤에 공백 한 칸을 둔다.

  | 타입 | 적용 기준 | 예시 |
  | --- | --- | --- |
  | `[Feat]` | 신규 기능, 에셋·리소스 추가 | `[Feat] 플레이어 후진 애니메이션 추가 및 연결` |
  | `[Fix]` | 버그·오류 수정 | `[Fix] 무기 모델링 파일 이름 수정` |
  | `[Refactor]` | 동작을 유지한 구조 정리 | `[Refactor] PlayerController 입력 처리 메서드 분리` |
  | `[Docs]` | 문서 추가·수정 | `[Docs] DevRules main 반영` |
  | `[Chore]` | 버전·패키지·LFS 설정, 파일 이동 등 유지보수 | `[Chore] Unity 6000.0.66f2 패키지 버전 반영` |
  | `[Remove]` | 불필요한 파일·에셋 삭제 | `[Remove] 테스트용 무기 모델링 삭제` |

- 커밋 후 커밋 해시, 포함한 파일, 제외한 미커밋 변경을 보고한다.

## 7. 검증과 리뷰

- 코드가 존재하거나 컴파일된다는 이유로 Runtime에서 정상 작동한다고 판단하지 않는다.
- Static 확인, Compile 확인, Runtime 확인을 구분한다.
- 불확실한 내용은 추측으로 채우지 않고 `UNKNOWN`, `RUNTIME_PENDING`, 또는 추가 검증 필요로 표기한다.
- 구현 후에는 `구현 완료 · 사용자 리뷰 대기`로 보고한다. 사용자의 명시적 승인 없이 승인 완료로 표현하지 않는다.
- 응답이 없거나 새 작업을 요청받았다는 이유로 이전 구현이 승인됐다고 추정하지 않는다.

## 8. 보고 형식

가능한 경우 다음을 포함한다.

- 결론
- 수정 또는 조사한 파일
- 구현/호출 흐름
- 기존 구조와 API 유지 여부
- Scene/Prefab/meta 변경 여부
- 테스트 및 검증 결과 (Static / Compile / Runtime 구분)
- Runtime 미검증 항목
- 사용자가 에디터에서 연결·확인할 항목
- 발견된 리스크
- git status
- 다음 추천 작업

"오늘 작업 내용 나열"을 요청받으면 번호와 소제목 없이 `-` 글머리표로, 작업 하나를 한 줄로 적는다. 파일명이 아니라 실제로 한 일을 적고, 미완료 작업을 완료처럼 적지 않는다.

## 9. 현재 주의 사항 (2026-11-30 기준, 상태가 바뀌면 갱신)

- `Assets/ART/Player/Legacy/Player_T-Pose.fbx`는 삭제·이동하지 않는다. `Player@*.fbx` 애니메이션 8개가 이 모델의 Avatar를 소스로 쓰고, 씬에 비활성 인스턴스가 남아 있다.
- Player 모델은 `Assets/ART/Player/Player/사이버.fbx`(Humanoid)로 교체됐고 Runtime 확인 전이다.
- `Player/`, `Legacy/` 폴더와 `사이버.fbx.meta`는 untracked다. 씬만 커밋하면 다른 환경에서 모델 참조가 깨지므로 함께 커밋해야 한다.
