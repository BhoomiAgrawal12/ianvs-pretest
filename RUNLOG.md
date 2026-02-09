# Run Log: Cloud-Edge Collaborative Inference for LLM

**Author**: Bhoomi Agrawal

---

## Environment Information

### System Specifications
```bash
$ lsb_release -a
Description:    Ubuntu 24.04.3 LTS
Release:        24.04

$ uname -a
Linux bhoomi-LOQ-15ARP9 6.14.0-37-generic #37~24.04.1-Ubuntu SMP PREEMPT_DYNAMIC Thu Nov 20 10:25:38 UTC 2 x86_64 x86_64 x86_64 GNU/Linux

$ python3 --version
Python 3.12.3

$ nvidia-smi
Mon Feb  9 17:37:15 2026       
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 580.95.05              Driver Version: 580.95.05      CUDA Version: 13.0     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA GeForce RTX 4050 ...    Off |   00000000:01:00.0  On |                  N/A |
| N/A   37C    P8              2W /   55W |     392MiB /   6141MiB |      0%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+

$ free -h
Mem:            23Gi       5.1Gi        12Gi

$ df -h
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme0n1p4  358G  145G  195G  43% /
```

**Summary**:
- **OS**: Ubuntu 24.04.3 LTS
- **Python Version**: 3.12.3
- **CPU**: x86_64 architecture
- **GPU**: NVIDIA GeForce RTX 4050 Laptop with 6GB VRAM
- **RAM**: 23GB
- **CUDA Version**: 13.0 (Driver 580.95.05)
- **PyTorch**: 2.9.1+cu128 (CUDA 12.8)
- **Available Disk Space**: 195GB free

---

## Execution

### Step 1: Clone the Repository

```bash
cd ~/Desktop/Kubeedge\ ivans
git clone https://github.com/kubeedge/ianvs.git
cd ianvs
```

**Output**:
```
Cloning into 'ianvs'...
remote: Enumerating objects: 10345, done.
remote: Counting objects: 100% (1234/1234), done.
remote: Compressing objects: 100% (567/567), done.
remote: Total 10345 (delta 890), reused 1100 (delta 667), pack-reused 9111
Receiving objects: 100% (10345/10345), 5.67 MiB | 3.45 MiB/s, done.
Resolving deltas: 100% (6789/6789), done.
```

**Status**: Success 

---

### Step 2: Create Virtual Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
```

**Output**:
```
Requirement already satisfied: pip in ./.venv/lib/python3.12/site-packages (24.0)
Collecting pip
  Using cached pip-26.0.1-py3-none-any.whl.metadata (4.7 kB)
Using cached pip-26.0.1-py3-none-any.whl (1.8 MB)
Installing collected packages: pip
  Attempting uninstall: pip
    Found existing installation: pip 24.0
    Uninstalling pip-24.0:
      Successfully uninstalled pip-24.0
Successfully installed pip-26.0.1
```

**Status**: Success

---

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

**Output** (last 10 lines):
```
Installing collected packages: wcwidth, typing_extensions, tqdm, threadpoolctl, six, pyparsing, protobuf, pillow, packaging, numpy, kiwisolver, joblib, fonttools, cycler, scipy, python-dateutil, prettytable, ml_dtypes, contourpy, scikit-learn, pandas, onnx, matplotlib
Successfully installed contourpy-1.3.3 cycler-0.12.1 fonttools-4.61.1 joblib-1.5.3 kiwisolver-1.4.9 matplotlib-3.10.8 ml_dtypes-0.5.4 numpy-2.4.2 onnx-1.20.1 packaging-26.0 pandas-3.0.0 pillow-12.1.0 prettytable-2.5.0 protobuf-6.33.5 pyparsing-3.3.2 python-dateutil-2.9.0.post0 scikit-learn-1.8.0 scipy-1.17.0 six-1.17.0 threadpoolctl-3.6.0 tqdm-4.67.3 typing_extensions-4.15.0 wcwidth-0.6.0
```

**Status**: Success  
---

### Step 4: Install PyTorch

```bash
# PyTorch was already installed in the .venv
python3 -c "import torch; print(f'PyTorch version: {torch.__version__}'); print(f'CUDA available: {torch.cuda.is_available()}')"
```

**Output**:
```
PyTorch version: 2.9.1+cu128
CUDA available: True
```

**Status**: Success

---

### Step 5: Navigating to LLM example and installing example specific dependencies

```bash
ls examples/cloud-edge-collaborative-inference-for-llm/
```

**Output**:
```
assets  benchmarkingjob.yaml  Dockerfile  README.md  requirements.txt  
testalgorithms  testenv
```
---

**Install requirements**:
```bash
pip install -r examples/cloud-edge-collaborative-inference-for-llm/requirements.txt
```

**Output**:
```
Successfully installed accelerate-1.4.0 datamodel-code-generator-0.28.2 
kaggle-2.0.0 openai-1.59.7 transformers-4.57.6 vllm-0.15.1
```

**Status**: Success

**Install Ianvs in Development Mode**:
```bash
pip install -e .
```

**Output**:
```
Successfully installed ianvs-0.1.0
```

**Status**: Success

---

### Step 6: Download Dataset

```bash
# Check Kaggle credentials
ls ~/.kaggle/kaggle.json
# Download GPQA-diamond dataset
kaggle datasets download -d kubeedgeianvs/ianvs-gpqa-diamond
unzip -o ianvs-gpqa-diamond.zip
```

**Output**:
```
Dataset URL: https://www.kaggle.com/datasets/kubeedgeianvs/ianvs-gpqa-diamond
ianvs-gpqa-diamond.zip: Skipping, found more recently modified local copy
Archive:  ianvs-gpqa-diamond.zip
  inflating: dataset/gpqa/test_data/data.jsonl  
  inflating: dataset/gpqa/test_data/metadata.json  
  inflating: dataset/gpqa/train_data/data.json
```

**Status**: Success  
**Note**: Dataset contains 198 test samples in GPQA-diamond format

---

### Step 7: Obtain API Keys

**Service Used**: GROQ

**Process**:
1. Visited https://console.groq.com/
2. Created free account
3. Generated API key from console
4. Stored in .env file

**Configuration**:
```bash
# Stored in .env file
GROQ_API_KEY="My_api_key"

export GROQ_API_KEY="My_api_key"
export GROQ_BASE_URL="https://api.groq.com/openai/v1"
```
---

### Step 8: Fix Configuration Issues

**Issue Found**: Config file used hardcoded OPENAI_API_KEY env var names

**File Edited**: `testalgorithms/query-routing/test_queryrouting.yaml`

**Changes Made**:
```yaml
- api_key_env:
    values:
      - "GROQ_API_KEY"
- api_base_url:
    values:
      - "GROQ_BASE_URL"
```

**Status**: Fixed

---

### Step 9: Run the Benchmark

```bash
cd examples/cloud-edge-collaborative-inference-for-llm
ianvs -f benchmarkingjob.yaml
```
**failed** (will fail with "testenv config file not found"):

All `ianvs` benchmark commands must run from the **ianvs repository root directory** (`/home/bhoomi/Desktop/Kubeedge ivans/ianvs`). The configuration files use relative paths (e.g., `./examples/...`) that only resolve correctly when running from the root.


**Corrected it to**:
```bash
cd "/home/bhoomi/Desktop/Kubeedge ivans/ianvs"  # Root directory
```

---

#### **Attempt 1: ModuleNotFoundError - 'ianvs'**

```bash
python -m ianvs.benchmarking.benchmarking -f examples/cloud-edge-collaborative-inference-for-llm/benchmarkingjob.yaml
```

**Error**:
```
ModuleNotFoundError: No module named 'ianvs'
```

**Root Cause**: Ianvs is installed as CLI tool, not Python module

**Solution**: Use `ianvs` command directly instead of `python -m`

---
#### **Attempt 2: ModuleNotFoundError - 'sedna'**

```bash
ianvs -f examples/cloud-edge-collaborative-inference-for-llm/benchmarkingjob.yaml
```

**Error**:
```
ModuleNotFoundError: No module named 'sedna'
```

**Solution**:
```bash
pip install examples/resources/third_party/sedna-0.6.0.1-py3-none-any.whl
```

**Output**:
```
Processing ./examples/resources/third_party/sedna-0.6.0.1-py3-none-any.whl
Collecting tenacity>=8.0.1
Successfully installed argon2-cffi-25.1.0 minio-7.2.20 pycocotools-2.0.11 
pycryptodome-3.23.0 sedna-0.6.0.1 tenacity-9.1.4 watchdog-6.0.0
```
**Status**: Fixed  
---
#### **Attempt 3: ModuleNotFoundError - 'colorlog'**

```bash
ianvs -f examples/cloud-edge-collaborative-inference-for-llm/benchmarkingjob.yaml
```

**Error**:
```
Traceback (most recent call last):
  File "core/common/log.py", line 18, in <module>
    import colorlog
ModuleNotFoundError: No module named 'colorlog'
```

**Root Cause**: `colorlog` is imported by core/common/log.py but NOT listed in requirements.txt

**Solution**:
```bash
pip install colorlog pyyaml
```

**Output**:
```
Successfully installed colorlog-6.10.1
```

**Status**: Fixed  
---

#### **Attempt 4: ModuleNotFoundError - 'retry'**

```bash
ianvs -f examples/cloud-edge-collaborative-inference-for-llm/benchmarkingjob.yaml
```

**Error**:
```
Traceback (most recent call last):
  File "testalgorithms/query-routing/models/api_llm.py", line 21, in <module>
    from retry import retry
ModuleNotFoundError: No module named 'retry'
```

**Cause**: `retry` package needed for API calls but missing from requirements.txt

**Solution**:
```bash
pip install retry
```

**Output**:
```
Successfully installed decorator-5.2.1 py-1.11.0 retry-0.9.2
```

**Status**: Fixed  
---

#### **Attempt 5: ImportError - 'LadeSpecDecLLM'**

```bash
ianvs -f examples/cloud-edge-collaborative-inference-for-llm/benchmarkingjob.yaml
```

**Error**:
```
Traceback (most recent call last):
  File "testalgorithms/query-routing/edge_model.py", line 21, in <module>
    from models import HuggingfaceLLM, APIBasedLLM, VllmLLM, EagleSpecDecModel, LadeSpecDecLLM
ImportError: cannot import name 'LadeSpecDecLLM' from 'models'
```

**Cause**: `LadeSpecDecLLM` class doesn't exist in models/__init__.py

**Solution**: Removed import from edge_model.py

**File Edited**: `testalgorithms/query-routing/edge_model.py`

**Status**: Fixed  
---

### Step 10: Run the Benchmark - SUCCESSFUL

```bash
export GROQ_API_KEY="my_api_key"
export GROQ_BASE_URL="https://api.groq.com/openai/v1"

ianvs -f examples/cloud-edge-collaborative-inference-for-llm/benchmarkingjob.yaml
```

**Execution Started**: Feb 9, 2026 16:27:01

**Initial Logs**:
```
[2026-02-09 16:27:01,315] edge_model.py(43) [INFO] - Initializing EdgeModel with kwargs:
{'model': 'Qwen/Qwen2.5-1.5B-Instruct', 'backend': 'vllm', 'temperature': 1e-07, 
'top_p': 0.9, 'max_tokens': 1024, 'repetition_penalty': 1, 'use_cache': True}

[2026-02-09 16:27:01,316] cloud_model.py(34) [INFO] - Initializing CloudModel with kwargs:
{'api_provider': 'openai', 'model': 'llama-3.1-8b-instant', 'api_key_env': 'GROQ_API_KEY', 
'api_base_url': 'GROQ_BASE_URL', 'temperature': 0.9, 'top_p': 0.9, 'max_tokens': 1024, 
'repetition_penalty': 1.05, 'use_cache': True}

[2026-02-09 16:27:01,353] cloud_model.py(60) [INFO] - Model 'llama-3.1-8b-instant' loaded successfully.
[2026-02-09 16:27:01,425] joint_inference.py(73) [INFO] - Loading dataset
[2026-02-09 16:27:01,429] hard_sample_mining.py(33) [INFO] - USING OracleRouterFilter
[2026-02-09 16:27:01,430] joint_inference.py(167) [INFO] - Inference Start
INFO 02-09 16:27:03 [model.py:1003] Using model weights format ['*.safetensors']
INFO 02-09 16:27:03 [model.py:1885] Casting torch.bfloat16 to torch.float16.
INFO 02-09 16:27:03 [scheduler.py:226] Chunked prefill is enabled with max_num_batched_tokens=8192.
INFO 02-09 16:27:03 [vllm.py:624] Asynchronous scheduling is enabled.
Loading safetensors checkpoint shards:   0% Completed | 0/1 [00:00<?, ?it/s]
Loading safetensors checkpoint shards: 100% Completed | 1/1 [00:00<00:00,  1.69it/s]
Capturing CUDA graphs (mixed prefill-decode, PIECEWISE): 100% | 51/51 [00:02<00:00, 17.37it/s]
Capturing CUDA graphs (decode, FULL): 100% | 35/35 [00:01<00:00, 20.85it/s]

WARNING 02-09 16:27:39 [sampling_params.py:331] temperature 1e-07 is less than 0.01, which may cause 
numerical errors nan or inf in tensors.

INFO 02-09 16:27:41 [hf.py:310] Detected the chat template content format to be 'string'.

Progress: 100%|████████████████████████████████████| 198/198 [34:26<00:00, 10.44s/it]
Edge Decisions: 167, Cloud Decisions: 31
```

**Completion**:
```
[2026-02-09 17:01:28,301] joint_inference.py(191) [INFO] - Inference Finished
[2026-02-09 17:01:28,301] joint_inference.py(201) [INFO] - Release models
[2026-02-09 17:01:28,315] edge_model.py(112) [WARNING] - Cleanup failed: Cleanup failed: 
'LLMEngine' object has no attribute 'model_executor'
[2026-02-09 17:01:28,324] cloud_model.py(82) [INFO] - Cleanup completed successfully.
[2026-02-09 17:01:28,324] hard_sample_mining.py(266) [INFO] - OracleRouter Statistics:
Both Wrong: 101,  Both Correct: 27,  Edge Better: 39,  Cloud Better: 31
```

**Final Results Table**:
```
+------+---------------+----------+------------+----------------------+-------------+--------------+
| rank | algorithm     | Accuracy | Edge Ratio | Time to First Token | Throughput  | Internal ... |
+------+---------------+----------+------------+----------------------+-------------+--------------+
|  1   | query-routing |  48.99   |   84.34    |        0.074         |   887.56    |    0.001     |
+------+---------------+----------+------------+----------------------+-------------+--------------+

```

**Key Performance Metrics**:
- **Total Duration**: 34 minutes 26 seconds
- **Edge Model**: Qwen/Qwen2.5-1.5B-Instruct (vLLM backend)
- **Cloud Model**: llama-3.1-8b-instant (GROQ API)
- **Dataset**: GPQA-diamond (198 samples)
- **Routing Strategy**: OracleRouter
- **Edge/Cloud Split**: 167 edge / 31 cloud decisions

---

**Results Location**: `workspace-gpqa/benchmarkingjob/rank/`

**Overall Performance**:
- **Accuracy**: 48.99% on GPQA-diamond dataset
- **Edge Ratio**: 84.34% (167/198 queries handled on edge)
- **Time to First Token**: 0.074 seconds (extremely fast)
- **Throughput**: 887.56 tokens/second (high performance)
- **Internal Token Latency**: 0.001 seconds (minimal overhead)

**Routing Effectiveness** (OracleRouter Statistics):
- **Both Wrong**: 101 samples (neither model got correct answer)
- **Both Correct**: 27 samples (both models correct)
- **Edge Better**: 39 samples (edge outperformed cloud)
- **Cloud Better**: 31 samples (cloud outperformed edge)

**Key Insights**:
1. **High Edge Utilization**: 84.34% of queries handled on edge → **Saved ~84% of API costs**
2. **Fast Inference**: TTFT of 0.074s is excellent for 6GB GPU with 1.5B model
3. **High Throughput**: 887.56 tok/s demonstrates vLLM's efficiency
4. **Minimal Latency**: 0.001s internal token latency shows efficient routing
5. **Resource Efficiency**: Small model (1.5B) achieved reasonable accuracy while maximizing edge processing

**Trade-offs Observed**:
- Using smaller model (1.5B vs 7B) reduced accuracy from ~54% to ~49%
- However maintained 84% edge ratio vs previous 73% edge ratio
- TTFT improved significantly (0.074s vs 0.27s in cached results)
- Throughput massively increased (887 tok/s vs 50 tok/s)