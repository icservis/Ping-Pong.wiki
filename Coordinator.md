Coordinator is responsible for displaying requested content on device.

## Coordinator protocol

### Coordinator loadMainMenu()


### Coordinator loadGame(level: Player.Difficulty)


### Coordinator loadPauseMenu(completion: PauseMenuController.CloseBlock?)


### Coordinator loadGameOver(result: GameResult, completion: GameOverController.CloseBlock?)


### Coordinator loadCountdownTimer(initialCount:Int, tick: CountDownController.TickBlock?, completion: CountDownController.CompletionBlock?)


### Coordinator isPlayerAuthenticated() -> Bool


### Coordinator loadGameCenterDashboard(completion: GameCenterCloseBlock?)
