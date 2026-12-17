# Basic Calculator FX

A JavaFX desktop calculator that combines standard arithmetic with local user registration, login, and calculation-history tracking. The project explores graphical user interfaces, object-oriented application structure, and file I/O.

**Stack:** Java, JavaFX, FXML, Scene Builder, Maven

## Features

- Addition, subtraction, multiplication, and division using a graphical interface.
- Local user registration, login, and logout.
- User-specific calculation history recorded in text files.
- Calculation history display and state reset on logout.

Registration and login are academic demonstration features, not a production authentication system.

## Screenshots

| Login | Calculator |
|---|---|
| <img src="images/login.png" width="300" alt="Login screen"> | <img src="images/main.png" width="300" alt="Calculator main view"> |

## Run locally

Prerequisites: JDK 23 (as configured in `pom.xml`) and Maven.

```bash
git clone https://github.com/nilayperktas/BasicCalculatorFX.git
cd BasicCalculatorFX
mvn javafx:run
```

The Maven configuration uses JavaFX 17.0.6. If you use an IDE, import the repository as a Maven project.

## Repository structure

- `src/` — Java source and application resources.
- `pom.xml` — Maven dependencies and build configuration.
- `images/` — Application screenshots.

## Acknowledgments

The original project credits are retained:

- `UserHistory.java`: [Mnour3593](https://linktr.ee/Mnour3593) and [Claude](https://claude.ai/new).
- `MainApplication.java`: [Gemini](https://gemini.google.com/app?hl=tr).
- `CalculatorController.java`: Nilay Nida Perktaş and [Claude](https://claude.ai/new).
- `Calculator-view.fxml`: [YouTube tutorial](https://youtu.be/n43ksPiJ0mg?si=sxY1Xi_np5ZzSbk6) and Scene Builder.
- `login-view.fxml`: Scene Builder.
