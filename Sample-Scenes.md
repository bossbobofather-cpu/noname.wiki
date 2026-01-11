# Sample Scenes

## Locomotion Tests

### Move&Jump (Move&Jump.unity)

#### Scene Goal
- AbilityInputRouter -> AbilitySystemComponent.HandleGameplayEvent 흐름으로 이동/점프 입력이 처리되는지 확인합니다.
- Block.Jump / Block.Move 태그로 능력 차단 동작을 검증합니다.

#### Abilities Covered
- Ability_Move
- Ability_Jump

#### Controls
- WASD / Gamepad Left Stick: Move (Player/Move)
- Space / Gamepad South Button: Jump (Player/Jump)

#### Scene Setup
- Block.Jump 영역: 진입 시 Jump가 차단됩니다.
- Block.Move 영역: 진입 시 Block.Move 태그가 5초간 부여되어 이동이 차단됩니다.

#### Ability Guide

##### Ability_Move
- Trigger: Event.Input.Move
- Required Tags: Action.Grounded
- Configs: TagConfig_Move, EventTriggerConfig_Move
- Definition: Noname/Assets/GAS/Ability/Ability_Move.asset
- Notes: 입력 payload(Vector2/Vector3/float)를 UnitMoveController에 전달합니다.

##### Ability_Jump
- Trigger: Event.Input.Jump
- Required Tags: Action.Grounded
- Configs: TagConfig_Jump, EventTriggerConfig_Jump
- Definition: Noname/Assets/GAS/Ability/Ability_Jump.asset
- Notes: UnitMoveController.RequestJump를 호출합니다.

#### Media
- GIF/영상: 추후 추가 (Noname.wiki/images 또는 Noname.wiki/media)

#### Known Issues
- 현재 없음
