# Move&Jump

## Scene Goal
- AbilityInputRouter -> AbilitySystemComponent.HandleGameplayEvent 흐름으로 이동/점프 입력이 처리되는지 확인합니다.
- Ability_Move / Ability_Jump의 Blocked Tags를 부여/해제함으로써 해당 능력의 차단 동작을 검증합니다.
- MoveSpeed Attribute를 수정하는 Effect를 적용하여 Player에 반영되는지 검증합니다.

## Scene Info
- Scene: `Noname/Assets/Scenes/Move&Jump.unity`

## Ability Guide

### Ability_Move
- Trigger: Event.Input.Move
- Required Tags: Action.Grounded
- Blocked Tags : Block.Move
- Notes: 입력 payload(Vector2/Vector3/float)를 UnitMoveController에 전달합니다.

### Ability_Jump
- Trigger: Event.Input.Jump
- Required Tags: Action.Grounded
- Blocked Tags : Block.Jump
- Notes: UnitMoveController.RequestJump를 호출합니다.

## Controls
- WASD : Move (Player/Move)
- Space : Jump (Player/Jump)

## Media
- Gameplay Video 
  - [![Gameplay Video](https://img.youtube.com/vi/bm0cqBL6IO0/0.jpg)](https://youtu.be/bm0cqBL6IO0)

- 점프 차단
  - ![](Sample-Scenes/images/blockjump.gif)

- 이동 차단 
  - ![](Sample-Scenes/images/blockmove.gif)

- 이속 변경 
  - ![](Sample-Scenes/images/movespeed.gif)




## Known Issues
- 현재 없음
