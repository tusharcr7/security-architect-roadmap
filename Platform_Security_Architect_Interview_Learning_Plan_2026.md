# Tushar Srivastava --- Platform Security Architect Interview Learning Plan

**Target:** Senior Platform Security Engineer → Staff/Principal Security
Engineer → Platform Security Architect\
**Duration:** 16 weeks at \~15--20 hours/week\
**Fast-track:** 4 weeks if an interview is imminent\
**Primary profile:** Java + Distributed Systems + KMS + PKI +
Cryptography + Kubernetes + Security Infrastructure

------------------------------------------------------------------------

## 0. How to use this plan

This plan is based on the experience represented in your current resume
and the gaps we identified for the 2026 market.

Your existing strengths are:

-   Java/backend engineering
-   distributed systems
-   Key Management Systems (KMS)
-   cryptography
-   PKI
-   TLS
-   certificate lifecycle management
-   Kubernetes
-   Docker
-   microservice-based cryptographic proxy
-   Prometheus/Grafana
-   IAM/authentication
-   production troubleshooting

Your main learning gaps are:

-   deeper Kubernetes internals and Kubernetes security
-   cloud security architecture, especially AWS
-   Terraform/IaC
-   advanced IAM/OAuth/OIDC
-   SPIFFE/SPIRE and workload identity
-   Zero Trust architecture
-   threat modeling
-   DevSecOps/software supply-chain security
-   advanced observability
-   AI/LLM security
-   architect-level system design
-   deeper Java concurrency
-   continued DSA/interview coding

### Important rule about technologies you do not have production experience with

Do **not** claim production experience you do not have.

You can learn fundamentals of AWS, Terraform, SPIFFE, AI security, etc.
quickly, but interviewers can distinguish real production depth from
tutorial knowledge.

A good interview statement is:

> "I haven't used Terraform extensively in production, but I have built
> security infrastructure and Kubernetes services. I have implemented
> Terraform-based cloud-security labs and understand IaC, modules,
> state, IAM policies and security guardrails."

Your existing KMS/PKI/platform-security experience is your
differentiator. The goal is to add cloud/workload/architecture depth
around it.

------------------------------------------------------------------------

# 1. Target interview profile

By the end of this plan, you should be able to say:

> **I am a senior software engineer specializing in platform security.
> I've built KMS and cryptographic infrastructure, PKI and
> Kubernetes-based security services. I understand how cryptographic
> primitives translate into secure distributed systems, and I can design
> cloud-native security platforms using IAM, workload identity, mTLS,
> Kubernetes and infrastructure-as-code.**

You should be able to whiteboard an architecture like:

``` text
                   ┌───────────────┐
                   │   Application │
                   └───────┬───────┘
                           │
                         mTLS
                           │
                   ┌───────▼───────┐
                   │ Workload       │
                   │ Identity       │
                   │ SPIFFE/SPIRE   │
                   └───────┬───────┘
                           │
                 ┌─────────▼─────────┐
                 │ Security Platform  │
                 │                   │
                 │ PKI   KMS   IAM    │
                 │ CRL   OCSP  Audit  │
                 └─────────┬─────────┘
                           │
                   ┌───────▼───────┐
                   │ External KMS   │
                   │ / HSM          │
                   └───────────────┘
```

And explain every component, trust boundary, threat, failure mode and
trade-off.

------------------------------------------------------------------------

# 2. Learning priority

  Area                                Priority
  ------------------------------- ------------
  KMS / Cryptography                ⭐⭐⭐⭐⭐
  PKI / TLS / mTLS                  ⭐⭐⭐⭐⭐
  Security System Design            ⭐⭐⭐⭐⭐
  Kubernetes internals/security     ⭐⭐⭐⭐⭐
  IAM / Authorization               ⭐⭐⭐⭐⭐
  Java / Distributed Systems          ⭐⭐⭐⭐
  Cloud -- AWS                        ⭐⭐⭐⭐
  Terraform                           ⭐⭐⭐⭐
  SPIFFE/SPIRE                        ⭐⭐⭐⭐
  Observability                         ⭐⭐⭐
  DevSecOps                             ⭐⭐⭐
  AI Security                           ⭐⭐⭐
  Kafka/Event-driven                      ⭐⭐
  Python                                  ⭐⭐
  DSA                                 ⭐⭐⭐⭐

Do **not** spend several weeks learning Python while your
KMS/PKI/system-design background remains your strongest differentiator.

------------------------------------------------------------------------

# 3. Interview baseline --- create these before Week 1

Create five personal notes/documents.

## Document 1 --- My Projects

Write detailed explanations of:

1.  ServiceNow instance-based PKI
2.  Cryptographic proxy
3.  External KMS integration
4.  Certificate lifecycle
5.  CRL/OCSP
6.  Kubernetes deployment
7.  Docker/microservices
8.  Prometheus monitoring
9.  Airtel ATOM
10. Optimus View

For every project use:

``` text
Problem
↓
Requirements
↓
Architecture
↓
My contribution
↓
Technology
↓
Security
↓
Scalability
↓
Failure handling
↓
Performance
↓
Trade-offs
↓
Result
```

This becomes your behavioral + system-design interview database.

## Document 2 --- Architecture diagrams

Maintain diagrams for:

-   KMS
-   PKI
-   TLS
-   mTLS
-   cryptographic proxy
-   Kubernetes security
-   SPIFFE/SPIRE
-   AWS security
-   Zero Trust
-   AI agent security

## Document 3 --- Interview questions

Maintain a running list of:

-   cryptography questions
-   PKI/TLS questions
-   Kubernetes questions
-   cloud/IAM questions
-   system-design questions
-   Java questions
-   behavioral questions

## Document 4 --- STAR stories

Prepare at least 10 stories:

-   difficult production issue
-   performance improvement
-   security issue
-   reliability problem
-   disagreement with another engineer
-   design decision
-   incident
-   mentoring
-   leadership without authority
-   project with measurable impact

## Document 5 --- Numbers

Memorize your actual measurable outcomes:

-   ATOM failure reduction: **80%**
-   Optimus operational dependency reduction: **95%**
-   Oracle Cloud adapter API efficiency: **25%**
-   API design efficiency: **15%**
-   TCS REST integration efficiency: **20%**
-   government project success improvement: **20%**

Never invent additional numbers.

------------------------------------------------------------------------

# PHASE 1 --- Cryptography mastery

## Weeks 1--2

This should be one of your deepest areas.

The goal is not introductory knowledge. The goal is to be able to
explain cryptographic design decisions at senior/staff level.

------------------------------------------------------------------------

## Week 1 --- Cryptographic foundations

### Day 1 --- Symmetric cryptography

Learn:

-   AES
-   AES-128/192/256
-   CBC
-   GCM
-   CTR
-   ECB
-   IV vs nonce
-   confidentiality
-   integrity
-   authenticated encryption

Be able to answer:

> Why is AES-GCM preferable to AES-CBC in many modern applications?

> Why is ECB insecure?

Free resources:

-   NIST AES/GCM standards:
    https://csrc.nist.gov/projects/block-cipher-techniques
-   OWASP Cryptographic Storage Cheat Sheet:
    https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html

------------------------------------------------------------------------

### Day 2 --- AES-GCM deeply

Understand:

``` text
Plaintext
   ↓
AES-GCM
   ↓
Ciphertext + Authentication Tag
```

Master:

-   nonce/IV
-   authentication tag
-   AAD
-   encryption
-   integrity
-   96-bit nonce
-   nonce reuse
-   consequences of GCM nonce reuse

Free resource:

-   OWASP Cryptographic Storage Cheat Sheet:
    https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html

------------------------------------------------------------------------

### Day 3 --- Asymmetric cryptography

Master:

-   RSA
-   ECC
-   ECDSA
-   EdDSA
-   Diffie-Hellman
-   ECDH
-   key exchange
-   digital signatures

Interview question:

> Why don't we simply use RSA to encrypt everything?

Free resource:

-   NIST Cryptographic Standards and Guidelines:
    https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines

------------------------------------------------------------------------

### Day 4 --- Hashing

Understand:

-   SHA-256
-   SHA-384
-   SHA-512
-   collision resistance
-   preimage resistance
-   password hashing
-   HMAC
-   digital signature vs MAC

Free resource:

-   OWASP Password Storage Cheat Sheet:
    https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html

------------------------------------------------------------------------

### Day 5 --- Key management

This is especially important for you.

Master:

``` text
Root Key
   ↓
KEK
   ↓
DEK
   ↓
Encrypted Data
```

Understand:

-   KEK
-   DEK
-   envelope encryption
-   key hierarchy
-   key rotation
-   key versioning
-   key destruction
-   key backup
-   key recovery
-   key compromise
-   cryptographic erasure
-   crypto-agility

Free resources:

-   AWS KMS best practices:
    https://docs.aws.amazon.com/prescriptive-guidance/latest/aws-kms-best-practices/introduction.html
-   OWASP Cryptographic Storage:
    https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html

------------------------------------------------------------------------

### Day 6 --- HSM / KMS / Secrets

Compare:

-   HSM
-   KMS
-   Secrets Manager
-   Vault
-   application-managed keys

Be able to answer:

> Why should private keys never leave an HSM?

> What happens when a KMS node goes down?

> How do you design a highly available KMS?

------------------------------------------------------------------------

### Day 7 --- Interview day

Without notes, explain:

1.  AES-GCM
2.  RSA vs ECC
3.  HMAC vs signature
4.  KEK vs DEK
5.  envelope encryption
6.  KMS architecture
7.  HSM
8.  key rotation
9.  nonce reuse
10. crypto-agility

Record yourself answering.

------------------------------------------------------------------------

# PHASE 2 --- PKI / TLS mastery

## Week 3

This is your second major differentiator.

You already have real-world experience with instance-based PKI, CA
workflows, certificate lifecycle, CRL/OCSP and certificate validation.

Now reach architect-level understanding.

------------------------------------------------------------------------

## Day 1 --- PKI fundamentals

Master:

``` text
Root CA
   ↓
Intermediate CA
   ↓
Issuing CA
   ↓
Certificate
```

Understand:

-   Root CA
-   intermediate CA
-   trust chain
-   certificate signing
-   CSR
-   SAN
-   CN
-   EKU
-   Key Usage
-   Basic Constraints
-   OID

Free resources:

-   RFC 5280: https://www.rfc-editor.org/rfc/rfc5280
-   Let's Encrypt documentation: https://letsencrypt.org/docs/

------------------------------------------------------------------------

## Day 2 --- Certificate lifecycle

Master:

``` text
Generate key
     ↓
Create CSR
     ↓
Submit
     ↓
Validate
     ↓
Sign
     ↓
Issue certificate
     ↓
Deploy
     ↓
Renew
     ↓
Revoke
```

Design an automated certificate lifecycle platform.

------------------------------------------------------------------------

## Day 3 --- TLS 1.2 / TLS 1.3

Understand the handshake deeply.

Know:

-   certificate validation
-   trust store
-   CA
-   SNI
-   ALPN
-   forward secrecy
-   ECDHE
-   cipher suites
-   TLS 1.2 vs TLS 1.3
-   session resumption

Free resource:

-   RFC 8446 --- TLS 1.3: https://www.rfc-editor.org/rfc/rfc8446

------------------------------------------------------------------------

## Day 4 --- mTLS

Master:

``` text
Client certificate
        +
Server certificate
        +
Mutual validation
        =
mTLS
```

Interview:

> How would you implement mTLS between 10,000 Kubernetes microservices?

This leads directly into SPIFFE/SPIRE.

------------------------------------------------------------------------

## Day 5 --- CRL / OCSP

Understand:

-   CRL
-   delta CRL
-   OCSP
-   OCSP stapling
-   revocation latency
-   caching
-   stale CRL
-   CRL size
-   availability vs revocation freshness

------------------------------------------------------------------------

## Day 6 --- PKI architecture

Design:

> Multi-tenant PKI service for 1 million certificates.

Discuss:

-   CA hierarchy
-   tenant isolation
-   certificate issuance
-   rate limiting
-   storage
-   revocation
-   CRL generation
-   OCSP
-   caching
-   HA
-   disaster recovery
-   CA key protection

------------------------------------------------------------------------

## Day 7 --- Interview

Whiteboard:

> Design a Certificate Management Platform.

------------------------------------------------------------------------

# PHASE 3 --- Kubernetes mastery

## Weeks 4--5

Your resume includes a Kubernetes-based cryptographic proxy and
Docker/microservices.

Therefore, interviewers can reasonably ask you about Kubernetes
internals rather than only deployment basics.

------------------------------------------------------------------------

# Week 4 --- Kubernetes fundamentals

### Day 1

Learn:

-   Pod
-   Deployment
-   ReplicaSet
-   StatefulSet
-   DaemonSet
-   Job
-   CronJob

### Day 2 --- Networking

``` text
Pod
 ↓
Service
 ↓
Ingress
 ↓
Load Balancer
```

Understand:

-   ClusterIP
-   NodePort
-   LoadBalancer
-   Ingress
-   DNS
-   kube-proxy
-   CNI

### Day 3 --- Control plane

``` text
API Server
    |
    +-- etcd
    |
    +-- Scheduler
    |
    +-- Controller Manager
```

Understand what happens when:

``` bash
kubectl apply -f deployment.yaml
```

### Day 4 --- Security

Learn:

-   ServiceAccount
-   RBAC
-   Secrets
-   NetworkPolicy
-   Pod Security
-   admission control
-   securityContext
-   capabilities
-   container isolation

### Day 5 --- Resources

Learn:

-   CPU requests
-   CPU limits
-   memory requests
-   memory limits
-   QoS
-   HPA
-   VPA
-   cluster autoscaling

### Day 6 --- Reliability

Learn:

-   readiness probe
-   liveness probe
-   startup probe
-   rolling deployment
-   graceful shutdown
-   PodDisruptionBudget

### Day 7 --- Interview

> Design a highly available Kubernetes-based cryptographic proxy.

Free resources:

-   Kubernetes security documentation:
    https://kubernetes.io/docs/concepts/security/
-   Kubernetes architecture:
    https://kubernetes.io/docs/concepts/architecture/
-   Kubernetes networking:
    https://kubernetes.io/docs/concepts/cluster-administration/networking/
-   Kubernetes RBAC:
    https://kubernetes.io/docs/reference/access-authn-authz/rbac/
-   Kubernetes RBAC good practices:
    https://kubernetes.io/docs/concepts/security/rbac-good-practices/

------------------------------------------------------------------------

# Week 5 --- Advanced Kubernetes security

Learn:

-   container escape
-   image security
-   image signing
-   admission controllers
-   Kyverno
-   OPA/Gatekeeper
-   NetworkPolicy
-   RBAC
-   secrets
-   CSI
-   workload identity
-   service mesh
-   mTLS

Also understand:

-   Pod Security Standards
-   Pod Security Admission
-   API server protection
-   encryption at rest
-   etcd security
-   node security
-   multi-tenancy

Free resources:

-   Kubernetes security: https://kubernetes.io/docs/concepts/security/
-   Kubernetes policies: https://kubernetes.io/docs/concepts/policy/
-   Kubernetes Pod Security Standards:
    https://kubernetes.io/docs/concepts/security/pod-security-standards/
-   Kubernetes network policies:
    https://kubernetes.io/docs/concepts/services-networking/network-policies/

------------------------------------------------------------------------

# PHASE 4 --- SPIFFE / SPIRE

## Week 6

This is one of the highest-ROI technologies for you because it connects:

**PKI + TLS + Kubernetes + IAM + Zero Trust**

SPIFFE provides workload identity for dynamic distributed environments.
SPIRE is a production implementation of the SPIFFE APIs and performs
node/workload attestation and SVID issuance.

Free official resources:

-   SPIFFE: https://spiffe.io/
-   SPIFFE specifications: https://spiffe.io/docs/latest/spiffe-specs/
-   SPIRE concepts:
    https://spiffe.io/docs/latest/spire-about/spire-concepts/
-   SPIFFE Workload API:
    https://spiffe.io/docs/latest/spiffe-specs/spiffe_workload_api/
-   SPIRE documentation:
    https://spiffe.io/docs/latest/spire-about/spire-concepts/

------------------------------------------------------------------------

## Day 1 --- SPIFFE ID

Learn:

``` text
spiffe://prod.example.com/service/payment
```

Understand:

-   trust domain
-   workload identity
-   identity namespace
-   selectors

------------------------------------------------------------------------

## Day 2 --- SVID

Learn:

``` text
X.509-SVID
JWT-SVID
```

Understand when each is useful.

------------------------------------------------------------------------

## Day 3 --- SPIRE architecture

``` text
             SPIRE Server
                  |
          ┌───────┴───────┐
          ↓               ↓
     SPIRE Agent      SPIRE Agent
          ↓               ↓
       Workload         Workload
```

Understand:

-   SPIRE Server
-   SPIRE Agent
-   registration
-   node attestation
-   workload attestation
-   selectors
-   trust bundles

------------------------------------------------------------------------

## Day 4 --- Workload API

Understand:

``` text
Application
     ↓
SPIFFE Workload API
     ↓
SVID
```

The Workload API provides access to workload identities and trust
bundles.

------------------------------------------------------------------------

## Day 5 --- SPIFFE + Kubernetes

``` text
Kubernetes Pod
       ↓
SPIRE Agent
       ↓
Workload Attestation
       ↓
SVID
       ↓
mTLS
       ↓
Other Service
```

------------------------------------------------------------------------

## Day 6 --- Compare identity models

Be able to compare:

-   Kubernetes ServiceAccount
-   SPIFFE identity
-   JWT
-   X.509 certificate
-   mTLS identity

------------------------------------------------------------------------

## Day 7 --- Architect question

> Design workload identity for 100,000 microservices across multiple
> Kubernetes clusters.

------------------------------------------------------------------------

# PHASE 5 --- IAM / Authorization

## Week 7

Your resume already includes IAM/JWT/authentication. Now take it to
architecture level.

Learn:

### Authentication

> Who are you?

### Authorization

> What are you allowed to do?

### Auditing

> What did you do?

Master:

-   RBAC
-   ABAC
-   PBAC
-   OAuth 2.0
-   OIDC
-   JWT
-   access tokens
-   refresh tokens
-   scopes
-   claims
-   service identity
-   workload identity
-   least privilege
-   policy evaluation
-   policy inheritance
-   cross-account authorization

Architecture:

``` text
Human Identity
      ↓
     IAM
      ↓
Temporary Credentials
      ↓
Cloud Resource
```

and:

``` text
Workload
    ↓
Workload Identity
    ↓
Short-lived Credential
    ↓
KMS
```

Free resources:

-   OAuth 2.0 RFC: https://www.rfc-editor.org/rfc/rfc6749
-   OpenID Connect: https://openid.net/developers/how-connect-works/
-   AWS IAM best practices:
    https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html
-   OWASP Authorization Cheat Sheet:
    https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html

------------------------------------------------------------------------

# PHASE 6 --- AWS Security

## Weeks 8--9

You do not need to become an AWS DevOps engineer.

You need cloud security architecture knowledge.

Focus on:

``` text
IAM
KMS
VPC
EC2
EKS
S3
RDS
CloudTrail
CloudWatch
Secrets Manager
```

------------------------------------------------------------------------

# Week 8 --- IAM + KMS

## IAM

Master:

-   IAM user
-   IAM role
-   policy
-   trust policy
-   resource policy
-   permission boundary
-   STS
-   temporary credentials
-   cross-account access
-   conditions
-   Access Analyzer

AWS recommends federation/temporary credentials for humans and
workloads, least privilege, conditions, Access Analyzer and permissions
guardrails.

Free resource:

https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html

## KMS

Architecture:

``` text
Application
     ↓
IAM
     ↓
KMS
     ↓
CMK
     ↓
DEK
```

Learn:

-   key policy
-   IAM policy
-   grants
-   encryption context
-   key rotation
-   aliases
-   multi-region keys
-   envelope encryption

Free resources:

-   AWS KMS best practices:
    https://docs.aws.amazon.com/prescriptive-guidance/latest/aws-kms-best-practices/introduction.html
-   KMS IAM policy best practices:
    https://docs.aws.amazon.com/kms/latest/developerguide/iam-policies-best-practices.html
-   AWS KMS developer guide:
    https://docs.aws.amazon.com/kms/latest/developerguide/

------------------------------------------------------------------------

# Week 9 --- AWS architecture

## VPC

``` text
VPC
├── Public subnet
└── Private subnet
       ↓
      NAT
       ↓
    Internet
```

Understand:

-   subnet
-   route table
-   security group
-   NACL
-   NAT Gateway
-   Internet Gateway
-   VPC endpoint
-   PrivateLink

## EKS

``` text
EKS
 ↓
Control Plane
 ↓
Worker Nodes
 ↓
Pods
```

Security:

-   IAM
-   RBAC
-   ServiceAccounts
-   workload identity
-   secrets
-   network policy

Free resources:

-   AWS Well-Architected Security Pillar:
    https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/
-   AWS EKS security:
    https://docs.aws.amazon.com/eks/latest/best-practices/security.html
-   AWS VPC documentation:
    https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html

------------------------------------------------------------------------

# PHASE 7 --- Terraform / IaC

## Week 10

This is an important cloud-security architecture gap.

Learn:

``` hcl
resource "aws_s3_bucket" "secure_bucket" {
  bucket = "secure-data"
}
```

Master:

-   providers
-   resources
-   variables
-   outputs
-   modules
-   state
-   remote state
-   plan
-   apply
-   destroy
-   dependencies
-   workspaces
-   secrets handling
-   drift
-   policy as code

Free resources:

-   Terraform language:
    https://developer.hashicorp.com/terraform/language
-   Terraform tutorials:
    https://developer.hashicorp.com/terraform/tutorials
-   Terraform AWS provider:
    https://registry.terraform.io/providers/hashicorp/aws/latest/docs

## Hands-on project

Build:

> Secure AWS KMS + S3 + IAM infrastructure using Terraform.

Architecture:

``` text
Terraform
    |
    +---- IAM
    |
    +---- KMS
    |
    +---- S3
    |
    +---- CloudTrail
```

Implement:

-   encrypted S3
-   KMS key
-   least privilege
-   logging
-   bucket policy
-   IAM role
-   no hard-coded secrets

------------------------------------------------------------------------

# PHASE 8 --- System Design + Distributed Systems

## Weeks 11--12

At your experience level, do not prepare only LeetCode.

Prepare security-focused distributed-system design.

------------------------------------------------------------------------

# Week 11 --- Distributed systems

Master:

## Scalability

-   horizontal scaling
-   vertical scaling
-   sharding
-   partitioning
-   replication

## Reliability

-   retries
-   timeouts
-   circuit breakers
-   backoff
-   idempotency
-   failover

## Consistency

-   strong consistency
-   eventual consistency
-   quorum
-   leader/follower
-   consensus basics

## Performance

-   caching
-   connection pooling
-   batching
-   asynchronous processing
-   queues
-   backpressure

Free resources:

-   MIT 6.5840 Distributed Systems: https://pdos.csail.mit.edu/6.5840/
-   MIT distributed systems lecture playlist:
    https://www.youtube.com/watch?v=cQP8WApzIQQ
-   Martin Kleppmann talks/material: https://martin.kleppmann.com/

------------------------------------------------------------------------

# Week 12 --- Security architecture system designs

Be able to design these from scratch:

## 1. KMS

> Design a highly available KMS.

## 2. PKI

> Design certificate management for 10 million certificates.

## 3. Secrets management

> Design a centralized secrets platform.

## 4. Cryptographic proxy

> Design a vendor-agnostic KMS proxy.

## 5. Workload identity

> Design SPIFFE-based identity for Kubernetes.

## 6. mTLS

> Design mTLS for 100k microservices.

## 7. Certificate revocation

> Design CRL/OCSP infrastructure for millions of certificates.

## 8. Audit system

> Design an immutable security audit platform.

## 9. Zero Trust

> Design Zero Trust for a microservice platform.

## 10. Multi-cloud security

> Design a secure multi-cloud platform.

For every design, always cover:

``` text
Requirements
↓
Threat model
↓
Trust boundaries
↓
API
↓
Data model
↓
Architecture
↓
Scaling
↓
Caching
↓
Consistency
↓
Availability
↓
Failure modes
↓
Security controls
↓
Observability
↓
Disaster recovery
↓
Trade-offs
```

------------------------------------------------------------------------

# PHASE 9 --- AI / LLM Security

## Week 13

Do not spend weeks learning machine learning.

Your goal:

> **Security engineer who understands how AI systems create new security
> boundaries.**

Learn:

-   prompt injection
-   indirect prompt injection
-   jailbreaks
-   sensitive information disclosure
-   excessive agency
-   insecure tool use
-   insecure output handling
-   RAG security
-   vector database access control
-   tenant isolation
-   model/data supply chain
-   model theft
-   agent identity
-   agent authorization
-   tool authorization
-   auditability
-   data leakage
-   secrets protection

Free resources:

-   OWASP GenAI Security Project: https://genai.owasp.org/
-   OWASP Top 10 for LLM Applications:
    https://genai.owasp.org/llm-top-10/
-   OWASP AI Exchange: https://owasp.org/www-project-ai-exchange/
-   NIST AI Risk Management Framework:
    https://www.nist.gov/itl/ai-risk-management-framework

## AI agent architecture

Think:

``` text
              User
                |
                ↓
          API Gateway
                |
             IAM/Auth
                |
                ↓
            AI Agent
             /    \
            /      \
           ↓        ↓
         RAG       Tools
          |          |
          ↓          ↓
       Vector DB   Backend APIs
```

Every connection needs:

**Identity + Authentication + Authorization + Audit**

## AI workload identity

Combine your new skills:

``` text
AI Agent Pod
     ↓
SPIFFE Identity
     ↓
Authorization Policy
     ↓
KMS
     ↓
Encrypted Model/Data
```

This is a strong architect-level topic for your profile.

------------------------------------------------------------------------

# PHASE 10 --- DevSecOps / Software Supply Chain

## Week 14

Learn enough to explain:

``` text
Developer
   ↓
Git
   ↓
CI
   ↓
SAST
   ↓
SCA
   ↓
Secrets Scan
   ↓
Container Scan
   ↓
IaC Scan
   ↓
SBOM
   ↓
Image Signing
   ↓
Deploy
   ↓
Kubernetes
   ↓
Runtime Monitoring
```

Learn:

-   SAST
-   SCA
-   secrets scanning
-   container scanning
-   IaC scanning
-   SBOM
-   image signing
-   provenance
-   software supply-chain security
-   CI/CD security
-   dependency security
-   artifact verification

Free resources:

-   OpenSSF free training: https://openssf.org/training/
-   Developing Secure Software LFD121:
    https://openssf.org/training/courses/
-   Sigstore course:
    https://openssf.org/training/securing-your-software-supply-chain-with-sigstore-course/
-   Sigstore: https://www.sigstore.dev/
-   SLSA: https://slsa.dev/

The OpenSSF LFD121 course is free and self-paced; the organization says
it takes roughly 14--18 hours. The Sigstore LFS182 course is also free
and self-paced and covers Cosign, Fulcio and Rekor.

------------------------------------------------------------------------

# PHASE 11 --- Observability

## Week 15

You already have Prometheus/Grafana experience, so deepen it.

## Metrics

``` text
Requests/sec
Latency
Error rate
CPU
Memory
Queue depth
```

## Golden signals

-   latency
-   traffic
-   errors
-   saturation

## Prometheus

Understand:

-   metrics
-   labels
-   counters
-   gauges
-   histograms
-   percentile latency
-   PromQL
-   recording rules
-   alerting
-   cardinality

Free resources:

-   Prometheus concepts: https://prometheus.io/docs/concepts/
-   PromQL basics:
    https://prometheus.io/docs/prometheus/latest/querying/basics/
-   Prometheus getting started:
    https://prometheus.io/docs/prometheus/latest/getting_started/

## Security-specific metrics

### KMS

``` text
key_operations_total
encrypt_latency
decrypt_latency
unwrap_latency
failed_operations
kms_provider_errors
```

### PKI

``` text
certificate_issuance_rate
certificate_expiry_count
revocation_count
ocsp_latency
crl_generation_time
```

### Kubernetes

``` text
pod_restart_count
api_server_errors
container_cpu
container_memory
network_errors
```

## Learn observability architecture

Understand:

``` text
Application
   |
   +---- Metrics
   |
   +---- Logs
   |
   +---- Traces
   |
   ↓
Observability Platform
```

Optional next step:

-   OpenTelemetry: https://opentelemetry.io/docs/

------------------------------------------------------------------------

# PHASE 12 --- Java + DSA

## Throughout all 16 weeks

Do not stop DSA preparation.

Your current preparation includes:

-   HashMap
-   HashSet
-   Two Sum
-   Three Sum
-   Group Anagrams
-   Top K Frequent
-   arrays
-   heaps

Continue with **5 quality problems/week**.

------------------------------------------------------------------------

## DSA priority

### Tier 1

-   HashMap
-   HashSet
-   Arrays
-   Strings
-   Two pointers
-   Sliding window
-   Binary search
-   Stack
-   Queue
-   Heap

### Tier 2

-   Linked list
-   Trees
-   BFS
-   DFS
-   Graphs
-   Intervals

### Tier 3

-   Dynamic programming
-   Backtracking
-   Advanced graph

------------------------------------------------------------------------

# Java interview preparation

Be extremely strong in:

## Collections

-   HashMap
-   HashSet
-   ArrayList
-   LinkedList
-   PriorityQueue
-   TreeMap
-   TreeSet
-   equals/hashCode
-   Comparable vs Comparator

## Concurrency

Very important at your senior level.

Learn:

-   Thread
-   Runnable
-   ExecutorService
-   CompletableFuture
-   synchronized
-   volatile
-   atomic classes
-   locks
-   ConcurrentHashMap
-   race conditions
-   deadlocks
-   starvation
-   livelock
-   thread pools
-   memory visibility
-   happens-before
-   producer/consumer
-   backpressure

Free resources:

-   Oracle Java concurrency tutorial:
    https://docs.oracle.com/javase/tutorial/essential/concurrency/
-   Dev.java concurrency: https://dev.java/learn/

------------------------------------------------------------------------

# 13. Hands-on projects

Do not only watch courses.

Build three portfolio/interview projects.

------------------------------------------------------------------------

# Project 1 --- Mini KMS

### Java + Spring Boot

Architecture:

``` text
                KMS API
                  |
        ┌─────────┴──────────┐
        ↓                    ↓
   Key Manager          Crypto Engine
        |                    |
        ↓                    ↓
   Key Metadata          AES-GCM
        |
        ↓
   Key Versions
```

APIs:

``` text
POST /keys
POST /keys/{id}/rotate
POST /encrypt
POST /decrypt
POST /wrap
POST /unwrap
GET  /keys/{id}
```

Add:

-   RBAC
-   audit logs
-   key versions
-   rotation
-   caching
-   rate limiting
-   idempotency
-   metrics
-   failure handling
-   provider abstraction

Interview questions to prepare:

-   Why envelope encryption?
-   How do you rotate keys?
-   What is cached?
-   What must never be cached?
-   How do you prevent unauthorized unwrap?
-   How do you handle provider failure?
-   How do you make operations idempotent?
-   How do you scale?
-   How do you audit key usage?

------------------------------------------------------------------------

# Project 2 --- PKI + SPIFFE

Build:

``` text
Kubernetes
     |
     ↓
SPIRE
     |
     ↓
Workload Identity
     |
     ↓
X.509 SVID
     |
     ↓
mTLS
     |
     ↓
Java Microservice
```

Implement/understand:

-   workload registration
-   node/workload attestation
-   SVID issuance
-   trust bundles
-   certificate rotation
-   mTLS
-   authorization based on workload identity

------------------------------------------------------------------------

# Project 3 --- Secure AI service

Architecture:

``` text
              User
                |
                ↓
          API Gateway
                |
             IAM/Auth
                |
                ↓
            AI Agent
             /    \
            /      \
           ↓        ↓
         RAG       Tools
          |          |
          ↓          ↓
       Vector DB   Backend APIs
```

Security:

``` text
SPIFFE identity
      +
RBAC
      +
Network policy
      +
KMS
      +
Audit
      +
Prompt-injection defenses
      +
Tool authorization
```

------------------------------------------------------------------------

# 14. Weekly schedule

## Monday--Friday

**2.5 hours/day**

``` text
60 min — Core security/cloud topic
45 min — Hands-on coding/lab
30 min — System design
15 min — Interview questions
```

## Saturday

**4 hours**

``` text
2 hr — Architecture/project
1 hr — DSA
1 hr — Mock interview
```

## Sunday

**3 hours**

``` text
1 hr — Revision
1 hr — System design
1 hr — Behavioral/project discussion
```

Total:

**\~19--20 hours/week**

If you only have 10 hours/week, stretch the plan to approximately 24
weeks.

------------------------------------------------------------------------

# 15. 16-week roadmap

  Week   Primary Focus            Deliverable
  ------ ------------------------ --------------------------------
  1      Symmetric cryptography   AES-GCM deep dive
  2      KMS/HSM                  Mini KMS architecture
  3      PKI/TLS                  Certificate platform design
  4      Kubernetes               Kubernetes internals
  5      Kubernetes Security      Secure Kubernetes architecture
  6      SPIFFE/SPIRE             Workload identity lab
  7      IAM/OAuth/OIDC           IAM architecture
  8      AWS Security             IAM + KMS + VPC
  9      AWS/EKS                  Secure EKS architecture
  10     Terraform                IaC security project
  11     Distributed Systems      Scalability/reliability
  12     Security System Design   5 architecture problems
  13     AI Security              Secure AI architecture
  14     DevSecOps                Secure CI/CD
  15     Observability            Prometheus/security metrics
  16     Interview Mode           Mock interviews

**DSA + Java concurrency continue every week.**

------------------------------------------------------------------------

# 16. The 30 questions you MUST be able to answer

## Cryptography

1.  AES-GCM vs AES-CBC?
2.  Why is nonce reuse dangerous?
3.  RSA vs ECC?
4.  HMAC vs digital signature?
5.  What is envelope encryption?
6.  KEK vs DEK?
7.  How do you rotate encryption keys?
8.  What happens if a key is compromised?

## PKI

9.  Explain certificate chain.
10. Root CA vs intermediate CA?
11. What is a CSR?
12. SAN vs CN?
13. CRL vs OCSP?
14. How would you design PKI for millions of certificates?
15. How do you protect CA private keys?

## TLS

16. Explain TLS 1.3 handshake.
17. Why ECDHE?
18. What is forward secrecy?
19. How does certificate validation work?
20. How would you implement mTLS?

## Kubernetes

21. What happens after `kubectl apply`?
22. How does Kubernetes networking work?
23. How does Kubernetes RBAC work?
24. How do you secure Kubernetes Secrets?
25. How do you secure a Kubernetes workload?

## SPIFFE

26. What is SPIFFE?
27. What is an SVID?
28. SPIFFE vs Kubernetes ServiceAccount?
29. How does SPIRE issue identity?
30. How would SPIFFE enable mTLS between 100k services?

------------------------------------------------------------------------

# 17. Architect-level questions

Eventually you should be able to handle these without notes:

1.  Design a multi-tenant KMS.
2.  Design a cloud PKI platform.
3.  Design a cryptographic proxy supporting AWS KMS, Azure Key Vault and
    an HSM.
4.  Design workload identity for 50,000 Kubernetes services.
5.  Design mTLS across multiple Kubernetes clusters.
6.  Design a certificate revocation infrastructure.
7.  Design a secrets management platform.
8.  Design an AI agent security platform.
9.  Design a zero-trust architecture for microservices.
10. Design a secure multi-cloud platform.

------------------------------------------------------------------------

# 18. Interview readiness levels

Do not judge readiness by:

> "I finished the course."

Use these five levels.

## Level 1 --- Explain

Example:

> What is envelope encryption?

You answer immediately.

## Level 2 --- Implement

Example:

> Implement AES-GCM encryption in Java.

You can code it safely.

## Level 3 --- Design

Example:

> Design a KMS.

You can whiteboard it.

## Level 4 --- Defend

Interviewer:

> Why did you use a cache?

Strong answer:

> Because KMS operations can be expensive, but I would not
> indiscriminately cache plaintext keys. I would define exactly what can
> be cached, TTL and invalidation semantics, versioning, security
> boundaries and failure behavior.

## Level 5 --- Troubleshoot

Interviewer:

> KMS latency suddenly jumps from 50 ms to 10 seconds. What do you do?

Think:

``` text
Metrics
 ↓
Logs
 ↓
Tracing
 ↓
Dependency health
 ↓
Connection pool
 ↓
KMS provider
 ↓
Network
 ↓
Retries
 ↓
Thread pool
 ↓
Queue saturation
 ↓
Thundering herd
```

This is senior/staff-level thinking.

------------------------------------------------------------------------

# 19. Four-week emergency interview plan

If you suddenly get an interview in four weeks:

## Week 1

**Cryptography + KMS + PKI**

-   AES-GCM
-   RSA/ECC
-   HMAC
-   envelope encryption
-   KMS
-   HSM
-   key rotation
-   certificate chains
-   CRL/OCSP

## Week 2

**TLS + mTLS + Kubernetes security**

-   TLS 1.3
-   mTLS
-   Kubernetes architecture
-   RBAC
-   NetworkPolicy
-   Secrets
-   admission control
-   container security

## Week 3

**IAM + AWS KMS + EKS + SPIFFE**

-   IAM
-   roles
-   policies
-   STS
-   KMS
-   VPC
-   EKS
-   SPIFFE
-   SPIRE
-   SVIDs
-   workload identity

## Week 4

**Security system design + DSA + behavioral**

Focus on:

-   KMS design
-   PKI design
-   cryptographic proxy
-   workload identity
-   mTLS
-   Zero Trust
-   AI security
-   5 DSA problems/week
-   STAR stories

Last three days:

``` text
Morning
Security interview

Afternoon
System design

Evening
DSA

Night
Project + behavioral revision
```

------------------------------------------------------------------------

# 20. Your strongest career story

Your skill progression should look like:

``` text
Java / Backend Engineering
        ↓
Distributed Systems
        ↓
Cryptography
        ↓
KMS
        ↓
PKI / TLS / mTLS
        ↓
Kubernetes + Docker
        ↓
Cryptographic Proxy / Security Platform
        ↓
SPIFFE / Workload Identity
        ↓
Zero Trust
        ↓
Cloud Security
        ↓
AI / LLM Security
```

This is a coherent progression, not a random technology checklist.

------------------------------------------------------------------------

# 21. Current-market capability map

## Already strong

-   Java
-   backend engineering
-   distributed systems
-   KMS
-   cryptography
-   PKI
-   TLS
-   certificate lifecycle
-   Kubernetes
-   Docker
-   microservices
-   Prometheus/Grafana
-   IAM/JWT
-   production troubleshooting

## Need deeper interview preparation

-   security architecture
-   Kubernetes internals
-   Kubernetes security
-   advanced IAM
-   distributed-system trade-offs
-   system design
-   observability architecture

## Need to learn / strengthen

-   AWS security architecture
-   EKS
-   Terraform/IaC
-   SPIFFE/SPIRE
-   workload identity
-   Zero Trust
-   DevSecOps
-   software supply-chain security
-   AI/LLM security

## Optional later

-   Kafka
-   Python
-   service mesh internals
-   advanced policy engines
-   advanced multi-cloud architecture

------------------------------------------------------------------------

# 22. What NOT to do

Do not try to become:

-   generic DevOps engineer
-   generic cloud engineer
-   generic AI engineer
-   generic cybersecurity analyst

Your advantage is:

> **Software engineer who understands security infrastructure deeply.**

The goal is not:

> "I know 50 cloud technologies."

The goal is:

> "I can design and build secure distributed platforms."

------------------------------------------------------------------------

# 23. Final target profile

Aim for:

``` text
                    PLATFORM SECURITY ARCHITECT
                              │
              ┌───────────────┼────────────────┐
              │               │                │
          Security        Distributed       Cloud
          Architecture    Systems            Security
              │               │                │
       ┌──────┼──────┐        │          ┌─────┼─────┐
       KMS    PKI   IAM       Java       AWS   K8s  Terraform
        │      │     │         │           │     │
        └──────┼─────┘         │           └─────┼───┘
               │               │                 │
             TLS/mTLS ─────────┴──────────── SPIFFE
                              │
                         Zero Trust
                              │
                         AI Security
```

If you follow this seriously for **16 weeks at \~15--20 hours/week**,
you should be substantially better prepared for:

-   Senior Platform Security Engineer
-   Staff Security Engineer
-   Security Infrastructure Engineer
-   Cloud Security Engineer
-   Security Software Engineer
-   Platform Security Architect
-   Cloud Security Architect

------------------------------------------------------------------------

# 24. Free learning library

Keep this section bookmarked.

## Cryptography

-   NIST Cryptographic Standards:
    https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines
-   NIST Block Cipher Techniques:
    https://csrc.nist.gov/projects/block-cipher-techniques
-   OWASP Cryptographic Storage:
    https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html
-   OWASP Password Storage:
    https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html

## PKI / TLS

-   RFC 5280: https://www.rfc-editor.org/rfc/rfc5280
-   TLS 1.3 RFC 8446: https://www.rfc-editor.org/rfc/rfc8446
-   Let's Encrypt docs: https://letsencrypt.org/docs/

## Kubernetes

-   Kubernetes security: https://kubernetes.io/docs/concepts/security/
-   Kubernetes architecture:
    https://kubernetes.io/docs/concepts/architecture/
-   Kubernetes networking:
    https://kubernetes.io/docs/concepts/cluster-administration/networking/
-   Kubernetes RBAC:
    https://kubernetes.io/docs/reference/access-authn-authz/rbac/
-   RBAC good practices:
    https://kubernetes.io/docs/concepts/security/rbac-good-practices/
-   Kubernetes policies: https://kubernetes.io/docs/concepts/policy/
-   Pod Security Standards:
    https://kubernetes.io/docs/concepts/security/pod-security-standards/
-   Network Policies:
    https://kubernetes.io/docs/concepts/services-networking/network-policies/

## SPIFFE / SPIRE

-   SPIFFE: https://spiffe.io/
-   SPIFFE specifications: https://spiffe.io/docs/latest/spiffe-specs/
-   SPIRE concepts:
    https://spiffe.io/docs/latest/spire-about/spire-concepts/
-   Workload API:
    https://spiffe.io/docs/latest/spiffe-specs/spiffe_workload_api/

## IAM / OAuth

-   AWS IAM best practices:
    https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html
-   OAuth 2.0 RFC: https://www.rfc-editor.org/rfc/rfc6749
-   OpenID Connect: https://openid.net/developers/how-connect-works/
-   OWASP Authorization Cheat Sheet:
    https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html

## AWS

-   AWS KMS best practices:
    https://docs.aws.amazon.com/prescriptive-guidance/latest/aws-kms-best-practices/introduction.html
-   AWS KMS IAM policies:
    https://docs.aws.amazon.com/kms/latest/developerguide/iam-policies-best-practices.html
-   AWS KMS Developer Guide:
    https://docs.aws.amazon.com/kms/latest/developerguide/
-   AWS Security Pillar:
    https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/
-   EKS security:
    https://docs.aws.amazon.com/eks/latest/best-practices/security.html
-   VPC documentation:
    https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html

## Terraform

-   Terraform language:
    https://developer.hashicorp.com/terraform/language
-   Terraform tutorials:
    https://developer.hashicorp.com/terraform/tutorials
-   AWS provider:
    https://registry.terraform.io/providers/hashicorp/aws/latest/docs

## Distributed Systems

-   MIT 6.5840: https://pdos.csail.mit.edu/6.5840/
-   MIT lecture: https://www.youtube.com/watch?v=cQP8WApzIQQ
-   Martin Kleppmann: https://martin.kleppmann.com/

## AI Security

-   OWASP GenAI Security Project: https://genai.owasp.org/
-   OWASP Top 10 for LLM Applications:
    https://genai.owasp.org/llm-top-10/
-   OWASP AI Exchange: https://owasp.org/www-project-ai-exchange/
-   NIST AI RMF: https://www.nist.gov/itl/ai-risk-management-framework

## DevSecOps / Supply Chain

-   OpenSSF Training: https://openssf.org/training/
-   LFD121 Developing Secure Software:
    https://openssf.org/training/courses/
-   LFS182 Sigstore course:
    https://openssf.org/training/securing-your-software-supply-chain-with-sigstore-course/
-   Sigstore: https://www.sigstore.dev/
-   SLSA: https://slsa.dev/

## Observability

-   Prometheus concepts: https://prometheus.io/docs/concepts/
-   PromQL basics:
    https://prometheus.io/docs/prometheus/latest/querying/basics/
-   Prometheus getting started:
    https://prometheus.io/docs/prometheus/latest/getting_started/
-   OpenTelemetry: https://opentelemetry.io/docs/

## Java

-   Oracle Java concurrency tutorial:
    https://docs.oracle.com/javase/tutorial/essential/concurrency/
-   Dev.java: https://dev.java/learn/

## Threat Modeling

-   OWASP Threat Modeling Cheat Sheet:
    https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html

------------------------------------------------------------------------

# 25. Weekly progress tracker

Use this every Sunday.

  ------------------------------------------------------------------------------------
  Week    Topic           Study   Hands-on   System   Interview   DSA     Confidence
                          Done    Done       Design   Questions           /10
                                             Done                         
  ------- --------------- ------- ---------- -------- ----------- ------- ------------
  1       Cryptography    \[ \]   \[ \]      \[ \]    \[ \]       \[ \]   

  2       KMS/HSM         \[ \]   \[ \]      \[ \]    \[ \]       \[ \]   

  3       PKI/TLS         \[ \]   \[ \]      \[ \]    \[ \]       \[ \]   

  4       Kubernetes      \[ \]   \[ \]      \[ \]    \[ \]       \[ \]   

  5       Kubernetes      \[ \]   \[ \]      \[ \]    \[ \]       \[ \]   
          Security                                                        

  6       SPIFFE/SPIRE    \[ \]   \[ \]      \[ \]    \[ \]       \[ \]   

  7       IAM             \[ \]   \[ \]      \[ \]    \[ \]       \[ \]   

  8       AWS Security    \[ \]   \[ \]      \[ \]    \[ \]       \[ \]   

  9       EKS/Cloud       \[ \]   \[ \]      \[ \]    \[ \]       \[ \]   
          Architecture                                                    

  10      Terraform       \[ \]   \[ \]      \[ \]    \[ \]       \[ \]   

  11      Distributed     \[ \]   \[ \]      \[ \]    \[ \]       \[ \]   
          Systems                                                         

  12      System Design   \[ \]   \[ \]      \[ \]    \[ \]       \[ \]   

  13      AI Security     \[ \]   \[ \]      \[ \]    \[ \]       \[ \]   

  14      DevSecOps       \[ \]   \[ \]      \[ \]    \[ \]       \[ \]   

  15      Observability   \[ \]   \[ \]      \[ \]    \[ \]       \[ \]   

  16      Interview Mode  \[ \]   \[ \]      \[ \]    \[ \]       \[ \]   
  ------------------------------------------------------------------------------------

------------------------------------------------------------------------

# 26. Final readiness checklist

Before applying seriously to Staff/Architect-level roles, aim to check
every box.

## Security

-   [ ] Explain AES-GCM
-   [ ] Explain envelope encryption
-   [ ] Explain KMS architecture
-   [ ] Explain HSM
-   [ ] Explain key rotation
-   [ ] Explain PKI
-   [ ] Explain certificate chains
-   [ ] Explain CRL
-   [ ] Explain OCSP
-   [ ] Explain TLS 1.3
-   [ ] Explain mTLS
-   [ ] Explain IAM
-   [ ] Explain OAuth/OIDC
-   [ ] Explain workload identity
-   [ ] Explain SPIFFE/SPIRE
-   [ ] Explain Zero Trust

## Kubernetes

-   [ ] Explain control plane
-   [ ] Explain networking
-   [ ] Explain RBAC
-   [ ] Explain NetworkPolicy
-   [ ] Explain Pod Security
-   [ ] Explain admission control
-   [ ] Explain Secrets
-   [ ] Explain EKS security
-   [ ] Design secure Kubernetes workloads

## Cloud

-   [ ] AWS IAM
-   [ ] AWS KMS
-   [ ] AWS VPC
-   [ ] AWS EKS
-   [ ] CloudTrail
-   [ ] Secrets Manager
-   [ ] Terraform basics
-   [ ] IaC security

## Architecture

-   [ ] KMS design
-   [ ] PKI design
-   [ ] Cryptographic proxy
-   [ ] mTLS platform
-   [ ] Workload identity
-   [ ] Secrets platform
-   [ ] Zero Trust
-   [ ] Multi-cloud security
-   [ ] AI agent security

## Software Engineering

-   [ ] Java collections
-   [ ] Java concurrency
-   [ ] CompletableFuture
-   [ ] ConcurrentHashMap
-   [ ] distributed systems
-   [ ] caching
-   [ ] queues
-   [ ] retries
-   [ ] circuit breakers
-   [ ] idempotency
-   [ ] DSA

## Operations

-   [ ] Prometheus
-   [ ] PromQL
-   [ ] Grafana
-   [ ] logs
-   [ ] traces
-   [ ] alerts
-   [ ] SLO/SLA
-   [ ] production troubleshooting

## Interview

-   [ ] 10 STAR stories
-   [ ] 30 security questions
-   [ ] 10 architecture questions
-   [ ] 5 DSA problems/week
-   [ ] 5 mock system designs
-   [ ] 5 mock security interviews
-   [ ] 2 full mock interviews

------------------------------------------------------------------------

# Final principle

Your goal is **not** to memorize technologies.

Your goal is to become the engineer who can look at:

``` text
Application
   ↓
Identity
   ↓
Network
   ↓
Kubernetes
   ↓
PKI
   ↓
KMS
   ↓
Cloud
   ↓
Data
   ↓
AI
```

and answer:

> **Who is trusted? What is protected? What can this workload do? How is
> identity established? Where are keys stored? What happens when
> something fails? How do we scale it? How do we detect an attack? How
> do we recover?**

That is the mindset that will move you from Senior Software Engineer
toward **Staff/Principal Platform Security Engineer and Platform
Security Architect**.

# 27. Detailed learning plan --- what to study every day

This section turns the 16-week roadmap into an execution plan. The
objective is not merely to read the material; every week must produce a
**knowledge artifact, hands-on artifact, architecture artifact, and
interview artifact**.

## Standard study cycle

Use this cycle every week:

``` text
Learn
  ↓
Take notes
  ↓
Implement / lab
  ↓
Draw architecture
  ↓
Explain without notes
  ↓
Solve interview questions
  ↓
Review weak areas
```

### Daily 2.5-hour template

**Block 1 --- 60 minutes: Learning**

-   Read official documentation or watch a free course.
-   Write 5--10 bullet notes.
-   Capture important definitions and trade-offs.

**Block 2 --- 45 minutes: Hands-on**

-   Code, configure, deploy, troubleshoot, or build a small lab.
-   Do not count passive video watching as hands-on work.

**Block 3 --- 30 minutes: Architecture**

-   Draw one architecture.
-   Identify trust boundaries.
-   Identify failure modes.
-   Explain scalability and security decisions.

**Block 4 --- 15 minutes: Interview**

Answer 2--3 questions verbally without notes.

### Weekly output rule

Every Sunday you should have:

-   [ ] 1 page of notes
-   [ ] 1 hands-on exercise/project update
-   [ ] 1 architecture diagram
-   [ ] 5--10 interview answers
-   [ ] 5 DSA problems
-   [ ] 1 mock explanation recorded in your own voice
-   [ ] confidence score out of 10

------------------------------------------------------------------------

# 28. Week-by-week detailed learning plan

## Week 1 --- Cryptography foundations

### Goal

Be able to explain symmetric/asymmetric cryptography and authenticated
encryption at senior-engineer depth.

### Monday --- AES

Study:

-   AES
-   block cipher
-   key sizes
-   modes of operation
-   ECB
-   CBC
-   CTR
-   GCM

Hands-on:

-   Implement AES-GCM encryption/decryption in Java.
-   Add random IV/nonce generation.
-   Verify that modified ciphertext fails authentication.

Interview:

-   Why is ECB insecure?
-   Why does GCM provide integrity as well as confidentiality?

### Tuesday --- IV, nonce and GCM

Study:

-   IV vs nonce
-   96-bit GCM nonce
-   authentication tag
-   AAD
-   nonce reuse

Hands-on:

-   Add AAD to your Java AES-GCM implementation.
-   Create a test demonstrating authentication failure.

Interview:

-   What happens if the same GCM nonce is reused?
-   What is AAD?

### Wednesday --- Hashing and MAC

Study:

-   SHA-256
-   SHA-384
-   SHA-512
-   collision resistance
-   preimage resistance
-   HMAC

Hands-on:

-   Implement HMAC verification.
-   Compare hashing, HMAC and encryption.

Interview:

-   HMAC vs digital signature?
-   Why can't SHA-256 be used for encryption?

### Thursday --- Public-key cryptography

Study:

-   RSA
-   ECC
-   ECDSA
-   ECDH
-   Diffie-Hellman
-   digital signatures

Hands-on:

-   Generate RSA and EC key pairs using Java.
-   Sign and verify a message.

Interview:

-   RSA vs ECC?
-   Encryption vs signing?

### Friday --- Cryptographic architecture

Study:

-   confidentiality
-   integrity
-   authenticity
-   non-repudiation
-   forward secrecy
-   crypto-agility

Architecture:

``` text
Application
   |
   +-- Encryption
   +-- Authentication
   +-- Integrity
   +-- Key Management
```

Interview:

-   Explain a complete secure data-protection architecture.

### Saturday --- Revision + DSA

-   Revise all cryptographic concepts.
-   Solve 5 DSA problems.
-   Draw an encryption architecture.
-   Record a 10-minute explanation.

### Sunday --- Test

Without notes:

-   Explain AES-GCM.
-   Explain RSA vs ECC.
-   Explain HMAC.
-   Explain nonce reuse.
-   Explain forward secrecy.

**Exit criterion:** You can explain all five in under 3 minutes each.

------------------------------------------------------------------------

# Week 2 --- KMS, HSM and key management

### Goal

Turn your existing KMS experience into architect-level knowledge.

### Monday --- Key hierarchy

Study:

-   KEK
-   DEK
-   master/root keys
-   key hierarchy
-   envelope encryption

Architecture:

``` text
Root/KEK
   ↓
DEK
   ↓
Encrypted Data
```

Hands-on:

-   Extend Mini KMS project with key metadata and versions.

### Tuesday --- Key lifecycle

Study:

``` text
Generate
  ↓
Activate
  ↓
Use
  ↓
Rotate
  ↓
Deactivate
  ↓
Destroy
```

Learn:

-   rotation
-   versioning
-   revocation
-   destruction
-   backup
-   recovery
-   compromise

Interview:

-   How would you rotate a key without downtime?

### Wednesday --- HSM

Study:

-   HSM
-   secure boundary
-   key generation
-   key import
-   key export restrictions
-   quorum / administrative controls
-   HSM-backed KMS

Interview:

-   KMS vs HSM?
-   Why should a private key not leave an HSM?

### Thursday --- KMS APIs

Design:

``` text
POST /keys
GET /keys/{id}
POST /keys/{id}/rotate
POST /encrypt
POST /decrypt
POST /wrap
POST /unwrap
```

Add:

-   authorization
-   audit
-   idempotency
-   rate limiting

### Friday --- KMS distributed architecture

Design:

``` text
Client
  ↓
API Gateway
  ↓
KMS Service
  ├── Key Metadata
  ├── Crypto Engine
  ├── Audit
  └── External KMS/HSM
```

Analyze:

-   HA
-   consistency
-   caching
-   provider failures
-   retries
-   thundering herd

### Saturday

-   Implement key rotation.
-   Add Prometheus metrics.
-   Solve 5 DSA problems.
-   Practice KMS design.

### Sunday

Answer:

1.  Design a KMS.
2.  How do you rotate keys?
3.  What do you cache?
4.  How do you handle HSM failure?
5.  How do you audit key usage?

**Exit criterion:** You can design a KMS for millions of requests/day
and explain every major trade-off.

------------------------------------------------------------------------

# Week 3 --- PKI and TLS

### Goal

Become extremely strong in the security area already represented in your
resume.

### Monday --- PKI

Study:

-   CA
-   Root CA
-   Intermediate CA
-   issuing CA
-   certificate chain
-   trust store
-   CSR

Draw:

``` text
Root CA
  ↓
Intermediate CA
  ↓
Issuing CA
  ↓
Leaf Certificate
```

### Tuesday --- X.509

Study:

-   Subject
-   Issuer
-   SAN
-   CN
-   Key Usage
-   Extended Key Usage
-   Basic Constraints
-   OID
-   serial number
-   validity period

Hands-on:

-   Generate a certificate using OpenSSL.
-   Inspect it using `openssl x509 -text`.

### Wednesday --- Certificate lifecycle

Build:

``` text
CSR
 ↓
Validation
 ↓
Approval
 ↓
Signing
 ↓
Issuance
 ↓
Deployment
 ↓
Renewal
 ↓
Revocation
```

Design questions:

-   What happens if renewal fails?
-   How do you avoid mass certificate expiry?

### Thursday --- TLS 1.2/1.3

Study:

-   handshake
-   certificate verification
-   ECDHE
-   cipher suites
-   SNI
-   ALPN
-   session resumption
-   forward secrecy

### Friday --- mTLS

Study:

-   client authentication
-   server authentication
-   trust bundles
-   certificate rotation

Design:

> mTLS between 10,000 microservices.

### Saturday

-   Build a local TLS/mTLS demo.
-   Solve 5 DSA problems.
-   Draw TLS and mTLS diagrams.

### Sunday

Explain:

-   certificate chain
-   TLS 1.3
-   mTLS
-   forward secrecy
-   certificate validation

**Exit criterion:** You can troubleshoot a failed TLS connection
systematically.

------------------------------------------------------------------------

# Week 4 --- Kubernetes architecture

### Goal

Know Kubernetes well enough that an interviewer can go beyond basic
deployment questions.

### Monday

Study:

-   Pod
-   Deployment
-   ReplicaSet
-   StatefulSet
-   DaemonSet

### Tuesday

Study networking:

-   Service
-   ClusterIP
-   NodePort
-   LoadBalancer
-   Ingress
-   DNS
-   CNI

### Wednesday

Study control plane:

``` text
API Server
etcd
Scheduler
Controller Manager
```

Answer:

> What happens after `kubectl apply`?

### Thursday

Study:

-   requests
-   limits
-   QoS
-   HPA
-   VPA
-   autoscaling

### Friday

Study:

-   readiness
-   liveness
-   startup probes
-   rolling deployments
-   graceful shutdown
-   PodDisruptionBudget

### Saturday

Hands-on:

-   Deploy a Java microservice.
-   Add readiness/liveness probes.
-   Add Service.
-   Add HPA.
-   Add Prometheus metrics.

### Sunday

Design:

> Highly available Kubernetes cryptographic proxy.

**Exit criterion:** You can explain Kubernetes request flow, deployment
lifecycle and service networking without notes.

------------------------------------------------------------------------

# Week 5 --- Kubernetes security

### Goal

Move from "I use Kubernetes" to "I can secure a Kubernetes platform."

### Monday

Study:

-   ServiceAccounts
-   RBAC
-   roles
-   cluster roles
-   role bindings

### Tuesday

Study:

-   Secrets
-   encryption at rest
-   etcd
-   secret access
-   CSI

### Wednesday

Study:

-   NetworkPolicy
-   ingress/egress controls
-   default-deny architecture

### Thursday

Study:

-   Pod Security Standards
-   securityContext
-   Linux capabilities
-   privilege escalation
-   rootless containers

### Friday

Study:

-   admission controllers
-   Kyverno
-   OPA/Gatekeeper
-   image policies
-   signed images

### Saturday

Hands-on:

Create a secure namespace:

``` text
Default deny network policy
       +
Restricted Pod Security
       +
Least-privilege RBAC
       +
Signed container image
```

### Sunday

Interview:

> How would you secure a Kubernetes cluster hosting security-critical
> services?

**Exit criterion:** You can identify at least 10 Kubernetes attack paths
and corresponding controls.

------------------------------------------------------------------------

# Week 6 --- SPIFFE/SPIRE and workload identity

### Goal

Connect your PKI + Kubernetes + mTLS experience to modern workload
identity.

### Monday

Study:

-   SPIFFE ID
-   trust domain
-   workload identity

### Tuesday

Study:

-   X.509-SVID
-   JWT-SVID
-   trust bundles

### Wednesday

Study SPIRE:

``` text
SPIRE Server
     |
SPIRE Agent
     |
Workload
```

Understand:

-   node attestation
-   workload attestation
-   selectors
-   registration

### Thursday

Study:

-   Workload API
-   SVID retrieval
-   identity rotation

### Friday

Study:

-   SPIFFE + Kubernetes
-   SPIFFE + mTLS
-   SPIFFE + service mesh

### Saturday

Hands-on:

-   Run a small SPIRE lab if your environment permits.
-   Otherwise deploy the official examples and trace identity issuance.

### Sunday

Design:

> Workload identity for 100,000 services across 20 Kubernetes clusters.

**Exit criterion:** Explain SPIFFE, SVID, SPIRE, attestation and mTLS
clearly without mixing them up.

------------------------------------------------------------------------

# Week 7 --- IAM, OAuth and authorization

### Goal

Understand identity and authorization as an architecture problem.

### Monday

Study:

-   authentication
-   authorization
-   accounting/auditing
-   least privilege

### Tuesday

Study:

-   RBAC
-   ABAC
-   policy-based authorization
-   policy evaluation

### Wednesday

Study:

-   OAuth 2.0
-   access tokens
-   refresh tokens
-   scopes

### Thursday

Study:

-   OIDC
-   ID token
-   JWT
-   claims
-   trust relationships

### Friday

Study:

-   service identity
-   workload identity
-   temporary credentials

### Saturday

Hands-on:

Implement a Spring Boot API with:

-   JWT authentication
-   RBAC
-   authorization checks
-   audit logging

### Sunday

Design:

> Multi-tenant IAM platform.

**Exit criterion:** You can explain authentication vs authorization and
design a least-privilege system.

------------------------------------------------------------------------

# Week 8 --- AWS security fundamentals

### Goal

Learn cloud security architecture rather than generic AWS
administration.

### Monday

AWS IAM:

-   users
-   roles
-   policies
-   trust policies

### Tuesday

AWS IAM advanced:

-   STS
-   temporary credentials
-   cross-account roles
-   conditions
-   permission boundaries
-   Access Analyzer

### Wednesday

AWS KMS:

-   key policies
-   IAM policies
-   grants
-   encryption context
-   rotation

### Thursday

AWS networking:

-   VPC
-   subnet
-   route table
-   security groups
-   NACL

### Friday

Private connectivity:

-   NAT
-   VPC endpoints
-   PrivateLink
-   internet gateway

### Saturday

Hands-on:

Terraform:

``` text
VPC
 +
IAM Role
 +
KMS
 +
Encrypted S3
 +
CloudTrail
```

### Sunday

Design:

> Secure AWS architecture for a multi-tenant application.

**Exit criterion:** You can explain how identity, networking and KMS
interact in AWS.

------------------------------------------------------------------------

# Week 9 --- EKS and cloud-native security

### Monday

Study:

-   EKS architecture
-   control plane
-   worker nodes
-   pods

### Tuesday

Study:

-   IAM + Kubernetes RBAC
-   ServiceAccounts
-   workload identity

### Wednesday

Study:

-   EKS networking
-   security groups
-   network policies

### Thursday

Study:

-   secrets
-   KMS encryption
-   audit logging

### Friday

Study:

-   multi-account/multi-cluster security
-   centralized security controls

### Saturday

Hands-on:

Deploy your Java cryptographic proxy to EKS or a local Kubernetes
cluster and add:

-   RBAC
-   NetworkPolicy
-   metrics
-   health checks

### Sunday

Design:

> Secure multi-cluster EKS platform.

**Exit criterion:** You can discuss cloud IAM and Kubernetes identity
together.

------------------------------------------------------------------------

# Week 10 --- Terraform and IaC

### Monday

Learn:

-   provider
-   resource
-   variable
-   output

### Tuesday

Learn:

-   modules
-   dependencies
-   state

### Wednesday

Learn:

-   remote state
-   locking
-   workspaces
-   drift

### Thursday

Learn:

-   secrets
-   state security
-   CI/CD integration

### Friday

Learn security-as-code:

-   policy validation
-   least privilege
-   insecure-resource detection

### Saturday

Build:

> Secure KMS + S3 + IAM Terraform module.

### Sunday

Interview:

-   What is Terraform state?
-   Why is state sensitive?
-   How do you secure Terraform?
-   How do you manage drift?

**Exit criterion:** You can read and write basic production-style
Terraform and explain its security risks.

------------------------------------------------------------------------

# Week 11 --- Distributed systems

### Monday

Study:

-   horizontal scaling
-   vertical scaling
-   partitioning
-   replication

### Tuesday

Study:

-   consistency
-   eventual consistency
-   quorum

### Wednesday

Study:

-   retries
-   timeouts
-   exponential backoff
-   jitter

### Thursday

Study:

-   circuit breakers
-   idempotency
-   rate limiting
-   backpressure

### Friday

Study:

-   caching
-   connection pools
-   asynchronous processing
-   queues

### Saturday

Apply these concepts to your cryptographic proxy.

Ask:

> What happens when an external KMS becomes slow?

### Sunday

Design:

> Globally distributed cryptographic proxy.

**Exit criterion:** You can reason about failure and scaling instead of
only drawing boxes.

------------------------------------------------------------------------

# Week 12 --- Security system design

Each day design one system.

### Monday

> Multi-tenant KMS

### Tuesday

> Certificate management platform

### Wednesday

> Cryptographic proxy

### Thursday

> Workload identity platform

### Friday

> Secrets management system

### Saturday

Do two full mock designs:

1.  mTLS platform
2.  Zero Trust platform

### Sunday

Review all designs.

For each design identify:

-   bottleneck
-   single point of failure
-   trust boundary
-   attack surface
-   consistency issue
-   scaling problem
-   disaster-recovery strategy

**Exit criterion:** 45-minute end-to-end security system design without
notes.

------------------------------------------------------------------------

# Week 13 --- AI / LLM security

### Monday

Study:

-   prompt injection
-   indirect prompt injection
-   jailbreaks

### Tuesday

Study:

-   sensitive data disclosure
-   data leakage
-   insecure output handling

### Wednesday

Study:

-   RAG security
-   vector DB authorization
-   tenant isolation

### Thursday

Study:

-   AI agents
-   tool calling
-   excessive agency
-   tool authorization

### Friday

Connect AI security to your existing knowledge:

``` text
AI Agent
   ↓
SPIFFE identity
   ↓
IAM authorization
   ↓
KMS
   ↓
Protected data
```

### Saturday

Build a conceptual secure AI-agent architecture.

### Sunday

Answer:

> How would you secure an AI agent that can call production APIs?

**Exit criterion:** You can explain AI security from an
infrastructure/security perspective without pretending to be an ML
researcher.

------------------------------------------------------------------------

# Week 14 --- DevSecOps and software supply chain

### Monday

Study:

-   SAST
-   SCA
-   dependency vulnerabilities

### Tuesday

Study:

-   container scanning
-   image signing

### Wednesday

Study:

-   SBOM
-   provenance
-   software supply chain

### Thursday

Study:

-   IaC scanning
-   secrets scanning

### Friday

Study:

-   secure CI/CD
-   artifact verification
-   admission policies

### Saturday

Design:

``` text
Git
 ↓
CI
 ↓
SAST
 ↓
SCA
 ↓
Container Scan
 ↓
SBOM
 ↓
Sign
 ↓
Registry
 ↓
Admission Policy
 ↓
Kubernetes
```

### Sunday

Interview:

> How would you secure a Kubernetes software supply chain?

**Exit criterion:** You can explain preventative, detective and runtime
controls.

------------------------------------------------------------------------

# Week 15 --- Observability and incident response

### Monday

Prometheus:

-   counters
-   gauges
-   histograms
-   labels

### Tuesday

PromQL:

-   rate
-   increase
-   histogram quantiles
-   aggregation

### Wednesday

Observability:

-   logs
-   metrics
-   traces
-   correlation IDs

### Thursday

Security metrics:

``` text
KMS latency
KMS failures
unwrap failures
certificate expiry
OCSP latency
CRL generation
pod restarts
authentication failures
authorization failures
```

### Friday

Incident response:

``` text
Detect
 ↓
Triage
 ↓
Contain
 ↓
Investigate
 ↓
Recover
 ↓
Postmortem
```

### Saturday

Simulate:

> KMS unwrap latency suddenly increases from 50 ms to 10 seconds.

Investigate:

-   metrics
-   logs
-   traces
-   dependency health
-   connection pool
-   network
-   retry storm
-   thread pool
-   queue saturation
-   thundering herd

### Sunday

Write an incident postmortem.

**Exit criterion:** You can troubleshoot a production security-platform
incident systematically.

------------------------------------------------------------------------

# Week 16 --- Interview mode

No major new technology.

## Monday --- Security interview

Answer 20 security questions.

## Tuesday --- System design

Two 45-minute designs.

## Wednesday --- Java + DSA

-   2 Java concurrency questions
-   2 DSA problems
-   1 coding problem under time pressure

## Thursday --- Behavioral

Practice:

-   leadership
-   conflict
-   failure
-   incident
-   difficult design decision
-   mentoring

## Friday --- Project deep dive

Be prepared for 45 minutes on:

> Your cryptographic proxy.

Know:

-   why it existed
-   architecture
-   APIs
-   KMS providers
-   Kubernetes
-   Docker
-   Prometheus
-   scaling
-   caching
-   security
-   failure modes
-   deployment
-   monitoring
-   incidents
-   trade-offs

## Saturday --- Full mock

``` text
45 min coding
45 min system design
30 min security
30 min behavioral
```

## Sunday --- Gap analysis

Score every area:

``` text
Cryptography      /10
KMS               /10
PKI               /10
TLS/mTLS          /10
Kubernetes        /10
SPIFFE            /10
IAM               /10
AWS               /10
Terraform         /10
Distributed Sys   /10
AI Security       /10
DevSecOps         /10
Java              /10
DSA               /10
System Design     /10
Behavioral        /10
```

Any area below **7/10** becomes your next revision priority.

------------------------------------------------------------------------

# 29. DSA plan alongside the security plan

Do this every week.

## Weeks 1--2

-   HashMap
-   HashSet
-   Two Sum
-   Group Anagrams
-   Top K Frequent
-   Contains Duplicate
-   Product Except Self
-   Valid Anagram

## Weeks 3--4

-   Two pointers
-   Sliding window
-   3Sum
-   Longest Substring Without Repeating Characters
-   Best Time to Buy and Sell Stock
-   Valid Palindrome
-   Container With Most Water

## Weeks 5--6

-   Stack
-   Queue
-   Monotonic stack
-   Valid Parentheses
-   Daily Temperatures
-   Min Stack
-   Largest Rectangle

## Weeks 7--8

-   Binary search
-   Search rotated array
-   Koko Eating Bananas
-   Find Minimum in Rotated Sorted Array

## Weeks 9--10

-   Linked lists
-   Reverse Linked List
-   Merge Two Sorted Lists
-   Linked List Cycle
-   LRU Cache

## Weeks 11--12

-   Trees
-   BFS
-   DFS
-   Maximum Depth
-   Diameter
-   Level Order Traversal
-   Lowest Common Ancestor

## Weeks 13--14

-   Graphs
-   Number of Islands
-   Clone Graph
-   Course Schedule
-   Pacific Atlantic

## Weeks 15--16

-   DP fundamentals
-   1D DP
-   2D DP
-   Knapsack
-   Coin Change
-   Word Break

### DSA rule

For every problem:

``` text
Understand
↓
Brute force
↓
Optimize
↓
Code
↓
Test edge cases
↓
Explain complexity
↓
Re-code without notes
```

------------------------------------------------------------------------

# 30. Interview preparation cadence

Starting Week 8, add formal mock interviews.

## Week 8

1 security mock

## Week 9

1 cloud-security mock

## Week 10

1 system-design mock

## Week 11

1 Java/concurrency mock

## Week 12

2 system-design mocks

## Week 13

1 AI/security architecture mock

## Week 14

1 DevSecOps/security mock

## Week 15

2 mixed mocks

## Week 16

3 full mocks

After every mock:

``` text
What did I not know?
What did I know but explain poorly?
What architecture did I miss?
What trade-off did I miss?
What follow-up question broke me?
What should I study tomorrow?
```

------------------------------------------------------------------------

# 31. Resource-to-week mapping

Use the free resources in this document according to this sequence.

  Resource                    Primary Weeks
  --------------------------- ---------------
  NIST Cryptography           1--2
  OWASP Crypto Cheat Sheets   1--2
  RFC 5280                    3
  TLS 1.3 RFC 8446            3
  Let's Encrypt docs          3
  Kubernetes Architecture     4
  Kubernetes Security         5
  Kubernetes RBAC             5
  SPIFFE/SPIRE                6
  OAuth/OIDC                  7
  AWS IAM                     7--8
  AWS KMS                     8
  AWS Security Pillar         8--9
  AWS EKS Security            9
  Terraform                   10
  MIT Distributed Systems     11
  OWASP GenAI                 13
  NIST AI RMF                 13
  OpenSSF                     14
  Sigstore/SLSA               14
  Prometheus                  15
  OpenTelemetry               15
  Java Concurrency            All weeks
  DSA                         All weeks

------------------------------------------------------------------------

# 32. What to build before interviews

By the end of the plan, aim to have these artifacts:

## Artifact 1 --- Mini KMS

``` text
Java
Spring Boot
AES-GCM
Key versions
Rotation
RBAC
Audit
Prometheus
```

## Artifact 2 --- Secure Kubernetes platform

``` text
Docker
Kubernetes
RBAC
NetworkPolicy
Pod Security
Prometheus
```

## Artifact 3 --- SPIFFE workload identity

``` text
SPIRE
SVID
Kubernetes
mTLS
Workload identity
```

## Artifact 4 --- Terraform cloud security

``` text
Terraform
AWS IAM
AWS KMS
S3
CloudTrail
```

## Artifact 5 --- Secure AI architecture

``` text
AI Agent
IAM
SPIFFE
KMS
RAG
Tool authorization
Audit
```

You do not need to make all five production-grade. They are
interview-learning projects whose purpose is to make the architecture
and trade-offs concrete.

------------------------------------------------------------------------

# 33. Final readiness gate

Do not consider yourself interview-ready until you can do all of the
following.

### In 3 minutes

Explain:

-   AES-GCM
-   envelope encryption
-   PKI
-   TLS
-   mTLS
-   KMS
-   SPIFFE
-   IAM
-   Zero Trust

### In 10 minutes

Explain:

-   your cryptographic proxy
-   your PKI platform
-   KMS architecture
-   Kubernetes security architecture

### In 30 minutes

Design:

-   KMS
-   PKI
-   workload identity
-   secrets platform

### In 45 minutes

Design:

-   multi-cluster Zero Trust platform
-   secure AI-agent platform

### In 60 minutes

Complete:

-   coding problem
-   system design
-   security deep dive
-   behavioral story

------------------------------------------------------------------------

# 34. The most important study principle for your profile

Your learning should continuously connect back to your real experience.

For example:

``` text
Your experience:
KMS
   ↓
Learn:
HSM + key hierarchy + envelope encryption
   ↓
Design:
Multi-tenant KMS
   ↓
Extend:
AWS KMS
   ↓
Extend:
SPIFFE workload identity
   ↓
Extend:
Zero Trust
   ↓
Extend:
AI agent identity
```

Similarly:

``` text
Your experience:
PKI
   ↓
Learn:
X.509 + TLS 1.3
   ↓
Learn:
mTLS
   ↓
Learn:
SPIFFE SVID
   ↓
Learn:
workload identity
   ↓
Learn:
service-to-service authorization
```

And:

``` text
Your experience:
Kubernetes crypto proxy
   ↓
Learn:
Kubernetes internals
   ↓
Learn:
Kubernetes security
   ↓
Learn:
EKS
   ↓
Learn:
Terraform
   ↓
Learn:
cloud security architecture
```

This is the fastest path because every new concept attaches to something
you already understand.

------------------------------------------------------------------------

# 35. Final target

The profile you are building is:

``` text
                    PLATFORM SECURITY ARCHITECT
                              │
              ┌───────────────┼────────────────┐
              │               │                │
          Security        Distributed       Cloud
          Architecture    Systems            Security
              │               │                │
       ┌──────┼──────┐        │          ┌─────┼─────┐
       KMS    PKI   IAM       Java       AWS   K8s  Terraform
        │      │     │         │           │     │
        └──────┼─────┘         │           └─────┼───┘
               │               │                 │
             TLS/mTLS ─────────┴──────────── SPIFFE
                              │
                         Zero Trust
                              │
                         AI Security
```

The objective is not to become a person who memorizes 50 technologies.

The objective is to become the engineer who can look at:

``` text
Application
   ↓
Identity
   ↓
Network
   ↓
Kubernetes
   ↓
PKI
   ↓
KMS
   ↓
Cloud
   ↓
Data
   ↓
AI
```

and answer:

> **Who is trusted? What is protected? How is identity established? What
> can this workload do? Where are keys stored? What happens when
> something fails? How do we scale it? How do we detect an attack? How
> do we recover?**

That is the mindset that will move you from **Senior Software Engineer →
Senior Platform Security Engineer → Staff/Principal Platform Security
Engineer → Platform Security Architect**.
