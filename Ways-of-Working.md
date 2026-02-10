<html><head></head><body><h1>Ways of Working</h1>
<h2>Project Overview</h2>
<p>This document defines the ways of working for the <strong>Network Automation Platform</strong> — a POC/MVP built on Infrahub, Temporal, and Containerlab with Nokia SR Linux, deployed on GCP. It covers our branching strategy, development workflow, code quality standards, testing expectations, and release process.</p>
<p>Everyone contributing to this repository should read and follow these guidelines.</p>
<hr>
<h2>Repository Structure</h2>
<pre><code>├── .github/workflows/       # CI/CD pipeline definitions
├── infrahub/schemas/         # Infrahub schema definitions
├── temporal/
│   ├── workers/              # Temporal worker implementations
│   └── workflows/            # Temporal workflow definitions
├── containerlab/             # Topology files (topology.clab.yml)
├── playbooks/                # Ansible playbooks
├── scripts/                  # Utility and automation scripts
├── tests/
│   ├── unit/                 # Unit tests
│   ├── integration/          # Integration tests
│   ├── pre_deployment/       # Pre-deployment validation tests
│   ├── post_deployment/      # Post-deployment validation tests
│   └── fixtures/             # Shared test data
├── docs/                     # Project documentation
├── requirements.txt          # Production dependencies
├── requirements-dev.txt      # Development dependencies
├── pyproject.toml            # Black, isort, bandit config
├── .pylintrc                 # Pylint config
├── mypy.ini                  # MyPy config
└── pytest.ini                # Pytest markers and settings
</code></pre>
<hr>
<h2>Branching Strategy</h2>
<p>We follow a <strong>GitFlow</strong> model with two long-lived branches and short-lived feature branches.</p>
<h3>Branch Naming</h3>

Branch | Purpose
-- | --
main | Production-ready code. Only receives merges from develop or hotfix branches.
develop | Integration branch. All feature work merges here first.
feature/<issue-number>-<short-description> | New features and enhancements (e.g., feature/7-infrahub-graphql-tests).
bugfix/<issue-number>-<short-description> | Bug fixes that go through the normal PR process.
hotfix/<short-description> | Urgent production fixes. Merge to both main and develop.


<h3>Device Communication</h3>
<ul>
<li>Use <strong>gNMI</strong> (via pygnmi) for configuration push and state retrieval.</li>
<li>Use <strong>JSON-RPC</strong> as an alternative API.</li>
<li>Configurations are always <strong>SR Linux JSON format</strong> aligned to YANG model paths — never CLI commands.</li>
</ul>
<hr>
<h2>Documentation</h2>
<ul>
<li><strong>Architecture:</strong> Maintained in <code>docs/</code> and the wiki. Includes the 7-layer abstraction model and component interaction diagrams.</li>
<li><strong>Runbooks:</strong> Operational procedures for adding devices, troubleshooting workflows, handling drift alerts, emergency rollback, and break-glass SSH access.</li>
<li><strong>Code comments:</strong> Focus on <em>why</em>, not <em>what</em>. The code should be self-explanatory; comments explain intent and trade-offs.</li>
<li><strong>Commit messages:</strong> Conventional commits format as described above.</li>
</ul>
<hr>
<h2>Definition of Done</h2>
<p>A piece of work is considered <strong>done</strong> when:</p>
<ol>
<li>Code is written and follows all formatting and linting standards.</li>
<li>Tests are written following the AAA pattern and all pass.</li>
<li>Coverage meets the 80% threshold (90% for critical paths).</li>
<li>CI pipeline passes with no blocking failures.</li>
<li>PR has been reviewed (where applicable) and merged.</li>
<li>The related GitHub Issue is closed.</li>
<li>Documentation is updated if the change affects architecture, APIs, or operational procedures.</li>
</ol>
<hr>
<h2>Getting Help</h2>
<ul>
<li><strong>CI failures:</strong> Check the GitHub Actions tab. Copy the error output and iterate locally.</li>
<li><strong>Infrahub questions:</strong> Refer to the schema definitions in <code>infrahub/schemas/</code> and the GraphQL query examples in the docs.</li>
<li><strong>SR Linux config format:</strong> Consult the Nokia SR Linux YANG model documentation and the JSON config reference in the project docs.</li>
<li><strong>Temporal workflows:</strong> Review the workflow definitions in <code>temporal/workflows/</code> and the Temporal UI for execution history.</li>
</ul>
<p>For anything else, raise a discussion in the repository or reach out on the project's Slack channel.</p></body></html>