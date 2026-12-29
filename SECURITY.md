# Security Policy

## Reporting a vulnerability

If you discover a security issue in `marlin-kv` or any published model artifact, please email `costas@simeron.ai` with a description and reproduction steps rather than opening a public issue.

We acknowledge reports within 48 hours and coordinate disclosure once a fix is verified.

## Model safety and serialization

All published Marlin weights are distributed in `safetensors` or `GGUF` format (zero Python `pickle` payloads). Verify SHA-256 hashes from the Hugging Face Hub commit history when deploying in production.
