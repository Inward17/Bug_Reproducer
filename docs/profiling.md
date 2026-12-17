# Profiling (macOS)

`autorepro/flamegraph.sh` starts the API under uvicorn, samples that process with macOS's `sample` tool, and renders a flame graph.

```bash
cd autorepro
./flamegraph.sh 60     # sample for 60 seconds
./flamegraph.sh 0      # sample until Ctrl+C
```

While it samples, open http://localhost:8000 and run the reproduction you want to profile. An idle server produces an empty graph, and the render step fails.

It writes `autorepro_flamegraph.svg`, plus `autorepro_sample.output`, `autorepro_flamegraph_server.log` and `autorepro_flamegraph_sample.log`.

Requirements:

- Brendan Gregg's [FlameGraph](https://github.com/brendangregg/FlameGraph) scripts, in `autorepro/tools/FlameGraph` or wherever `AUTOREPRO_FLAMEGRAPH_DIR` points.
- Often `sudo`, which macOS needs to sample a Python process. The script asks before sampling.
