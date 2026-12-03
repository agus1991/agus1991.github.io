---
title: "Building a Personal Website with AngularJS: A Practitioner's Guide, Client-Side MVC Architecture, and Critical Reflections in the Modern Era"
description: "A practical guide to building a Single Page Application (SPA) personal portfolio website using AngularJS 1.8 with zero build steps: implementing $scope, ngRoute, $http, form validation, and critical SEO trade-offs."
pubDate: 2026-12-04
updatedDate: 2026-12-04
category: "Tutorials"
tags:
  - AngularJS
  - Frontend Development
  - Tutorials
  - JavaScript
  - Single Page Application
  - Web Architecture
featured: false
draft: false
cover: "/images/articles/website-pribadi-angularjs.svg"
coverAlt: "Client-side MVC architecture diagram and AngularJS 1.8 code for building a zero-build personal portfolio website"
seoTitle: "Building a Personal Website with AngularJS: A Practitioner's Guide — MAS-AGUS"
seoDescription: "Learn how to build a personal portfolio website using AngularJS (1.x): project structure, ngRoute SPA, $http JSON loading, reactive forms, and critical SEO reflections."
focusKeyword: "Build Personal Website with AngularJS"
lang: "en"
translationSlug: "tutorial-membuat-website-pribadi-dengan-angularjs"
---

> **Practitioner Guide & Architectural Reflection (Model 2)**  
> **Author:** Agus Sifaunajah (MAS-AGUS)  
> **Core Focus:** Client-Side MVC Engineering, AngularJS 1.8, SPA Routing (`ngRoute`), Two-Way Data Binding, and Technology Trade-Off Analysis.

---

## Why Still Explore AngularJS Amid Modern Framework Dominance?

Inside university web programming laboratories and during thesis consultations with final-year students, one critical question inevitably surfaces whenever I mention **AngularJS (version 1.x)**: *"Didn't Google officially end support (End of Life) for AngularJS back in December 2021? Why should we still learn how to build a website using AngularJS?"*

As both an academic and an information systems practitioner, I always answer with objective technical candor: **for new large-scale commercial software or public content portals chasing top Google SEO rankings, you should not start with AngularJS 1.x—choose modern Angular, Vue, or Jamstack architectures instead**. I have analyzed that architectural transition thoroughly in [The Evolution of Angular Framework: From AngularJS to Modern Enterprise](/en/blog/evolution-of-angular-framework-from-angularjs-to-modern-enterprise).

Nevertheless, there are **three compelling pedagogical and pragmatic reasons** why building a personal website with AngularJS remains an insightful engineering exercise:
1. **Zero Build-Step Friction**: Unlike modern frontend toolchains requiring Node.js, npm, Vite, or hundreds of megabytes of `node_modules`, AngularJS drops straight into a standard HTML file via a single `<script>` CDN tag.
2. **A Transparent Client-Side MVC Laboratory**: Students immediately witness how the *Model-View-Controller* pattern operates directly inside the browser—spanning `$scope`, declarative directives (`ng-repeat`, `ng-model`), and dependency-injected services (`$http`). Internalizing these foundational concepts is vastly more valuable than copy-pasting modern syntax from AI prompts, as I emphasize in [Teaching in the Shadow of AI: Challenges for IT Educators](/en/blog/challenges-for-it-educators-in-the-age-of-artificial-intelligence).
3. **Legacy System Maintenance**: Many municipal intranet dashboards, campus administrative portals, and internal business tools still run on AngularJS 1.x and require engineers who understand its `$digest` lifecycle.

In this practitioner guide, I will walk you through constructing a clean, modular **Personal Portfolio & Academic Website** powered by AngularJS 1.8 that runs immediately on any local web server (Laragon, XAMPP, or VS Code Live Server).

---

## Single Page Application (SPA) Architecture for a Personal Website

Before writing code, examine how AngularJS orchestrates view transitions without triggering full-page browser reloads:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│             ANGULARJS (1.8 SPA) PERSONAL WEBSITE ARCHITECTURE               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  [index.html (App Shell)] ──> Loads angular.min.js + angular-route.min.js   │
│         │                                                                   │
│         ├── Route #/          ──> [views/home.html]     (HomeController)    │
│         ├── Route #/projects  ──> [views/projects.html] (ProjectsController)│
│         └── Route #/contact   ──> [views/contact.html]  (ContactController) │
│                                         │                                   │
│                                         ▼ $http.get('data/portfolio.json')  │
│                                 [data/portfolio.json]                       │
│                                 (Decoupled JSON Data Store)                 │
└─────────────────────────────────────────────────────────────────────────────┘
```

By isolating profile and project records inside `data/portfolio.json`, you never have to edit HTML templates whenever you add a new project or publication.

---

## Step 1: Organizing the Project Directory

Create a new folder in your local web server root (for example, `personal-site-angularjs`) with the following structure:

```text
personal-site-angularjs/
├── index.html
├── css/
│   └── style.css
├── data/
│   └── portfolio.json
├── js/
│   └── app.js
└── views/
    ├── home.html
    ├── projects.html
    └── contact.html
```

---

## Step 2: Creating the Structured Data Store (`data/portfolio.json`)

Sound software engineering separates the data layer (*Model*) from the presentation layer (*View*). Create `data/portfolio.json`:

```json
{
  "profile": {
    "name": "Agus Sifaunajah",
    "title": "Information Systems Academic & Enterprise Architect",
    "bio": "Information Systems lecturer and software practitioner focused on e-government (SPBE) governance, RESTful API architectures, and resilient network infrastructure.",
    "email": "agus.syifa@unwaha.ac.id",
    "location": "Jombang, East Java"
  },
  "projects": [
    {
      "id": 1,
      "title": "Multi-School Educational Foundation Payment Platform",
      "category": "Laravel & MySQL",
      "year": 2026,
      "summary": "Single-database multi-tenant architecture featuring Eloquent Global Scopes, ACID transactions, and RESTful API integration."
    },
    {
      "id": 2,
      "title": "SPBE Public Sector Interoperability Gateway",
      "category": "REST API",
      "year": 2024,
      "summary": "Distributed JSON & JWT data exchange middleware eliminating redundant manual entry across municipal government agencies."
    },
    {
      "id": 3,
      "title": "Redundant Multi-WAN Campus Network Backbone",
      "category": "MikroTik",
      "year": 2025,
      "summary": "Policy-based routing, automated failover, and encrypted WireGuard tunnels across campus buildings on RouterOS v7."
    }
  ]
}
```

---

## Step 3: Building the Application Shell (`index.html`)

Create `index.html`. Note the two core directives: `ng-app="personalSiteApp"` which bootstraps AngularJS over the document, and `<div ng-view></div>` which acts as the dynamic viewport where route templates are injected:

```html
<!DOCTYPE html>
<html lang="en" ng-app="personalSiteApp">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Personal Website — AngularJS SPA</title>
  <link rel="stylesheet" href="css/style.css" />

  <!-- AngularJS 1.8.3 & ngRoute via CDN (Zero Build-Step) -->
  <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.min.js"></script>
  <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-route.min.js"></script>
</head>
<body>
  <header class="navbar">
    <div class="container nav-inner">
      <a href="#!/" class="brand">MAS-AGUS</a>
      <nav class="nav-links">
        <a href="#!/">Home</a>
        <a href="#!/projects">Projects</a>
        <a href="#!/contact">Contact</a>
      </nav>
    </div>
  </header>

  <main class="container main-content">
    <!-- Dynamic route views are injected here -->
    <div ng-view></div>
  </main>

  <footer class="footer">
    <div class="container">
      <p>&copy; 2026 Personal Website • Built with AngularJS 1.8</p>
    </div>
  </footer>

  <script src="js/app.js"></script>
</body>
</html>
```

Add clean, responsive styling in `css/style.css`:

```css
* { box-sizing: border-box; margin: 0; padding: 0; }
body { font-family: system-ui, -apple-system, sans-serif; background: #f8fafc; color: #1e293b; line-height: 1.6; }
.container { max-width: 900px; margin: 0 auto; padding: 0 20px; }
.navbar { background: #0f172a; color: #f8fafc; padding: 16px 0; }
.nav-inner { display: flex; justify-content: space-between; align-items: center; }
.brand { font-weight: 800; font-size: 1.2rem; color: #fb7185; text-decoration: none; }
.nav-links a { color: #cbd5e1; text-decoration: none; margin-left: 20px; font-weight: 500; }
.nav-links a:hover { color: #ffffff; }
.main-content { padding: 40px 20px; min-height: 75vh; }
.card { background: #ffffff; border: 1px solid #e2e8f0; border-radius: 10px; padding: 20px; margin-bottom: 16px; }
.badge { display: inline-block; background: #ffe4e6; color: #be123c; font-size: 0.75rem; font-weight: 700; padding: 3px 10px; border-radius: 999px; }
.input-field { width: 100%; padding: 10px 12px; border: 1px solid #cbd5e1; border-radius: 8px; margin-bottom: 12px; font-size: 1rem; }
.btn { background: #e11d48; color: #ffffff; border: none; padding: 10px 18px; border-radius: 8px; cursor: pointer; font-weight: 600; }
.btn:disabled { background: #94a3b8; cursor: not-allowed; }
.footer { text-align: center; padding: 24px 0; color: #64748b; font-size: 0.9rem; border-top: 1px solid #e2e8f0; }
```

---

## Step 4: Configuring the Module, Routes, & Controllers (`js/app.js`)

Now we wire the application logic in `js/app.js`. Notice AngularJS's signature *Dependency Injection* injecting `$routeProvider`, `$scope`, and `$http` cleanly into each Controller:

```javascript
// js/app.js
var app = angular.module('personalSiteApp', ['ngRoute']);

// 1. SPA Route Configuration
app.config(['$routeProvider', function ($routeProvider) {
  $routeProvider
    .when('/', {
      templateUrl: 'views/home.html',
      controller: 'HomeController'
    })
    .when('/projects', {
      templateUrl: 'views/projects.html',
      controller: 'ProjectsController'
    })
    .when('/contact', {
      templateUrl: 'views/contact.html',
      controller: 'ContactController'
    })
    .otherwise({
      redirectTo: '/'
    });
}]);

// 2. Centralized Data Factory (Prevents duplicate $http requests)
app.factory('PortfolioService', ['$http', function ($http) {
  var cachedData = null;

  return {
    getData: function () {
      if (cachedData) {
        return Promise.resolve(cachedData);
      }
      return $http.get('data/portfolio.json').then(function (response) {
        cachedData = response.data;
        return cachedData;
      });
    }
  };
}]);

// 3. Home Controller
app.controller('HomeController', ['$scope', 'PortfolioService', function ($scope, PortfolioService) {
  $scope.profile = {};
  $scope.loading = true;

  PortfolioService.getData().then(function (data) {
    $scope.profile = data.profile;
    $scope.loading = false;
    $scope.$applyAsync();
  });
}]);

// 4. Projects Controller with Live Search
app.controller('ProjectsController', ['$scope', 'PortfolioService', function ($scope, PortfolioService) {
  $scope.projects = [];
  $scope.searchQuery = '';
  $scope.selectedCategory = '';

  PortfolioService.getData().then(function (data) {
    $scope.projects = data.projects;
    $scope.$applyAsync();
  });
}]);

// 5. Contact Form Controller with Reactive Validation
app.controller('ContactController', ['$scope', function ($scope) {
  $scope.form = { name: '', email: '', message: '' };
  $scope.submitted = false;

  $scope.sendMessage = function (isValid) {
    if (!isValid) return;
    $scope.submitted = true;
    // In production, POST this payload to a backend REST API endpoint
    console.log('Message submitted:', $scope.form);
  };
}]);
```

Notice the `PortfolioService` Factory pattern: caching `cachedData` in memory ensures navigating back and forth between Home and Projects never triggers redundant HTTP round-trips.

---

## Step 5: Creating the View Templates (`views/*.html`)

Create the three partial views inside the `views/` folder. Notice how `ng-model` and `filter` deliver instant project filtering without writing a single manual DOM event listener:

### A. `views/home.html`
```html
<section class="card">
  <p ng-if="loading">Loading profile...</p>
  <div ng-if="!loading">
    <span class="badge">{{ profile.location }}</span>
    <h1 style="margin: 12px 0 6px;">{{ profile.name }}</h1>
    <h3 style="color: #475569; font-weight: 500; margin-bottom: 14px;">{{ profile.title }}</h3>
    <p>{{ profile.bio }}</p>
    <div style="margin-top: 20px;">
      <a href="#!/projects" class="btn" style="text-decoration: none;">Explore Project Portfolio</a>
    </div>
  </div>
</section>
```

### B. `views/projects.html`
```html
<section>
  <h2 style="margin-bottom: 16px;">Selected Portfolio &amp; Research</h2>

  <!-- Two-Way Data Binding for Instant Search & Filtering -->
  <div class="card">
    <input
      type="text"
      class="input-field"
      ng-model="searchQuery"
      placeholder="Search projects by title or technology..."
    />
    <select class="input-field" ng-model="selectedCategory" style="margin-bottom: 0;">
      <option value="">All Categories</option>
      <option value="Laravel &amp; MySQL">Laravel &amp; MySQL</option>
      <option value="REST API">REST API</option>
      <option value="MikroTik">MikroTik</option>
    </select>
  </div>

  <!-- Dual-Filtered Project Loop -->
  <div
    class="card"
    ng-repeat="p in projects | filter:searchQuery | filter:{category: selectedCategory}"
  >
    <span class="badge">{{ p.category }} • {{ p.year }}</span>
    <h3 style="margin: 10px 0 6px;">{{ p.title }}</h3>
    <p style="color: #475569;">{{ p.summary }}</p>
  </div>
</section>
```

### C. `views/contact.html`
```html
<section class="card">
  <h2 style="margin-bottom: 12px;">Contact Me</h2>

  <div ng-if="submitted" style="background: #dcfce7; color: #166534; padding: 14px; border-radius: 8px;">
    Thank you, <strong>{{ form.name }}</strong>! Your message has been recorded.
  </div>

  <form name="contactForm" ng-submit="sendMessage(contactForm.$valid)" ng-if="!submitted" novalidate>
    <label>Full Name</label>
    <input type="text" name="name" class="input-field" ng-model="form.name" required />

    <label>Email Address</label>
    <input type="email" name="email" class="input-field" ng-model="form.email" required />

    <label>Message</label>
    <textarea name="message" rows="4" class="input-field" ng-model="form.message" required></textarea>

    <button type="submit" class="btn" ng-disabled="contactForm.$invalid">
      Send Message
    </button>
  </form>
</section>
```

---

## Critical Practitioner Notes: XSS Security and the SEO Dilemma

Once your site runs smoothly on your local HTTP server (remember: access it via `http://localhost/...`, **not** `file:///` because browsers block local `$http.get` calls under CORS rules), two engineering realities deserve careful reflection:

### 1. Client-Side Security Hygiene (*Strict Contextual Escaping*)
By default, AngularJS `{{ expression }}` bindings automatically escape HTML, neutralizing basic script injection. However, as I emphasized in [Facing the Cyber Storm: Critical Reflections on Digital Infrastructure](/en/blog/facing-the-cyber-storm-critical-reflections-on-digital-infrastructure), never bypass `$sce.trustAsHtml()` to render unsanitized user input. Furthermore, because AngularJS 1.x no longer receives official security patches (*EOL*), avoid deploying it for sensitive financial transactions or public authentication portals without modern security layers.

### 2. The SEO & AdSense Reality for Personal Websites
This is where many early-career developers stumble. AngularJS operates via **Client-Side Rendering (CSR)**: the server delivers an empty `<div ng-view></div>` shell, and browser JavaScript subsequently fetches `portfolio.json` to assemble the page.

The architectural consequences:
* **Initial Load Latency**: Low-end mobile devices must download and parse `angular.min.js` before any text becomes visible.
* **Search Engine Indexing Risks**: For a personal website focused on technical blogging, organic Google search traffic, and AdSense monetization, pure CSR trails far behind **Static Site Generation (SSG)** which emits complete HTML at build time—the exact reason the **MAS-AGUS Knowledge Hub** is engineered atop [Jamstack and Astro Architecture](/en/blog/optimizing-modern-web-performance-with-jamstack-and-astro).

---

## Conclusion: From Declarative Experiment to Architectural Maturity

Building a personal website with AngularJS is a rewarding intellectual exercise. In fewer than a hundred lines of code—and zero compiler configuration—you witness the elegance of *Two-Way Data Binding*, *Controller-Service* decoupling, and responsive *Single Page Application* routing.

Use this hands-on AngularJS prototype as a stepping stone to appreciate why web engineering evolved toward modern paradigms—whether toward strict TypeScript enterprise systems in modern Angular, lightweight reactivity in Vue, or zero-JavaScript static HTML performance in Astro.

---

## References & Related Resources

1. **AngularJS Legacy API Documentation**: Official archive covering directives, `$scope`, and `ngRoute` at [AngularJS Documentation](https://docs.angularjs.org/api).
2. **Relevant Articles in the MAS-AGUS Knowledge Hub**:
   - Understanding the historical rewrite from AngularJS to modern Angular: [The Evolution of Angular Framework: From AngularJS to Modern Enterprise](/en/blog/evolution-of-angular-framework-from-angularjs-to-modern-enterprise).
   - Why modern blogs and content sites thrive on SSG: [Optimizing Modern Web Performance with Jamstack and Astro](/en/blog/optimizing-modern-web-performance-with-jamstack-and-astro).
   - Reactive frontend framework inspired by AngularJS directives: [The Evolution of Vue.js Framework: From Experiment to Modern Standard](/en/blog/evolution-of-vuejs-from-reactive-experiment-to-modern-frontend-standard).
   - Computing pedagogy in the AI era: [Teaching in the Shadow of AI: Challenges for IT Educators](/en/blog/challenges-for-it-educators-in-the-age-of-artificial-intelligence).
