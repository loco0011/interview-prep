---
id: devops
title: DevOps & Cloud
short: DevOps
color: #f97316
blurb: Follow a request through a deployment and decide when to drain, roll back or promote a release.
---

## Cheatsheet
- Promote the tested image digest across environments.
- Readiness decides when traffic starts. Draining gives existing requests time to finish.
- Page on failed customer outcomes and use infrastructure metrics to explain them.

## Docker

### A redeployed container loses yesterday's uploads. What did the image actually preserve? {basic, hot, id=16nzm8}
An image packages the application and its dependencies. Files written into a container's writable layer belong to that instance. Put user uploads in durable object storage or a volume with the required lifetime.

#### Practice task
Start two replicas behind a router. An upload lands on A and a download lands on B. Which storage design serves the same bytes?

> [!check] Both replicas need access to the same stored object and a durable reference to it. Separate local directories cannot guarantee that.

### A one-line Node source edit reinstalls every dependency in Docker. How would you reorder the build? {mid, hot, id=1iyp6w}
Copy the package manifest and lockfile, run npm ci, then copy changing source and compile. Use a runtime stage containing the compiled app and its runtime dependencies. Exclude host node_modules from the build context.

#### Practice task
Predict the first invalidated layer after a source edit and after a lockfile edit.

> [!check] Source changes invalidate the source copy and following layers. A new lockfile also invalidates dependency installation.

### Your Laravel web container is healthy, but queue jobs run yesterday's code. What would you deploy together? {mid, id=k4ch2d}
Build the app and its Composer dependencies once. Run PHP-FPM and queue workers from the same immutable release with different startup commands. Drain and restart long-lived workers during deployment, accounting for old jobs still in the queue.

#### Practice task
A queued job was serialized before the release. Which compatibility test should the new worker pass?

> [!check] It should decode and process the old payload or route its version to a compatible handler.

### A container ignores shutdown until Docker kills it. What would you inspect in its startup command? {basic, id=12hc0l}
Check which process is PID 1 and whether it receives termination signals. Use exec-form startup or have a wrapper exec the application after setup. Ensure the application actually handles shutdown within the grace period.

#### Practice task
Sketch the process tree before and after replacing a shell wrapper's last line with exec.

> [!check] Before, the shell can sit between Docker and the child. After exec, the app replaces the shell and receives the signal directly.

### A Compose app tries localhost for its database and refuses the connection. Which host should it use? {basic, id=1evq00}
Inside the app container, localhost refers to that container. Connect to the database service name and its container port on the shared Compose network. Retry initial connections while the database becomes ready.

#### Practice task
A database publishes host port 5433 to container port 5432 and is named db. Give the endpoint for the app and a host-side client.

> [!check] The app uses db port 5432. A client on the host uses localhost port 5433 if published there.

## CI/CD

### A release passed staging. How do you prove production received the same build? {mid, hot, id=t14h8e}
Build once in CI, record the image digest and promote that digest after tests and smoke checks. Supply environment-specific configuration at runtime. Record the deployed digest alongside release health metrics.

#### Practice task
The staging and production images share a tag but have different digests. What can the release record establish?

> [!check] They are different image artifacts. Promote the tested digest to make artifact identity verifiable.

### A rolling deploy returns errors during the first 15 seconds of each new instance. What would you change? {senior, hot, id=jn3exe}
Keep the new instance out of traffic until readiness passes. Preserve enough old ready capacity during startup and drain terminating instances. Use backward-compatible schema changes while both versions serve requests.

#### Practice task
Draw a rollout where startup takes 15 seconds and an old request needs 5 seconds to finish.

> [!check] Start the new instance, wait for readiness, shift traffic, then give the old instance time to finish its in-flight request.

### A secret rotates successfully in the vault but workers still use the old value. Where can rotation stall? {mid, id=j8rhlu}
Trace how each process obtains the credential. An environment value injected at startup stays in that process until restarted. Support a bounded overlap if available, roll consumers to the new value and verify usage before revocation.

#### Practice task
List the observation you need before disabling the old credential on an API with four workers.

> [!check] Confirm successful authentication with the new credential from every live consumer, including background and scheduled workers.

## Servers & Networking

### Nginx logs a one-second request, but the app logs only 50 ms of work. Where else could time go? {mid, hot, id=147zak}
Compare request time with upstream connect, header and response timing. Inspect buffering, queues and client transfer duration. A fast handler can finish while Nginx is still sending a large response to a slow client.

#### Practice task
A trace shows a fast upstream response and a slow total only on large downloads. Which measurement comes next?

> [!check] Compare bytes sent and transfer duration by client or network, alongside upstream timing.

### A page loads slowly only on the first visit. How do you separate connection setup from server work? {mid, hot, id=c3agfc}
Inspect the browser waterfall for DNS, connection, TLS, waiting for the first byte and body transfer. A warm connection can reuse setup. Compare equivalent cache conditions so content caching does not hide the cause.

#### Practice task
First visit spends 200 ms in TLS and 40 ms waiting for a byte. Which interval should shrink with connection reuse?

> [!check] The new handshake cost can disappear. Server processing may still take about 40 ms.

### The proxy sometimes returns 502, sometimes 504. How would you distinguish them during an incident? {mid, id=1ck51p}
Inspect upstream details. A 502 points to an invalid or failed upstream exchange, such as a reset. A 504 means a gateway timeout. A 503 can signal unavailable capacity. Correlate logs before assigning a root cause.

#### Practice task
Classify an upstream connection reset and an upstream that never sends headers before the deadline.

> [!check] A proxy commonly reports 502 for the reset and 504 for the timeout. Confirm its configured mappings.

### A Linux host reports "no space left" with gigabytes free. Which resource could be exhausted? {basic, id=14k6po}
Check the target mount with `df -h` and `df -i`. Many tiny files can exhaust inodes while data blocks remain free. Find which producer is creating files and apply a retention policy.

#### Practice task
Cache entries each use a new file. Bytes are 40% used and inodes 100%. Would compressing each file fix new-file creation?

> [!check] No. Reduce file count or provide inode capacity, then verify that new files can be created.

## Cloud & Kubernetes

### A photo upload needs a preview, but resizing slows the API. How would you split it on AWS? {mid, hot, id=1qzdyx}
Store the original in S3, queue a resize request and let a worker produce a thumbnail. Acknowledge the upload once durably stored under the agreed contract. Make repeated work on the same version safe.

#### Practice task
The same object-created event arrives twice, and tomorrow the photo is replaced. Choose the thumbnail identity.

> [!check] Include the object key, source version and transformation spec. Duplicate deliveries converge while a replacement produces a distinct thumbnail.

### A Kubernetes rollout has running Pods but no traffic reaches them. Which link would you inspect? {mid, id=t46728}
Follow ingress routing to the Service, then inspect selected ready endpoints and target ports. A Running Pod can still fail readiness or have labels that do not match the Service selector.

#### Practice task
Two ready Pods have app=orders-v2 but the Service selects app=orders. Predict the endpoint set.

> [!check] Neither Pod matches. Correct labels or selectors to include the intended release and verify ready endpoints appear.

### Adding web replicas barely changes throughput. When would scaling up or out help? {basic, hot, id=1k83rm}
Identify the saturated resource. More stateless replicas help when work can spread and downstream capacity exists. A single hot database row serializes updates regardless of web replica count. Measure waiting time at each tier.

#### Practice task
Compare two traces, one dominated by web CPU and one by lock wait on one row. Which benefits from more web replicas?

> [!check] The CPU-bound tier may benefit. The lock-bound workload needs shorter contention, a different write design or reduced demand.

## Monitoring

### A 5% canary looks healthy on the service-wide graph. Would you promote it? {senior}
Compare the canary with the old release on the same route, region and traffic mix. A small rollout can fail badly while the overall success rate barely moves. Check sample size and stop the rollout when the canary exceeds the agreed error budget.

#### Practice task
The old release handled 9,500 requests with 19 errors. The canary handled 500 with 10 errors. Calculate both error rates and decide whether to promote if the release limit is 0.5%.

> [!check] The old version failed 0.2% of requests. The canary failed 2%. The combined rate is just 0.29%, which hides the regression. Pause promotion and investigate the canary errors.

### Your hosts are green while customers cannot check out. What should page the on-call engineer? {mid, hot, id=etplom}
Measure the customer outcome, such as the rate of successful valid checkout attempts and their latency. Alert on sustained harm or rapid error-budget burn. Use host metrics and traces to diagnose the alert.

#### Practice task
All requests return HTTP 200 but the body says payment unavailable. Design a signal that detects this failure.

> [!check] Count successful business outcomes against eligible attempts, with a reason for unsuccessful checkouts. CPU and HTTP status alone miss it.
