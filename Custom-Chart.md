## 개요

`CustomChart`는 `react-chartjs-2`(Chart.js)를 기반으로 **여러 차트 타입(line/bar/pie/doughnut/bubble/radar/polarArea)** 을 하나의 컴포넌트로 통합 제공하는 위젯이다.
대시보드에서 반복 사용되는 공통 기능(툴팁 포맷, tick 제한, 애니메이션 off, 커스텀 레전드, 엑셀 다운로드, 클릭 이벤트)을 한곳에 모아 **일관된 UI/UX**를 유지하는 것이 목적이다.

---

## 지원 차트 타입

* Time-series: `line`, `bar`
* 분포/비율: `pie`, `doughnut`, `polarArea`
* 관계/군집: `bubble`
* 다차원 비교: `radar`

---

## Props 설계

### `type`

차트의 기본 타입. (혼합 차트는 dataset의 `chartType`으로 override 가능)

```ts
type: "line" | "bar" | "pie" | "doughnut" | "bubble" | "radar" | "polarArea"
```

### `datasets`

차트 타입에 따라 입력 데이터 형태가 달라진다.

#### 1) line / bar (time-series)

```ts
datasets: [
  {
    label: "Requests",
    data: [{ timestamp: 1700000000000, value: 10 }, ...],
  }
]
```

컴포넌트 내부에서 `{ x: timeMs, y: value }` 형태로 변환한다.

#### 2) pie / doughnut / polarArea

```ts
datasets: [
  {
    label: "Errors",
    data: { "4xx": 12, "5xx": 3, "Timeout": 5 }
  }
]
```

* label = slice label 목록
* value = 각 slice 값

#### 3) radar

```ts
datasets: [
  {
    label: "Service A",
    data: [{ label: "CPU", value: 30 }, { label: "MEM", value: 60 }]
  }
]
```

#### 4) bubble

```ts
datasets: [
  {
    label: "Group A",
    data: [{ x: 10, y: 20, r: 5 }, ...]
  }
]
```

---

## 옵션(options) 동작 규칙

### `tickCount`

* time-series/bubble x축 tick 최대 개수 제한
* 라벨 겹침 방지 목적

### `animationOff`

* `true`일 경우 애니메이션 duration을 0으로 설정
* 실시간/대시보드에서 성능 개선 목적

### Legend 옵션

* `useCustomLegend`: line/bar 등 dataset 단위 커스텀 레전드 사용
* `useCustomPieLegend`: pie 계열 slice 단위 커스텀 레전드 사용
* 둘 중 하나라도 켜지면 Chart.js 기본 legend는 `display: false`

---

## 툴팁 포맷 규칙

* line/bar: `[datasetLabel] value`
* pie/radar: raw 값만 표시
* bubble: y값 중심 표시(필요 시 x/y/r로 확장 가능)

---

## 커스텀 레전드 구현

### 목적

Chart.js 기본 legend 대신 **외부 영역에 레전드를 렌더링**해서,

* 스크롤/레이아웃 제어를 쉽게 하고
* 클릭 시 항목 숨김/표시를 커스텀하게 제어한다.

### 구조

* `datasetLegendRef`: dataset 단위 레전드 컨테이너
* `pieLegendRef`: pie slice 단위 레전드 컨테이너
  (ref를 분리하여 동시에 켜졌을 때 DOM ref 충돌을 방지)

### 로직 개요

* Chart.js의 `generateLabels(chart)`로 레전드 라벨 목록 생성
* 숨김 상태는

  * dataset legend: `chart.getDatasetMeta(datasetIndex).hidden`
  * pie legend: `chart.getDatasetMeta(0).data[sliceIndex].hidden`
* 클릭 시 hidden 토글 후 `chart.update()`
* update 이후 아이템 목록을 다시 생성하여 재렌더링

> 레전드 관련 로직은 `chartLegend.ts`(유틸)로 분리되어 있다.

---

## 엑셀 다운로드 (Export to XLSX)

### 목적

차트 데이터(가시화된 데이터)를 **xlsx 파일로 내보내기**.

### 구현 위치

* `exportChartDataToXlsx` 유틸 함수로 분리
* `CustomChart`는 버튼 클릭 시 유틸만 호출

### 타입별 Export 포맷

* line/bar: `Time` + 각 dataset이 컬럼으로 펼쳐짐
* pie/doughnut/polarArea: `Dataset / Label / Value`
* radar: `Label` + 각 dataset이 컬럼으로 펼쳐짐
* bubble: `Dataset / X / Y / R`

---

## 이벤트: 차트 요소 클릭(onElementClick)

차트 요소 클릭 시 아래 payload를 제공한다.

```ts
{
  datasetIndex,
  index,
  label,
  value,
  datasetLabel
}
```

* pie 계열은 `chartData.labels[index]`가 label로 사용됨
* line/bar은 `value`가 point 객체일 수 있어(필요하면 export 시점과 동일하게 normalize 가능)

---

## 성능/주의사항

### 1) Chart.js register

Chart.js 요소(`CategoryScale`, `TimeScale`, `ArcElement` 등)는 앱 초기화 시 한 번 등록되어야 하며, 해당 컴포넌트에서 `ChartJS.register(...)`로 처리한다.

### 2) 데이터 변환 비용

`datasets` 변경 시 `useEffect`에서 변환/merge가 수행된다.
대량 데이터/빈번한 갱신이 있으면 `useMemo` 기반으로 전환하거나, 상위에서 미리 변환된 데이터를 전달하는 방식을 고려한다.

### 3) legend 렌더 방식

현재는 DOM 직접 생성 방식. React 컴포넌트로 치환하면 유지보수가 쉬워질 수 있으나, Chart.js 내부 hidden 상태와 동기화 설계가 필요하다.


