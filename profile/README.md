# Open Engineering Crates

Rust crates for the Open Engineering ecosystem.

![Open Engineering Crates hero-banner.png](../assets/hero-banner.png)

Open Engineering Crates is the home for Rust libraries, components, bindings, and reusable building blocks developed as part of Open Engineering.

The organization provides the GitHub source and ownership boundary for crates that can be published through the Rust ecosystem and consumed using Cargo.

## Purpose

Open Engineering uses Rust where performance, safety, portability, concurrency, or systems-level control matter.

This organization provides a dedicated home for those Rust artifacts.
```
Open Engineering
       │
       ├── Definitions
       │       ↓
       ├── Implementations
       │       ↓
       ├── Crates
       │       ↓
       └── crates.io
               ↓
             Cargo
               ↓
       Applications / Picos / Tools
```
A crate should be a reusable engineering artifact rather than merely an implementation detail of one application.

## Relationship with crates.io

Public Open Engineering crates are intended to be distributed through crates.io, the official package registry of the Rust ecosystem.

The responsibilities are deliberately separated:

Layer	Responsibility
Open Engineering Crates	Source ownership, development, governance, releases
crates.io	Public package registry and distribution
Cargo	Dependency resolution, building, testing and publishing
Consumers	Applications, Picos, tooling and other Open Engineering components

The GitHub organization therefore represents the source and governance side of Open Engineering’s Rust package ecosystem, while crates.io provides its public distribution mechanism.

## Naming

Open Engineering crates should use clear, descriptive names and, where appropriate, the open-engineering- prefix.

For example:
```
open-engineering-hello
open-engineering-identifiers
open-engineering-definition
open-engineering-pico
```
A crate can then be consumed normally:
```
[dependencies]
open-engineering-hello = "0.1"
```
and used from Rust:
```
use open_engineering_hello::hello;
fn main() {
    println!("{}", hello());
}
```
Cargo automatically maps hyphens in package names to underscores in Rust crate identifiers where applicable.

## Repository Structure

A typical crate repository follows the conventional Rust layout:
```
my-crate/
├── Cargo.toml
├── Cargo.lock
├── README.md
├── LICENSE
├── src/
│   └── lib.rs
└── tests/
```
Cargo.toml should provide sufficient metadata for both developers and the public registry.

For example:
```
[package]
name = "open-engineering-example"
version = "0.1.0"
edition = "2024"
description = "An Open Engineering Rust crate."
license = "Apache-2.0"
repository = "https://github.com/open-engineering-crates/example"
homepage = "https://open-engineering.io"
```
Additional metadata such as documentation, keywords and categories should be provided where useful.

## Publishing

The normal release path is:
```
Source
  ↓
cargo test
  ↓
cargo package
  ↓
cargo publish
  ↓
crates.io
```
Before publishing, a crate should at minimum:

1. build successfully;
2. pass its tests;
3. contain appropriate package metadata;
4. contain the intended license;
5. reference its canonical source repository;
6. have an intentional semantic version;
7. contain no credentials, generated secrets, or unintended files.

A useful final verification is:

cargo publish --dry-run

followed by:

cargo publish

when the package is ready for release.

## Ownership

Crate ownership should not depend unnecessarily on a single individual.

Where supported by the registry and GitHub integration, Open Engineering should use organization/team ownership so that publishing authority can be governed through the Open Engineering organization.

This provides continuity while keeping repository permissions and package publishing permissions aligned.

## Versioning

Open Engineering crates follow Semantic Versioning:

MAJOR.MINOR.PATCH

For example:
```
0.1.0
0.2.0
1.0.0
1.0.1
```
Versions published to crates.io are immutable. A correction therefore requires publishing a new version rather than replacing an existing artifact.

## Crates as Open Engineering Artifacts

A crate is one form of an Open Engineering Artifact.

The distinction is useful:
```
Artifact
   │
   ├── Rust crate       → crates.io
   ├── Python package   → PyPI
   ├── JavaScript package → npm
   └── other distributable artifacts
```
This allows Open Engineering to use the native package ecosystem of each language while retaining common conventions around provenance, versioning, documentation, testing, and release management.

## Rust + Python

Open Engineering may also use Rust crates as the systems-level implementation behind Python packages.

With projects such as PyO3, an architecture can look like:
```
Python API
    │
    ▼
PyO3 binding
    │
    ▼
Rust crate
    │
    ▼
Native implementation
```
This makes it possible to combine Python’s approachable interface with Rust’s performance and safety characteristics.

Such components may therefore produce more than one artifact:
```
Rust source
   │
   ├── .crate → crates.io
   │
   └── Python wheel → PyPI
```
The artifacts serve different ecosystems while originating from the same engineered component.

## Open Engineering Academy

Crates created while learning or demonstrating Open Engineering concepts may originate in Open Engineering Academy labs.

A lab can take an artifact through its complete lifecycle:
```
Understand
   ↓
Design
   ↓
Implement
   ↓
Test
   ↓
Package
   ↓
Publish
   ↓
Consume
```
This means learners do not merely write Rust code—they learn how a reusable engineering artifact moves from source code to a versioned dependency that another system can consume.

## Principles

Open Engineering crates should aim to be:

### Small
A crate should have a clear responsibility.

### Composable
Crates should work as building blocks rather than isolated frameworks.

### Typed
Use Rust’s type system to make invalid states difficult to represent.

### Testable
Expected behavior should be verifiable automatically.

### Documented
Public APIs and intended usage should be understandable to consumers.

### Versioned
Published behavior should have an explicit version and compatibility contract.

### Traceable
A published artifact should point back to its canonical source.

### Reusable
Prefer capabilities that can serve multiple components over tightly coupled application-specific implementations.

## Ecosystem

Open Engineering Crates forms part of the wider Open Engineering artifact lifecycle:
```
Definitions
     ↓
Conventions
     ↓
Source
     ↓
Build
     ↓
Test
     ↓
Package
     ↓
Publish
     ↓
Registry
     ↓
Consume
     ↓
Compose
     ↓
Run
```
The goal is not simply to publish packages.

The goal is to make small, understandable, versioned engineering capabilities reusable throughout Open Engineering.

⸻

Open Engineering Crates  
Build small. Type strongly. Compose freely.
