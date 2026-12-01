# Development Methodology

## 1. Software Development Lifecycle (SDLC)

- **Framework:** Iterative and incremental development.
- **Planning & Tracking:** Tasks are recorded and assigned using GitHub Issues.
- **Collaboration:** Group 18 members divide responsibilities across version control, documentation and containerization.

## 2. Version Control & Branching Strategy

- **Workflow:** GitHub Flow.
- **main:** Contains stable and reviewed code.
- **feature/*:** Used for new features and isolated changes.
- **fix/*:** Used for bug fixes.
- **docs/*:** Used for technical documentation.
- **Commit Convention:** Descriptive commit messages using prefixes such as Docs, feat and fix.

## 3. Code Review & Definition of Done (DoD)

1. The application runs locally without errors or regressions.
2. Applicable tests pass.
3. Relevant documentation is updated.
4. Changes are submitted through a pull request.
5. Another group member reviews changes before merging into main.

## 4. Testing & Quality Assurance Strategy

- **Unit Testing:** Flask's test client can be used to verify HTTP status codes and response content. All implemented application routes should be covered.
- **Integration Testing:** Verify that the application responds correctly through a web browser.
- **Container Testing:** Build and run the Docker image locally to verify application functionality.
- **Deployment Verification:** Pull the published image from Docker Hub and verify successful execution.
