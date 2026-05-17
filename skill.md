---
name: police-pst-simulator
description: >
  경찰 순환식 체력검정(PST) 에이전트 시뮬레이션 웹앱을 설계·구현하는 스킬.
  사용자가 "순환식 체력검정 시뮬레이션", "PST 웹앱", "경찰 체력검정 에이전트 시뮬레이션",
  "체력검정 시뮬레이터 만들기" 등을 언급할 때 즉시 이 스킬을 사용하라.
  React + Tailwind 기반 단일 파일(.jsx)로 즉시 실행 가능한 아티팩트를 출력한다.
---

# 경찰 순환식 체력검정 에이전트 시뮬레이션 웹앱 스킬

## 개요

이 스킬은 대한민국 경찰청 **PST(Police Standard Test, 순환식 체력검사)**를
에이전트 시뮬레이션(Agent-Based Simulation) 방식으로 구현한 웹앱을 만들기 위한
설계·코딩 가이드다.

**출력 형식**: React JSX 단일 파일 아티팩트 (Tailwind + 인라인 로직)

---

## 1. 도메인 지식 — PST 규정 (2026년 기준)

### 1-1. 시험 개요

| 항목 | 내용 |
|------|------|
| 공식 명칭 | 순환식 체력검사 (PST, Police Standard Test) |
| 복장 | 4.2 kg 조끼 착용 필수 |
| 판정 기준 | 전 종목 완주 시간으로 등급 산정 |
| **우수 (합격)** | 완주시간 ≤ 4분 40초 (280초) |
| **보통 (불합격)** | 4분 40초 < 시간 ≤ 5분 10초 (310초) |
| **미흡 (불합격)** | 완주시간 > 5분 10초 (310초) |
| 채점 방식 | 우수 = 48점 + 무도가산점 (최대 50점) |
| 남녀 구분 | 기준시간 남녀 동일 |
| 도입 시기 | 순경공채 2026년부터 전면시행 |

### 1-2. 5개 종목 세부 사양

```
종목 1: 장애물코스 달리기 (Obstacle Course Run)
  - 총 거리: 340m (6바퀴 반복)
  - 구성 요소:
      • 1바퀴: 매트 넘기(1.5m) → 계단 오르내리기(5단) → 허들 넘기(0.6m)
      • 2바퀴: 장벽 넘기(1.5m) → 매트 넘기 → 계단 → 허들
      • 3~6바퀴: 매트 넘기 → 계단 → 허들
  - 피로도 소비: 높음 (전체 체력의 약 45~55% 소진)
  - 예상 소요: 상위권 90~120초, 평균 120~150초

종목 2: 장대허들 넘기 (Pole Hurdle)
  - 허들 높이: 0.9m
  - 동작: 엎드리기 → 기립 → 장대 짚고 넘기 → 뒤로 눕기 × 3회 반복
  - 피로도 소비: 중간 (전신 협응력)
  - 예상 소요: 20~35초

종목 3: 당기기·밀기 (Push-Pull)
  - 기구 무게: 32 kg 신체저항성 기구
  - 동작: 당기기 180도 + 밀기 180도 = 1세트, 총 3세트 왕복
  - 파울: LED 센서 기반 자동 감지
  - 피로도 소비: 상지 근력 중~고
  - 예상 소요: 25~45초

종목 4: 구조하기 (Rescue Drag)
  - 모형인형 무게: 72 kg
  - 이동 거리: 10.7 m (줄 당기기 방식)
  - 피로도 소비: 하지·등 근력 고소비
  - 예상 소요: 15~30초

종목 5: 방아쇠 당기기 (Trigger Pull)
  - 구조물: 직경 23cm 원통 내 리볼버 삽입
  - 횟수: 주손 16회 + 반대손 15회 = 총 31회
  - 동작: 더블액션 방식, 한 손·한 손가락만 사용
  - 파울: 총열 원통 미삽입, 원통 접촉, 두 손가락 사용 등
  - 피로도 소비: 소근육, 전체 피로 누적에 따른 손떨림
  - 예상 소요: 20~40초
```

---

## 2. 에이전트 모델 설계

### 2-1. 에이전트 속성 (Agent State)

```js
const createAgent = (config = {}) => ({
  id: uuid(),
  name: config.name || "에이전트",
  gender: config.gender || "M",          // M / F (현재 기준 동일)

  // 체력 특성 (0~100 스케일, 정규분포 샘플링)
  stats: {
    cardio:   clamp(gauss(config.cardioMean  ?? 60, 12), 10, 100), // 심폐지구력
    strength: clamp(gauss(config.strengthMean?? 60, 12), 10, 100), // 근력
    agility:  clamp(gauss(config.agilityMean ?? 60, 12), 10, 100), // 민첩·협응
    grip:     clamp(gauss(config.gripMean    ?? 60, 12), 10, 100), // 악력(방아쇠)
  },

  // 시뮬레이션 런타임 상태
  fatigue: 0,          // 0~100 (100 = 탈진)
  totalTime: 0,        // 누적 완주시간 (초)
  stageLog: [],        // [{stage, time, fatigue}]
  foul: false,         // 파울 여부
  grade: null,         // "우수" | "보통" | "미흡"
});
```

### 2-2. 피로도-속도 변환 공식

```
각 종목에서 에이전트 수행 시간 = baseDuration / performanceFactor × noiseFactor

performanceFactor = relevantStat(0~100) / 100
                    × (1 - fatigue / 200)    ← 피로도 패널티 (최대 50% 감속)
                    × vestPenalty(0.88)       ← 4.2kg 조끼 약 12% 패널티

noiseFactor = 1 + N(0, 0.06)                 ← 개인 내 변산 ±6%

종목별 baseDuration (초, 엘리트 기준):
  장애물코스: 95
  장대허들:   18
  당기기밀기: 22
  구조하기:   13
  방아쇠당기기: 18
```

### 2-3. 피로도 누적 모델

```
피로도_t+1 = 피로도_t + Δfatigue_종목

Δfatigue:
  장애물코스: cardio 역비례    → (1 - cardio/100) × 38 + 12
  장대허들:   agility 역비례   → (1 - agility/100) × 10 + 5
  당기기밀기: strength 역비례  → (1 - strength/100) × 12 + 6
  구조하기:   strength 역비례  → (1 - strength/100) × 14 + 6
  방아쇠당기기: grip 역비례    → (1 - grip/100) × 8 + 4

피로도 상한: 100 (탈진 상태에서도 완주는 가능하나 시간 패널티 최대)
```

### 2-4. 파울 확률 모델

```
파울 발생 확률:
  장대허들:     P_foul = max(0, (60 - agility) / 200)   ← 민첩 낮을수록
  방아쇠당기기: P_foul = max(0, (50 - grip) / 200)
                        + fatigue / 300                  ← 피로도 누적 시 증가
```

---

## 3. 시뮬레이션 루프

```
function simulate(agents, repetitions=1) {
  results = []
  for each agent in agents:
    for rep in range(repetitions):
      reset agent state
      for stage in [장애물코스, 장대허들, 당기기밀기, 구조하기, 방아쇠당기기]:
        t = calcTime(agent, stage)
        f = calcFatigue(agent, stage)
        foul = rollFoul(agent, stage)
        agent.fatigue += f
        agent.totalTime += t
        agent.stageLog.push({stage, time: t, fatigue: agent.fatigue, foul})
      agent.grade = assignGrade(agent.totalTime)
      results.push(deepCopy(agent))
  return results
}
```

### 등급 판정

```js
const assignGrade = (totalSec) => {
  if (totalSec <= 280) return "우수";      // 합격
  if (totalSec <= 310) return "보통";     // 불합격
  return "미흡";                          // 불합격
};
```

---

## 4. 웹앱 UI 설계

### 4-1. 레이아웃 구성

```
┌────────────────────────────────────────────────────────┐
│  헤더: "경찰 순환식 체력검정 에이전트 시뮬레이터"        │
│  부제: PST (Police Standard Test) Agent Simulation      │
├──────────────────────┬─────────────────────────────────┤
│  [설정 패널]          │  [결과 패널]                    │
│  - 에이전트 수 슬라이더│  - 합격률 요약 카드             │
│  - 능력치 평균 설정   │  - 종목별 평균 소요시간 바차트   │
│  - 반복 횟수          │  - 에이전트 개별 타임라인 테이블 │
│  - [시뮬레이션 실행]  │  - 합격/불합격 도넛차트         │
│                       │  - 피로도 누적 꺾은선 그래프    │
└──────────────────────┴─────────────────────────────────┘
```

### 4-2. 컴포넌트 트리

```
<App>
  <Header />
  <main className="grid grid-cols-3 gap-6">
    <ConfigPanel          (col-span-1)
      sliders: agents(1~200), reps(1~100)
      statSliders: cardio, strength, agility, grip (각 10~90)
      button: runSimulation />
    <ResultPanel          (col-span-2)
      <SummaryCards />          ← 합격률, 평균시간, 최단시간, 최장시간
      <StageBarChart />         ← recharts BarChart
      <FatigueLineChart />      ← recharts LineChart (상위 5명 추적)
      <GradeDonut />            ← recharts PieChart
      <AgentTable />            ← 개별 에이전트 상세 결과 (정렬/필터)
    />
  </main>
</App>
```

### 4-3. 시각화 상세

**SummaryCards (4개)**
- 합격률 (%) — 우수 비율
- 평균 완주시간 (초)
- 최단 완주시간 + 에이전트명
- 최장 완주시간 + 에이전트명

**StageBarChart**
- X축: 5개 종목명 (한글 약칭)
- Y축: 평균 소요시간 (초)
- 색상 인코딩: 종목별 고정색

**FatigueLineChart**
- X축: 종목 진행 순서 (0~5)
- Y축: 피로도 (0~100)
- 라인: 상위 N명(조절 가능) + 평균선 강조

**GradeDonut**
- 우수(합격) / 보통 / 미흡 비율
- 중앙 텍스트: 합격률 %

**AgentTable**
- 컬럼: 순위, 이름, 총시간, 등급, 종목별 세부시간, 파울여부
- 정렬: 총시간 기준 오름차순
- 조건부 서식: 우수=초록, 보통=노랑, 미흡=빨강

---

## 5. 구현 가이드라인

### 5-1. 기술 스택

```
- React (useState, useMemo, useCallback)
- Tailwind CSS (유틸리티 클래스)
- recharts (BarChart, LineChart, PieChart)
- lodash (통계 유틸: _.mean, _.min, _.max)
- mathjs 또는 순수 JS 정규분포 샘플러
```

### 5-2. 정규분포 샘플러 (Box-Muller)

```js
const gauss = (mean, std) => {
  const u1 = Math.random(), u2 = Math.random();
  const z = Math.sqrt(-2 * Math.log(u1)) * Math.cos(2 * Math.PI * u2);
  return mean + z * std;
};
const clamp = (v, lo, hi) => Math.max(lo, Math.min(hi, v));
```

### 5-3. 에이전트 이름 자동 생성

```js
const SURNAMES = ["김","이","박","최","정","강","조","윤","장","임"];
const NAMES    = ["민준","서연","지우","예준","서현","도윤","수빈","지호","하은","지원"];
const makeName = (i) =>
  SURNAMES[i % SURNAMES.length] + NAMES[Math.floor(i / SURNAMES.length) % NAMES.length];
```

### 5-4. 성능 고려

- 에이전트 200명 × 반복 100회 = 20,000회 시뮬레이션 → 동기 루프로 처리 가능
- `useMemo`로 결과 캐싱, 슬라이더 변경 시 디바운스 적용
- 테이블 가상 스크롤 불필요 (최대 200행)

---

## 6. 코딩 시작 전 체크리스트

Claude가 이 스킬로 코드를 작성하기 전에 반드시 확인:

- [ ] `frontend-design` SKILL.md 확인 (디자인 원칙)
- [ ] 아티팩트 형식: `.jsx` 단일 파일
- [ ] recharts import: `import { BarChart, ... } from "recharts"`
- [ ] lodash import: `import _ from 'lodash'`
- [ ] Tailwind: 사전 정의된 유틸리티 클래스만 사용 (커스텀 빌드 불가)
- [ ] localStorage/sessionStorage 사용 금지 → useState 사용
- [ ] `<form>` 태그 사용 금지 → `onClick`, `onChange` 핸들러 사용
- [ ] 모든 표시 숫자: `Math.round()` 또는 `.toFixed(1)` 처리

---

## 7. 확장 기능 (선택 구현)

### 7-1. 훈련 시뮬레이션 모드
```
사용자가 "n주 훈련 후 합격률"을 설정하면:
  매주 cardio/strength/agility/grip += trainGain (0~3 랜덤)
  피로도 회복 모델 적용
  주별 합격률 변화 꺾은선 그래프 출력
```

### 7-2. 개인 목표 시뮬레이터
```
단일 에이전트 + 능력치 직접 입력
종목별 예상 시간 + 총시간 + 등급 즉시 피드백
"합격하려면 어느 능력치가 부족한가?" 진단
```

### 7-3. 파울 분석
```
파울 발생 시 해당 종목 재시도 횟수 = 1~3회 (무작위)
재시도 시간 += 5~15초 추가
파울 에이전트 비율, 종목별 파울 빈도 시각화
```

### 7-4. 비교 시뮬레이션
```
"훈련 전 vs 훈련 후" 또는 "집단 A vs 집단 B"
두 집단의 합격률/시간 분포 오버레이 히스토그램
```

---

## 8. 샘플 출력 예시

시뮬레이션 완료 후 예상 결과 (n=100명 기준):

```
합격률(우수): 약 52~65%  (능력치 평균 60 기준)
평균 완주시간: 약 265~275초
종목별 평균 소요시간:
  장애물코스: ~138초
  장대허들:   ~27초
  당기기밀기: ~34초
  구조하기:   ~22초
  방아쇠:     ~28초
```

---

## 9. 관련 연구 맥락

이 시뮬레이터는 다음 연구 맥락에 활용 가능:

- **직무관련 체력검정(JRFT) 타당성 연구** — 기준시간의 합격률 민감도 분석
- **훈련 효과 시뮬레이션** — 체력향상 시나리오별 합격률 예측
- **남녀 합격률 비교** — 동일 기준 적용 시 집단 간 통계적 차이 분석
- **강의 교육자료** — 에이전트 시뮬레이션 실습 예제 (디지털 포렌식·범죄빅데이터 수업)

---

## 레퍼런스

- 경찰공무원 임용령 시행규칙 [별표 5의3] 순환식 체력검사 평가기준 및 방법
- 뉴욕경찰 JST(Job Standard Test) 벤치마크
- 완주기준: 우수 ≤280초, 보통 281~310초, 미흡 >310초
- 채점: 우수 = 48점 + 무도가산점(2~3단 1점, 4단 이상 2점)
