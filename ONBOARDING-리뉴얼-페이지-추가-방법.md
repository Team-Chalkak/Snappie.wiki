# Onboarding 구조

## 핵심 구조

온보딩은 크게 4개 파일로 나뉩니다.

- `OnboardingStep.swift`
  - 온보딩에 어떤 step이 있는지 정의
  - step 순서 정의
  - 각 step이 자동으로 넘어갈지, 버튼으로 넘어갈지, 완료 step인지 정의

- `OnboardingFlowController.swift`
  - 현재 몇 번째 step인지 관리
  - 다음/이전 step으로 이동 처리
  - 캐러셀에서 선택한 카드 상태 관리

- `OnboardingView.swift`
  - 현재 step에 맞는 화면을 실제로 렌더링
  - 버튼 클릭, 자동 전환, 완료 처리 담당

- `SubViews/OnboardingSubView.swift`
  - 온보딩에서 쓰는 재사용 UI 컴포넌트 모음
  - 텍스트 화면, 캐러셀 화면, 아이콘 애니메이션, 프레임 애니메이션, 버튼 등이 있음

## 온보딩이 굴러가는 방식

앱 시작 시 `ChalkakApp.swift`에서 `hasCompletedOnboarding` 값을 확인합니다.

- `false`면 `OnboardingView` 표시
- `true`면 메인 화면 표시

온보딩이 끝나면 `OnboardingView`의 `onComplete()`가 실행되고, `hasCompletedOnboarding = true`가 저장됩니다.

## Step 추가 방법

새 온보딩 화면을 추가하려면 보통 아래 순서대로 작업합니다.

### 1. `OnboardingStep.swift`에 step 추가

```swift
enum OnboardingStep {
    case newStep
}
```

### 2. `activeSteps`에 순서 추가

```swift
static let activeSteps: [OnboardingStep] = [
    .introExactComposition,
    .newStep,
    .guideSimpleRecord
]
```

여기에 들어간 순서대로 온보딩이 진행됩니다.

### 3. 전환 방식 추가

```swift
var advanceBehavior: OnboardingAdvanceBehavior {
    switch self {
    case .newStep:
        .manual
    }
}
```

전환 방식은 3가지입니다.

- `.automatic(delay:)`: 일정 시간 뒤 자동으로 다음 step
- `.manual`: 버튼을 눌러 다음 step
- `.completion`: 마지막 step. 버튼을 누르면 온보딩 종료

### 4. `OnboardingView.swift`에서 화면 연결

```swift
case .newStep:
    OnboardingTextStepView(...)
```

여기서 해당 step이 어떤 UI로 보일지 정합니다.

## 새 화면 UI를 만들고 싶을 때

기존 컴포넌트로 충분하면 `OnboardingView.swift`에서 바로 연결하면 됩니다.

새로운 화면 형태가 필요하면 `SubViews/OnboardingSubView.swift`에 새 View를 추가하고, `OnboardingView.swift`에서 해당 View를 호출합니다.


이미지는 `Assets.xcassets`에 넣고, SwiftUI에서는 asset 이름으로 호출합니다.

## 정리

온보딩을 수정할 때는 이 순서로 보면 됩니다.

1. step을 추가/삭제/순서 변경하려면 `OnboardingStep.swift`
2. step이 어떤 화면인지 연결하려면 `OnboardingView.swift`
3. 새 UI 컴포넌트가 필요하면 `OnboardingSubView.swift`
4. 현재 step 이동 로직을 확인하려면 `OnboardingFlowController.swift`
5. 온보딩 완료 후 앱 진입 처리는 `ChalkakApp.swift`