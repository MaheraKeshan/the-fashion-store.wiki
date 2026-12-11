<html>
<body>
<!--StartFragment--><h1>The Fashion Store Wiki</h1><p>Welcome to the developer and project handbook for <strong>The Fashion Store</strong>, a MERN-based clothing e-commerce application being developed for a clothing retail business in Bambalapitiya, Sri Lanka.</p><blockquote><p><strong>Development status:</strong> This project is still under active development. This Wiki documents the architecture and behaviours established so far, and identifies work that remains subject to implementation, verification or business decisions. A page in this Wiki is not proof that a feature is production-ready.</p></blockquote><h2>Start here</h2><ul><li><a href="Project-Overview"><span><span>Project Overview</span></span></a> — purpose, scope, roles and project conventions.</li><li><a href="System-Architecture"><span><span>System Architecture</span></span></a> — application components and how they communicate.</li><li><a href="Development-Setup"><span><span>Development Setup</span></span></a> — local prerequisites and workspace commands.</li><li><a href="Frontend-Guide"><span><span>Frontend Guide</span></span></a> — React application structure and client-side responsibilities.</li><li><a href="Backend-API-Guide"><span><span>Backend and API Guide</span></span></a> — Express API, services, validation and route conventions.</li><li><a href="Database-Architecture"><span><span>Database Architecture</span></span></a> — MongoDB models, relationships, indexes and transactions.</li><li><a href="Authentication-and-Authorization"><span><span>Authentication and Authorization</span></span></a> — customer/admin sessions, permissions and CSRF.</li><li><a href="Cart-Orders-and-Inventory"><span><span>Cart, Orders and Inventory</span></span></a> — server-authoritative cart quotes, checkout and stock handling.</li><li><a href="PayHere-Integration"><span><span>PayHere Integration</span></span></a> — hosted checkout and notification handling.</li><li><a href="Testing-and-CI"><span><span>Testing and CI</span></span></a> — unit/integration tests and GitHub Actions.</li><li><a href="Security-and-Operations"><span><span>Security and Operations</span></span></a> — security baseline, secrets, backup and operational cautions.</li><li><a href="Development-Workflow"><span><span>Development Workflow</span></span></a> — GitHub Issues, commits and contribution expectations.</li></ul><h2>Project at a glance</h2><div><div><div>
Area | Current project convention
-- | --
Architecture | Modular monolith in an npm-workspaces monorepo
Frontend | React storefront in apps/web
Backend | Express REST API in apps/api
Shared contracts | packages/shared
API prefix | /api/v1
Currency | LKR; whole-rupee integer amounts
Local frontend | Typically http://localhost:5173
Local API | Typically http://localhost:5000
Database | MongoDB / Mongoose
Shared rate limiting | Redis
Online payments | PayHere hosted checkout; keep sandbox mode during development

</div></div></div><h2>Important project principles</h2><ol start="1"><li><strong>The server is authoritative.</strong> Never trust client-submitted prices, stock quantities, roles, payment status or order totals.</li><li><strong>Business logic belongs in backend services</strong>, not route handlers.</li><li><strong>Protect customer boundaries.</strong> Every private customer resource must be scoped to the authenticated customer on the server.</li><li><strong>Use transactions for related state changes</strong> where MongoDB transaction support is required, such as order placement, cancellation and catalog import apply operations.</li><li><strong>Dry-run first.</strong> Data import and operational scripts should validate input before applying changes.</li><li><strong>No production assumptions.</strong> Local test results do not prove that live hosting, live payment processing or production infrastructure has been configured.</li></ol><h2>Source of truth</h2><p>The application code and committed documents in the main repository are authoritative. This Wiki is a developer-friendly guide and should be updated when implementation changes.</p><p>Detailed security test cases belong in <code dir="ltr">docs/security/SECURITY_TEST_PLAN.md</code> in the main repository once that document is added there. This Wiki's <a href="Security-and-Operations"><span><span>Security and Operations</span></span></a> page gives an overview and links to that canonical document.</p><h2>Current development status</h2><p>Features, tests and workflow checks evolve. For the current state, consult:</p><ul><li>GitHub <a href="https://github.com/MaheraKeshan/the-fashion-store/issues"><span><span>Issues</span></span></a></li><li>GitHub <a href="https://github.com/MaheraKeshan/the-fashion-store/projects"><span><span>Projects</span></span></a></li><li>GitHub <a href="https://github.com/MaheraKeshan/the-fashion-store/actions"><span><span>Actions</span></span></a></li></ul><p>Do not rely on a historical test count or a Wiki page to determine whether the latest commit is green. Check the latest workflow run.</p><!--EndFragment-->
</body>
</html>The Fashion Store Wiki
Welcome to the developer and project handbook for The Fashion Store, a MERN-based clothing e-commerce application being developed for a clothing retail business in Bambalapitiya, Sri Lanka.
Development status: This project is still under active development. This Wiki documents the architecture and behaviours established so far, and identifies work that remains subject to implementation, verification or business decisions. A page in this Wiki is not proof that a feature is production-ready.

Start here
- [Project Overview](https://github.com/MaheraKeshan/the-fashion-store/wiki/Project-Overview) — purpose, scope, roles and project conventions.
- [System Architecture](https://github.com/MaheraKeshan/the-fashion-store/wiki/System-Architecture) — application components and how they communicate.
- [Development Setup](https://github.com/MaheraKeshan/the-fashion-store/wiki/Development-Setup) — local prerequisites and workspace commands.
- [Frontend Guide](https://github.com/MaheraKeshan/the-fashion-store/wiki/Frontend-Guide) — React application structure and client-side responsibilities.
- [Backend and API Guide](https://github.com/MaheraKeshan/the-fashion-store/wiki/Backend-API-Guide) — Express API, services, validation and route conventions.
- [Database Architecture](https://github.com/MaheraKeshan/the-fashion-store/wiki/Database-Architecture) — MongoDB models, relationships, indexes and transactions.
- [Authentication and Authorization](https://github.com/MaheraKeshan/the-fashion-store/wiki/Authentication-and-Authorization) — customer/admin sessions, permissions and CSRF.
- [Cart, Orders and Inventory](https://github.com/MaheraKeshan/the-fashion-store/wiki/Cart-Orders-and-Inventory) — server-authoritative cart quotes, checkout and stock handling.
- [PayHere Integration](https://github.com/MaheraKeshan/the-fashion-store/wiki/PayHere-Integration) — hosted checkout and notification handling.
- [Testing and CI](https://github.com/MaheraKeshan/the-fashion-store/wiki/Testing-and-CI) — unit/integration tests and GitHub Actions.
- [Security and Operations](https://github.com/MaheraKeshan/the-fashion-store/wiki/Security-and-Operations) — security baseline, secrets, backup and operational cautions.
- [Development Workflow](https://github.com/MaheraKeshan/the-fashion-store/wiki/Development-Workflow) — GitHub Issues, commits and contribution expectations.
Project at a glance
Area	Current project convention
Architecture	Modular monolith in an npm-workspaces monorepo
Frontend	React storefront in apps/web
Backend	Express REST API in apps/api
Shared contracts	packages/shared
API prefix	/api/v1
Currency	LKR; whole-rupee integer amounts
Local frontend	Typically http://localhost:5173
Local API	Typically http://localhost:5000
Database	MongoDB / Mongoose
Shared rate limiting	Redis
Online payments	PayHere hosted checkout; keep sandbox mode during development


Important project principles
1. The server is authoritative. Never trust client-submitted prices, stock quantities, roles, payment status or order totals.
2. Business logic belongs in backend services, not route handlers.
3. Protect customer boundaries. Every private customer resource must be scoped to the authenticated customer on the server.
4. Use transactions for related state changes where MongoDB transaction support is required, such as order placement, cancellation and catalog import apply operations.
5. Dry-run first. Data import and operational scripts should validate input before applying changes.
6. No production assumptions. Local test results do not prove that live hosting, live payment processing or production infrastructure has been configured.
Source of truth
The application code and committed documents in the main repository are authoritative. This Wiki is a developer-friendly guide and should be updated when implementation changes.

Detailed security test cases belong in docs/security/SECURITY_TEST_PLAN.md in the main repository once that document is added there. This Wiki's [Security and Operations](https://github.com/MaheraKeshan/the-fashion-store/wiki/Security-and-Operations) page gives an overview and links to that canonical document.
Current development status
Features, tests and workflow checks evolve. For the current state, consult:
- GitHub [Issues](https://github.com/MaheraKeshan/the-fashion-store/issues)
- GitHub [Projects](https://github.com/MaheraKeshan/the-fashion-store/projects)
- GitHub [Actions](https://github.com/MaheraKeshan/the-fashion-store/actions)
Do not rely on a historical test count or a Wiki page to determine whether the latest commit is green. Check the latest workflow run.