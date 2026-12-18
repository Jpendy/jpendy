# Jake Pendergraft

Full-stack engineer who builds platforms that hold up. 5+ years shipping TypeScript across React frontends and Node.js/GraphQL APIs. Most recently I designed and led role-based access control, tenant isolation and SSO for multi-tenant fintech platforms, across React, GraphQL and Go services: one permission system for 1,600+ monthly users across 4 tenants, shipped with no outage.

I design for safety by default: contract gates in CI, fail-closed permissions, and checks an AI agent can't talk its way past, so teams ship fast without breaking things.

## Work you can see

- **[Brigade](https://github.com/jpendy/brigade)**: a distributed food delivery platform I designed and built in Go: a core service plus outposts, every architecture decision recorded and enforced by automated checks. [Docs site](https://jpendy.github.io/brigade/) with clickable C4 architecture and request flows.
- **[pendergraftsoftware.com](https://pendergraftsoftware.com)**: my company's site. Static, almost no JavaScript, Lighthouse 100s.
- **[redturtleplantspirits.com](https://redturtleplantspirits.com)**: a small herbal business. 66 product pages built from Etsy at build time, every image AVIF.
- **[Style samples](https://samples.pendergraftsoftware.com/)**: one sample site per design style, for clients to pick from.

## How I build

I wrote a guardrail kit that every site I build is moving onto: check scripts, lint rules, Claude Code hooks and a review step, backed by 225 tests. A change that breaks a rule doesn't get committed, whether a person or an agent wrote it.

## Stack

**Backend:** Go, Node.js, GraphQL (Apollo, gqlgen), gRPC, PostgreSQL<br>
**Frontend:** React, Next.js, TypeScript, TanStack Query<br>
**Infra and quality:** AWS (Cognito), Terraform, Docker, Bazel, Playwright

## Find me

[LinkedIn](https://linkedin.com/in/jake-pendergraft) · [Pendergraft Software](https://pendergraftsoftware.com)
