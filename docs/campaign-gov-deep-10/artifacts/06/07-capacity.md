# Inferencia y capacidad
Ideal weight GB (decimal) = B params × bits/8. No overhead included.
|Model size|BF16|8 bit|4 bit|
|---|---:|---:|---:|
|7B|14|7|3.5|
|24B|48|24|12|
|40B|80|40|20|
|119B MoE|238|119|59.5|
|123B|246|123|61.5|
MoE active params affect compute, not total weight residency. Quant scales, KV, activations, allocator and replicas increase memory; model card does not guarantee fit. Standard transformer KV bytes ≈2×layers×KVheads×headDim×bytes×resident tokens; verify architecture and parallel layout. Example hypothetical 40 layers, 8 KV heads, dim128, BF16, 8192 tokens ≈1.34GB per sequence; four concurrent ≈5.37GB, not actual ALIA config. Context max not default allocation; cap per role. vLLM optimization https://docs.vllm.ai/en/latest/configuration/optimization/ documents memory utilization, KV tuning; runtime exact version and support OCP MT05 pending.
Lab matrix CPU embedding/rerank, small GPU 7B, 24B quantized on candidate 24GB GPU only after measurement, 40B and MoE on larger/multi-GPU pool; no purchase or sizing commitment. Measure TTFT, p95 end-to-end, tokens/s, queue, GPU peak, OOM, preemption, energy, concurrency, restart and isolation. Cost local = amortized approved hardware+energy+operations+license allocated per accepted task; remote = verified invoice tokens/features/retries + gateway/operations divided by accepted tasks; no current prices asserted. Include idle utilization and failure rate. Import signed digest weights and tokenizer; prefer safetensors where supported, disallow unreviewed remote code, offline runtime, read-only artifacts, quotas, separate GPU worker identities. Quantization new artifact requires benchmark and approval. No cluster confirmed.