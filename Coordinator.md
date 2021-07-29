Coordinator is responsible for displaying requested content on device. It keeps reference to current controller presented on the top of window.
Two methods allow to present first controller and later, when requests, replace the current controller with new one. New controller is added as child controller and view is added as subview of coordinator's view.

## Presentation

### - loadViewController(_ viewController: UIViewController)
Loads first view controller as child controller to coordinator.

### - transition(to newController: UIViewController, completion: (() -> Void)? = nil)
Replaces the curent controlelr with new one, views transistion is animated by default transition (cross dissolve).

### - instatiateController(identifier: StoryboardIdentifier) -> UIViewController?
Loads xib from storyboard and instatiate new controller by storyboard identifier.

## Coordinator protocol
Cooridnator protocol is used fro presenting custom controllers on the top od coordinator.

### Coordinator loadMainMenu()


### Coordinator loadGame(level: Player.Difficulty)


### Coordinator loadPauseMenu(completion: PauseMenuController.CloseBlock?)


### Coordinator loadGameOver(result: GameResult, completion: GameOverController.CloseBlock?)


### Coordinator loadCountdownTimer(initialCount:Int, tick: CountDownController.TickBlock?, completion: CountDownController.CompletionBlock?)


### Coordinator isPlayerAuthenticated() -> Bool


### Coordinator loadGameCenterDashboard(completion: GameCenterCloseBlock?)
