# Document

## GameplayAbilitySystem (Plugin)

### Overview
- Ability/Tag/Event/Effect 기반으로 능력을 정의하고 실행하는 플러그인입니다.
- AbilitySystemComponent(ASC)가 능력 부여/활성화, 태그/효과 관리, 이벤트 처리의 중심입니다.
- 태그는 계층 구조를 지원하며 부모-자식 매칭을 허용합니다.

### Key Types
- AbilitySystemComponent
- GameplayAbility
- GameplayAbilityDefinition
- GameplayTagConfig
- GameplayEffectConfig
- GameplayEventTriggerConfig
- GameplayTagContainer / FGameplayTag
- GameplayTagRegistry
- SystemMessageBus
- GameplayTagRegistryRuntime

### API Summary
| Type | Member | Summary |
| --- | --- | --- |
| AbilitySystemComponent | GiveAbility | 능력을 부여합니다. |
| AbilitySystemComponent | RemoveAbility | 부여된 능력을 해제합니다. |
| AbilitySystemComponent | TryActivateAbility | 능력 사양/핸들로 활성화를 시도합니다. |
| AbilitySystemComponent | HandleGameplayEvent | 이벤트 태그로 트리거되는 능력을 활성화합니다. |
| AbilitySystemComponent | AddLooseTag | 느슨한 태그를 추가합니다. |
| AbilitySystemComponent | RemoveLooseTag | 느슨한 태그를 제거합니다. |
| GameplayTagRegistry | IsTagDefined | 태그가 정의되어 있는지 확인합니다. |
| GameplayTagUtility | EnumerateParents | 부모 태그를 열거합니다. |
| GameplayTagUtility | EnumerateTagAndParents | 태그와 부모 태그를 순회합니다. |
| SystemMessageBus | Publish | 시스템 메시지를 브로드캐스트합니다. |

### Notes
- ActivationRequired/BlockedTags 비교는 부모 태그 매칭을 허용합니다.
- 태그는 Effect/Loose 카운트 기반으로 OwnedTags에 반영됩니다.
- SystemMessageBus는 UI/디버그에서 구독하여 상단 메시지 출력에 사용합니다.
- GameplayTagRegistryRuntime을 씬에 배치하면 TagRegistry를 런타임 전역 참조로 연결합니다.

## Noname Project

### Overview
- Noname 프로젝트는 ASC 기반으로 이동/점프/공격 어빌리티를 구성합니다.
- Unit이 로코모션 상태를 애니메이터와 태그에 반영합니다.
- Debug UI와 SystemMessageUI로 상태/메시지를 확인할 수 있습니다.

### Key Types
- Unit
- UnitMoveController
- Ability_Move / Ability_Jump / Ability_Attack
- AbilityInputRouter
- AbilityDebugUI / AbilityDebugPanel
- SystemMessageUI
- AbilitySystemTriggerVolume
- QuarterViewFollowCamera
- CanvasObjectLabel

### API Summary
| Type | Member | Summary |
| --- | --- | --- |
| Unit | ConfigureLocomotionTags | 로코모션 상태에 맞는 태그를 설정합니다. |
| UnitMoveController | SetMoveInput | 이동 입력 벡터를 설정합니다. |
| UnitMoveController | RequestJump | 점프 요청을 예약합니다. |
| Ability_Move | ActivateAbility | 이동 입력을 처리합니다. |
| Ability_Jump | ActivateAbility | 점프 요청을 처리합니다. |
| Ability_Attack | ActivateAbility | 공격 실행을 처리합니다. |
| AbilitySystemTriggerVolume | OnTrigger | 트리거 진입/이탈 시 태그/효과를 부여/해제합니다. |
| SystemMessageUI | Post | 상단 시스템 메시지를 출력합니다. |

### Notes
- 입력은 AbilityInputMap/AbilityInputRouter를 통해 GameplayEvent로 전달됩니다.
- 로코모션 태그는 Action.Grounded/Moving/Jumping/Falling을 사용합니다.
- Debug UI는 ASC가 붙은 오브젝트를 추적 표시할 수 있습니다.
