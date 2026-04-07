# 디노런 게임 구현 계획

## 1. 프로젝트 구조

### 파일 구성
- `game.html` - 단일 HTML 파일 (HTML, CSS, JavaScript 모두 포함)
- 외부 라이브러리 불가 (Canvas API만 사용)

### 코드 구조 (game.html 내부)
```
1. CONFIG 객체 - 모든 상수 정의
2. 게임 상태 객체 (gameState)
3. 드로잉 함수들
4. 게임 로직 함수들
5. 이벤트 핸들러
6. requestAnimationFrame 게임 루프
```

---

## 2. CONFIG 객체 (상수 정의)

필요한 상수들:
- **Canvas**: 너비, 높이
- **Logan**: 크기, 위치, 색상, 점프력, 중력값
- **Obstacles**: 크기, 속도, 생성 간격 (최소/최대)
- **Flowers**: 크기, 수집 목표 개수 (5)
- **Game**: 게임 속도 증가율, 프레임 데이터

---

## 3. 게임 상태 객체 (gameState)

```javascript
{
  // 게임 상태
  gameRunning: boolean,
  gameOver: boolean,
  gameCleared: boolean,
  
  // Logan 캐릭터
  logan: {
    x, y,
    width, height,
    velocityY: 점프 속도,
    isJumping: boolean,
    animationFrame: 달리는 애니메이션 프레임 인덱스
  },
  
  // 수집 상태
  flowers: {
    collected: 개수,
    target: 5
  },
  
  // 장애물 배열
  obstacles: [{ x, y, width, height }, ...],
  
  // 꽃 아이템 배열
  flowerItems: [{ x, y, width, height }, ...],
  
  // 게임 난이도
  speed: 기본 장애물 속도,
  spawnRate: 장애물 생성 빈도
}
```

---

## 4. 핵심 모듈 설계

### 4.1 드로잉 모듈
- `drawBackground()` - 땅 라인, 스크롤링 배경 (구름, 산)
- `drawLogan(state)` - Logan 캐릭터 (머리, 몸통, 팔, 다리)
- `drawObstacles(state)` - 장애물 (바위, 상자 등)
- `drawFlowerItems(state)` - 꽃 아이템
- `drawUI(state)` - "꽃: X/5" 텍스트
- `drawGameOver(state)` - 게임오버 화면 + 재시작 버튼
- `drawGameCleared(state)` - 엔딩 화면 (Logan + 여자친구)
- `clearDirtyRegion()` - dirty 영역만 갱신 (전체 clearRect 금지)

### 4.2 로직 모듈
- `updateLogan(state, deltaTime)` - 점프, 중력, 애니메이션
- `updateObstacles(state, deltaTime)` - 장애물 이동, 화면 밖 제거
- `updateFlowerItems(state, deltaTime)` - 꽃 이동
- `spawnObstacle(state)` - 랜덤 간격으로 장애물 생성
- `spawnFlower(state)` - 장애물 사이에 꽃 랜덤 생성
- `checkCollisions(state)` - AABB 충돌 판정 (Logan vs Obstacles)
- `checkFlowerCollection(state)` - 꽃 수집 판정
- `resetGame(state)` - 게임 상태 완전 리셋
- `updateGameSpeed(state)` - 시간 경과에 따른 난이도 증가

### 4.3 이벤트 핸들러
- `handleKeyDown(event)` - 스페이스바 점프
- `handleRestart()` - 게임오버 후 재시작

---

## 5. 구현 순서 (Phase 별)

### Phase 1: 기본 구조 및 캐릭터
1. HTML 기본 틀, Canvas 설정
2. CONFIG 객체 정의
3. gameState 초기화
4. drawBackground() - 땅 라인 그리기
5. drawLogan() - 정적 캐릭터 그리기
6. updateLogan() - 점프 물리 (중력, 이중점프 불가)
7. 점프 키 입력 처리

### Phase 2: 장애물 및 충돌
8. drawObstacles() - 장애물 그리기
9. spawnObstacle() - 랜덤 생성 로직
10. updateObstacles() - 왼쪽 이동, 화면 밖 제거
11. AABB 충돌 판정 구현
12. 게임오버 처리

### Phase 3: 꽃 아이템
13. drawFlowerItems() - 꽃 그리기
14. spawnFlower() - 장애물 사이에 생성
15. checkFlowerCollection() - 수집 판정
16. drawUI() - "꽃: X/5" 표시

### Phase 4: 게임오버 & 엔딩
17. drawGameOver() - 게임오버 화면
18. 재시작 버튼 + resetGame()
19. drawGameCleared() - 엔딩 화면 (Logan + 여자친구)
20. 게임 클리어 트리거 (꽃 5개 수집)

### Phase 5: 폴리싱 & 최적화
21. Logan 달리는 애니메이션
22. 배경 스크롤링 (구름, 산)
23. dirty 영역만 갱신 (성능 최적화)
24. 난이도 증가 (시간 경과에 따른 속도 상향)
25. requestAnimationFrame 게임 루프 완성

---

## 6. 상세 기능별 설계

### 6.1 Logan 캐릭터 그리기
- 머리: 원형 (fillCircle)
- 몸통: 직사각형 (fillRect)
- 팔/다리: 선 또는 원통형 (line 또는 rect)
- 색상: 검은색 또는 갈색
- 크기: 약 30x50px

### 6.2 점프 메커닉
- 스페이스바 누르면 velocityY = -jumpPower
- 매 프레임: velocityY += gravity (아래로 가속)
- Logan.y += velocityY
- 땅 (y = groundY)에 닿으면: y = groundY, velocityY = 0, isJumping = false
- isJumping = true일 때 다시 점프 불가

### 6.3 장애물
- 바위 또는 상자 형태
- 크기: 약 20x40px
- 속도: CONFIG.obstacleSpeed (오른쪽→왼쪽)
- 생성 간격: 랜덤 1500~3000ms (CONFIG.minSpawnInterval, maxSpawnInterval)

### 6.4 꽃 아이템
- 원형 (fillCircle), 노란색 또는 분홍색
- 크기: 약 15px 반지름
- 장애물 생성 시 일정 확률(예: 30%)로 함께 생성
- 장애물과 같은 속도로 왼쪽 이동

### 6.5 AABB 충돌 판정
```javascript
function checkAABB(rect1, rect2) {
  return rect1.x < rect2.x + rect2.width &&
         rect1.x + rect1.width > rect2.x &&
         rect1.y < rect2.y + rect2.height &&
         rect1.y + rect1.height > rect2.y;
}
```

### 6.6 게임오버 화면
- 반투명 검은색 오버레이
- "Game Over" 텍스트
- 점수 표시
- "Restart" 버튼 (클릭 가능한 직사각형)

### 6.7 게임 클리어 화면
- 배경: 노을/해질녘 그라데이션
- Logan 캐릭터
- 여자친구 캐릭터 (다른 색상, 다른 머리 모양 등)
- "Congratulations!" 또는 "Mission Complete!" 텍스트

---

## 7. Dirty 영역 갱신 전략

전체 clearRect 대신:
1. 배경 부분만 repaint (y = groundY 아래 영역)
2. 스크롤링 배경 (구름/산) repaint
3. 오브젝트들만 새로 그리기

또는 간단하게:
- 매 프레임 배경만 다시 그린 후 오브젝트 그리기 (배경 재그리기는 빠르므로 clearRect 생략 가능)

---

## 8. 파일 구조 (HTML)

```html
<!DOCTYPE html>
<html>
<head>
  <title>Logan's Dino Run</title>
  <style>
    /* Canvas 스타일 */
  </style>
</head>
<body>
  <canvas id="gameCanvas"></canvas>
  <script>
    // CONFIG 객체
    // gameState 객체
    // 드로잉 함수들
    // 로직 함수들
    // 이벤트 핸들러들
    // 게임 루프 (requestAnimationFrame)
  </script>
</body>
</html>
```

---

## 9. 완료 체크리스트

- [ ] Phase 1: 기본 구조 및 점프
- [ ] Phase 2: 장애물 및 충돌
- [ ] Phase 3: 꽃 아이템 및 UI
- [ ] Phase 4: 게임오버 & 엔딩
- [ ] Phase 5: 폴리싱
- [ ] 콘솔 에러 없음
- [ ] CONFIG 객체로 상수 분리
- [ ] requestAnimationFrame 게임 루프
- [ ] 게임오버 후 완전 리셋 테스트
- [ ] 꽃 5개 수집 시 엔딩 화면 표시

---

## 10. 추가 고려사항

- **성능**: Canvas 크기를 적절히 설정 (너무 크면 성능 저하)
- **난이도 곡선**: 시간 경과에 따라 장애물 속도 증가 또는 생성 빈도 증가
- **사운드**: 없음 (요구사항 없음)
- **모바일 대응**: 터치 입력 고려 (선택사항)
- **코드 가독성**: 변수명, 함수명 명확하게, 주석 추가
