**Introduction to ExaAI**

Good morning, everyone. Today, I will demonstrate how we can fine-tune large language models on HPC systems using ExaAI.

Many researchers and AI developers understand model development and fine-tuning. However, when they move their workloads from a local workstation to an HPC cluster, they encounter additional challenges involving resource allocation, software dependencies, distributed execution and monitoring.

To address these challenges, we developed ExaAI using Bhaskera as the underlying framework, providing users with a unified environment for training, monitoring, evaluating and serving AI models.

By the end of this session, you should be able to independently configure and launch your own fine-tuning experiment on an HPC system.

**Explain traditional training difficulties**

Traditional HPC training workflow
01 Cluster access
SSH, authentication, storage and permissions

02 Environment setup
Python, CUDA, PyTorch and library compatibility

03 Model and dataset preparation
Downloads, file formats and tokenization

04 Training implementation
Model loading, optimizer, LoRA and training loop

05 Distributed configuration
Ranks, workers, NCCL and synchronization

06 Job scheduling
Slurm scripts, partitions and GPU allocation

07 Monitoring and recovery
Logs, GPU metrics, checkpoints and failures

08 Evaluation and deployment
Benchmarks, inference engines and endpoints

**ExaAI workflow**

```
Prepare   Configure   Train   Evaluate
```
# CLI demonstration

**Cluster login**

Login node, compute node, scratch storage
```
ssh -p 4422 dlapp@paramrudra.cdacb.in
```
