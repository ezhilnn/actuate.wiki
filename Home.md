# Actuate Wiki

Actuate wraps any generative **plant** (LLM, NIM, Ollama, custom OpenAI-compatible
server) in a closed control loop or multi-agent DAG. Judges score output, the graph
retries until a target is met, and the run produces a reward your trainer can consume.

## Start here
- [Install & quickstart](README.md#install) — see the main README for the up-to-date install command
- [Architecture](https://github.com/ezhilnn/actuate/blob/main/docs/architecture/architecture.md) — plant / sensor / actuator mapping
- [Control console](README.md#control-console) — dashboard, graph designer, observability

## Pages in this wiki
- Concepts — control loop vocabulary (plant, sensor, actuator, convergence)
- Graph authoring — building DAGs, parallel nodes, judges
- Training — GraphEnv, reward, dpo_pairs
- FAQ

*This wiki covers concepts and deeper walkthroughs. For install steps and the
canonical API, the [README](https://github.com/ezhilnn/actuate#readme) is always
the source of truth.*