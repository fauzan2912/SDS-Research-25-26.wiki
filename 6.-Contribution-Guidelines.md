# Contribution Guidelines

To ensure our codebase remains clean and manageable, please follow these guidelines.

### Branching Strategy
We use a simple feature branching workflow.
1.  The `main` branch is protected. It contains stable, production-ready code.
2.  All development should be done on separate branches. Name your branch `feature/<your-feature-name>` (e.g., `feature/data-preprocessing`).
3.  Create your new branch from the `main` branch:
    ```
    git checkout main
    git pull
    git checkout -b feature/your-feature-name
    ```

### Committing Code
*   Commit your changes frequently with clear, descriptive messages.
*   Use the present tense (e.g., "Add feature" not "Added feature").
*   Example: `git commit -m "Feat: Implement baseline CNN model architecture"`

### Creating a Pull Request (PR)
1.  When your feature is complete, push your branch to GitHub:
    ```
    git push origin feature/your-feature-name
    ```
2.  Go to the GitHub repository and create a new Pull Request from your feature branch to the `main` branch.
3.  Assign at least one other team member or a mentor to review your PR.
4.  Do not merge your own PR. The reviewer will merge it after approval.
