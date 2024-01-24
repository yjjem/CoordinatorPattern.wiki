![image](https://github.com/yjjem/CoordinatorPattern/assets/88357373/8000eb0c-0ab6-4119-9551-22b8cfab4a72)



# Intro
**Coordinator**는 ViewController로 부터 유저 흐름 제어 로직을 분리해 관리한다. 코드가 비대해지는 문제점들을 해소해줄 수 있다.

Boostrap 설정들로 채워지기 쉬운 AppDelegate와 SceneDelegate로부터 설정 로직을을 분리하고 RootCoordinator에서 관리한다. AppDelegate와 SceneDelegat가 LifeCycle 처리에 집중할 수 있게 해준다. 

Massive ViewController 문제도 해소해준다. 유저의 흐름은 Coordiantor가 처리하고 컨텍스트도 직접 설정한다. ViewController는 컨텍스트에 대한 정보 그리고 다른 ViewController에 대한 의존성이 없기 떄문에 재사용에 용이하다.

# 구현하기
### 1. Coordinator protocol 추가하기
우선 기본 인터페이스를 정의해주어야한다. Flow를 시작하는 `start()` 메서드와 `childCoordinators` 변수가 필요하다.</br>
`star()` 메서드에서 기본 flow를 설정하고 실행되고 메모리에서 해제되기 때문에 참조를 `childCoordinators` 관리할 collection 변수가 필요한 것이다.

```swift
protocol Coordinator {
    var childCoordinators: [UUID: Coordinator] { get set }
    var identiier: UUID { get }
    func start()
}
```

### 2. Coordinator 구현하기
RootCoordinator를 예시로 들었다. 하지만 일반적인 Coordinator와 구현은 크게 다르지 않다. 다만 RootCoordinator는 앱을 제어하는 최상단 Coordinator이기 때문에 window를 설정하고 관리한다.. AppCoordinator를 구현하면 된다. 멀티태스킹을 지원한다면 SceneCoordinator를 추가하면 된다.

```swift
final class SceneCoordinator: Coordinator {
    var childCoordinators: [UUID: Coordinator] = [:]
    let identifier: UUID = .init()

    private let window: UIWindow
    private let navigationController: UINavigationController = .init()

    init(window: UIWindow) {
        self.window = window
    }

    func start() { ... }
}
```

### 4. Flow 생성하기
Coordinator에서 보여줄 flow를 private 메서드에 구현한다. Flow(Coordinator, ViewController)의 초기화는 이곳에서 수행하면 된다.

```swift
private func showAuthFlow() {
    let authCoordinator = AuthCoordinator(navigationController: navigationController)
    authCoordinator.delegate = self
    authCoordinator.start()
}
```

### 5. Coordinator 종료하기
유저가 이전 흐름으로 돌아가려한다면 현재 Coordinator를 종료시켜야한다. <br/>
Delgate 패턴을 활용해 이벤트를 전달하고 메모리에서 해제될 수 있도록 `removeChild`를 해주면 된다.

```swift
protocol SomeCoordinatorFinishDelgate {
    func didFinish(_ coordinator: Coordinator)
}
```

```swift
extension RootCoordinator: SomeCoordinatorFinishDelgate {
    func didFinish(_ coordinator: Coordinator) {
        removeChild(coordinator: coordinator)
    }
}
```


