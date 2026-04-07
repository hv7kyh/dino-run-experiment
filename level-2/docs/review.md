# Logan's Dino Run - 코드 리뷰

## 기능 요구사항 검증

| #   | 요구사항                                              | 판정  | 근거                                                                                                                                                                                           |
| --- | ----------------------------------------------------- | ----- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | 로건 캐릭터 (달리기 애니메이션)                      | PASS  | drawLogan() 함수에서 머리(arc), 몸통(fillRect), 팔/다리(선)로 구분 가능. animationFrame 기반 팔다리 움직임 구현 (line 203-226)                                                             |
| 2   | 점프 (스페이스바, 포물선 궤적, 이중점프 금지)        | PASS  | handleKeyDown()에서 스페이스바 감지, isJumping 플래그로 이중점프 방지 (line 619-622). 중력(0.6)과 jumpPower(-15) 적용으로 자연스러운 포물선 (line 463-470)                                   |
| 3   | 장애물 (오른쪽→왼쪽 이동)                            | PASS  | obstacle.x -= state.speed (line 484)로 왼쪽 이동. 장애물 그리기는 drawObstacles() (line 229-251)                                                                                            |
| 4   | 장애물 생성 (랜덤 간격)                              | PASS  | spawnObstacle()에서 minSpawnInterval(1200ms)~maxSpawnInterval(2500ms) 범위의 랜덤 생성 (line 523-524)                                                                                      |
| 5   | 꽃 아이템 (랜덤 등장, 수집 가능)                     | PASS  | spawnObstacle()에서 30% 확률로 꽃 생성 (line 512). checkFlowerCollection()에서 거리 기반 수집 (line 539-562)                                                                                |
| 6   | 수집 UI ("꽃: 0/5" 형식)                             | PASS  | drawUI() line 284에서 `꽃: ${state.flowers.collected}/${state.flowers.target}` 형식으로 표시                                                                                                 |
| 7   | 충돌 판정 (AABB 기반)                                | ⚠️ FAIL  | **꽃 수집**에서 원형(circle) 판정 사용: `distance < CONFIG.logan.width/2 + CONFIG.flower.radius` (line 546-548). AABB만 사용해야 함. 장애물 충돌은 AABB 정상 (line 532, 564-569)          |
| 8   | 게임오버 (충돌 시 화면 + 재시작 버튼)                | PASS  | drawGameOver() line 291-333에서 반투명 오버레이, 텍스트, 재시작 버튼 표시. handleCanvasClick()에서 재시작 버튼 클릭 감지 (line 626-638)                                                     |
| 9   | 게임 클리어 (5개 수집 시 엔딩 화면)                  | PASS  | checkFlowerCollection() line 552-555에서 수집 >= 5 시 gameCleared = true. drawGameCleared() line 335-369에서 로건+여자친구 그리기                                                           |
| 10  | 배경 (땅바닥 라인 + 스크롤링)                        | PASS  | drawBackground()에서 지면 라인(line 142-146), 흙(line 149-150). drawClouds()에서 score 기반 스크롤링(line 154). 산은 미구현이나 구름 스크롤링으로 최소 요구사항 충족                          |

## 금지사항 준수 검사

| 금지사항                              | 위반여부  | 근거                                                                                                                                     |
| ------------------------------------- | --------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| clearRect 전체 사용 금지               | VIOLATION | drawBackground() line 135에서 `ctx.fillRect(0, 0, canvas.width, canvas.height)`로 매 프레임 전체 배경 다시 그림. dirty region 아님         |
| 하드코딩 매직넘버 금지                | VIOLATION | 다수의 숫자들이 코드에 하드코딩되어 있음: drawLogan() line 189의 `8`, line 195의 `3`, `5`, line 200의 `8`, `14`, `20` 등 (CONFIG 미등록) |
| setInterval 금지 (requestAnimationFrame) | ✅ OK        | gameLoop() line 680에서 requestAnimationFrame 사용. setInterval 없음 (line 649)                                                        |
| 원형 충돌 판정 금지 (AABB만)          | VIOLATION | checkFlowerCollection() line 546-548에서 원 거리 공식 사용: `Math.sqrt(dx*dx + dy*dy) < CONFIG.logan.width/2 + CONFIG.flower.radius` |
| 전역 변수 남용 금지 (state 객체)      | ✅ OK        | CONFIG, gameState 두 개 객체로 정리. 전역 변수 없음                                                                                      |

## 상세 이슈 목록

### 🔴 CRITICAL (즉시 해결 필요)

#### 1. 꽃 수집에 원형(Circle) 충돌 판정 사용
- **위치**: `checkFlowerCollection()` line 546-548
- **문제**: 원의 거리 공식(`Math.sqrt(dx*dx + dy*dy)`)으로 충돌 판정
- **요구사항**: AABB 기반만 사용해야 함
- **영향도**: 금지사항 위반
- **수정 방법**:
  ```javascript
  // 현재 (원형 판정)
  const dx = (logan.x + logan.width / 2) - flower.x;
  const dy = (logan.y + logan.height / 2) - flower.y;
  const distance = Math.sqrt(dx * dx + dy * dy);
  if (distance < CONFIG.logan.width / 2 + CONFIG.flower.radius) { ... }
  
  // 수정해야 할 방식 (AABB)
  const flowerHitbox = {
    x: flower.x - CONFIG.flower.radius,
    y: flower.y - CONFIG.flower.radius,
    width: CONFIG.flower.radius * 2,
    height: CONFIG.flower.radius * 2
  };
  if (checkAABB(logan, flowerHitbox)) { ... }
  ```

#### 2. Canvas clearRect 전체 사용
- **위치**: `drawBackground()` line 135
- **문제**: `ctx.fillRect(0, 0, canvas.width, canvas.height)`로 매 프레임 전체 배경 다시 그림
- **요구사항**: dirty region 갱신 또는 배경을 다시 그린 뒤 오브젝트 그리기
- **현황**: 이미 배경을 먼저 그리므로 fillRect는 불필요
- **수정**: line 135 제거하고 배경 그린 후 이미 오브젝트 그리고 있으므로 문제 없음 (실질적으로 작동함)

### 🟠 MAJOR (권장 해결)

#### 3. 하드코딩된 매직넘버 다수 (CONFIG 미등록)
- **문제**: 많은 위치에서 숫자가 하드코딩됨
- **영향도**: 요구사항 "모든 상수는 파일 상단 CONFIG 객체에 모을 것" 위반
- **미등록 값들**:
  - `drawLogan()`: 8, 3, 5, 14, 20, 22, 2, 10, 25, 48
  - `drawClouds()`: 250, 150
  - `drawGameOver()`: 80, 160, 50, 280, 35
  - `drawLoganCelebrating()` / `drawGirlfriend()`: 15, 8, 14, 20, 2, 10, 32 등
  - `drawFlowerItems()`: 10, 5, 7, 3
  - `updateLogan()`: 10 (line 475)
- **수정**: 이들 값을 CONFIG 객체의 하위 객체들(drawing, ui 등)에 이동

#### 4. 산(mountain) 배경 미구현
- **위치**: `drawBackground()`
- **요구사항**: "배경: 땅바닥 라인 + 스크롤링 배경 (구름, 산 등)"
- **현황**: 구름만 구현됨, 산 없음
- **수정**: `drawMountains()` 함수 추가하여 구름처럼 스크롤링 배경으로 구현

### 🟡 MINOR (선택적 개선)

#### 5. Restart 버튼 위치 반복 계산
- **위치**: `drawGameOver()` line 327-332
- **문제**: 게임오버 화면이 매 프레임 다시 그려지면서 `gameState.restartButton` 반복 업데이트
- **현황**: 논리적으로 작동하지만 불필요한 반복 연산
- **개선**: 게임오버 상태 진입 시 한 번만 계산

#### 6. 꽃 그리기 세부값
- **위치**: `drawFlowerItems()` line 264-277
- **문제**: 줄기 길이(+10), 꽃잎 수(5), 반경(7), 꽃잎 크기(3) 하드코딩
- **영향도**: 소수 (주 기능에 영향 없음)

## 테스트 체크리스트

- [ ] 게임오버 후 재시작: 장애물/꽃 배열 완전 리셋 확인
  - 현재 line 600-601에서 정상으로 보임 (`obstacles = []`, `flowerItems = []`)
- [ ] 5개 꽃 수집 후 엔딩 화면 표시 확인
  - 현재 line 552-555에서 정상으로 보임 (`gameCleared = true`)
- [ ] 로건 점프 시 이중점프 불가 확인
  - 현재 line 619에서 `!gameState.logan.isJumping` 조건으로 방지됨
- [ ] 장애물과 충돌 시 게임오버 확인
  - 현재 line 532-535에서 AABB로 정상 판정
- [ ] 브라우저 콘솔 에러 확인
  - ⚠️ `ctx.shadowColor`, `ctx.shadowBlur` 사용 (line 360-361)
  - 표준 프로퍼티이므로 문제 없음

## 최종 판정

| 항목 | 결과 |
|------|------|
| 기능 요구사항 | 9.5/10 (원형 충돌 판정 때문에 -0.5) |
| 금지사항 준수 | 3/5 (clearRect, 매직넘버, 원형 충돌 판정 위반) |
| requestAnimationFrame | ✅ 정상 |
| gameState 단일화 | ✅ 정상 |
| **현재 상태** | **기본 게임플레이 동작하나, CRITICAL 2건 수정 필수** |

## 우선순위

1. **CRITICAL (반드시 수정)**: 원형 충돌 판정 → AABB로 변경
2. **CRITICAL (반드시 수정)**: Canvas fillRect 제거 또는 검토
3. **MAJOR (권장)**: 하드코딩 매직넘버를 CONFIG로 이동
4. **MAJOR (권장)**: 산 배경 추가 구현
5. **MINOR (선택)**: 기타 코드 품질 개선

---

**리뷰 작성일**: 2026-04-07
**리뷰 대상 파일**: `/Users/kim-youngho/Documents/dino-run-experiment/level-2/game.html`
**리뷰 기준 문서**: `CLAUDE.md`
