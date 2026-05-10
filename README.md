# Strategy Pattern

Change the algorythm dynamically in the runtime

```mermaid
classDiagram

    class PlatformStrategy {
        <<interface>>
        +login(): void
        +logout(): void
        +createTask(): void
        +getTasks(): void
        +getAllTasks(): void
        +deleteTask(): void
        +editTask(): void
    }

    class JiraStrategy {
        +login(): void
        +logout(): void
        +createTask(): void
        +getTasks(): void
        +getAllTasks(): void
        +deleteTask(): void
        +editTask(): void
    }

    class WrikeStrategy {
        +login(): void
        +logout(): void
        +createTask(): void
        +getTasks(): void
        +getAllTasks(): void
        +deleteTask(): void
        +editTask(): void
    }

    class TaskManagerStategy {
        -strategy: PlatformStrategy
        +TaskManagerStategy(strategy: PlatformStrategy)
        +setStrategy(strategy: PlatformStrategy): void
        +login(): void
        +logout(): void
        +createTask(): void
        +getTasks(): void
        +getAllTasks(): void
        +deleteTask(): void
        +editTask(): void
    }

    class ClientCode {
        +main(): void
    }

    PlatformStrategy <|.. JiraStrategy
    PlatformStrategy <|.. WrikeStrategy

    TaskManagerStategy --> PlatformStrategy : has-a
    ClientCode --> TaskManagerStategy : uses
```
