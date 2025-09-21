# Geometry of Scattering

## 1. 위쪽 그림 (a)
- **입사광**: 평행광이 매질(두께 \(dr\))을 통과. 입사광의 면적은 \(dA\).  
- **입사광 강도**: Irradiance \(E\).  
- 매질의 작은 부피 요소:  
  \[
  dV = dA \cdot dr
  \]  
- 이 작은 부피 안에서, 빛이 **산란 각도 \(\theta\)** 방향으로 산란됨.  
- 산란 강도는 \(dI(\theta)\) 로 표시.

즉, **입사광이 얇은 매질 층에서 산란되어 특정 각도 방향으로 퍼져 나가는 상황**을 묘사.

---

## 2. 아래쪽 그림 (b)
- 산란이 일어난 지점을 **단위 구(sphere of unit radius)의 중심**으로 생각.  
- 매질 내 한 점에서 산란된 빛은 **단위 구의 표면** 위에 도달한다고 가정.  
- \(\theta\) ~ \(\theta + d\theta\) 사이로 산란되는 빛은, 단위 구 표면에 **원환대(circular strip)**를 형성.  
  - 반지름: \(\sin\theta\)  
  - 폭: \(d\theta\)  
- 따라서 면적(strip area):  
  \[
  dA = 2\pi \sin\theta \, d\theta
  \]  
- 이 면적은 곧 **고체각 요소 \(d\Omega\)**에 해당:  
  \[
  d\Omega = 2\pi \sin\theta \, d\theta
  \]

즉, 산란광은 단위 구에서 **고체각 요소**로 표현 가능.

---

## 3. 핵심 개념: Volume Scattering Function (VSF)
이 기하학을 토대로, **체적 산란 함수** \(\beta(\theta)\)가 정의됩니다.

\[
\beta(\theta) = \frac{dI(\theta)}{E \, dV \, d\Omega}
\]

- \(dI(\theta)\): 각도 \(\theta\) 방향으로 산란된 강도  
- \(E\): 입사 irradiance  
- \(dV\): 매질의 작은 체적 요소  
- \(d\Omega\): 해당 방향의 고체각 요소  

즉, **입사 조도 1, 부피 1, 고체각 1 sr 당 특정 각도로 산란되는 세기**를 나타내는 함수. 이것이 VSF이고, 해양광학에서 매우 중요한 기본량입니다.

---

## 4. VSF → 산란계수 b → 위상함수 P(θ)

- **산란계수 (Scattering Coefficient, b)**  
  \[
  b = \int_{4\pi} \beta(\theta) \, d\Omega
  \]
  - 모든 방향으로 산란된 빛의 총량  
  - 단위: m\(^{-1}\)

- **위상함수 (Phase Function, P(θ))**  
  \[
  P(\theta) = \frac{\beta(\theta)}{b}
  \]
  - 무차원(normalized)  
  - 정규화 조건:  
  \[
  \int_{4\pi} P(\theta) \, d\Omega = 1
  \]

---

## 5. 관계 요약
- \(\beta(\theta)\): 각도별 산란량 (m\(^{-1}\) sr\(^{-1}\))  
- \(b = \int \beta(\theta)\, d\Omega\): 총 산란계수 (m\(^{-1}\))  
- \(P(\theta) = \beta(\theta)/b\): 방향성만 남긴 위상함수 (무차원)

👉 한 줄 요약:  
- **VSF**: 실제 측정량 (각도·길이·입체각 기준).  
- **b**: 전방위적으로 적분한 총 산란량.  
- **P(θ)**: 산란의 방향성 분포만 남긴 함수.
