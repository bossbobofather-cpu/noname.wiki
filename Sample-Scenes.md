# Sample Scenes

## MoveScene

### Scene Goal
- AbilityInputRouter -> AbilitySystemComponent.HandleGameplayEvent 흐름으로 이동/점프가 동작하는지 확인합니다.
- 로코모션 상태에 따라 태그/애니메이션 파라미터가 갱신되는지 확인합니다.

### Abilities Covered
- Ability_Move
- Ability_Jump

### Controls
- WASD / Gamepad Left Stick: Move (Player/Move)
- Space / Gamepad South Button: Jump (Player/Jump)

### Ability Guide

#### Ability_Move
- Trigger: Event.Input.Move
- Required Tags: Action.Grounded
- Configs: TagConfig_Move, EventTriggerConfig_Move
- Definition: Assets/GAS/Ability/Ability_Move.asset
- Notes: 입력 payload(Vector2/Vector3/float)을 UnitMoveController로 전달해 이동합니다.

#### Ability_Jump
- Trigger: Event.Input.Jump
- Required Tags: Action.Grounded
- Configs: TagConfig_Jump, EventTriggerConfig_Jump
- Definition: Assets/GAS/Ability/Ability_Jump.asset
- Notes: UnitMoveController.RequestJump을 호출합니다.

### Media
- GIF/영상: 추후 추가 (wiki의 images/ 또는 media/ 폴더에 배치)

### Known Issues
- Ability_Jump.asset의 `_abilityTypeName`이 `Ability_Move`로 설정되어 있어 점프 능력이 실제로는 이동 능력으로 동작합니다.
- EventTriggerConfig_Jump.asset의 TriggerTag가 `Event.Input.Move`로 설정되어 있어 Jump 입력이 연결되지 않습니다.
- TagConfig_Jump.asset의 AbilityTag가 `Ability_Move`로 설정되어 있습니다.
