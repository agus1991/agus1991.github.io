---
title: "Beginner's Guide to CI/CD with GitHub Actions: Automating CodeIgniter 4 Deployment to Shared Hosting via FTP"
description: "A step-by-step beginner's guide to CI/CD using GitHub Actions for CodeIgniter 4 projects deployed to shared hosting via FTP (lftp), featuring a line-by-line breakdown of deploy.yml."
pubDate: 2026-12-20
updatedDate: 2026-12-20
category: "Software Engineering"
tags:
  - CI/CD
  - GitHub Actions
  - CodeIgniter 4
  - Shared Hosting
  - FTP
  - PHP 8.3
  - DevOps
featured: false
draft: false
cover: "/images/articles/cicd-github-codeigniter4-ftp.svg"
coverAlt: "CI/CD GitHub Actions pipeline diagram for CodeIgniter 4 deployment to Shared Hosting via lftp mirror"
seoTitle: "CI/CD GitHub Actions for CodeIgniter 4 to Shared Hosting FTP — MAS-AGUS"
seoDescription: "Learn how to automate CodeIgniter 4 deployments to shared hosting via FTP (lftp) using GitHub Actions. Includes complete deploy.yml and beginner explanations."
focusKeyword: "CI/CD GitHub Actions CodeIgniter 4 FTP"
lang: "en"
translationSlug: "cicd-github-actions-codeigniter-4-deploy-shared-hosting-ftp"
---

> **Practitioner Column, Structured Tutorial & DevOps Primer (Model 2)**  
> **Author:** Agus Sifaunajah (MAS-AGUS)  
> **Core Focus:** Understanding *Continuous Integration / Continuous Deployment (CI/CD)*, Secure CodeIgniter 4 Directory Separation on Shared Hosting, *GitHub Secrets* Setup, and a Line-by-Line Breakdown of `deploy.yml` with `lftp`.

---

## Why Beginners Need CI/CD (Even on Shared Hosting)

In web programming classes and student project mentoring, I still frequently see the classic manual workflow: every time a developer fixes a bug or adds a feature locally, they open FileZilla, hunt down the modified folders, and drag-and-drop files manually onto shared hosting.

That manual habit carries three major risks:
1. **Human Error**: Forgetting to upload a modified file, or accidentally uploading sensitive files such as `.env`, `.git/`, or `tests/` into a public web directory.
2. **Local Vendor Bottlenecks**: Uploading thousands of tiny files inside `vendor/` over a residential internet connection is slow and prone to mid-transfer drops.
3. **Inconsistent Releases**: It becomes difficult to verify whether the code running on the live server actually matches the latest commit in GitHub.

This is where **CI/CD (*Continuous Integration / Continuous Deployment*)** solves the problem. With **GitHub Actions**, a simple `git push` triggers a temporary cloud runner that checks out your code, installs clean production Composer dependencies, rewrites paths for shared hosting, and syncs only changed files via FTP.

---

## Understanding CodeIgniter 4 Folder Separation on Shared Hosting

Before dissecting the YAML workflow, beginners need to understand one critical security practice. A standard CodeIgniter 4 project looks like this locally:

```text
local-project/
├── app/
├── public/          <-- Only this folder should be web-accessible
│   └── index.php
├── system/
├── writable/
├── vendor/
└── .env
```

Uploading the entire project directly into `public_html/` exposes internal directories if `.htaccess` rules ever fail. The recommended *shared hosting* layout **places the application core outside `public_html`** (in this example, inside a folder named `audit_news`) and puts only the contents of `public/` inside `public_html/`:

```text
/home/hosting-user/
├── audit_news/      <-- Holds app/, system/, vendor/, writable/, .env (PROTECTED)
└── public_html/     <-- Holds public/ contents: index.php, css/, js/ (PUBLIC)
```

Because `index.php` now lives inside `public_html/` instead of `public/`, it needs to know that `app/` resides at `../audit_news/app/Config/Paths.php`. Our `deploy.yml` script automates that path adjustment on every build.

---

## Prerequisite: Configuring *GitHub Secrets*

Never hardcode FTP usernames, passwords, or server hostnames inside `deploy.yml`, because the workflow file is committed to your Git repository.

In your GitHub repository, navigate to **Settings → Secrets and variables → Actions → New repository secret**, and add these four secrets:

| Secret Name | Example / Purpose |
| :--- | :--- |
| `FTP_SERVER` | Your hosting provider's FTP hostname or IP (e.g., `ftp.yourdomain.com`). |
| `FTP_USERNAME` | FTP account username with access to the hosting root directory. |
| `FTP_PASSWORD` | Password for the FTP account. |
| `FTP_PORT` | FTP port number (e.g., `21` or `2121`; defaults to `2121` if left unset). |

---

## Complete `.github/workflows/deploy.yml`

Create a `.github/workflows/` directory inside your CodeIgniter 4 project and save the following as `deploy.yml`:

```yaml
name: CI -> Deploy to My website in shared hosting
on:
  push:
    branches: [ main, development ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.3'
          extensions: intl, mbstring, mysqli

      - name: Install Composer dependencies
        run: composer install --no-dev --optimize-autoloader --no-interaction

      - name: Adjust public/index.php path for shared hosting
        run: |
          sed -i "s|../app/Config/Paths.php|../audit_news/app/Config/Paths.php|g" public/index.php

      - name: Upload to server via FTP (lftp)
        env:
          FTP_SERVER: ${{ secrets.FTP_SERVER }}
          FTP_USERNAME: ${{ secrets.FTP_USERNAME }}
          FTP_PASSWORD: ${{ secrets.FTP_PASSWORD }}
          FTP_PORT: ${{ secrets.FTP_PORT }}
        run: |
          sudo apt-get update && sudo apt-get install -y lftp
          PORT="${FTP_PORT:-2121}"
          lftp -u "$FTP_USERNAME","$FTP_PASSWORD" -p "$PORT" "$FTP_SERVER" << 'EOF'
          set dns:order "inet inet6"
          set ftp:ssl-allow false
          set ftp:passive-mode true
          set ftp:fix-pasv-address true
          set net:max-retries 5
          set net:reconnect-interval-base 3
          set net:timeout 30
          mkdir -p audit_news
          mkdir -p public_html
          mirror -R --parallel=1 --only-newer --verbose \
            --exclude ^\.git \
            --exclude ^\.github \
            --exclude ^public/ \
            --exclude ^tests/ \
            --exclude ^build/ \
            --exclude ^builds$ \
            --exclude \.ps1$ \
            --exclude \.bat$ \
            --exclude \.log$ \
            --exclude \.md$ \
            --exclude \.txt$ \
            --exclude ^phpunit\.dist\.xml$ \
            --exclude ^env$ \
            ./ ./audit_news
          mirror -R --parallel=1 --only-newer --verbose \
            ./public ./public_html
          bye
          EOF
```

---

## Line-by-Line Breakdown for Beginners

Let's unpack every single section so you understand exactly what happens behind the scenes.

### 1. Workflow Name and Triggers

```yaml
name: CI -> Deploy to My website in shared hosting
on:
  push:
    branches: [ main, development ]
```

* **`name`**: The human-readable title shown in GitHub's **Actions** tab.
* **`on: push: branches: [ main, development ]`**: Defines *when* the automation runs. Every `git push` to either `main` or `development` triggers this pipeline automatically.

### 2. Defining the Cloud Runner

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
```

* **`jobs: build`**: Declares a job named `build`.
* **`runs-on: ubuntu-latest`**: GitHub spins up a fresh, temporary Ubuntu Linux virtual machine in the cloud to execute the steps below, then destroys it once finished.

### 3. Checking Out Code & Setting Up PHP 8.3

```yaml
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.3'
          extensions: intl, mbstring, mysqli
```

* **`actions/checkout@v4`**: Downloads your repository's source code into the Ubuntu runner.
* **`shivammathur/setup-php@v2`**: Installs PHP **8.3** along with the three core extensions required by CodeIgniter 4:
  * `intl`: Internationalization, date, and number formatting.
  * `mbstring`: Multibyte UTF-8 string handling.
  * `mysqli`: MySQL/MariaDB database driver.

### 4. Installing Production Composer Dependencies

```yaml
      - name: Install Composer dependencies
        run: composer install --no-dev --optimize-autoloader --no-interaction
```

Because `vendor/` is typically excluded from Git via `.gitignore`, the CI runner builds it cleanly with three flags:
* **`--no-dev`**: Skips development-only packages (like PHPUnit or Faker), keeping the deployment lean and secure.
* **`--optimize-autoloader`**: Generates an optimized classmap so PHP resolves classes faster in production.
* **`--no-interaction`**: Prevents Composer from pausing for interactive prompts.

### 5. Rewriting `public/index.php` for Shared Hosting

```yaml
      - name: Adjust public/index.php path for shared hosting
        run: |
          sed -i "s|../app/Config/Paths.php|../audit_news/app/Config/Paths.php|g" public/index.php
```

This single line keeps your local development workflow clean:
* The Linux **`sed -i`** command performs an in-place find-and-replace inside `public/index.php`, updating `../app/Config/Paths.php` to `../audit_news/app/Config/Paths.php`.
* Your local code and Git repository remain standard (`php spark serve` continues to work out of the box), while the deployed copy seamlessly points to `audit_news/`.

### 6. Uploading via `lftp`: Every Flag Explained

```yaml
      - name: Upload to server via FTP (lftp)
        env:
          FTP_SERVER: ${{ secrets.FTP_SERVER }}
          FTP_USERNAME: ${{ secrets.FTP_USERNAME }}
          FTP_PASSWORD: ${{ secrets.FTP_PASSWORD }}
          FTP_PORT: ${{ secrets.FTP_PORT }}
```

The `env:` block injects your *GitHub Secrets* safely into the shell environment (GitHub automatically masks secret values in logs).

Inside `run: |`:

1. **`sudo apt-get update && sudo apt-get install -y lftp`**: Installs `lftp`, a resilient command-line FTP client built for reliable mirroring.
2. **`PORT="${FTP_PORT:-2121}"`**: Uses `FTP_PORT` if set, or falls back to `2121`.
3. **`lftp` Connection Settings**:
   * `set dns:order "inet inet6"`: Prioritizes IPv4 to avoid IPv6 DNS timeout delays on shared hosting.
   * `set ftp:ssl-allow false`: Disables TLS negotiation (useful when shared hosts use self-signed certificates that strict clients reject; switch to `true` if your host supports valid FTPS).
   * `set ftp:passive-mode true` & `set ftp:fix-pasv-address true`: Enables passive FTP and corrects private NAT IP responses so data connections are not dropped by firewalls (related to stateful firewall behavior discussed in [Network Firewalls: Stateful Inspection, NGFW, and Future Zero Trust](/en/blog/network-firewalls-stateful-inspection-ngfw-and-future-zero-trust)).
   * `set net:max-retries 5`, `reconnect-interval-base 3`, `timeout 30`: Configures automatic retries for transient network hiccups.
4. **Creating Target Directories**:
   * `mkdir -p audit_news` and `mkdir -p public_html` ensure both destination folders exist without failing if they are already present.
5. **First `mirror` (Core Application to `audit_news`)**:
   * `mirror -R`: Reverse mirror — syncs from **local (GitHub runner)** to **remote (FTP server)**.
   * `--parallel=1`: Transfers one file at a time so shared hosting connection limits are respected.
   * `--only-newer`: Uploads only new or modified files, making subsequent deployments much faster.
   * `--verbose`: Prints transferred files to the Actions log for easy debugging.
   * **`--exclude` Rules**: Keeps non-production files off your live server:
     * `^\.git` and `^\.github`: Git history and CI workflows.
     * `^public/`: Excluded here because `public/` is mirrored separately into `public_html`.
     * `^tests/`, `^build/`, `^builds$`, `^phpunit\.dist\.xml$`: Test suites and local build artifacts.
     * `\.ps1$`, `\.bat$`, `\.log$`, `\.md$`, `\.txt$`: Windows scripts, logs, and documentation files.
     * `^env$`: CodeIgniter's sample `env` template so production settings are never overwritten.
6. **Second `mirror` (`./public ./public_html`)**:
   * Syncs the contents of `public/` (including the rewritten `index.php`, `.htaccess`, CSS, JS, and images) into `public_html/`.
7. **`bye`**: Cleanly closes the FTP session.

---

## Essential First-Time Deployment Checklist

Before testing your first automated push:
* **Create `.env` Manually on the Server**: Since `^env$` is excluded, create `audit_news/.env` once via your hosting File Manager (set `CI_ENVIRONMENT = production` and your live database credentials).
* **Verify `writable/` Permissions**: Confirm that `audit_news/writable/` (including `cache`, `logs`, and `session`) has `755` or `775` permissions so CodeIgniter 4 can write sessions and logs without errors.

With this `deploy.yml` pipeline in place, every `git push` builds clean production dependencies and deploys your CodeIgniter 4 application to shared hosting in minutes—eliminating manual FTP guesswork.
