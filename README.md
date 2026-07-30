# GitHub Actions Lab Guide

![GitHub Actions](https://img.shields.io/badge/GitHub-Actions-blue?logo=githubactions)
![CI/CD](https://img.shields.io/badge/CI%2FCD-Automation-success)
![Node.js](https://img.shields.io/badge/Node.js-24-green?logo=node.js)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

# Project Overview

Continuous Integration and Continuous Deployment (CI/CD) have become essential practices in modern software development because they enable developers to automate repetitive tasks such as building, testing, and deploying applications. Instead of manually verifying every code change, CI/CD pipelines automatically validate changes whenever code is pushed to a repository, improving both software quality and development efficiency.

This project demonstrates the implementation of a basic Continuous Integration pipeline using *GitHub Actions*. Throughout the lab, a GitHub repository was created, a workflow was configured, multiple jobs were executed, repository secrets were integrated securely, and workflow executions were monitored using GitHub's built-in Actions dashboard.

The deployment stage provided in the original lab guide was marked as optional. Therefore, the primary focus of this project is on designing, configuring, executing, and validating a functional CI workflow while demonstrating industry best practices for automation and secure credential management.

---

# Objectives

The objectives of this laboratory exercise are to:

- Understand the fundamental concepts of GitHub Actions.
- Create and configure a GitHub Actions workflow.
- Automate Continuous Integration processes.
- Execute automated build and testing stages.
- Configure workflows containing multiple jobs.
- Secure sensitive information using GitHub Repository Secrets.
- Monitor workflow execution through GitHub Actions.
- Understand how CI pipelines improve software development productivity.

---

# Learning Outcomes

After completing this project, the following learning outcomes were achieved:

- Successfully created and configured GitHub repositories.
- Learned the architecture of GitHub Actions workflows.
- Implemented automated Continuous Integration pipelines.
- Understood workflow triggers such as Push and Pull Requests.
- Configured multiple workflow jobs.
- Managed repository secrets securely.
- Executed and monitored automated workflow runs.
- Identified and resolved workflow configuration errors.
- Applied industry best practices when designing CI pipelines.

---

# Technologies Used

| Technology | Purpose |
|------------|---------|
| Git | Version Control |
| GitHub | Source Code Hosting |
| GitHub Actions | CI/CD Automation |
| Node.js | Runtime Environment |
| YAML | Workflow Configuration |
| Visual Studio Code | Code Editor |
| Markdown | Documentation |

---

# Implementation Steps

## Step 1 — Create a GitHub Repository

The first stage involved creating a new GitHub repository that serves as the remote storage location for the project files. GitHub repositories provide centralized version control, making collaboration, history tracking, and automation possible.

A README file was initialized during repository creation to simplify project documentation from the beginning.

### Screenshot

![GitHub Repository Created](screenshots/01-github-repository-created.png)

---

## Step 2 — Clone the Repository

The repository was cloned from GitHub to the local computer using Git.

This created a local working directory connected to the remote repository, allowing project files to be edited locally while maintaining synchronization with GitHub.

Example command:

```bash
git clone https://github.com/USERNAME/github-actions-lab-guide.git
```

After cloning, the project directory was opened for development.

### Screenshot

![Clone Repository](screenshots/02-clone-repository.png)

---

## Step 3 — Open the Project in Visual Studio Code

The cloned repository was opened using Visual Studio Code, which served as the primary development environment throughout this laboratory exercise.

VS Code provides integrated Git support, syntax highlighting, YAML validation, terminal access, and GitHub integration, making it an excellent environment for configuring GitHub Actions workflows.

### Screenshot

![Project Opened in VS Code](screenshots/03-project-opened-vscode.png)

---

## Step 4 — Create the GitHub Actions Workflow Directory

GitHub Actions automatically searches for workflow files inside a special directory named `.github/workflows`. Any YAML workflow placed in this directory is recognized and executed whenever its configured trigger event occurs.

To prepare the repository for automation, the required directory structure was created.

```bash
mkdir -p .github/workflows
```

This command creates:

```text
.github/
└── workflows/
```

The `.github` directory is reserved by GitHub for configuration files such as workflows, issue templates, pull request templates, and community standards.

### Screenshot

![Workflow Folder Created](screenshots/04-workflow-folder-created.png)

---

## Step 5 — Create the Workflow File

After creating the workflow directory, a workflow definition file named *main.yml* was created.

```bash
touch .github/workflows/main.yml
```

The `main.yml` file contains the instructions that GitHub Actions follows whenever the workflow is triggered.

YAML (YAML Ain't Markup Language) is the standard language used to define GitHub Actions workflows because it is easy to read and organizes configuration using indentation.

### Screenshot

![Main YAML Created](screenshots/05-main-yml-created.png)

---

## Step 6 — Configure the First GitHub Actions Workflow

The next step involved writing the first Continuous Integration workflow inside the `main.yml` file.

The workflow was configured to execute automatically whenever code was pushed to the *main* branch or whenever a Pull Request targeted the *main* branch.

The workflow performs the following operations:

- Checks out the repository.
- Installs Node.js.
- Installs project dependencies.
- Executes automated tests.
- Uses a repository secret securely.
- Runs an additional lint job.

The completed workflow is shown below.

```yaml
name: CI Pipeline

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '24'

      - name: Display Node.js Version
        run: node -v

      - name: Install Dependencies
        run: npm install

      - name: Run Tests
        run: npm test

      - name: Use Repository Secret
        run: echo "${{ secrets.MY_SECRET }}"

  lint:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '24'

      - name: Run Linter
        run: echo "Linting completed successfully!"
```

### Explanation of the Workflow

The workflow begins by assigning the name *CI Pipeline*, making it easy to identify within the GitHub Actions dashboard.

The `on` section defines the workflow triggers. In this project, the workflow executes automatically whenever code is pushed to the *main* branch or when a Pull Request is created against the *main* branch.

The *build* job performs the primary Continuous Integration tasks. It checks out the repository, installs the required Node.js runtime, installs project dependencies, executes automated tests, and securely accesses a repository secret stored in GitHub.

A second job named *lint* was added to demonstrate how multiple jobs can run independently within a single workflow. Although this project uses a simple placeholder command for linting, the same approach can be extended to execute static code analysis tools in production projects.

### Screenshot

![First Workflow Code](screenshots/06-first-workflow-code.png)

---

## Step 7 — Review the Project Structure

After creating the workflow and supporting project files, the repository structure was verified.

Maintaining an organized project structure is important because GitHub Actions automatically detects workflow files from the `.github/workflows` directory. Proper organization also improves maintainability and collaboration.

At this stage, the repository contained:

- Workflow configuration
- Application source files
- Package configuration
- License
- Project documentation
- Screenshot folder

### Screenshot

![Project Structure](screenshots/07-project-structure.png)

---

## Step 8 — Execute the First Workflow

The workflow was triggered by committing and pushing the project files to GitHub.

```bash
git add .

git commit -m "Initial GitHub Actions workflow"

git push origin main
```

Once the push completed successfully, GitHub Actions automatically detected the workflow and started executing the configured jobs.

The workflow execution status was monitored from the *Actions* tab of the repository.

The successful execution confirmed that:

- The workflow syntax was valid.
- GitHub Actions successfully detected the workflow.
- The build job completed successfully.
- The repository configuration was functioning correctly.

### Screenshot

![First Workflow Success](screenshots/08-first-workflow-success.png)

---

## Step 9 — Configure Multiple Jobs in the Workflow

One of the major advantages of GitHub Actions is its ability to execute multiple independent jobs within a single workflow. This allows different stages of a software pipeline to run simultaneously or sequentially, depending on project requirements.

To demonstrate this capability, a second job named *lint* was added alongside the existing *build* job.

The *build* job is responsible for preparing and testing the application, while the *lint* job represents a code quality verification stage. In production environments, linting helps developers identify formatting issues, syntax inconsistencies, and potential coding errors before deployment.

Adding multiple jobs improves pipeline organization and makes workflows easier to maintain as projects become larger.

### Screenshot

![Multiple Jobs Workflow](screenshots/09-multiple-jobs-workflow.png)

---

## Step 10 — Execute the Multiple Jobs Workflow

After updating the workflow to include multiple jobs, the changes were committed and pushed to GitHub.

```bash
git add .

git commit -m "Add multiple jobs to GitHub Actions workflow"

git push origin main
```

GitHub Actions automatically detected the updated workflow and executed both the *build* and *lint* jobs.

The successful execution demonstrated that:

- Both jobs were recognized correctly.
- Each job executed independently.
- The workflow completed without configuration errors.
- GitHub Actions displayed the status of each job separately.

This illustrates how complex CI/CD pipelines can be divided into logical stages while maintaining clarity and reliability.

### Screenshot

![Multiple Jobs Success](screenshots/10-multiple-jobs-success.png)

---

# Repository Secrets

## Step 11 — Create a Repository Secret

Sensitive information such as API keys, authentication tokens, passwords, and deployment credentials should never be stored directly inside source code.

GitHub provides *Repository Secrets*, an encrypted storage mechanism that allows confidential information to be accessed securely during workflow execution without exposing its value.

For this project, a repository secret named *MY_SECRET* was created through the GitHub repository settings.

Navigation:

```text
Repository
│
└── Settings
     └── Secrets and variables
             └── Actions
                     └── New Repository Secret
 ```                    


The secret was successfully created and stored securely within GitHub.

### Screenshot

![Repository Secret Created](screenshots/11-repository-secret-created.png)

---

## Step 12 — Integrate the Repository Secret into the Workflow

After creating the repository secret, the workflow was updated to reference the secret securely.

The following step was added to the *build* job:

```yaml
- name: Use Repository Secret
  run: echo "${{ secrets.MY_SECRET }}"
```

GitHub automatically masks the actual value of repository secrets during workflow execution. Instead of displaying the real value, GitHub replaces it with a series of asterisks (`***`) to prevent accidental disclosure.

This demonstrates one of the most important security practices when implementing CI/CD pipelines.

### Screenshot

![Secret Added to Workflow](screenshots/12-secret-added-to-workflow.png)

---

## Step 13 — Validate Secure Secret Execution

After updating the workflow, the project was committed and pushed once again.

```bash
git add .

git commit -m "Integrate repository secret"

git push origin main
```


GitHub Actions automatically executed the updated workflow.

The successful workflow confirmed that:

- The repository secret was successfully accessed.
- GitHub securely masked the secret value.
- The workflow completed without exposing confidential information.

This demonstrates secure credential handling within automated software pipelines.

### Screenshot

![Secret Workflow Success](screenshots/13-secret-workflow-success.png)

---

## Step 14 — Verify Repository Secret Protection

The workflow logs were reviewed through the GitHub Actions dashboard.

The execution log displayed the *Use Repository Secret* step successfully completing while masking the secret value.

This behavior verifies that GitHub encrypts sensitive information during workflow execution and prevents accidental exposure of credentials within build logs.

Secure secret management is considered one of the fundamental security requirements for modern DevOps pipelines.

### Screenshot

![Use Repository Secret Success](screenshots/14-use-repository-secret-success.png)

---

## Step 15 — Create a Sample HTML File

Although the deployment stage of this lab was marked as optional, a simple HTML file named *index.html* was created to demonstrate how a basic web page could be included in a GitHub Actions project. This file serves as a placeholder application and can be expanded in future projects.

The HTML document contains a simple heading and descriptive text indicating that it was created as part of the GitHub Actions laboratory exercise.

Creating this file demonstrates how GitHub Actions workflows can be adapted to build and deploy static web applications in more advanced CI/CD pipelines.

### Screenshot

![Index HTML Created](screenshots/15-index-html-created.png)

---

## Step 16 — Verify the Final Workflow

After completing the workflow configuration, repository secret integration, and project updates, the workflow was executed one final time.

The workflow completed successfully, confirming that:

- The workflow syntax was valid.
- GitHub Actions detected the workflow correctly.
- The build job executed successfully.
- The lint job completed successfully.
- The repository secret was securely accessed.
- No workflow configuration errors remained.

Successful workflow execution is an important validation step because it confirms that the CI pipeline is functioning as intended.

The GitHub Actions dashboard displayed a green success indicator, providing confirmation that every configured stage completed successfully.

### Screenshot

![Final Successful Workflow](screenshots/16-final-successful-workflow.png)

---

## Step 17 — Verify the Local Repository Status

After committing and pushing all project changes to GitHub, the repository status was verified using Git.

The following command was executed:

```bash
git status
```

The terminal returned:

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```


This output confirms that:

- Every project file had been committed.
- All changes had been pushed successfully.
- The local repository was synchronized with GitHub.
- No pending modifications remained.

Verifying the repository status is considered a best practice before submitting any software project because it ensures that the remote repository accurately reflects the final version of the work.

### Screenshot

![Working Tree Clean](screenshots/17-working-tree-clean.png)

---

# Challenges Encountered

Several challenges were encountered during the implementation of this project. Each issue provided valuable practical experience in troubleshooting GitHub Actions workflows.

### YAML Syntax Errors

During workflow creation, an incorrect indentation within the `main.yml` file caused GitHub Actions to reject the workflow configuration.

*Solution*

The workflow was carefully reviewed, and the incorrect indentation was corrected to satisfy YAML syntax requirements.

---

### Workflow Execution Errors

Some workflow executions initially failed because of configuration mistakes and optional deployment settings.

*Solution*

Each workflow log was reviewed through the GitHub Actions dashboard. Errors were analyzed individually, unnecessary deployment configurations were removed, and the workflow was simplified to focus on Continuous Integration.

---

### Repository Secret Configuration

Initially, the repository secret was not referenced correctly within the workflow.

*Solution*

The repository secret was recreated and referenced using GitHub's recommended syntax:

```yaml
${{ secrets.MY_SECRET }}
```

This allowed GitHub Actions to securely access the secret during workflow execution.

---

### Node.js Version Warning

GitHub displayed a warning indicating that Node.js 20 was being deprecated.

*Solution*

The workflow configuration was updated to use a newer supported Node.js version to maintain compatibility with GitHub's hosted runners.

---

# Best Practices Applied

The following software engineering and DevOps best practices were implemented throughout this project:

- Used Git for version control.
- Maintained a clean repository structure.
- Stored workflow files inside `.github/workflows`.
- Used descriptive commit messages.
- Implemented automated Continuous Integration.
- Separated workflow responsibilities into multiple jobs.
- Protected sensitive credentials using Repository Secrets.
- Verified workflow execution after every major update.
- Maintained comprehensive project documentation.
- Followed Markdown documentation standards for GitHub repositories.

---

# Key Lessons Learned

Completing this laboratory exercise provided practical experience with GitHub Actions and modern Continuous Integration practices.

Key lessons learned include:

- Continuous Integration improves software quality through automation.
- GitHub Actions simplifies workflow automation.
- YAML syntax and indentation are critical when defining workflows.
- Repository Secrets provide secure credential management.
- Multiple jobs improve workflow organization.
- Automated workflows reduce manual effort and improve development efficiency.
- Monitoring workflow execution helps identify and resolve configuration issues quickly.

---

# Conclusion

This project successfully demonstrated the implementation of a Continuous Integration pipeline using GitHub Actions.

Beginning with repository creation, the project progressed through workflow configuration, automated build execution, multiple job implementation, repository secret integration, and workflow validation.

The successful completion of each stage demonstrates a practical understanding of GitHub Actions, workflow automation, secure credential management, and CI best practices.

Although the deployment stage was optional and therefore omitted, the project successfully achieved its primary objective of implementing and validating a functional Continuous Integration workflow.

The knowledge acquired through this project provides a strong foundation for implementing more advanced CI/CD pipelines involving automated testing, containerization, cloud deployment, Infrastructure as Code (IaC), and DevOps automation.

# References

The following resources were consulted during the implementation of this GitHub Actions laboratory project:

1. [GitHub Actions Documentation](https://docs.github.com/actions)

2. [GitHub Actions Quickstart Guide](https://docs.github.com/actions/quickstart)

3. [GitHub Actions Workflow Syntax](https://docs.github.com/actions/using-workflows/workflow-syntax-for-github-actions)

4. [GitHub Actions Contexts](https://docs.github.com/actions/learn-github-actions/contexts)

5. [GitHub Repository Secrets Documentation](https://docs.github.com/actions/security-guides/encrypted-secrets)

6. [GitHub Pages Documentation](https://docs.github.com/pages)

7. [Git Documentation](https://git-scm.com/doc)

8. [Node.js Documentation](https://nodejs.org/docs/latest/api/)

9. [Visual Studio Code Documentation](https://code.visualstudio.com/docs)

10. [YAML Official Documentation](https://yaml.org/spec/)

11. [Markdown Guide](https://www.markdownguide.org/)

12. [GitHub Skills – Introduction to GitHub Actions](https://skills.github.com/)

13. [GitHub Skills – Hello GitHub Actions](https://github.com/skills/hello-github-actions)

14. [Continuous Integration – Martin Fowler](https://martinfowler.com/articles/continuousIntegration.html)

15. [Continuous Delivery Foundation (CDF)](https://cd.foundation/)

16. [OpenJS Foundation – Node.js](https://openjsf.org/projects/nodejs/)

17. Humble, J., & Farley, D. (2011). Continuous Delivery: Reliable Software Releases through Build, Test, and Deployment Automation. Addison-Wesley Professional.

18. Kim, G., Humble, J., Debois, P., & Willis, J. (2021). The DevOps Handbook (2nd Edition). IT Revolution Press.

19. Forsgren, N., Humble, J., & Kim, G. (2018). Accelerate: The Science of Lean Software and DevOps. IT Revolution Press.

20. Bass, L., Weber, I., & Zhu, L. (2015). DevOps: A Software Architect's Perspective. Addison-Wesley Professional.