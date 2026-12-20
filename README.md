# Bhaskar Sharma

Staff engineer with 11+ years of backend work, mostly Scala on the JVM. I've built event-driven systems for banking, logistics and AI companies.

I'm currently building [Aegis-KMS](https://github.com/sharma-bhaskar/aegis-kms), an open-source key management service for AI agent workloads, and learning Rust.

## Projects

**[Aegis-KMS](https://github.com/sharma-bhaskar/aegis-kms)**: Key management for systems where LLM agents sign and decrypt. Each agent gets its own scoped, short-lived credential tied to the person who issued it. Every operation is audited, and an anomaly engine can revoke access during an incident. It runs on top of AWS KMS, GCP Cloud KMS, Azure Key Vault or Vault Transit. Scala 3, Apache-2.0. [Docs](https://sharma-bhaskar.github.io/aegis-kms/)

**[sig](https://github.com/sharma-bhaskar/sig)**: A runtime for LLM agents built on Cats Effect, where every agent run can be inspected, bounded, cancelled and replayed. Early design stage.

**[mobile-sec-lab](https://github.com/sharma-bhaskar/mobile-sec-lab)**: Defensive mobile security research. Read-only Android device assessment, plus a Rust parser lab that checks how malformed inputs are handled. No exploit code.

**[VoiceDetection](https://github.com/sharma-bhaskar/VoiceDetection)**: Rule-based mental-health risk scoring from short text check-ins, with Hinglish normalization. Research prototype.

## Experience

Avlino · Bank of America (London) · Everbridge · Publicis Sapient · Aricent Technologies

Day to day: Scala, Akka/Pekko, Cats, ZIO, Kafka, Spark, PostgreSQL, MongoDB, Redis, Kubernetes, AWS.

## Writing

- [AWS KMS vs HashiCorp Vault vs OpenBao, and where Aegis-KMS fits in](https://medium.com/@sharma.b6/aws-kms-hashicorp-vault-openbao-and-where-aegis-kms-fits-in-fe93862cc742)
- [Why we built Aegis-KMS in Scala 3 + Pekko](https://medium.com/@sharma.b6/why-we-built-aegis-kms-in-scala-3-pekko-and-why-its-a-security-argument-not-an-aesthetic-one-5064a351fc08)
- [A Letter, a Mailbox, an Actor: A Ground-Up Tour of Akka](https://medium.com/@sharma.b6/a-letter-a-mailbox-an-actor-a-ground-up-tour-of-akka-c3bd3d90f307)
- [Kafka Internals, Explained Like You're Curious](https://medium.com/@sharma.b6/kafka-internals-explained-like-youre-curious-not-a-distributed-systems-phd-80a94cfd77e5)
- [JVM Internals, Explained Like You're Curious](https://medium.com/@sharma.b6/jvm-internals-explained-like-youre-curious-not-a-compiler-phd-2e6e3a625d8a)

More on [Medium](https://medium.com/@sharma.b6).

## Contact

[LinkedIn](https://www.linkedin.com/in/bhaskar-sharma-6643b860/) · [Medium](https://medium.com/@sharma.b6)
