# memsearch_rbnx — long-term agent memory provider

Robonix system service. Serves three MCP tools registered against the
contracts `robonix/srv/memory/{search,save,compact}`:

| Tool             | Contract                       | Use                        |
|------------------|--------------------------------|----------------------------|
| `search_memory`  | `robonix/srv/memory/search`    | Semantic search over notes |
| `save_memory`    | `robonix/srv/memory/save`      | Append a fact to memory    |
| `compact_memory` | `robonix/srv/memory/compact`   | Summarise + trim history   |

Pilot prefetches `search_memory` before each VLM round, and runs
`compact_memory` at session end (see `rust/.../planner.rs`).

## Backend

- Vector store: Milvus-Lite (single-file, no daemon).
- Embeddings: prefer `onnxruntime` (built-in MiniLM); falls back to
  `ollama` with `nomic-embed-text` if onnx is unavailable.
- Source corpus: a directory of Markdown notes (one file per day by default).

## Required env

```sh
export AGENT_MEMORY_DIR="./agent_memory"          # default
export AGENT_MILVUS_URI="./agent_milvus.db"       # default
export ROBONIX_ATLAS="localhost:50051"
export MEMSEARCH_PORT="50105"
```

## Run

```sh
./scripts/build.sh
pip install -r requirements.txt
python3 -m memsearch_service.service
```
