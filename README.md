 <p align="center">
  <img src="./assets/iconNormus.ico" alt="Normus logo" width="130">
</p>

<h1 align="center">Normus</h1>

<p align="center">
  Desktop application for automating school disciplinary document generation.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-23-ED8B00?logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/JavaFX-23.0.2-007396" alt="JavaFX">
  <img src="https://img.shields.io/badge/Maven-Build-C71A36?logo=apachemaven&logoColor=white" alt="Maven">
  <img src="https://img.shields.io/badge/Platform-Windows-0078D6" alt="Windows">
</p>

--- 
# Normus

Desktop application for generating standardized school disciplinary documents, built with Java and JavaFX.

## Project overview

Normus was developed as an academic project to address a real administrative need at a public school in Dourados, Brazil. School staff had to manually prepare disciplinary warnings and suspension notices, repeatedly entering student information and formatting documents.

The application replaces repetitive document editing with a structured form and generates editable Word documents from a predefined template. A desktop architecture was chosen to avoid requiring web hosting or a dedicated application server.

## Features

- Generate disciplinary warnings and suspension notices (`.docx`).
- Enter student information, class, incident date and incident description through a graphical interface.
- Select applicable duties and prohibitions from predefined school regulations.
- Specify suspension start and return dates and calculate the duration in calendar days.
- Populate a Word template with the supplied information and numbered lists of selected regulations.
- Choose the destination of the generated document through a file dialog.

## Technology stack

| Technology | Purpose |
| --- | --- |
| Java 23 | Application logic and domain models |
| JavaFX 23.0.2 | Desktop graphical interface |
| FXML and CSS | Interface layout and styling |
| Maven | Dependency management and packaging |
| poi-tl 1.12.2 | Word template rendering |
| Jackson 2.19.2 | JSON deserialization of school regulations |

## Architecture

The application separates interface controllers, document generation, domain models and resource loading.

```mermaid
flowchart LR
    A[JavaFX / FXML interface] --> B[FormatadorController]
    B --> C[RegimentoService]
    D[School regulations JSON] --> C
    B --> E[FormatadorService]
    F[Word template] --> E
    E --> G[Rendered DOCX]
    G --> H[Save dialog]
```

```text
src/main/
├── java/guibarao/advsusp/
│   ├── controller/    # User interface controllers
│   ├── domain/        # Document and justification types
│   ├── models/        # Regulation justification model
│   ├── services/      # Document rendering and regulation loading
│   ├── util/          # Interface utilities
│   ├── App.java
│   ├── Main.java
│   └── ScreenManager.java
└── resources/
    ├── regimento/     # Duties and prohibitions in JSON
    ├── views/         # FXML layouts
    ├── stylesSheets/  # CSS styles
    ├── icons/
    └── Template.docx  # Document template
```

## Getting started

### Prerequisites

- Windows (the current Maven configuration uses Windows-specific JavaFX dependencies).
- JDK 23.
- Git.
- Internet access for the initial Maven dependency download.

### Build and run

Clone the repository and package the application using the included Maven Wrapper. Run the following commands in PowerShell:

```powershell
git clone https://github.com/GuiBarao/Normus.git
cd Normus
.\mvnw.cmd clean package
java -cp "target\dist\Normus.jar;target\dist\lib\*" guibarao.advsusp.Main
```

The Maven configuration packages the application as `Normus.jar` and copies runtime dependencies to `target/dist/lib`.

### Usage

1. Select a warning or suspension notice.
2. Fill in the student and incident information.
3. Select the applicable school regulations.
4. For suspension notices, enter the start and return dates.
5. Export the document and choose where to save the `.docx` file.

The application interface and document templates are in Brazilian Portuguese.

## Engineering considerations

- **Local execution:** no dedicated server or database is required for the documented workflow.
- **Template-based generation:** document formatting is separated from the form input and rendering logic.
- **Structured regulations:** duties and prohibitions are loaded from JSON resources rather than embedded in the document generation service.

## Project scope

Normus is an academic desktop application designed for a specific school administrative workflow. It aims to reduce repetitive manual formatting and improve document consistency. No measured time savings are claimed.

The current build targets Windows. Suspension duration is calculated in calendar days, not school or business days. The project is not presented as a general-purpose school management system.

## Author

Developed by [Guilherme Barão Machado Xavier](https://github.com/GuiBarao) as part of his Information Systems degree at UEMS (State University of Mato Grosso do Sul).
