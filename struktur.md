src/main/java/de/dhbw/turniermanager
├── domain (Schicht 1: Reine Geschäftslogik, keine Abhängigkeiten nach außen)
│   ├── tournament
│   │   ├── Tournament.java (Aggregate)
│   │   ├── Match.java (Entity)
│   │   └── MatchResult.java (Value Object)
│   ├── fighter
│   │   ├── Fighter.java (Entity)
│   │   └── WeightClass.java (Value Object)
│   ├── team (Composite Pattern für die Hierarchische Team-Wertung)
│   │   ├── Competitor.java (Interface / Component)
│   │   ├── Dojo.java (Composite - aggregiert Punkte)
│   │   └── SoloFighter.java (Leaf - liefert Einzelpunkte)
│   ├── scoring (Strategy Pattern für Mehrstufige Tie-Breaker)
│   │   ├── TieBreakerStrategy.java (Interface)
│   │   ├── HeadToHeadStrategy.java (Logik für direkten Vergleich)
│   │   ├── SubmissionCountStrategy.java (Logik für Anzahl Submissions)
│   │   └── ShortestTimeStrategy.java (Logik für kürzeste Kampfzeit)
│   └── repository 
│       ├── TournamentRepository.java (Interface / Dependency Inversion)
│       └── FighterRepository.java (Interface)
│
├── application (Schicht 2: Anwendungslogik und Orchestrierung)
│   ├── usecase
│   │   ├── CreateTournamentUseCase.java (Interactor)
│   │   ├── AddFighterUseCase.java (Interactor)
│   │   └── EvaluateTournamentUseCase.java (Interactor für Tie-Breaker-Ausführung)
│   └── boundary
│       ├── TournamentInputBoundary.java (Interface für Controller-Aufrufe)
│       ├── TournamentOutputBoundary.java (Interface für Presenter)
│       └── dto (Data Transfer Objects für den Schichtenaustausch)
│           ├── FighterRequest.java
│           └── TournamentResponse.java
│
├── adapters (Schicht 3: Schnittstellenanpassung)
│   ├── controller
│   │   ├── TournamentController.java (Konvertiert CLI-Eingaben in DTOs)
│   │   └── FighterController.java
│   └── presenter
│       └── ConsoleTournamentPresenter.java (Implementiert OutputBoundary, formatiert Daten)
│
└── infrastructure (Schicht 4: Externe Tools, UI und Datenbank)
    ├── cli
    │   ├── Main.java (Applikationsstart, Dependency Injection Setup)
    │   └── ConsoleRouter.java (Menüschleife und Benutzereingaben)
    └── persistence
        ├── JsonTournamentRepository.java (Jackson/GSON Implementierung)
        └── JsonFighterRepository.java

src/test/java/de/dhbw/turniermanager
├── domain
│   └── scoring
│       └── TieBreakerStrategyTest.java (Testet die Algorithmen isoliert)
├── application
│   └── usecase
│       └── AddFighterUseCaseTest.java (Unit Test für die Logik)
└── infrastructure
    └── fakes
        └── InMemoryTournamentRepositoryFake.java (Gefordertes Fake-Objekt zur Simulation des JSON-Speichers im RAM)