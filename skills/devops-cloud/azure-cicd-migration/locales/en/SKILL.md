# CI/CD, preview and production migration to Azure

## Purpose

Move a product to Azure in three separate, verifiable stages: CI/CD first, then the
preview environment, and production last. Each stage has its own evidence gate; none
is declared done because something was deployed, but because it was proven.

## When to Use

- The current CI is limited by the host running the runner (memory, CPU or
  contention with other services).
- Hosting has been moved to Azure by decision, and CI/CD must be part of the same
  plan instead of being solved separately.
- Previous migration work exists (templates, logs, images) and should be reviewed
  and continued rather than repeated.

## When Not to Use

- A single isolated container must be published with no CI or promotion involved.
- There is no authorization to create resources and no approved budget.
- The goal is an immediate DNS cutover: that is the last stage, never the first.

## Required Information

- **Measured CI inventory**: who orchestrates (GitHub Actions, OpenShip, other),
  where it runs, container limits and **memory actually available** during jobs.
- **Real resource needs**: build peak, typecheck peak and size of test databases.
  Measure them; do not estimate.
- **A deployment identity** that works without interaction: service principal or
  OIDC federation. MFA, passkey and device-code flows are unusable for CI.
- Subscription, tenant, region and an approved budget.

## Procedure

1. **Inventory before changing anything.**
   - Find the runner's real definition (infrastructure repository, not only the
     provider panel). Check whether the running container has the limit the file
     declares: an updated compose changes nothing until the container is recreated.
   - Measure available memory inside the job (`/proc/meminfo` and
     `/sys/fs/cgroup/memory.max`) on every attempt. Without that number, any tuning
     is a guess.
2. **Separate container limit from host capacity.** A generous `cgroup` does not
   create memory. If the host runs many services, the build still dies with a kernel
   SIGKILL. Record both numbers before deciding.
3. **Fix the declared configuration** (memory and CPU limits) through a branch and a
   review in the infrastructure repository. Check known traps: `memswap_limit` equal
   to `mem_limit` means **no swap**; and a `deploy` rebuilt from Git may overwrite
   values saved in the panel.
4. **Settle identity before creating resources.** Create or request a service
   principal scoped to the resource group, or configure OIDC from the repository.
   Never personal credentials, never the password of an MFA-protected account.
   Record credential removal as a mandatory task.
5. **Size the runner from step 1's measurements.** Practical reference: build
   ~6.5 GB, typecheck ~4 GB ⇒ 4 vCPU / 16 GB and a 12–16 GiB cgroup. Add the test
   PostgreSQL (tmpfs sidecar) and keep at least a 2× margin.
6. **Move CI/CD first.** Reuse the runner's existing compose on a dedicated VM;
   change only location, credentials and registration. Keep runner labels, the
   ephemeral work directory and the dependency cache. Remove duplicate builds of the
   same SHA: publish the artifact in the build job and consume it in the browser job.
7. **Build images by digest**, never by a mutable tag. Record digest and commit.
   Avoid a new registry if one is already published.
8. **Bring up the isolated preview** with a declarative template (for example, Bicep
   for Container Apps): minimum replicas 0, daily log quota, **no payment, email or
   external storage keys**, **no crons or workers**, and an isolated (or read-only)
   database. Verify `/api/health` and run the full browser and accessibility matrix
   on that SHA.
9. **Prepare production only after the preview is certified.** Restorable copy,
   migrations as an explicit task with a single migrator, crons with their secret
   injected, and a rehearsed rollback. DNS cutover and decommissioning the previous
   host require explicit written approval.
10. **Avoid double scheduling.** While both hosts coexist, no cron may run twice:
    double billing or double sends. Disable the old one before enabling the new one.
11. **Decommission the old stack** (runner, environment, DNS, credentials) only once
    the new stage is green and evidence is recorded.

## Validation

- The runner's memory limit is read **inside the job** and matches what is declared.
- A full CI job finishes green on the candidate SHA with no memory failures.
- The preview answers `/api/health` and the browser matrix passes on the same SHA
  that will be deployed.
- In production: healthy status, migrations applied exactly once, crons running in a
  single place, and rollback tested.
- Every gate leaves evidence: run identifier, SHA, digest and result.

## Expected Result

Three stages closed in order — CI/CD, preview, production — each with its own
evidence, a runner sized from data and a reversible cutover procedure. Prior work is
continued, not duplicated.

## Safety

Risk level: **high**. Creating resources, moving runners, changing DNS and touching
production are costly and impactful actions. Do none of it without explicit
authorization, an approved budget and a restorable copy. Refer to credentials by
name, never print them, and remove temporary ones when done. A successful deployment
does not prove the product works: only validation does.
