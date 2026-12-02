# CI/CD, preview and production migration to Azure

## Purpose

Move a product to Azure in three separate, verifiable stages — CI/CD first, then the
preview environment, and production last — under a closed budget and with elastic
scaling from the first environment. Each stage has its own evidence gate; none is
declared done because something was deployed, but because it was proven.

## When to Use

- The current CI is limited by the host running the runner (memory, CPU or
  contention with other services).
- Hosting has been moved to Azure by decision, and CI/CD must be part of the same
  plan instead of being solved separately.
- There is an annual spending ceiling that must not be exceeded, and the design must
  be elastic: cheap at rest and able to grow during peaks.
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
- **Budget**: the maximum annual amount and therefore the monthly ceiling. Without
  that number you are not choosing an architecture, only guessing.
- **Traffic pattern**: idle, normal peak and extreme peak (campaigns, press, one-off
  donations). Size for the peak, not for the average.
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
3. **Budget before sizing.** Turn the annual ceiling into a monthly one
   (annual ÷ 12) and separate fixed from variable cost. Get reproducible prices from
   the public pricing API (for example,
   `https://prices.azure.com/api/retail/prices?$filter=serviceName eq 'Azure Container Apps' and armRegionName eq '<region>'`)
   and compute:
   `replicas × hours × (vCPU × vCPU_rate + GiB × memory_rate) + requests + registry + logs`.
   Distinguish *active* from *idle* rates. Keep an explicit allowance for peaks and
   write the result into the plan; a figure without a reproducible query is not a
   fact.
4. **Settle identity before creating resources.** Create or request a service
   principal scoped to the resource group, or configure OIDC from the repository.
   Never personal credentials, never the password of an MFA-protected account.
   Record credential removal as a mandatory task.
5. **Drop fixed cost that does not fit.** A 24/7 VM spends budget every day, with or
   without work. Measured reference (2026-12, Spain Central): a `D4s_v5` at
   USD 0.214/h is ~USD 156/month and ~USD 1,875/year before disks; against a
   USD 2,000/year ceiling that is ~94% of the total. If the budget cannot absorb it
   with headroom, do not deploy it: use ephemeral compute.
6. **Build elastic CI/CD.** Publish images with registry tasks (for example, ACR
   Tasks), billed per build second. For heavy jobs that need memory, use
   container execution that scales to zero (for example, ACA Jobs) instead of a
   permanent runner. If a VM is truly required, prove it with the model from step 3
   and add a scheduled shutdown. Keep runner labels, the ephemeral work directory
   and the dependency cache; remove duplicate builds of the same SHA.
7. **Build images by digest**, never by a mutable tag. Record digest and commit.
   Avoid a new registry if one is already published.
8. **Bring up the preview with elastic scaling**, in a declarative template:
   - `minReplicas = 0` (no cost at rest) and `maxReplicas` as a **hard cost cap**,
     not as a reservation.
   - An HTTP concurrency scale rule (for example, 50 requests per replica); size CPU
     and memory for the real profile, not the maximum.
   - A daily log quota and **no payment, email or external storage keys**, **no
     crons or workers**.
   - Check that the template API accepts each property: for example,
     `cooldownPeriod` does not exist on the `Scale` type of
     `Microsoft.App/containerApps@2024-03-01`; the build rejects it with BCP037.
   - Keep **one active revision** and `minReplicas=0` unless required: several
     revisions with `minReplicas=1` can exhaust environment capacity and leave new
     revisions stuck in `Activating`. If that happens, recreate the **app** (not the
     environment) to clear the state; it is a minutes-long operation, not hours.
9. **Choose the preview database deliberately.** Reuse the real preview database
   (or a branch of it), not an empty clone that only keeps the schema. Before
   migrating, create a restorable safety branch. Apply migrations as an explicit
   task through the project's guarded flow, not when the container starts, and
   validate the environment manifest or bootstrap. If the database provider scales
   on its own, verify its autoscaling and pooler instead of assuming them.
10. **Separate build environment from runtime environment.** Variables from the
    build stage do not reach the final container. A secret the build needs (for
    example, a captcha) must also be injected at runtime; otherwise the app starts
    and fails only on the route that uses it.
11. **Protect the preview edge.** A preview hosted on a provider without edge
    protection is public even if the previous one looked private; Vercel's gate does
    not travel with the application. On Azure Container Apps use **Easy Auth with
    Entra ID** (a single-tenant app registration and the
    `/.auth/login/aad/callback` redirect). Details that matter:
    - ACA answers **401** with `WWW-Authenticate` instead of redirecting. Testers
      enter through `https://<fqdn>/.auth/login/aad`, or add an edge redirect; do not
      promise a redirect the product does not perform.
    - Exclude `/api/health` from the gate so the service can be verified.
    - QA autologin, if present, is enabled **only after** the edge is verified (an
      explicit flag) and never in production. Accounts per environment (separate QA
      domain), password injected as a secret.
    - Prove it with an anonymous request: `/` must return 401/302 and the login
      endpoint 302 to the identity provider.
12. **Prepare production only after the preview is certified.** Restorable copy,
    migrations as an explicit task with a single migrator, crons with their secret
    injected, and a rehearsed rollback. In production raise `minReplicas` to 1 if
    cold starts hurt conversion, keep `maxReplicas` as the cap, and keep the DNS
    cutover subject to explicit written approval.
13. **Avoid double scheduling.** While both hosts coexist, no cron may run twice:
    double billing or double sends. Disable the old one before enabling the new one.
14. **Decommission the old stack** (runner, environment, DNS, credentials) only once
    the new stage is green and evidence is recorded.

## Validation

- The cost model is written down and its annual projection stays **below the
  ceiling** with headroom for peaks; rates come from a reproducible query.
- The scaling configuration is read from the deployed resource: `minReplicas`,
  `maxReplicas` and the concurrency rule match the plan.
- The CI memory limit is read **inside the job** and matches what is declared; a full
  job finishes green on the candidate SHA.
- The preview answers `/api/health`, authenticates a real account, returns identity
  from `/api/auth/me` and the browser matrix passes on the same SHA.
- The edge is proven: anonymous `/` returns 401/302, `/.auth/login/aad` returns 302
  to the identity provider, and `/api/health` stays reachable.
- Migrations are applied exactly once; the database points at the right environment
  and a previous branch or backup exists.
- An anonymous request proves the preview is not public (or the risk is documented
  as accepted and temporary).
- Every gate leaves evidence: run identifier, SHA, digest, revision and result.

## Expected Result

Three stages closed in order — CI/CD, preview, production — with a projected and
verified cost against the annual ceiling, elastic scaling configured and evidenced,
and a reversible cutover procedure. Prior work is continued, not duplicated.

## Safety

Risk level: **high**. Creating resources, moving runners, changing DNS and touching
production are costly and impactful actions. Do none of it without explicit
authorization, an approved budget and a restorable copy. Treat the budget as a hard
gate: if the projection exceeds the ceiling, stop the design instead of trusting it
will not happen. Refer to credentials by name, never print them, and remove
temporary ones when done. A successful deployment does not prove the product works:
only validation does.
