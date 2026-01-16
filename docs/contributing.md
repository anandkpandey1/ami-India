# Contributing

We welcome contributions to the Access My Info (AMI) project!

## Development Workflow

1.  **Fork the repository:** Start by forking the [main repository](https://github.com/OpenEffect/access-my-info) to your own GitHub account.

2.  **Clone your fork:** Clone your forked repository to your local machine.
    ```bash
    git clone https://github.com/YOUR_USERNAME/access-my-info.git
    ```

3.  **Create a new branch:** Create a new branch for your feature or bug fix.
    ```bash
    git checkout -b my-new-feature
    ```

4.  **Make your changes:** Make your changes to the codebase.

5.  **Commit your changes:** Commit your changes with a descriptive commit message. We recommend using the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification.
    ```bash
    git commit -m "feat: Add new feature"
    ```

6.  **Push your changes:** Push your changes to your forked repository.
    ```bash
    git push origin my-new-feature
    ```

7.  **Create a pull request:** Open a pull request from your forked repository to the main repository.

## Branching Strategy

We use a simple branching strategy:

-   `master`: This is the main branch of the repository. It should always be stable and deployable.
-   **Feature branches:** All new features and bug fixes should be developed on their own branches. These branches should be created from the `master` branch.

When a feature is complete, it should be merged back into the `master` branch via a pull request.

## Conventional Commits

We use the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification for our commit messages. This helps us to keep our commit history clean and readable.

Each commit message should consist of a **header**, a **body**, and a **footer**.

```
<type>[optional scope]: <description>

[optional body]

[optional footer]
```

### Type

The type must be one of the following:

-   **feat**: A new feature
-   **fix**: A bug fix
-   **docs**: Documentation only changes
-   **style**: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
-   **refactor**: A code change that neither fixes a bug nor adds a feature
-   **perf**: A code change that improves performance
-   **test**: Adding missing tests or correcting existing tests
-   **chore**: Changes to the build process or auxiliary tools and libraries such as documentation generation

### Examples

```
feat: Add support for custom themes
```

```
fix: Correct a typo in the README file
```
