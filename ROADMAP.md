# Four-in-a-row Super — revival review & roadmap

## Context
School project (INFO2051, 2024-25), Flutter + Provider, ~5.7k lines of Dart in `lib/`. The owner wants to bring it back: clean up, fix the AI, and repair the architecture. No working tests exist, the packages were never resolved on this machine (`.dart_tool` missing), and Flutter is now 3.50.1. The goal is a codebase where the game rules are a pure, tested engine that both the UI and the AI use, instead of logic spread across controllers.

## Current architecture (as is)
- `main.dart`: one `MultiProvider` with `GameController`, `PlayerController`, `ScenarioController`. `GameController` gets a hard reference to `ScenarioController` and reads it live during play.
- `GameController` (823 lines) holds everything: placement in 4 directions, bombs, popout, gravity, scoring, power-ups, rounds, turn switching, AI scheduling, and the animation position of the winning popup (900/400 px).
- `GameState` is a mutable data bag that takes a `ScenarioController` and a strange `call` flag.
- `ScenarioController` + `RulesController` + `Rule` subclasses: rules are found by **name string**. Gravity is encoded as ints (`0/1/2` per side), power-ups as `-1/0/1`, sides as `'up'/'left'` strings, and the UI layout as magic ints (`whichGameboardScaffold() → 0..4`).
- `AIController`: minimax with alpha-beta that only knows classic 6x7, top-drop, single-four rules.

## Bugs found (concrete)
### AI (`lib/controllers/ai_controller.dart`)
1. **Wrong player in the search tree.** `simulateMove` keeps `currentPlayer`, then the code flips it after each ply. Below the root, *both* the max and min nodes drop the **human's** pieces (trace: root AI move → min node plays `opponent`=human → state flips to 0 → max node's `currentPlayer`=human plays human again …). The AI is in effect searching "what if the human plays every move".
2. **The evaluation perspective changes with depth.** `evaluateBoard` and the terminal checks score from `state.currentPlayer`, which alternates, so leaf scores have inconsistent signs.
3. **Crash when every move loses.** Terminal loss = `-1000000000` < initial `bestScore = -999999999`, so `bestMove` stays `-1`, and `placeSomething('up', -1)` throws a RangeError.
4. Wins are not depth-adjusted (no preference for a fast win or a slow loss). The heuristic is asymmetric: it only penalises the opponent's open threes.
5. The AI ignores the active rules: it always drops from `'up'` and checks `grid[0][col]` for playability. It ignores popout, other gravity directions, power-ups and points scoring (it treats any four as terminal).
6. **Stale dimensions:** `gameState.rows/columns` are set once in the constructor; `resetGame()` regenerates only `grid`. On a non-6x7 grid the AI scans the wrong size (crash on 4x5, ignores columns on 8x8 and 7x10).
7. It runs synchronously on the UI isolate (the `Future.delayed` only defers it), so depth 7 can freeze the UI. Each node clones the full state plus `sublist` allocations.
8. With "random first player" in settings plus AI mode, the AI never starts (only `switchPlayer` triggers it), and the human can play the AI's piece.
9. If the user resets during the AI's 500 ms delay, the AI move lands on the new game.

### Game logic (`lib/controllers/game_controller.dart`)
- `placeLeft/Right/Up/Down` are four copies of the same algorithm with sentinel indices (`-1`, `length`). One generic "drop along a direction vector" function replaces them.
- A full column is signalled by abusing `switchPlayerAllowed` as a return value.
- **Bomb gravity:** the loop `i > 0` skips column 0 (it should be `>= 0`). The 3x3 blast area is computed from the landing cell, but the gravity pass is applied to `index±1` columns, which is only right for top drops. The README's "gravity not triggered on bomb" belongs to this tangle.
- `placeBomb` calls `deselectPowerUp(getCurrentPlayer())` after switching, so it deselects the **other** player.
- **Popout never checks for a win** (`popout()` skips `countScores`/`updateGameOverState`). It also lets you pop an empty cell or the opponent's checker (real PopOut: only your own).
- **Scoring is inconsistent:** horizontal and vertical lines count 5-in-a-row as 1 and 8 as 2, while diagonals count overlapping windows (5 in a diagonal = 2 points).
- `GameState` initialises power-ups to `[0, 0]` (two bombs!) while `resetGame` uses `[-1, -1]`.
- The winner is chosen by `p1 > p2 ? 0 : 1`, so a simultaneous tie (possible with popout or bombs) goes to P2.
- The rules (`ScenarioController`) are mutable and read live mid-game; changing them changes the running game.
- `notifyListeners()` is called 5–10 times per move.

### Models and rules
- `Scenario.remove` uses `removeAt` inside an index loop (skips elements). Rule identity is name-based (the `GridSizeRule.getName` override is acknowledged in a TODO).
- `checkCurrentRulesCompatibility`: `scenario.rules == []` is always false. It throws on `GravityDirectionRule` (no branch for it).
- `loadClassicScenario` adds SuddenDeath to a scenario that already has it.
- Big `switch (index)` tables map UI indices to values; they should be `const` lists.
- `AppExitManager` (UI) lives in `models/`.

### UI
- Grid fixed at 300x300, input rows 300 px, winning popup at absolute `top: 900/400`. A random victory sentence is picked on **every rebuild**.
- `GridView` inside a fixed box makes cells square, so non-square grids leave dead space.

### Repo hygiene
- Committed: `app-release.apk` (binary in git), `.DS_Store` ×3, `*.iml`. `pubspec.lock` is ignored (an app should commit it).
- `pubspec.yaml`: `material: any` is an unrelated pub package (remove it), the description is "A new Flutter project.", and the `flutter_lints ^4` version is old.
- `test/widget_test.dart` is the default counter test and fails.
- The Android id is `com.example.four_in_a_row_super` (blocks a Play Store release), and the Gradle setup is probably outdated for Flutter 3.50.
- `GameMode.online` is declared but unused.

## Target architecture
```
lib/
  engine/            # pure Dart, no Flutter import, 100% unit-tested
    board.dart       # rows, cols, List<int> cells (flat), copy/apply helpers
    rules.dart       # immutable RuleSet: gridSize, Set<Side> dropSides, popout, winScore, powerUps
    move.dart        # sealed Move: Drop(side, index) | PopOut(col) | Bomb(side, index) + playTwice flag
    game_state.dart  # immutable: board, currentPlayer, scores, inventories, round, status
    game_engine.dart # legalMoves(state), apply(state, move) -> state, score(board), winner
  ai/
    ai_player.dart   # negamax + alpha-beta + iterative deepening, runs via Isolate.run
    evaluation.dart  # symmetric window heuristic, generic over grid size and win score
  controllers/       # thin ChangeNotifiers: hold state, call engine, notify once per move
  views/ ...
```
Key principles:
- **One source of truth for the rules.** `GameEngine.apply` is used by both the UI and the AI, so the AI supports every rule automatically (gravity sides, popout, bombs, points scoring).
- **Enums and sealed classes instead of magic values:** `enum Side {top,bottom,left,right}`, `enum PowerUp {bomb, playTwice}`, `enum Cell {empty,p1,p2}` (or `int`, kept internal to the engine).
- **Snapshot the rules when a game starts:** `GameController.startGame(RuleSet)` instead of holding `ScenarioController`. This removes the cross-controller coupling and mid-game mutation.
- **Rule metadata** (name, descriptions, allowed values) lives with each rule type as `const` data, and `RulesController` disappears.
- Keep **Provider** (adequate at this size; no need for Riverpod or Bloc).

## Roadmap (incremental, not a big-bang rewrite)
**Phase 0 — Make it build and add a safety net**
- [ ] `flutter pub get`, `flutter analyze`, migrate Android Gradle if needed, run on device or emulator.
- [ ] Remove `material: any`, `.DS_Store`, `*.iml`, and the APK from git (publish it as a GitHub Release instead). Commit `pubspec.lock`, bump lints, delete the counter test.
- [ ] Add GitHub Actions: `flutter analyze` + `flutter test`.

**Phase 1 — Extract the engine (with tests first)**
- [ ] Write unit tests that capture today's intended behaviour: drops in 4 directions, a full column, popout, bomb + gravity, scoring per direction, sudden death and N points.
- [ ] Implement `engine/` with a single direction-vector drop, a single generic line counter (decide the scoring semantics: maximal runs of ≥4 count `floor(len/4)` in **all** directions), and immutable state.
- [ ] Fix the logic bugs above along the way (popout win check, bomb column 0, deselect the wrong player, power-up initialisation, ties).

**Phase 2 — New AI**
- [ ] Negamax with alpha-beta over `engine.legalMoves`/`apply`. Use one score perspective (side to move), wins = `WIN - ply`, and handle the no-legal-move case.
- [ ] Iterative deepening with a time budget (e.g. 300 ms / 800 ms / 1.5 s), center-first move ordering, plus the best move from the previous iteration. Optional transposition table (Zobrist).
- [ ] Run in `Isolate.run` and drop the result if the game generation changed (fixes the reset race).
- [ ] Difficulty = time/depth **plus** a deliberate error rate (easy picks a random move among the top-k), so "easy" feels human.
- [ ] AI support for power-ups: treat "use bomb at X" and "play twice" as extra legal moves.
- [ ] Benchmark: a self-play harness (AI vs AI, AI vs random) as a Dart test/CLI.

**Phase 3 — Rewire the controllers and models**
- [ ] `GameController` → thin: `startGame(RuleSet, mode, difficulty, firstPlayer)`, `play(Move)`, `reset()`. AI turn scheduling lives here, keyed on whose turn it is (fixes the random-first-player case).
- [ ] `ScenarioController` builds an immutable `RuleSet`; replace the switch tables with `const` option lists.
- [ ] Merge the `playerOne*/playerTwo*` duplicated fields into `List<PlayerState>`.
- [ ] Move `AppExitManager` into `views/`.

**Phase 4 — UI**
- [ ] Responsive board: `LayoutBuilder` + `AspectRatio(cols/rows)`, with input arrows sized from the cell size. A centred overlay for the win popup; pick the victory sentence once per game.
- [ ] Drop and fall animations (now easy, because the engine returns the moves and the cells that changed).
- [ ] Sounds (`audioplayers` is fine on current Flutter).

**Phase 5 — Features (later)**
- [ ] Undo, game-length options, Five-in-a-row / Pop10 as `RuleSet` presets, a scrabble-style bonus grid, timers, persisted settings (`shared_preferences`).
- [ ] Licence: PolyForm Noncommercial 1.0.0 matches "no commercial use, sharing and modification allowed".

## Critical files
- Rewrite / replace: `lib/controllers/game_controller.dart`, `lib/controllers/ai_controller.dart`, `lib/models/game/game_state.dart`, `lib/controllers/scenario_controller.dart`, `lib/controllers/rules_controller.dart`
- Adapt: `lib/main.dart`, `lib/views/pages/gameboard.dart`, `lib/views/widgets/input_selection_row.dart`, `lib/views/widgets/popup.dart`, `lib/views/widgets/power_up_containers.dart`, `lib/views/widgets/scrollchoice.dart`
- Reusable as-is: `_gravityfy` logic (move it into the engine), the window-scoring idea in `evaluateWindow`, the styles and widgets in `lib/views/styles` and `lib/views/widgets`.

## Verification
- `flutter analyze` is clean; `flutter test` covers the engine (rules, scoring, every gravity mode, popout, bombs) and AI sanity tests: the AI takes an immediate win, blocks an immediate loss, never returns an illegal move, and works on every grid size.
- A self-play harness: the hard AI beats random 100% and beats the easy AI in more than 90% of games.
- Manual run on an Android emulator or `flutter run -d linux`: play each scenario (classic, popout, custom with all gravity modes, bombs, play-twice, points) against a friend and against the AI on every grid size, with no freezes or crashes.
