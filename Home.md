# 📁 Section 1: Repository Structure

This project follows a logical and modular file structure, designed for clarity and CI/CD compatibility.

```
ci-cd-docker-demo/
├── .github/
│   ├── workflows/
│   │   └── main.yml                    # GitHub Actions workflow file
│   ├── ISSUE_TEMPLATE/
│   │   └── bug_report.md              # Issue template for bug reports
│   ├── CODE_OF_CONDUCT.md            # Community standards
│   ├── CONTRIBUTING.md               # Contributor guidelines
│   └── SECURITY.md                   # Security disclosure instructions
├── app/
│   └── app.py                         # Minimal Flask application
├── tests/
│   └── test_app.py                    # Pytest-based unit tests
├── venv/                              # (Optional) local Python virtual environment (excluded via .gitignore)
├── .flake8                            # Linting config file
├── .gitignore                         # File exclusion for Git
├── Dockerfile                         # Docker instructions to containerize the app
├── LICENSE                            # MIT license
├── README.md                          # Project overview and usage instructions
├── requirements.txt                   # Python dependencies
└── trivy-results.md                   # Markdown artifact created during CI
```

## 🔍 Key Highlights

- **`.github/workflows/main.yml`**  
  This is the heart of the automation. It defines all the CI/CD stages and their execution order using GitHub Actions.

- **`app/` and `tests/`**  
  A clean separation of application logic and test cases to maintain modularity and testability.

- **Trivy Reports**  
  Markdown (`trivy-results.md`) and SARIF (`trivy-results.sarif`) outputs are generated during the CI/CD pipeline and used for both audit artifact upload and GitHub Code Scanning integration.


# 🚀 Section 2: CI/CD Pipeline Overview

The centerpiece of this project is a secure, automated CI/CD pipeline built using **GitHub Actions**. The pipeline is triggered on every push or pull request to the `main` branch and is designed to follow best practices in testing, security, and container delivery.

---

## ⚙️ Pipeline Stages

### 🧪 Test Job

The `test` job runs first and includes:
- **Dependency Installation** – using `pip install -r requirements.txt`
- **Linting** – enforced via `flake8`
- **Testing** – run with `pytest`
- **Code Coverage** – generated using the `coverage` package

This job ensures that the application passes static checks and unit tests before proceeding to Docker packaging or any form of deployment.

---

### 🐳 Build-and-Push Job

Triggered **only if the test job passes**, this stage handles:
- **Docker login** to Docker Hub using GitHub Secrets
- **Docker image build** using the project's `Dockerfile`
- **Trivy scanning** (both human-readable and SARIF output)
- **Upload of scan artifacts** (Markdown + SARIF)
- **Optional notification via email**
- **Push to Docker Hub**

The conditional execution ensures that only clean, secure builds are deployed.

---

## 🛡️ CI/CD Flow Summary

1. GitHub receives a code update via push or pull request
2. It triggers the `test` job
3. If the tests and linting pass:
   - It builds the Docker image
   - Runs security scans
   - Pushes the image to Docker Hub
   - Sends notifications and uploads reports

---

## 📄 GitHub Workflow File: `.github/workflows/main.yml`

The entire CI/CD process is defined in a single YAML file:
- Modular jobs (`test` and `build-and-push`)
- Secure credentials pulled from GitHub Secrets
- Full audit trail via workflow logs and uploaded artifacts
- SARIF integration for visibility into security findings directly in GitHub’s UI

This CI/CD workflow not only automates delivery, but it also reinforces security, quality, and transparency.


# 🧹 Section 3: Linting with Flake8

## ✅ Purpose of Linting

Linting ensures that your code adheres to a consistent style and avoids common programming errors. In this project, linting is handled using [`flake8`](https://flake8.pycqa.org/en/latest/), a powerful tool that checks for:

- Syntax errors
- PEP8 compliance
- Unused variables or imports
- Indentation issues

This step is essential for maintaining **readability**, **maintainability**, and **baseline code quality** in collaborative or production environments.

---

## ⚙️ Configuration

A dedicated `.flake8` configuration file is used to define the style rules. Example contents:

```ini
[flake8]
max-line-length = 100
exclude = venv,__pycache__,.git
```

This allows you to tweak linting rules without modifying the CLI command in the workflow.

---

## 🛠️ Linting in CI/CD

In the GitHub Actions pipeline (`main.yml`), linting is executed during the `test` job:

```yaml
- name: Run Linter (flake8)
  run: flake8 app/ tests/
```

- Only the `app/` and `tests/` directories are scanned.
- If `flake8` detects any violations, it will **exit non-zero** and stop the pipeline early, preventing low-quality code from being built or deployed.

---

## 💡 Why It Matters

Integrating linting into your CI pipeline helps:
- Catch bugs earlier in the development process
- Enforce consistent code style across teams
- Reduce friction during code reviews
- Act as a gatekeeper before code reaches production

By automating lint checks, you ensure that **every commit is held to a defined standard**.


# 🧪 Section 4: Testing and Coverage with Pytest

## ✅ Purpose of Testing

Testing is a core pillar of software reliability. In this project, we use [`pytest`](https://docs.pytest.org/en/stable/) to write and run unit tests, ensuring that the application behaves as expected under defined conditions.

Additionally, we use the `coverage` package to measure how much of our code is exercised by the test suite — a metric known as **test coverage**.

---

## 📁 Test Layout

All test files are stored in the `tests/` directory. Example file:

```
tests/
└── test_app.py
```

Example test case:

```python
from app.app import app

def test_home_route():
    client = app.test_client()
    response = client.get('/')
    assert response.status_code == 200
    assert b"Hello from Flask CI/CD!" in response.data
```

This test checks that the `/` route of the Flask app returns a successful response and the expected content.

---

## 🛠️ Testing in CI/CD

In the GitHub Actions pipeline (`main.yml`), testing is done in two stages:

### 🧪 Pytest Run with Coverage
```yaml
- name: Run Tests with Coverage
  run: |
    coverage run -m pytest
    coverage report
```

- `coverage run` executes the tests while tracking which lines of code are executed.
- `coverage report` displays a summary in the console.

If any test fails, the pipeline halts before the Docker build stage.

---

## 📈 Why It Matters

Integrating tests into the CI/CD pipeline helps:

- Prevent regressions by catching bugs early
- Document expected behaviors of the codebase
- Provide safety when refactoring or extending features
- Establish a culture of quality and maintainability

Combined with coverage reporting, it ensures that you're not just writing tests — you're writing **effective** tests.

---

## 🔍 Future Enhancement

You can integrate a coverage service like [Codecov](https://codecov.io/) or [Coveralls](https://coveralls.io/) to generate visual dashboards and track test coverage over time.

# 🐳 Section 5: Dockerization

## ✅ Why Docker?

Docker allows us to package the application and all its dependencies into a standardized unit for deployment — a **container**. This ensures that the app will run reliably in any environment, whether it's a developer's laptop, a CI pipeline, or a production server.

---

## 📝 Dockerfile Overview

The `Dockerfile` in this project defines how the image is built:

```dockerfile
FROM python:3.9-slim

WORKDIR /app

COPY requirements.txt requirements.txt
RUN pip install --upgrade pip setuptools && \
    pip install -r requirements.txt

COPY . .

CMD ["python", "app/app.py"]
```

### Key Instructions:
- `FROM python:3.9-slim`: A minimal base image with Python 3.9.
- `WORKDIR /app`: Sets the working directory in the container.
- `COPY` and `RUN`: Installs dependencies from `requirements.txt`.
- `CMD`: Runs the Flask application when the container starts.

---

## 🛠️ Docker in CI/CD

In the GitHub Actions pipeline (`main.yml`), Docker is used in the `build-and-push` job:

```yaml
- name: Build Docker Image
  run: docker build -t ${{ secrets.DOCKER_IMAGE }} .
```

This builds the image and tags it using your Docker Hub name, pulled securely from GitHub Secrets.

---

## 🚀 Deployment via Docker Hub

After building, the pipeline logs into Docker Hub and pushes the image:

```yaml
- name: Push Image to Docker Hub
  run: docker push ${{ secrets.DOCKER_IMAGE }}
```

This makes the image available for:
- Production deployment
- Use in cloud services like AWS ECS, Azure Container Apps, or GCP Cloud Run
- Local use via `docker pull`

---

## 🔐 Security Notes

- The image is scanned with **Trivy** before being pushed to detect vulnerabilities.
- Credentials are stored securely in `DOCKER_USERNAME`, `DOCKER_PASSWORD`, and `DOCKER_IMAGE` GitHub secrets.
- Using a slim base image minimizes the attack surface.

---

## 🧠 Summary

By using Docker, this project achieves:
- **Environment consistency**
- **Portability**
- **Security scanning integration**
- **Simple and scalable deployment workflows**

# 🔒 Section 6: Trivy Security Scanning

## 🛡️ Why Security Scanning?

Security is a core responsibility in modern DevOps practices. By integrating security scanning into the CI/CD pipeline, you can detect vulnerabilities early and avoid shipping insecure software.

In this project, we use [Trivy](https://github.com/aquasecurity/trivy) — a comprehensive, easy-to-use vulnerability scanner for containers and other artifacts.

---

## 🔍 What Trivy Scans

Trivy scans for:
- **OS-level vulnerabilities** (e.g., in Debian packages)
- **Application dependencies** (e.g., Python packages via `pip`)
- **Secrets** embedded in code or container layers (optional)
- **License violations** (optional)

---

## 🧪 Trivy Markdown Report

Trivy is first run in **human-readable table format**, outputting results to `trivy-results.md`:

```yaml
- name: Run Trivy Security Scan
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: ${{ secrets.DOCKER_IMAGE }}
    format: table
    output: trivy-results.md
    exit-code: 1
    ignore-unfixed: true
    vuln-type: 'os,library'
    severity: 'HIGH,CRITICAL'
```

### ✅ Features:
- Stops the pipeline if any `HIGH` or `CRITICAL` vulnerabilities are found (`exit-code: 1`)
- Filters out known-but-unfixed issues (`ignore-unfixed: true`)
- Artifact `trivy-results.md` is uploaded for inspection

---

## 📈 SARIF Output for GitHub Code Scanning

A second run of Trivy exports the scan as a **SARIF file**, which is uploaded to GitHub’s native **Code Scanning Dashboard**:

```yaml
- name: Run Trivy Security Scan (SARIF)
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: ${{ secrets.DOCKER_IMAGE }}
    format: sarif
    output: trivy-results.sarif
    ignore-unfixed: true
    vuln-type: 'os,library'
    severity: 'HIGH,CRITICAL'

- name: Upload Trivy SARIF Report to GitHub
  uses: github/codeql-action/upload-sarif@v3
  with:
    sarif_file: trivy-results.sarif
```

---

## 📂 Where to Find Results

- **Markdown report**: Downloadable artifact from GitHub Actions run
- **SARIF scan results**: Visible in `Security > Code scanning alerts` tab in the repo

---

## 🧠 Summary

Integrating Trivy ensures that:
- No insecure Docker images are shipped
- You comply with DevSecOps practices
- Auditable reports are created for future reference
- Your project remains visible in GitHub's built-in security UI

This is a production-level security integration that would be welcomed in any professional setting.

# 📦 Section 7: Docker Hub Deployment

## 🚀 Why Use Docker Hub?

Docker Hub is a popular container registry that allows you to store, version, and share Docker images. By pushing your containerized application to Docker Hub, you make it deployable on any environment that supports Docker — from your laptop to production servers.

---

## 🔐 Secure Credential Handling

This project uses **GitHub Secrets** to store Docker Hub credentials:

- `DOCKER_USERNAME`: your Docker Hub username
- `DOCKER_PASSWORD`: a Docker Hub access token (safer than a password)
- `DOCKER_IMAGE`: the full image name including username/repo (e.g., `aedingto/ci-cd-docker-demo`)

These are referenced securely in the workflow:

```yaml
- name: Log in to Docker Hub
  uses: docker/login-action@v3
  with:
    username: ${{ secrets.DOCKER_USERNAME }}
    password: ${{ secrets.DOCKER_PASSWORD }}
```

---

## 🛠️ Pushing to Docker Hub in CI/CD

Once the Docker image is built and scanned, it is pushed to your public/private Docker Hub repository:

```yaml
- name: Push Image to Docker Hub
  run: docker push ${{ secrets.DOCKER_IMAGE }}
```

This step only runs if all prior jobs succeed — ensuring that only clean, secure builds are published.

---

## 🔍 Benefits

- **Availability**: Anyone can `docker pull yourname/ci-cd-docker-demo`
- **Repeatable Deployments**: Same image can be deployed anywhere
- **Versioning**: Tags or digests ensure consistent rollouts
- **Pipeline Automation**: Enables GitOps, cloud deploys, and Kubernetes usage

---

## 📥 Pulling the Image Locally

To test or deploy the image on your own machine:

```bash
docker pull aedingto/ci-cd-docker-demo
docker run -p 5000:5000 aedingto/ci-cd-docker-demo
```

---

## 🧠 Summary

Docker Hub serves as a **distribution layer** for your CI/CD pipeline:
- Push once, deploy anywhere
- Tightly integrated into GitHub Actions
- Secured by secrets and gated by tests + scans

# 📧 Section 8: Email Notification Integration

## 📬 Purpose of Notifications

An effective CI/CD pipeline not only runs tasks but also communicates their outcomes. In this project, email notifications are sent upon completion of each workflow run — whether successful or failed — so that stakeholders can be immediately informed.

This is especially useful for:
- Developers monitoring deployment pipelines
- QA or security engineers reviewing scan results
- Solo developers keeping tabs on automation

---

## 🔧 Email Setup with GitHub Actions

The pipeline uses [`dawidd6/action-send-mail`](https://github.com/dawidd6/action-send-mail), a GitHub Action that sends emails via an SMTP server.

### ✅ Required GitHub Secrets

You’ll need the following secrets configured:
- `EMAIL_USERNAME` – your Gmail address (e.g. `myemail@gmail.com`)
- `EMAIL_PASSWORD` – an [App Password](https://support.google.com/accounts/answer/185833?hl=en) (not your normal Gmail password)

> 🔐 Note: Gmail requires you to enable 2FA and generate an App Password.

---

## 🛠️ Email Notification in Workflow

This step is included at the end of the `build-and-push` job:

```yaml
- name: Send Email Notification
  if: always()
  uses: dawidd6/action-send-mail@v3
  with:
    server_address: smtp.gmail.com
    server_port: 465
    username: ${{ secrets.EMAIL_USERNAME }}
    password: ${{ secrets.EMAIL_PASSWORD }}
    subject: GitHub Actions Pipeline - ${{ job.status }}
    to: ${{ secrets.EMAIL_USERNAME }}
    from: GitHub CI/CD <${{ secrets.EMAIL_USERNAME }}>
    html_body: |
      <h3>CI/CD Pipeline Result</h3>
      <p><strong>Repository:</strong> ${{ github.repository }}</p>
      <p><strong>Status:</strong> ${{ job.status }}</p>
      <p><a href="https://github.com/${{ github.repository }}/actions">View Workflow Logs</a></p>
```

### 🧠 Key Details
- `if: always()` ensures it runs even if the workflow fails
- `html_body` allows formatted emails with links to logs

---

## ✉️ Sample Output

An example email might say:

> **CI/CD Pipeline Result**  
> Repository: `amedingt92/ci-cd-docker-demo`  
> Status: `success`  
> [View Workflow Logs](https://github.com/amedingt92/ci-cd-docker-demo/actions)

---

## 📈 Future Improvements

- Send emails **only on failure** using `if: failure()`
- Add log excerpts or attached reports
- Extend to Slack, Discord, or Teams using webhooks

---

## 🧠 Summary

Email alerts turn your pipeline from passive automation into active communication. This is ideal for solo developers, small teams, or anyone managing long-lived projects.

# 🔐 Section 9: Security & Permissions Configuration

## 🔑 Overview

Security is a top concern in any CI/CD pipeline — not just for your application, but for the pipeline itself. This section outlines how secrets, permissions, and access control are handled safely in this project.

---

## 🔐 GitHub Secrets

All sensitive data is stored using GitHub Actions **Secrets**. These are encrypted environment variables that are not exposed in logs or workflows by default.

### ✅ Secrets Used in This Project

| Secret Name         | Purpose                                         |
|---------------------|-------------------------------------------------|
| `DOCKER_USERNAME`   | Docker Hub login username                       |
| `DOCKER_PASSWORD`   | Docker Hub access token                         |
| `DOCKER_IMAGE`      | Full Docker image name (e.g., user/image-name)  |
| `EMAIL_USERNAME`    | Email address used to send notifications        |
| `EMAIL_PASSWORD`    | App password for SMTP access (not Gmail password) |

These secrets are used via `${{ secrets.SECRET_NAME }}` inside the workflow file.

---

## 🔐 Workflow Permissions

By default, GitHub workflows run with **limited permissions**. This project explicitly sets only the minimum required:

```yaml
permissions:
  contents: read
  security-events: write
```

- `contents: read`: Allows reading the repository contents.
- `security-events: write`: Required to upload SARIF files to GitHub’s **Code Scanning Alerts** dashboard.

This limits unnecessary access and aligns with **principle of least privilege**.

---

## ⚠️ Trivy Security Configuration

Trivy is configured to scan only for:
- OS and Python package vulnerabilities (`vuln-type: os,library`)
- High and critical severity issues (`severity: HIGH,CRITICAL`)
- It skips known-but-unfixed issues (`ignore-unfixed: true`)
- Produces two outputs: Markdown (`.md`) and SARIF (`.sarif`)

This ensures the scan remains fast, relevant, and auditable.

---

## 🔐 Additional Security Practices

- Secrets are **never hardcoded** in the repository.
- The Docker base image is a **slim Python image**, minimizing attack surface.
- The pipeline runs **unit tests and linters before any build or deployment**.

---

## 🧠 Summary

This project integrates security throughout the CI/CD lifecycle:
- Secrets are encrypted and scoped
- GitHub permissions are minimal and specific
- Vulnerability scanning is automated
- Results are both human-readable and machine-reportable

These practices demonstrate a commitment to **DevSecOps standards** and readiness for production workflows.

# 🛠️ Section 10: Suggested Enhancements (TODO)

This project is already well-equipped with professional CI/CD features, but there are several enhancements you can explore to further develop your skills and infrastructure capabilities.

---

## 🔄 CI/CD Pipeline Improvements

### ⏰ 1. Scheduled Scans
Add scheduled workflows (e.g., daily or weekly) to detect new vulnerabilities even if the code hasn’t changed.

```yaml
on:
  schedule:
    - cron: '0 3 * * *'  # Every day at 3 AM UTC
```

---

### 🧪 2. Upload Test Coverage to Codecov
Integrate [Codecov](https://codecov.io) to visualize and track test coverage metrics across commits and PRs.

---

### 🛡️ 3. Add Static Code Analysis
Integrate static analysis tools such as:
- [`bandit`](https://bandit.readthedocs.io/en/latest/) – Python security linting
- [`semgrep`](https://semgrep.dev) – Policy-as-code for app security

---

## 📦 Docker & Deployment Ideas

### 🐳 4. Multi-Stage Docker Build
Optimize image size and security using multi-stage builds to separate build-time and runtime dependencies.

---

### 🚀 5. Deploy to Cloud (Bonus)
Extend the project to deploy using:
- GitHub Actions + AWS ECS / Fargate
- GitHub Actions + GCP Cloud Run
- GitHub Actions + Azure Container Apps

---

## 🔔 Notification Enhancements

### 📩 6. Send Email on Failure Only
Refactor the email step with:

```yaml
if: failure()
```

So notifications are only sent on failed builds.

---

### 📡 7. Slack or Discord Integration
Use webhook-based actions to alert a Slack or Discord channel. Example:
- [`slackapi/slack-github-action`](https://github.com/slackapi/slack-github-action)

---

## 🧠 Learning & Practice Goals

These enhancements serve as a way to:
- Gain confidence with real-world tools
- Explore DevSecOps and cloud-native practices
- Expand your automation portfolio
- Prepare for cloud, SRE, or platform engineering roles

---

## ✅ How to Track TODOs

Create a `TODO.md` or use GitHub Issues + Project Boards to track these enhancements over time. Keep improving and documenting what you learn!

# 🧠 Section 11: Reflection & Key Takeaways

## 🚀 Project Summary

This project began as a simple Flask app but evolved into a **production-grade CI/CD learning experience**. It incorporated real-world best practices across testing, security, automation, and observability.

What started as a "hello world" app became a robust showcase of DevOps and DevSecOps principles — designed, built, and iterated entirely by hand.

---

## 🔍 What I Learned

### ✅ GitHub Actions Workflow Design
- Structuring workflows into modular `jobs` (`test`, `build-and-push`)
- Using conditions like `needs`, `if: always()`, and `github.ref`
- Separating validation, build, and deployment phases

### ✅ Testing & Quality Automation
- Running `pytest` and generating coverage reports
- Automating `flake8` linting for consistent code style enforcement
- Understanding how early pipeline failures gate deployments

### ✅ Docker and CI Integration
- Building Docker images from a `Dockerfile`
- Tagging and pushing to Docker Hub securely
- Using GitHub Secrets for credentials

### ✅ Security Scanning with Trivy
- Scanning containers for OS & library vulnerabilities
- Producing both Markdown reports and SARIF output
- Integrating SARIF with GitHub Code Scanning dashboard

### ✅ Notification & Monitoring
- Sending email alerts via SMTP using GitHub Actions
- Building awareness of CI/CD state through proactive feedback

---

## 🧰 Tools Mastered

- **GitHub Actions**
- **Docker**
- **Trivy**
- **Flake8**
- **Pytest + Coverage**
- **Markdown Artifact Uploads**
- **SARIF Code Scanning Integration**
- **Email via `dawidd6/action-send-mail`**

---

## 🛣️ Next Steps

- Extend to a multi-container system (e.g., API + DB + Redis)
- Add IaC tools like Terraform or Pulumi for environment automation
- Deploy to a real cloud environment
- Wrap project into a portfolio case study or blog post

---

## 🏁 Final Thoughts

This was more than a CI/CD exercise — it was a hands-on **DevOps engineering simulation**. It helped me:

- Strengthen my technical foundation
- Reinforce best practices
- Build confidence as a platform-minded developer

> “The best way to learn is to build.” – This project was proof of that.
