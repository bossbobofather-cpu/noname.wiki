# GameAbilitySystem 플러그인

## 개요
GameAbilitySystem은 능력(Ability), 태그(Tag), 이벤트(Event), 효과(Effect)를 기반으로 능력을 활성화하는 경량 시스템입니다.
GAS의 핵심 개념을 단순화해서 Unity 프로젝트에 바로 적용할 수 있도록 구성했습니다.

[게임플레이 어빌리티 시스템](https://dev.epicgames.com/documentation/ko-kr/unreal-engine/gameplay-ability-system-for-unreal-engine)

## 설계 포인트
- 태그 기반 활성화/차단: Ability/Effect 모두 Tag 조건으로 제어
- Config 중심 설계: ScriptableObject로 재사용 가능한 설정 구성
- 비동기 능력 흐름: AbilityTask로 대기/이벤트/타게팅 분리
- 타겟팅 분리: GameplayTargetActor가 타겟 탐색/선택을 담당

## 핵심 타입
| Name | Description |
|---|---|
| `AbilitySystemComponent` | 능력 보유/활성화, 태그 관리, 효과 적용 |
| `GameplayAbility` | 능력 베이스 클래스, `ActivateAbility`를 오버라이드 |
| `GameplayAbilityDefinition` | Ability Type과 Config 목록을 묶는 ScriptableObject |
| `GameplayTagConfig` | 능력 태그, 활성화 필요/차단 태그 |
| `GameplayEventTriggerConfig` | 이벤트 태그로 능력 트리거 |
| `GameplayEffectConfig` | 지속 시간/태그/속성 수정자 정의 |
| `GameplayEffectCalculator` | 효과 크기 계산 로직(SO) |
| `GameplayTargetConfig` | 타겟팅 방식과 적용 효과 묶음 |
| `GameplayTargetActorConfig / GameplayTargetActor` | 타겟 탐색 로직 |
| `AbilityTask_*` | 입력/애니메이션/타겟 대기 작업 |
| `AbilityDebug*` | 디버그 UI/툴팁/카탈로그 |

## 기본 사용 흐름
1. `GameplayTagRegistry`에 태그를 정의합니다.
2. `GameplayAbility`를 상속한 능력 클래스를 작성합니다. (기본 생성자 필요)
3. `GameplayTagConfig`, `GameplayEffectConfig`, `GameplayEventTriggerConfig` 등을 생성합니다.
4. `GameplayAbilityDefinition`에서 Ability Type과 Config들을 연결합니다.
5. `AbilitySystemComponent`가 있는 오브젝트에 `IAbilitySystemProvider`를 구현해 참조를 제공합니다.
6. `AbilitySystemComponent`의 `Startup Ability Definitions`에 능력 정의를 등록합니다.
7. 이벤트 또는 입력으로 능력을 트리거합니다.

## 이벤트/입력
- 이벤트는 `GameplayEventData(EventTag, Payload)` 형태로 전달합니다.
- 입력 연동은 `AbilityInputMap` + `AbilityInputRouter` 조합을 사용합니다.

```csharp
var eventData = new GameplayEventData(new FGameplayTag("Event.Attack.Hit"));
abilitySystemComponent.HandleGameplayEvent(eventData);
```

## 효과(Effect)와 속성
- `Instant`: 즉시 1회 적용
- `HasDuration`: 시간 기반으로 유지/해제
- `Infinite`: 수동 해제 전까지 유지
- `Period`는 현재 런타임 로직에서 사용되지 않습니다.
- `AttributeModifier`는 `Static/Calculated/StaticPlusCalculated` 모드를 지원합니다.

## 태그 규칙
- `A.B.C` 형태의 계층 태그를 사용합니다.
- 허용 문자: 영문, 숫자, `_`.
- 시작/끝에 `.` 금지, 연속된 `..` 금지.

## 참고 사항
- 태그 드롭다운은 `GameplayTagRegistry`가 있을 때만 표시됩니다.
- DebugTool은 플러그인 런타임에 포함되어 있어 다른 프로젝트에서도 재사용 가능합니다.

## 샘플

### Overview
- 어빌리티 단위 테스트 환경과 사용 예시를 제공합니다.

### Debug UI Panel
- ![Debug UI Panel](Sample-Scenes/images/DebugUIPannel.png)
- F1 키 : Debug UI Panel On/Off 토글
- 1 : 구현 된 Ability 목록. 클릭으로 장착/해제 토글
- 2 : 구현 된 Effect 목록. 클릭으로 효과 부여
- 3 : 현재 적용 중인 효과. 클릭으로 해제
- 4 : 대상에게 현재 부여된 태그 목록
- 5 : 대상의 속성 값으로써, Base/Current 값을 확인
- 6 : 마우스 오버로 확인 할 수 있는 정보 툴팁

### Media
- 게임플레이 비디오
- [![Gameplay Video](Sample-Scenes/images/Sampe_Thumbnail.png)](https://youtu.be/4lewfMLXdOE)

### Known Issues
- 현재 없음
