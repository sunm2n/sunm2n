### Hi, I'm Sunmin 👋

Backend developer working mainly with **Java** and **Spring Boot**.

I'm interested in open source 

---

## 🌍 Open Source Contributions

`✅ Merged / resolved` &nbsp;·&nbsp; `🔍 In review` &nbsp;·&nbsp; `🔁 Superseded` &nbsp;·&nbsp; `💬 Discussion`

<details>
<summary><b>apache/kafka</b> &nbsp;-&nbsp; 1 KIP &nbsp;·&nbsp; 11 merged &nbsp;·&nbsp; 6 in review</summary>

<br>

Authored KIP-1389 to surface effective group configurations to clients.
Kafka Streams state management: three JIRA-tracked fixes around state directory cleanup
after a corrupted store or an interrupted shutdown and interrupt handling in the global stream thread, two share group assignor fixes for stale
topic assignments and a delayed first assignment, an async consumer fix for members fenced during offset fetch, a classic group fix
for restarting static members in a full group, plus ongoing test work: Java 9+ cleanup
across tools, storage and server, assertion cleanup in Streams and Connect, filling test gaps
in the group coordinator and Streams task assignor, and cutting the runtime of slow Streams integration tests.

| | Type | Title | Status |
|:--|:--|:--|:--|
| [KIP](https://cwiki.apache.org/confluence/spaces/KAFKA/pages/462815689/KIP-1389+Surface+effective+group+configurations+to+clients) | KIP | `KIP-1389`: Surface effective group configurations to clients | 💬 Discussion |
| [#24441](https://github.com/apache/kafka/pull/24441) | PR | `KAFKA-21681`: Accept a restarting static member when the classic group is full | 🔍 In review |
| [#24381](https://github.com/apache/kafka/pull/24381) | PR | `KAFKA-21610`: Run the share group assignor when share partitions are initialized | 🔍 In review |
| [#24240](https://github.com/apache/kafka/pull/24240) | PR | `KAFKA-21522`: Clear the interrupt status before the global stream thread shuts down | ✅ Merged |
| [#24181](https://github.com/apache/kafka/pull/24181) | PR | `KAFKA-21453`: Skip position initialization for members fenced during offset fetch | 🔍 In review |
| [#23972](https://github.com/apache/kafka/pull/23972) | PR | `KAFKA-21360`: Revoke unsubscribed topics in the heterogeneous share assignor | 🔍 In review |
| [#23962](https://github.com/apache/kafka/pull/23962) | PR | `MINOR`: Test stale task assignments in `StickyTaskAssignor` | ✅ Merged |
| [#23874](https://github.com/apache/kafka/pull/23874) | PR | `MINOR`: Test topic removal in the share group assignor | ✅ Merged |
| [#23860](https://github.com/apache/kafka/pull/23860) | PR | `MINOR`: Replace try/fail/catch with `assertThrows` in Connect tests | ✅ Merged |
| [#23746](https://github.com/apache/kafka/pull/23746) | PR | `MINOR`: Fix login callback config cleanup in `SaslAuthenticatorTest` | ✅ Merged |
| [#23720](https://github.com/apache/kafka/pull/23720) | PR | `KAFKA-21227`: Speed up `ColdStartStickinessIntegrationTest` | 🔍 In review |
| [#23655](https://github.com/apache/kafka/pull/23655) | PR | `KAFKA-21193`: Speed up `SuppressionIntegrationTest` | ✅ Merged |
| [#23652](https://github.com/apache/kafka/pull/23652) | PR | `MINOR`: Replace `Collections` factory methods with Java 9+ equivalents in server tests | ✅ Merged |
| [#23636](https://github.com/apache/kafka/pull/23636) | PR | `MINOR`: Replace try/fail/catch with `assertThrows` in remaining Streams tests | ✅ Merged |
| [#23617](https://github.com/apache/kafka/pull/23617) | PR | `MINOR`: Replace `Collections` factory methods with Java 9+ equivalents in storage tests | ✅ Merged |
| [#23549](https://github.com/apache/kafka/pull/23549) | PR | `KAFKA-21070`: Fix task cleanup when state updater shutdown is interrupted | ✅ Merged |
| [#23390](https://github.com/apache/kafka/pull/23390) | PR | `KAFKA-21034`: Wipe the global state directory when the store is corrupted | 🔍 In review |
| [#23344](https://github.com/apache/kafka/pull/23344) | PR | `MINOR`: Replace `Collections`/`Arrays` factory methods with Java 9+ equivalents in tools | ✅ Merged |

</details>

<details>
<summary><b>strimzi/strimzi-kafka-operator</b> &nbsp;-&nbsp; 1 merged &nbsp;·&nbsp; 1 in review</summary>

<br>

The Cluster Operator detects platform features such as the Gateway API `TLSRoute` resource
only at startup. Following the triage of [#13164](https://github.com/strimzi/strimzi-kafka-operator/issues/13164), made that limitation visible in the
operator's warnings and the TLSRoute docs instead of leaving users to hit failed reconciliations.
Now working on [#13262](https://github.com/strimzi/strimzi-kafka-operator/issues/13262): moving the Cruise Control client to `operator-common`
so the Topic Operator can migrate to it in a follow-up.

| | Type | Title | Status |
|:--|:--|:--|:--|
| [#13397](https://github.com/strimzi/strimzi-kafka-operator/pull/13397) | PR | Move the Cruise Control client to `operator-common` and add a provider | 🔍 In review |
| [#13373](https://github.com/strimzi/strimzi-kafka-operator/pull/13373) | PR | Recommend restarting the operator when the TLSRoute API is missing | ✅ Merged |

</details>

<details>
<summary><b>docker/docs</b> &nbsp;-&nbsp; 7 merged &nbsp;·&nbsp; 1 in review</summary>

<br>

Started with BuildKit caching docs: corrected a wrong description of the **local cache
backend**, documented its undocumented `tag` and `reset` parameters, then fixed arithmetic
in a build cache GC policy example. Since then, smaller fixes across install and admin docs.

| | Type | Title | Status |
|:--|:--|:--|:--|
| [#26197](https://github.com/docker/docs/pull/26197) | PR | Correct GitHub Actions cache version selection | ✅ Merged |
| [#26087](https://github.com/docker/docs/pull/26087) | PR | Fix install options on the Raspberry Pi OS 32-bit page | 🔍 In review |
| [#26054](https://github.com/docker/docs/pull/26054) | PR | Scope the SCIM note in the team removal section. A maintainer folded it into a broader docs pass in [#26346](https://github.com/docker/docs/pull/26346) | 🔁 Superseded |
| [#26025](https://github.com/docker/docs/pull/26025) | PR | Restore `/docker-for-windows/troubleshoot/` alias | ✅ Merged |
| [#26016](https://github.com/docker/docs/pull/26016) | PR | Fix arithmetic in build cache GC policy example | ✅ Merged |
| [#25977](https://github.com/docker/docs/pull/25977) | PR | Replace GHA local cache workaround with `reset` | ✅ Merged |
| [#25976](https://github.com/docker/docs/pull/25976) | PR | Document `reset` parameter for local cache backend | ✅ Merged |
| [#25943](https://github.com/docker/docs/pull/25943) | PR | Document `tag` parameter and restructure local cache versioning | ✅ Merged |
| [#25942](https://github.com/docker/docs/pull/25942) | PR | Fix incorrect description in local cache page | ✅ Merged |
| [#13390](https://github.com/docker/docs/issues/13390#issuecomment-5564820406) | Comment | Traced which half of a 3-year-old report [#21420](https://github.com/docker/docs/pull/21420) had already fixed, and which part still stands. The reporter closed the thread a week later | ✅ Resolved |

</details>

<details>
<summary><b>moby/buildkit</b> &nbsp;-&nbsp; 1 issue resolved</summary>

<br>

While documenting `reset` for docker/docs, I found the flag can race with a concurrent
export and reported it as #7102. A maintainer opened #7153 to fix it; I built both branches
and re-ran the reproduction to confirm the patch closes the race. Merged to `master` after
v0.33.0, and #7102 closed as completed.

| | Type | Title | Status |
|:--|:--|:--|:--|
| [#7153](https://github.com/moby/buildkit/pull/7153#issuecomment-5785957508) | Verification | `client`: protect concurrent local cache exports from `reset`, a maintainer's fix for #7102 that I verified against the reported repro | ✅ Merged |
| [#7102](https://github.com/moby/buildkit/issues/7102) | Issue | local cache exporter: `reset=true` can delete blobs from a concurrent export | ✅ Resolved |
| [#310](https://github.com/docker/buildx/issues/310#issuecomment-5537817848) | Comment | docker/buildx: Corrected which component gates `reset=true`, the **buildx** version rather than the builder's BuildKit, with the release each side landed in | ✅ Resolved |

</details>
