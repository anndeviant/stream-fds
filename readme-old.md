# End-to-End Fraud Detection Pipeline (Hybrid + Neo4j + Real-Time API + React Suptech)

This document describes a complete fraud detection pipeline that includes batch training, real-time scoring via API, Neo4j graph risk scoring for fraud rings, and a React-based suptech dashboard for real-time simulation.

## Goals

- Detect fraud with a hybrid model (supervised + anomaly + graph + rules).
- Serve low-latency risk scores through an API.
- Visualize alerts and ring signals in a real-time dashboard.

## High-level architecture

1. Data ingestion: batch history + streaming transactions.
2. Data validation: schema checks, range checks, duplicate checks, missing checks.
3. Graph update: entities and relationships are ingested into Neo4j (near real time).
4. Feature generation: offline batch features and online real-time features with the same logic.
5. Model scoring:
   - Supervised score (primary).
   - Anomaly score (secondary).
   - Graph risk score (Neo4j queries + algorithms).
   - Rules score (policy).
6. Decisioning: combine scores into tiered actions (approve, review, block).
7. Monitoring: drift, alert rate, precision/recall, latency, and stability.
8. Feedback loop: confirmed outcomes feed back into labels and retraining.

## Neo4j graph model

- Nodes: `Account`, `Customer`, `Merchant`, `Device`, `IP`, `Transaction`.
- Relationships: `MADE`, `PAID_TO`, `USED_DEVICE`, `CONNECTED_IP`, `SAME_DEVICE`, `SAME_IP`.
- Properties: timestamps, amount, channel, status, location, risk flags.

## Graph risk scoring and fraud rings

- Real-time: query the graph for hop-based risk (distance to known fraud nodes).
- Batch: run community detection to find dense clusters and fraud rings.
- Features: shared device count, shared IP count, ring size, ring density, and ring membership.
- Risk propagation: high-risk clusters push risk to members.

## Feature examples

- Amount: raw, log1p, z-score per initiator, percentile per user.
- Velocity: count/sum in last 5m, 1h, 24h for initiator and recipient.
- Balance deltas: new - old for initiator/recipient.
- Counterparty history: first-time recipient, frequency, average amount.
- Time signals: step or timestamp, hour-of-day, day-of-week.
- Graph: shared device count, shared IP count, ring score, hop distance to fraud.

## Risk fusion and decisioning

- Combine scores with weighted rules or a stacking model.
- Calibrate risk score to probability for thresholding.
- Use tiers:
  - Approve: low risk.
  - Review: medium risk (manual or delayed verification).
  - Block: high risk.

Suggested starting point:

- Alert rate 1%.
- False positive rate around 0.5% to 1% (tune to review capacity).

## Real-time scoring API

### Endpoint

- `POST /score`

### Request (example)

```json
{
  "transaction_id": "tx_123",
  "timestamp": "2026-06-01T10:30:00Z",
  "amount": 579.16,
  "transaction_type": "PAYMENT",
  "initiator_id": "4018807983755588",
  "recipient_id": "30-0000345",
  "device_id": "dev_01",
  "ip": "10.1.1.10"
}
```

### Response (example)

```json
{
  "transaction_id": "tx_123",
  "risk_score": 0.83,
  "decision": "review",
  "reasons": ["high_amount", "shared_device", "ring_member"],
  "graph": {
    "ring_id": "ring_42",
    "ring_score": 0.78,
    "hop_to_fraud": 2
  },
  "latency_ms": 45
}
```

### Feedback endpoint (optional)

- `POST /feedback` to submit confirmed outcomes for retraining.

## React suptech dashboard (real-time simulation)

Core views:

- Live stream table with risk score and decision.
- Alert queue with filters (type, risk tier, ring).
- Ring explorer (graph view of suspected clusters).
- KPI cards: alert rate, FPR estimate, review backlog, model latency.

Real-time data options:

- WebSocket for live updates.
- Polling endpoint for batches of recent scores.

## Simulation flow (real-time demo)

1. Replay transactions from the CSV in a timed stream.
2. Each event hits the `/score` API.
3. API logs risk scores and decisions.
4. Dashboard consumes live updates and visualizes alerts and rings.

## Evaluation

- Use time-based train/val/test splits to avoid leakage.
- Track PR-AUC, recall at fixed FPR, and precision at top-k.
- Compare with and without graph features to quantify lift.

## Deployment notes

- Keep online and offline feature code identical (single source of truth).
- Cache graph features for hot accounts to reduce API latency.
- Log features and scores for monitoring and debugging.
- Retrain on a schedule and when drift is detected.
