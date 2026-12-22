# 40-Week Career Roadmap

## Senior Software Engineer → Staff Engineer → Platform Security Architect

**Profile:** 9+ years of software engineering experience, currently
focused on Platform Security Engineering at ServiceNow.\
**Current strengths:** Java, cryptography, KMS, HSM integrations, PKI,
certificate lifecycle management, Kubernetes, distributed systems,
caching, and production reliability.\
**Starting point:** Intermediate DSA and system design.\
**Study capacity:** 2 hours per day, 6 days per week (about 12
hours/week).\
**Interview target:** Begin interviewing within 1--2 months.

------------------------------------------------------------------------

## 1. Strategy and outcomes

This roadmap has two major phases, followed by focused interview
execution:

  ------------------------------------------------------------------------
  Phase                                        Weeks Main outcome
  --------------------- ---------------------------- ---------------------
  Interview preparation                         1--8 Become ready for
                                                     Senior Software
                                                     Engineer interviews

  Interview execution                          9--16 Improve through real
  and Staff-level                                    interviews, mocks,
  growth                                             and deeper system
                                                     design

  Platform Security                           17--40 Build enterprise
  Architect development                              security architecture
                                                     capability and a
                                                     portfolio
  ------------------------------------------------------------------------

The aim is not to start security learning from zero. Build on existing
KMS, PKI, cryptography, and platform engineering experience, while
expanding into IAM, Zero Trust, cloud-native security, AI security, and
architecture leadership.

**Weekly commitment:** 2 hours/day × 6 days = approximately 12
hours/week.\
**40-week total:** Approximately 480 focused hours.

> Start networking and exploring roles during Weeks 1--4. Do not wait
> until Week 8 to begin applying if mock interview performance is
> improving.

------------------------------------------------------------------------

## 2. Daily study routine

### Weeks 1--8: Interview preparation

  Time         Activity               Duration
  ------------ -------------------- ----------
  0:00--0:45   DSA / coding             45 min
  0:45--1:15   Java / LLD               30 min
  1:15--1:55   System design            40 min
  1:55--2:00   Notes and revision        5 min

On mock interview days, replace the relevant study blocks with a timed
interview.

### Weeks 9--40: Architecture development

  Time         Activity                     Duration
  ------------ -------------------------- ----------
  0:00--0:30   Security concepts              30 min
  0:30--1:15   Architecture design            45 min
  1:15--1:50   Practical implementation       35 min
  1:50--2:00   Documentation                  10 min

Keep one flexible/rest day each week. Use it for catch-up only when
needed.

------------------------------------------------------------------------

# Phase 1 --- Interview preparation (Weeks 1--8)

## Week 1 --- DSA patterns and Java internals

**Objective:** Strengthen problem-solving speed and Java fundamentals.

  -----------------------------------------------------------------------
  Day               DSA               Java / LLD        System design
  ----------------- ----------------- ----------------- -----------------
  Monday            Two Sum, Contains HashMap internals URL Shortener
                    Duplicate                           

  Tuesday           Group Anagrams    HashSet,          URL Shortener
                                      equals/hashCode   scaling

  Wednesday         Top K Frequent    PriorityQueue     Rate Limiter
                    Elements                            

  Thursday          Longest Substring Sliding Window    Rate Limiter
                    Without Repeating                   design
                    Characters                          

  Friday            Product of Array  Arrays and        Caching
                    Except Self       complexity        strategies

  Saturday          Timed DSA         Java collections  Mock system
                    revision          interview         design
  -----------------------------------------------------------------------

**Deliverables** - Complete 6--8 coding problems. - Explain HashMap
internals and collision handling. - Draw URL Shortener architecture. -
Understand fixed-window and sliding-window rate limiting.

Resources: - https://neetcode.io/practice - https://dev.java/learn/

## Week 2 --- Binary search, trees, and concurrency

  -------------------------------------------------------------------------
  Day               DSA               Java / LLD          System design
  ----------------- ----------------- ------------------- -----------------
  Monday            Binary Search     Comparator          API Gateway

  Tuesday           Search in Rotated Comparable          API Gateway
                    Sorted Array                          scaling

  Wednesday         Validate Binary   Thread basics       Notification
                    Search Tree                           System

  Thursday          Binary Tree Level synchronized        Notification
                    Order Traversal                       delivery

  Friday            Lowest Common     Locks and deadlocks Message queues
                    Ancestor                              

  Saturday          DSA timed test    ConcurrentHashMap   Mock interview
  -------------------------------------------------------------------------

**Deliverables** - Complete about 8 problems. - Explain `synchronized`
vs `Lock`. - Explain ConcurrentHashMap. - Design notification delivery
with retries and idempotency.

## Week 3 --- Graphs, heaps, and multithreading

  -------------------------------------------------------------------------
  Day               DSA               Java / LLD          System design
  ----------------- ----------------- ------------------- -----------------
  Monday            Number of Islands ExecutorService     Distributed Job
                                                          Scheduler

  Tuesday           Clone Graph       Callable and Future Job execution

  Wednesday         Course Schedule   CompletableFuture   Distributed Cache

  Thursday          BFS / DFS         Thread pools        Cache
                    revision                              invalidation

  Friday            Top K Frequent    Race conditions     Consistency
                    Elements                              

  Saturday          Coding mock       Java concurrency    HLD mock
                                      revision            
  -------------------------------------------------------------------------

**Deliverables** - Complete about 8 problems. - Design a thread-safe LRU
cache. - Explain thread-pool sizing and backpressure.

## Week 4 --- Dynamic programming and LLD

  -----------------------------------------------------------------------
  Day               DSA               Java / LLD        System design
  ----------------- ----------------- ----------------- -----------------
  Monday            Climbing Stairs   SOLID principles  Parking Lot

  Tuesday           House Robber      Strategy pattern  Parking Lot
                                                        implementation

  Wednesday         Coin Change       Factory pattern   Payment Service

  Thursday          Longest           Observer pattern  Payment
                    Increasing                          reliability
                    Subsequence                         

  Friday            Word Break        Dependency        Idempotency
                                      Injection         

  Saturday          DP timed          LLD mock          HLD mock
                    assessment                          
  -----------------------------------------------------------------------

**Deliverables** - Complete 8--10 DP problems. - Implement Parking Lot
in Java. - Understand SOLID and common design patterns.

## Week 5 --- Advanced DSA and distributed systems

  -----------------------------------------------------------------------
  Day               DSA               Java / LLD        System design
  ----------------- ----------------- ----------------- -----------------
  Monday            Merge Intervals   Immutable objects Database sharding

  Tuesday           Insert Interval   Thread safety     Replication

  Wednesday         Word Search       LRU               Consistency
                                      implementation    models

  Thursday          Combination Sum   Rate limiter      CAP theorem
                                      implementation    

  Friday            Meeting Rooms     API design        Partitioning

  Saturday          Coding mock       LLD revision      Distributed
                                                        systems mock
  -----------------------------------------------------------------------

**Deliverables** - Complete about 8 problems. - Implement LRU cache and
rate limiter. - Explain CAP, consistency, replication, and sharding.

## Week 6 --- Security-focused system design

Use existing platform security experience as an interview
differentiator.

  -----------------------------------------------------------------------
  Day               DSA               Java / Security   System design
  ----------------- ----------------- ----------------- -----------------
  Monday            Graph revision    AES-GCM           KMS architecture

  Tuesday           Tree revision     Encryption vs     Key rotation
                                      hashing           

  Wednesday         DP revision       PKI and           Certificate
                                      certificates      management

  Thursday          Heap revision     CRL and OCSP      Revocation
                                                        service

  Friday            Mixed DSA         TLS and mTLS      Secure API
                                                        Gateway

  Saturday          Coding mock       Security          KMS architecture
                                      interview         mock
  -----------------------------------------------------------------------

**Deliverables** - Explain KMS architecture end-to-end. - Design a
multi-tenant KMS. - Explain certificate issuance and revocation. -
Understand cryptographic key lifecycle management.

## Week 7 --- Interview simulation

  Day         Focus                 Deliverable
  ----------- --------------------- ---------------------------------
  Monday      DSA timed test        Two problems in 90 minutes
  Tuesday     Java interview        JVM, concurrency, collections
  Wednesday   LLD interview         Rate Limiter
  Thursday    HLD interview         Distributed Cache
  Friday      Security interview    KMS and PKI deep dive
  Saturday    Full mock interview   Coding, design, and behavioural

## Week 8 --- Final preparation and applications

  Day         Focus                     Deliverable
  ----------- ------------------------- --------------------------------
  Monday      DSA weak areas            Three revised problems
  Tuesday     Java revision             Java interview notes
  Wednesday   LLD revision              One timed design
  Thursday    HLD revision              One timed design
  Friday      Behavioural preparation   Eight STAR stories
  Saturday    Full mock                 Interview readiness assessment

### Week 8 readiness checklist

-   [ ] Solve common medium DSA questions independently.
-   [ ] Explain Java concurrency and JVM fundamentals.
-   [ ] Complete LLD designs in 45--60 minutes.
-   [ ] Design common distributed systems.
-   [ ] Defend KMS, PKI, and cryptography design decisions.
-   [ ] Explain engineering impact with concrete examples.

------------------------------------------------------------------------

# Phase 1.5 --- Interview execution and Staff-level growth (Weeks 9--16)

Preparation and clearing interviews are different skills. Use real
interview feedback to guide this phase.

  Week   Primary focus                      Expected outcome
  ------ ---------------------------------- --------------------------------
  9      Identify interview weaknesses      Personal gap analysis
  10     Advanced Java and concurrency      Stronger Senior Java readiness
  11     Distributed systems                Strong HLD discussions
  12     Security architecture interviews   KMS/PKI deep dives
  13     Staff-level system design          Architectural trade-offs
  14     Behavioural and leadership         STAR story preparation
  15     Full interview simulations         3--4 mock interviews
  16     Feedback and revision              Refined interview strategy

**Staff-level preparation:** Demonstrate ownership beyond individual
implementation. Explain why an architecture was chosen, which
alternatives were rejected, operational consequences, and how
engineering decisions were influenced across teams.

------------------------------------------------------------------------

# Phase 2 --- Platform Security Architect development (Weeks 17--40)

## Month 5 --- Security architecture foundations (Weeks 17--20)

**Objective:** Develop structured security architecture thinking.

  -----------------------------------------------------------------------
  Week                    Topics                  Practical assignment
  ----------------------- ----------------------- -----------------------
  17                      CIA Triad, threat       Threat model a banking
                          modelling, security     application
                          boundaries              

  18                      Zero Trust, Defence in  Design a Zero Trust
                          Depth, least privilege  architecture

  19                      STRIDE, attack          Threat model a
                          surfaces, security      microservices system
                          controls                

  20                      Security architecture   Document a security
                          reviews, risk analysis  architecture review
  -----------------------------------------------------------------------

**Weekly routine** - Monday: Security principles and concepts. -
Tuesday: Standards and documentation. - Wednesday: Architecture
diagrams. - Thursday: Threat modelling exercises. - Friday: Practical
security implementation. - Saturday: Architecture review and revision.

Resources: - NIST Zero Trust Architecture:
https://csrc.nist.gov/pubs/sp/800/207/final - OWASP Threat Dragon:
https://owasp.org/www-project-threat-dragon/ - OWASP ASVS:
https://owasp.org/www-project-application-security-verification-standard/

## Month 6 --- IAM and workload identity (Weeks 21--24)

  -----------------------------------------------------------------------
  Week                    Topics                  Practical assignment
  ----------------------- ----------------------- -----------------------
  21                      Authentication,         Design an identity
                          authorization, OAuth    provider
                          2.0, OIDC               

  22                      RBAC, ABAC, policy      Build a policy
                          engines                 evaluation service

  23                      SPIFFE, SPIRE, workload Design workload
                          identity                identity

  24                      Federation, mTLS,       Secure Kubernetes
                          short-lived credentials microservices
  -----------------------------------------------------------------------

**Important interview questions** 1. Authentication vs authorization? 2.
RBAC vs ABAC? 3. How does OAuth 2.0 work? 4. How does OIDC differ from
OAuth? 5. How does SPIFFE establish workload identity? 6. How would you
eliminate long-lived service credentials? 7. How would you secure
service-to-service communication?

Resources: - SPIFFE/SPIRE: https://spiffe.io/docs/latest/ - OpenID
Connect: https://openid.net/specs/openid-connect-core-1_0.html - OAuth
2.0 RFC: https://www.rfc-editor.org/rfc/rfc6749

## Month 7 --- Advanced cryptographic architecture (Weeks 25--28)

**Objective:** Move from implementation-level knowledge to
architecture-level depth.

  -----------------------------------------------------------------------
  Week                    Topics                  Practical assignment
  ----------------------- ----------------------- -----------------------
  25                      AES, AES-GCM, RSA, ECC, Cryptographic design
                          digital signatures      comparison

  26                      PKI, CA hierarchy,      Enterprise PKI
                          certificate lifecycle   architecture

  27                      KMS, HSM, key rotation, Multi-tenant KMS design
                          access control          

  28                      Crypto agility,         Cryptographic
                          post-quantum            modernization strategy
                          cryptography, disaster  
                          recovery                
  -----------------------------------------------------------------------

**Advanced topics** - Envelope encryption. - Key Encryption Keys and
Data Encryption Keys. - HSM-backed root key management. - Cryptographic
isolation between tenants. - Key rotation and versioning. -
Cryptographic audit trails. - KMS high availability and regional
failover. - Post-quantum cryptography migration planning.

Resources: - NIST Key Management:
https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final - NIST Post-Quantum
Cryptography: https://csrc.nist.gov/projects/post-quantum-cryptography -
NIST Key Management Project:
https://csrc.nist.gov/projects/key-management

## Month 8 --- Cloud-native security (Weeks 29--32)

  -----------------------------------------------------------------------
  Week                    Topics                  Practical assignment
  ----------------------- ----------------------- -----------------------
  29                      Kubernetes security and Secure Kubernetes
                          RBAC                    cluster

  30                      Network policies, mTLS, Secure service
                          service mesh            communication

  31                      Container security and  Secure CI/CD
                          supply chain            architecture

  32                      Runtime security and    Build security
                          observability           monitoring design
  -----------------------------------------------------------------------

Focus areas: - Kubernetes API security. - Pod Security Standards. -
Workload identity. - Secrets management. - Admission controllers. -
Network segmentation. - Container image signing. - Software supply-chain
security. - Runtime detection and response.

Resources: - Kubernetes Security:
https://kubernetes.io/docs/concepts/security/ - SLSA:
https://slsa.dev/ - Pod Security Standards:
https://kubernetes.io/docs/concepts/security/pod-security-standards/

## Month 9 --- AI Security (Weeks 33--36)

**Objective:** Build genuine AI security understanding rather than
simply adding AI keywords to a profile.

  -----------------------------------------------------------------------
  Week                    Topics                  Practical assignment
  ----------------------- ----------------------- -----------------------
  33                      LLM architecture,       Design enterprise RAG
                          inference, and RAG      

  34                      Prompt injection, data  Threat model an LLM
                          leakage, model security 

  35                      AI agents, tools,       Secure AI agent
                          identity, and           architecture
                          authorization           

  36                      AI governance and       AI Security Gateway
                          monitoring              design
  -----------------------------------------------------------------------

**Key concepts** 1. Direct and indirect prompt injection. 2.
Retrieval-Augmented Generation (RAG) security. 3. Sensitive information
disclosure. 4. AI agent authorization. 5. Tool execution permissions. 6.
Model supply-chain security. 7. Human approval for sensitive actions. 8.
AI auditability and governance.

Resources: - OWASP GenAI Security: https://genai.owasp.org/ - MITRE
ATLAS: https://atlas.mitre.org/ - NIST AI Risk Management Framework:
https://www.nist.gov/itl/ai-risk-management-framework

## Month 10 --- Architecture leadership (Weeks 37--40)

  -----------------------------------------------------------------------
  Week                    Topics                  Practical assignment
  ----------------------- ----------------------- -----------------------
  37                      Enterprise architecture Document architectural
                          and ADRs                decisions

  38                      Security reviews and    Perform architecture
                          risk management         review

  39                      Multi-region resilience Design enterprise
                          and disaster recovery   security platform

  40                      Architecture            Present your capstone
                          presentation and        
                          defence                 
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 3. Portfolio projects

Build three meaningful architectural case studies instead of many small
applications.

## Project 1 --- Enterprise Cryptographic Proxy Service

**Suggested timeline:** Weeks 25--30

Build a vendor-agnostic cryptographic proxy.

**Technologies** - Java and Spring Boot. - Kubernetes. - External
KMS/HSM integrations. - Encryption and decryption APIs. - Authentication
and authorization. - Key rotation and audit logging.

**Architecture challenge:** How would you support 10,000 requests per
second while maintaining key isolation, auditability, and availability?

**Expected output** - Working prototype. - Architecture diagrams. -
Threat model. - Architecture Decision Records (ADRs). - Performance
tests.

## Project 2 --- Zero Trust Workload Identity Platform

**Suggested timeline:** Weeks 31--34

Build a workload identity and secure communication demonstration.

**Technologies** - SPIFFE/SPIRE. - Kubernetes. - mTLS. - Certificate
lifecycle management. - Policy-based authorization.

**Architecture challenge:** How can you eliminate long-lived credentials
and establish workload trust across multiple Kubernetes clusters?

**Expected output** - Working multi-service demonstration. - Security
architecture. - Identity and certificate lifecycle documentation.

## Project 3 --- Enterprise AI Security Gateway

**Suggested timeline:** Weeks 35--40

Build a security gateway around an enterprise AI application.

**Technologies** - Java or Python. - LLM integration. - RAG. - Identity
and access control. - Prompt injection testing. - Audit logging.

**Architecture challenge:** How would you prevent an AI agent from
accessing data or executing actions beyond the user's authorization?

**Expected output** - Secure AI architecture. - Threat model. -
Demonstrable prototype. - Security test cases.

You do not need to build all three as production-grade applications.
Build Project 1 in depth, and create detailed architecture designs and
working prototypes for Projects 2 and 3.

------------------------------------------------------------------------

# 4. Milestone scorecard

    Week Target achievement
  ------ ----------------------------------------------
       4 DSA patterns and Java fundamentals refreshed
       8 Ready for Senior SWE interviews
      12 Stronger HLD and distributed systems
      16 Staff-level interview preparation
      20 Security threat modelling
      24 IAM and Zero Trust architecture
      28 Enterprise KMS and PKI architecture
      32 Kubernetes security architecture
      36 AI security architecture
      40 Complete security architecture portfolio

## Weekly accountability checklist

Use this checklist at the end of each week.

### Interview preparation weeks

-   [ ] DSA practice: 4--5 problems.
-   [ ] Java / LLD: 2 focused sessions.
-   [ ] System design: 2 design exercises.
-   [ ] Security learning: 1 focused session.
-   [ ] One mock interview or timed assessment.
-   [ ] Weekly revision and mistake review.

### Architecture development weeks

-   [ ] Study architecture concepts: 3 sessions.
-   [ ] Read security standards: 2 sessions.
-   [ ] Create architecture diagrams: 2 sessions.
-   [ ] Complete practical implementation.
-   [ ] Document one architecture decision.
-   [ ] Complete weekly technical review.

------------------------------------------------------------------------

# 5. Career execution principles

1.  **Code, don't just watch.** Every Java, DSA, and architecture topic
    should involve practical work.
2.  **Maintain one engineering notebook.** Document concepts, mistakes,
    architecture decisions, and interview answers.
3.  **Draw architecture diagrams.** Use Excalidraw
    (https://excalidraw.com/) or diagrams.net
    (https://app.diagrams.net/).
4.  **Start interviewing early.** Do not wait for all 40 weeks to
    finish.
5.  **Preserve your specialization.** KMS, PKI, cryptography, and
    platform engineering are key differentiators.

## Recommended Git repository structure

``` text
career-roadmap/
├── README.md
├── phase-1-interview-preparation/
│   ├── week-01/
│   ├── week-02/
│   ├── week-03/
│   ├── week-04/
│   ├── week-05/
│   ├── week-06/
│   ├── week-07/
│   ├── week-08/
│   └── interview-notes/
├── phase-1-5-interview-execution/
│   ├── mock-interviews/
│   ├── behavioural-stories/
│   └── feedback-log/
├── phase-2-security-architecture/
│   ├── security-foundations/
│   ├── iam-zero-trust/
│   ├── cryptography-pki-kms/
│   ├── cloud-native-security/
│   ├── ai-security/
│   └── architecture-leadership/
├── projects/
│   ├── cryptographic-proxy/
│   ├── zero-trust-workload-identity/
│   └── ai-security-gateway/
└── resources/
    ├── books.md
    ├── courses.md
    └── standards-and-rfcs.md
```

## Final career direction

**Senior Software Engineer → Staff Software Engineer → Platform Security
Architect**

The immediate objective is Week 8: become interview-ready and start
converting preparation into actual interview opportunities.

The long-term objective is Week 40: demonstrate that you can design,
review, defend, and evolve enterprise security architectures.

**Execution commitment:** Two focused hours per day, six days per week.
Consistency and practical deliverables matter more than completing every
resource.
