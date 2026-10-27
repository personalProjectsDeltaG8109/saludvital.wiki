<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=800&size=34&duration=2600&pause=900&color=13B8B0&center=true&vCenter=true&width=650&lines=SALUDVITAL;Healthcare+Management+Platform;Technology+for+better+care" alt="SaludVital animated title" />

### 💠 Connecting patients, healthcare professionals, and administrators in one place

<p>
  <img src="https://img.shields.io/badge/Project-SaludVital-123B73?style=for-the-badge" alt="Project SaludVital" />
  <img src="https://img.shields.io/badge/Focus-Healthcare-168DE2?style=for-the-badge" alt="Healthcare" />
  <img src="https://img.shields.io/badge/Design-Responsive-13B8B0?style=for-the-badge" alt="Responsive design" />
</p>

**Organization · Accessibility · Security · User Experience**

---

</div>

## ✨ ABOUT THE PROJECT

**SaludVital** is a platform designed to organize and simplify processes related to healthcare services. Its goal is to provide a clear and consistent experience for the different user roles interacting with the system.

> 🎯 **Goal:** centralize the platform's available features in an intuitive interface that adapts to different devices and is built on a maintainable technical foundation.

### 🧭 PROJECT PRINCIPLES

| Principle | Focus |
| --- | --- |
| 🩺 People-centered care | Clear workflows for patients and healthcare professionals. |
| 🔐 Security | Controlled access and information protection. |
| 📱 Responsive design | An interface for mobile devices, tablets, laptops, and desktops. |
| 🧩 Maintainability | Organized code and clearly defined responsibilities. |
| ✅ Quality | Validation, testing, and continuous review. |

## 👥 USER ROLES

> Specific modules and permissions should remain aligned with the features implemented in the project codebase.

<details>
<summary><strong>🧑‍⚕️ Patient</strong></summary>

An area where patients can review information and use the features enabled for their role.

</details>

<details>
<summary><strong>🩺 Healthcare Professional</strong></summary>

An area for healthcare professionals to access the professional features available in the application, according to their assigned permissions.

</details>

<details>
<summary><strong>🛡️ Administrator</strong></summary>

An area for managing and monitoring the administrative resources and processes enabled in the platform.

</details>

## 🗂️ PROJECT DOCUMENTATION

Use this section as the Wiki index. **Update the page names or create the corresponding pages** so that each link points to existing documentation.

### 📌 Planning & Product

- [📖 User Stories](User-Stories)
- [🧭 System Requirements](System-Requirements)
- [🗺️ Project Scope & Modules](Project-Scope)

### 🧑‍🤝‍🧑 Functional Modules

- [🧑‍⚕️ Patient Module](Patient-Module)
- [🩺 Healthcare Professional Module](Doctor-Module)
- [🛡️ Administration Module](Administrator-Module)

### 🏗️ Technical Documentation

- [🏛️ System Architecture](System-Architecture)
- [🗃️ Database Model](Database-Model)
- [🔌 API & Endpoints](API-Documentation)
- [🔐 Authentication & Authorization](Authentication-and-Authorization)

### 🧪 Development & Quality

- [⚙️ Development Setup](Development-Setup)
- [🧪 Testing Strategy](Testing-Strategy)
- [🌿 Git Workflow](Git-Workflow)
- [🚀 Deployment](Deployment)

## 🧰 TECHNOLOGY STACK

> Confirm the actual versions and dependencies in `package.json` and the repository configuration files.

| Technology | Purpose |
| --- | --- |
| ![Node.js](https://img.shields.io/badge/Node.js-Runtime-339933?logo=nodedotjs&logoColor=white) | Server-side JavaScript runtime. |
| ![Express](https://img.shields.io/badge/Express-Backend-000000?logo=express&logoColor=white) | Server routing and application logic. |
| ![Pug](https://img.shields.io/badge/Pug-Templates-A86454?logo=pug&logoColor=white) | View templates. |
| ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-Styles-06B6D4?logo=tailwindcss&logoColor=white) | User interface styling. |
| ![Sequelize](https://img.shields.io/badge/Sequelize-ORM-52B0E7?logo=sequelize&logoColor=white) | Data access and modeling. |
| ![Jest](https://img.shields.io/badge/Jest-Testing-C21325?logo=jest&logoColor=white) | Automated testing. |
| ![ESLint](https://img.shields.io/badge/ESLint-Linting-4B32C3?logo=eslint&logoColor=white) | Static code analysis. |
| ![Prettier](https://img.shields.io/badge/Prettier-Formatting-F7B93E?logo=prettier&logoColor=black) | Consistent code formatting. |

## 🏛️ ARCHITECTURE OVERVIEW

The application should maintain a clear separation of responsibilities:

```text
┌─────────────────────────────┐
│       User Interface        │
│       Pug + Tailwind CSS    │
└──────────────┬──────────────┘
               │ HTTP
┌──────────────▼──────────────┐
│       Express Server        │
│ Routes · Middleware · Logic │
└──────────────┬──────────────┘
               │
┌──────────────▼──────────────┐
│       Data Access Layer     │
│          Sequelize          │
└──────────────┬──────────────┘
               │
┌──────────────▼──────────────┐
│           Database          │
└─────────────────────────────┘
```

**Implementation guideline:** reuse existing models, services, routes, and components. Avoid duplicating logic or assuming that endpoints exist when they have not yet been implemented.

## 🎨 VISUAL IDENTITY

SaludVital uses a color palette focused on trust, clarity, and well-being.

| Color | Hex Code | Suggested Use |
| --- | --- | --- |
| <img src="https://singlecolorimage.com/get/123B73/24x24" alt="Primary blue" /> Primary Blue | `#123B73` | Headings and primary elements |
| <img src="https://singlecolorimage.com/get/168DE2/24x24" alt="Secondary blue" /> Secondary Blue | `#168DE2` | Actions and links |
| <img src="https://singlecolorimage.com/get/13B8B0/24x24" alt="Teal" /> Teal | `#13B8B0` | Details and visual accents |
| <img src="https://singlecolorimage.com/get/36A96B/24x24" alt="Wellness green" /> Wellness Green | `#36A96B` | Positive states |
| <img src="https://singlecolorimage.com/get/FFFFFF/24x24" alt="White" /> White | `#FFFFFF` | Backgrounds and clean layouts |

### 📐 UI GUIDELINES

- Design for mobile first, then adapt progressively to larger screens.
- Maintain a clear visual hierarchy and consistent navigation.
- Provide loading, empty, success, and error states where appropriate.
- Use accessible labels and messages with sufficient contrast.
- Avoid displaying unnecessary sensitive information.

## 🔐 SECURITY & PRIVACY

Security should be integrated into every module rather than treated as a visual detail.

- Restrict pages and endpoints according to authentication and user roles.
- Validate data on the server and in the interface where appropriate.
- Do not expose secrets, credentials, or sensitive information in the repository.
- Handle errors without revealing unnecessary internal details.
- Log only the information necessary and in accordance with project policies.

> ⚠️ This section describes project principles; it does not confirm that every control has already been implemented. Verify compliance in the code and tests.

## 🌿 DEVELOPMENT WORKFLOW

```text
Issue / User Story
        │
        ▼
   Feature Branch
        │
        ▼
 Implementation & Tests
        │
        ▼
  Pull Request Review
        │
        ▼
      develop
```

Example branch names:

```bash
feature/patient-dashboard
feature/admin-specialties
fix/login-validation
```

Example commit messages:

```bash
feat: add patient dashboard layout
fix: handle invalid login input
test: add appointment validation tests
docs: update project wiki
```

Follow the branch, review, and protection rules configured in the repository.

## 🧪 QUALITY CHECKS

Before integrating changes, run the checks available in the project and review their results. For example:

```bash
npm run lint
npm run format:check
npm run css:build
npm test -- --runInBand
npm run test:e2e
git diff --check
```

> ℹ️ Run only scripts that exist in `package.json`. If a command is not defined, review the available scripts before using it.

## 🚀 GETTING STARTED

### 1. Prerequisites

- Git.
- Node.js and npm versions compatible with the project.
- Access to the environment variables and services required to run the application.

### 2. Clone the Repository

```bash
git clone <repository-url>
cd <repository-folder>
```

Replace the placeholders with the actual repository URL and folder name.

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure the Environment

Create the environment variables file using the repository template, if one is available. **Never publish real secrets or credentials.**

### 5. Start the Application

Check `package.json` for the available scripts. If a `dev` script exists, start the development environment with:

```bash
npm run dev
```

## 📊 PROJECT STATUS

Update these indicators according to the actual repository status. They are not automatically generated metrics.

| Area | Status |
| --- | --- |
| Application | In development |
| Documentation | In progress |
| Testing | Verify in CI |
| Deployment | Verify configuration |

## 🤝 CONTRIBUTING

1. Review the related user story or issue.
2. Create a branch with a descriptive name.
3. Implement the change while respecting the existing architecture.
4. Run the available validation checks.
5. Review the diff and open a Pull Request with a clear description.
6. Update the documentation whenever application behavior changes.

## 📬 PROJECT INFORMATION

| Field | Details |
| --- | --- |
| Project | SaludVital |
| Type | Healthcare management platform |
| Repository | Add the official repository link |
| Documentation | GitHub Wiki |
| Team | Add team members or maintainers |

---

<div align="center">

### 💠 SALUDVITAL

**Technology with purpose. Clear experiences. Connected care.**

<sub>Project documentation · Keep this page up to date with the codebase.</sub>

</div>
