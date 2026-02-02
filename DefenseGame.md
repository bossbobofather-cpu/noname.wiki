# DefenseGame

## 개요
DefenseGame은 **GameHost 플러그인**과 **GameAbilitySystem 플러그인**을 함께 사용하는 샘플 게임입니다.  
Host 스레드에서 시뮬레이션을 돌리고, View는 Result/Event/스냅샷을 받아 화면과 로그를 갱신하는 흐름을 보여줍니다.

## 플레이 영상
### 리소스 최소화를 위해 SystemMessage UI로 대체합니다.
- [Youtube](https://www.youtube.com/watch?v=mV5qnZL1XmU)
- ![DefenseGame Sample](Sample-Scenes/images/DefenseGameSample.gif)

## 목표
- Host/Client 분리를 전제로 한 **멀티스레드 시뮬레이션 구조** 검증
- GAS 기반 **전투/스킬/쿨다운/태그** 흐름 검증
- 단순 View(UI/로그)만으로도 게임 진행을 확인할 수 있는 구조

## 전체 흐름 요약
1. GameHost가 별도 스레드에서 게임 상태를 갱신합니다.
2. View는 커맨드 전송 → 결과/이벤트 수신 → 로그/UI 출력 흐름만 담당합니다.
3. 상태 동기화는 Snapshot을 통해 갱신합니다.

```
View -> Command 전송
Host -> Command 처리 -> Result/Event 발행
View -> Result/Event 수신 -> 로그/UI 갱신
View -> Snapshot 조회 -> 상태 동기화
```

## 핵심 구성 요소
### Host
- `DefenseGameHost`
  - `GameHostBase` 상속
  - Host 루프에서 `OnTick`으로 시뮬레이션 진행
  - `BuildSnapshotInternal`로 스냅샷 생성
  - Result/Event는 큐에 쌓아 메인 스레드에서 `FlushEvents()`로 디스패치

### 모듈 구조
- `DefenseSpawnModule`
  - 몬스터 스폰과 웨이브 제어
- `DefenseCombatModule`
  - 전투 루프/결과 처리
- `PlayerAutoBattleAI`, `MonsterAutoBattleAI`
  - AbilitySystemComponent 기반 자동 전투

### GAS 연동
- 각 엔티티(플레이어/몬스터)는 `AbilitySystemComponent`를 보유
- 스킬은 Ability로 정의되고, 쿨다운/효과/태그 기반으로 동작
- 타겟 선택은 `TargetContext` + `TargetingStrategy`로 분리

## 상태/스냅샷
Host는 `DefenseHostSnapshot`을 생성하고 View는 최신 스냅샷을 조회하여 UI를 갱신합니다.
- 게임 진행 상태(웨이브/시간/킬 수 등)
- 플레이어/몬스터 상태(HP, 레벨 등)

## 입력/선택 흐름
DefenseGame은 레벨업 구간에서 **옵션 선택**을 요구합니다.
- View에서 옵션 번호 키 입력 → `SelectLevelUpAbilityCommand` 전송
- Host에서 결과 처리 후 이벤트 발행

## 로그 출력
Result/Event는 SystemMessageBus로 출력됩니다.
텍스트 로그만으로 진행을 확인할 수 있도록 설계되어 있습니다.

## 폴더 구조 (요약)
```
Assets/Scripts/Features/DefenseGame/
├── Application/Host/    # Host 루프, 커맨드 처리, 모듈
├── Domain/              # 게임 상태/AI/데이터 정의
└── Presentation/        # View/입력/로그 출력
```

## 확장 포인트
- Monster/Ability/Effect를 데이터 기반으로 확장
- AI 타겟팅 전략 추가
- 로그 UI를 실제 UI/이펙트로 확장
- 네트워크 Host/Client 분리로 확장
