# DEVOPS AND CI/CD

## PART I: DEVOPS FUNDAMENTALS

### What is DevOps?

DevOps is an ensemble of practices emphasizing **collaboration and communication** between software developers and IT operations professionals. It automates software delivery processes and infrastructure changes, bridging the gap between development ("Dev") and operations ("Ops").

**Origins**: Born around 2008 from Agile methodologies  
**Goal**: Eliminate silos, foster shared responsibilities, enable faster and more reliable software delivery

---

### The Three Core Principles of DevOps

1. **Collaboration**: Build a culture where dev, ops, and QA teams work together seamlessly
2. **Automation**: Use tools to repeat tasks (testing, deployment, infrastructure) to minimize errors and accelerate workflows
3. **Continuous Improvement**: Implement feedback loops to learn from each cycle, enhancing efficiency, reliability, and resilience

---

### The CALMS Framework

| Pillar | Description |
|--------|-------------|
| **C**ulture | Promote ROI through collaborative culture and employee experience |
| **A**utomation | Constantly seek to automate tasks for ongoing improvement |
| **L**ean | Eliminate waste in resources for a highly structured approach |
| **M**easurement | Use metrics to identify errors and apply necessary fixes |
| **S**haring | Continuously share information for better development and operations quality |

---

### DevOps Lifecycle (The Infinity Loop)

**1. PLAN**
- Define requirements, set objectives
- Create and prioritize backlog

**2. DEVELOP**
- Write code, use version control
- Automated reviews and tests

**3. BUILD** (Continuous Integration)
- Automated builds and tests
- Early issue detection

**4. TEST** (Continuous Testing)
- Integration, end-to-end, and security testing

**5. RELEASE** (Continuous Delivery)
- Package code, deploy to staging
- Get approvals

**6. DEPLOY** (Continuous Deployment)
- Push to production
- Rollback capability

**7. OPERATE** (Continuous Monitoring)
- Monitor performance
- Analyze logs, set alerts

**8. FEEDBACK** (Continuous Improvement)
- Collect insights
- Conduct post-mortems, iterate

*The cycle repeats - feedback flows back into planning*

---

### Modern DevOps Strategy: Shift-Left Principle

**What**: Move testing, quality checks, and security **earlier** in the process (during development/build phase)

**Why**: Prevents delays from late discoveries, aligns with DevOps agility

**How**: Integrate automated vulnerability scans in CI/CD pipelines to monitor code continuously

**Connection**: Ties directly to DevSecOps for proactive security

---

### DevOps Advantages

1. **Collaboration**: Unites teams for better problem-solving
2. **Speed/Agility**: Reduces Time-to-Market (TTM) via continuous testing/automation; adapts to demand fluctuations
3. **Customer Satisfaction**: Delivers higher-quality, user-focused software faster
4. **Innovation**: Encourages learning from client needs
5. **Security (DevSecOps)**: Iterative improvements speed up incident recovery
6. **Reliability**: Lowers failure rates, shortens fix times, improves MTTR (Mean Time To Recovery)

---

### Agile vs. DevOps Comparison

| Aspect | Agile Development | DevOps |
|--------|-------------------|--------|
| **Objectives** | Manage complex projects; bridge client-developer gap | Integrated IT engineering; bridge dev-ops gap |
| **Focus** | Ongoing dialogue, adaptation to change, client collaboration | Reliable/secure deployment, accelerated delivery |
| **Tasks** | Exclusive software development | CI (Continuous Integration), CT (Continuous Testing), CD (Continuous Delivery) |
| **Interaction** | Between team and client | With internal team and business stakeholders |
| **Feedback** | From client/end-users | Internal, focused on processes |
| **Automation** | Little or none | **Core to the practice** |

---

### DevOps Best Practices

#### TECHNICAL PRACTICES (Tools & Processes)

**1. Continuous Integration (CI)**
- Frequent code integration, early detection
- Tools: Jenkins, GitLab CI, CircleCI

**2. Continuous Delivery/Deployment (CD)**
- Automated releases, reliable deploys
- Tools: Bamboo, TeamCity

**3. Continuous Testing & QA**
- Integrate QA in pipelines
- Automated tests, quality throughout

**4. Infrastructure as Code (IaC)**
- Version-controlled configs, auto-provision
- Tools: Terraform, Ansible, Puppet, Salt

**5. Monitoring & Logging**
- Real-time insights, quick fixes
- Tools: Prometheus + Grafana (Kubernetes), ELK Stack (Elasticsearch, Logstash, Kibana)

**6. Automate Everything**
- Reduce manual errors
- Auto-config servers and actions

**7. Shift-Left Security (DevSecOps)**
- Early integration in pipelines
- Tools: Vault (secrets management), Kubernetes Secrets

**8. Containers & Orchestration**
- Isolate apps, consistent environments
- Tools: Docker (containers), Kubernetes/Mesos/Docker Swarm (orchestration)

**9. Code Management**
- Shared repositories
- Tools: Git, GitHub, GitLab, Bitbucket

**10. Project Management**
- Plan and track work
- Tools: Jira (Agile/sprints), Trello (simple tasks)

**11. Cloud Providers**
- Storage and load balancing
- Examples: AWS (leader), Google Cloud, Azure

#### CULTURAL PRACTICES

**12. Collaborative Culture**
- Open communication
- Shared ownership
- Blameless environment

**13. Quality-First Culture**
- QA embedded in all phases
- Accept failures as learning opportunities

---

## PART II: CI/CD

### Key Definitions

**Continuous Integration (CI)**
- Developers regularly merge code changes into central repo
- Triggers automated builds and tests
- **Goals**: Detect bugs early, improve quality, reduce validation time
- **Example**: Run unit tests before merge to avoid "it works on my machine" issues

**Continuous Delivery (CD)**
- Extends CI by auto-preparing code for production release (staging environment)
- All steps automated **except final production deploy** (manual approval required)
- Ensures deploy-ready artifacts after tests

**Continuous Deployment**
- Full automation of CI/CD, including **auto-deploy to production** without manual intervention
- Ideal for high-maturity teams
- Includes delivery but goes further for rapid feature rollout

---

### CI/CD Pipeline Workflow

A CI/CD pipeline is a series of automated steps for software delivery, improving DevOps distribution via monitoring and automation.

**Trigger**: Starts on code push to repository (e.g., GitLab)

**Common Phases**:

| Phase | Description |
|-------|-------------|
| **Création (Build)** | Compile the app; verify code integrity |
| **Test** | Automated unit/integration tests; save time and effort |
| **Lancement (Release/Distribution)** | Package and store artifact in repository |
| **Déploiement (Deploy)** | Auto-push to production |
| **Validation et Conformité** | Custom checks (security, compliance); adapt per needs |

---

### Benefits of CI/CD Pipelines

1. **Reproducible** software preparation before production
2. **Automate delivery** to save time and boost deployment reliability
3. **Eliminate manual errors**; standardize developer feedback loops
4. **Increase product iteration speed**

---

### Implementation with GitLab

**GitLab CI/CD**: Built-in tool for automating pipelines via `.gitlab-ci.yml` files

**Setup**:
- Define stages (e.g., build, test, deploy) in YAML format
- Use runners (agents) to execute jobs

**Example Workflow**:
1. Code commit
2. CI builds and tests
3. CD deploys to staging/production (if approved)

**Tools Integration**:
- Combine with Docker for containers
- Use Kubernetes for orchestration

---

## SUMMARY

### Key Concepts:

**CALMS Framework** = Culture, Automation, Lean, Measurement, Sharing

**DevOps Lifecycle** = Plan → Develop → Build → Test → Release → Deploy → Operate → Feedback (loop)

**CI vs CD vs Continuous Deployment**:
- CI = Automated build + test
- CD = CI + automated staging (manual prod deploy)
- Continuous Deployment = Full automation to production

**Key Tools**:
- CI/CD: Jenkins, GitLab CI, CircleCI
- IaC: Terraform, Ansible, Puppet
- Containers: Docker, Kubernetes
- Monitoring: Prometheus, Grafana, ELK Stack
- Cloud: AWS, Google Cloud, Azure

**Agile vs DevOps**: Agile has little automation and focuses on client interaction; DevOps has automation as core practice and focuses on internal process improvement

---
