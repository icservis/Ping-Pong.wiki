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
Coord.nator protocol is used fro presenting custom controllers on the top of coordinator. Controller is added as child view controller to Coordinator controller. Every controller presented keeps reference to Coordinator (as protocol). So the controller can easily communicate with other parts of application.

### - loadMainMenu()
Loads Main Menu controller. Main Menu controlls the sthe start and the end of game.


### - loadGame(level: Player.Difficulty)
Load Game controller. Gamecontroller presents GameScene as it's root view.

### - loadPauseMenu(completion: PauseMenuController.CloseBlock?)
Loads Pause Menu. Menu is presented modally, but can be closed by gesture.


### - loadGameOver(result: GameResult, completion: GameOverController.CloseBlock?)


### - loadCountdownTimer(initialCount:Int, tick: CountDownController.TickBlock?, completion: CountDownController.CompletionBlock?)


### - isPlayerAuthenticated() -> Bool


### - loadGameCenterDashboard(completion: GameCenterCloseBlock?)
