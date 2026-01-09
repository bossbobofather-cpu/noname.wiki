# Document

## GameplayAbilitySystem (Plugin)

### Overview
- 능력(Ability), 태그(Tag), 이벤트(Event), 효과(Effect)를 기반으로 능력을 활성화/관리하는 경량 시스템입니다.
- AbilitySystemComponent가 능력 정의를 로드하고, 태그/효과/이벤트 트리거를 처리합니다.

### Key Types
- AbilitySystemComponent: 능력 보유/활성화, 태그/효과/이벤트 처리
- GameplayAbility: 능력 베이스 클래스, ActivateAbility 오버라이드
- GameplayAbilityDefinition: 능력 타입과 Config 묶음
- GameplayTagConfig: 능력 태그, 활성화 필요/차단 태그
- GameplayEffectConfig: 지속 타입/기간/태그/속성 수정자 정의
- GameplayEventTriggerConfig: 이벤트 태그로 능력 활성화
- GameplayTagContainer / FGameplayTag: 계층형 태그 모델
- GameplayTagRegistry: 태그 목록 관리
- GameplayTargettingConfig / GameplayTargetData: 타겟팅 요청/데이터 구조

### API Summary
| Type | Member | Summary |
| --- | --- | --- |
| AbilitySystemComponent | GiveAbility | 능력을 부여합니다. |
| AbilitySystemComponent | TryActivateAbilityByType | 특정 타입의 능력을 활성화 시도합니다. |
| AbilitySystemComponent | TryActivateAbilityByTag | 특정 태그를 가진 능력을 활성화 시도합니다.(복수 가능) |
| AbilitySystemComponent | TryActivateAbility | 핸들을 통해 능력을 활성화 시도합니다. |
| AbilitySystemComponent | TryActivateAbility | 능력사양을 통해 능력을 활성화 시도합니다. |
| AbilitySystemComponent | HandleGameplayEvent | 게임플레이 이벤트를 처리합니다. 이벤트 태그로 트리거되는 능력을 활성화합니다. |
| AbilitySystemComponent | AddLooseTag | 느슨한 태그를 추가합니다. |
| AbilitySystemComponent | RemoveLooseTag | 느슨한 태그를 제거합니다. |
| GameplayTagRegistry | IsTagDefined | 태그가 정의되었는지 확인합니다. |
| GameplayTagUtility | IsValidTagString | 태그 문자열이 유효한지 확인합니다. |
| GameplayTagUtility | EnumerateParents | 부모 태그들을 열거합니다. |
| GameplayTagUtility | EnumerateTagAndParents | 태그와 부모 태그들을 열거합니다. |

### Notes
- AbilitySystemComponent는 IAbilitySystemProvider가 있는 오브젝트에서 초기화됩니다.
- 이벤트 태그 비교는 부모 태그 일치도 허용합니다.
- GameplayEffectConfig의 Period는 현재 로직에서 사용되지 않습니다.

## Noname Project

### Overview
- Noname 프로젝트는 GameplayAbilitySystem을 이용해 이동/점프 등 기본 행동을 구성합니다.
- Unit이 로코모션 상태를 애니메이터와 태그로 연결하고, Ability_*가 입력 이벤트에 반응합니다.

### Key Types
- Unit: ASC/Animator/AnimationEventReceiver 연결, 로코모션 상태 기반 태그 적용
- UnitMoveController: Rigidbody 기반 이동/점프/회전 제어
- Ability_Move / Ability_Jump / Ability_Attack: 능력 구현 클래스
- AnimationEventReceiver: 애니메이션 이벤트 브로드캐스트
- LocomotionStateProvider: 로코모션 상태 인터페이스
- Targetable / TargetRegistry: 타겟 선택/관리

### API Summary
| Type | Member | Summary |
| --- | --- | --- |
| Unit | ConfigureLocomotionTags | 로코모션 상태에 맞는 태그를 설정합니다. |
| UnitMoveController | SetMoveInput | 이동 입력 벡터를 설정합니다. |
| UnitMoveController | RequestJump | 점프 요청을 예약합니다. |
| Ability_Move | ActivateAbility | 입력 payload로 이동 입력을 전달합니다. |
| Ability_Jump | ActivateAbility | 점프 요청을 전달합니다. |
| AnimationEventReceiver | OnAnimationEventReceive | 애니메이션 이벤트를 브로드캐스트합니다. |

### Notes
- 입력은 AbilityInputMap.asset에서 이벤트 태그로 매핑되고 AbilityInputRouter가 HandleGameplayEvent로 전달합니다.
- MoveScene에서 Player 프리팹은 Ability_Move/Ability_Jump 정의를 Startup Ability로 등록합니다.
