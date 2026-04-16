# memsearch_rbnx

Robonix long-term agent memory provider. MCP tools backed by Milvus-Lite +
ONNX/Ollama embeddings. Pilot uses this to remember user preferences,
prior decisions, and project context across sessions.

> **Status**: maintained replacement for the legacy reference impl in
> `syswonder/robonix/rust/examples/packages/memsearch_service`. The
> example stays in-tree as documentation only and is not maintained.

## Quick start

```sh
git clone https://github.com/enkerewpo/memsearch_rbnx.git
cd memsearch_rbnx
./scripts/build.sh
pip install -r requirements.txt
python3 -m memsearch_service.service
```

See [CAPABILITY.md](CAPABILITY.md) for the contracts served and the
embedding-backend selection logic.

## License

MulanPSL-2.0
