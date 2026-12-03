# Review hotmint

Map the diff to the affected operations in the [review guide](../../docs/ai/review-core.md).
Use the matching [subsystem checks](../../docs/ai/patterns/) and
[technical patterns](../../docs/ai/technical-patterns.md) to trace candidates,
then verify their triggers against the [false-positive guide](../../docs/ai/false-positive-guide.md).

For a full audit cover the consensus engine, voting and commit rules,
pacemaker and sync, types and crypto, storage, network, mempool, API and
ABCI, light client, staking, facade and management. For changes on the vote
path, check quorum weight and epoch transitions, restart state, and latency
to form a QC. Trace locks held across waits and changes to the Application
trait through its implementations.
