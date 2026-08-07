
# Create Dummy LoRA Adapter for Qwen3.5-122B

## Prerequisites

* **VM Type:** CPU-based VM with high memory (e.g., `n4-highmem-64` with 512 GB RAM).
* **Region:** Must match the region where your GCS bucket is located (e.g., `us-east5`) to avoid cross-region network egress charges and ensure maximum transfer speed.
* **Boot Disk:** 1000 GB (1 TB) to comfortably fit the 240GB base model, 240GB merged model, and OS overhead.

---

## Step 1: System Setup and Dependencies

SSH into your newly created VM and run the following commands to install dependencies, verify your disk space, and set up the `/workspace` directory.

```bash
# Update package lists and install pip
sudo apt-get update
sudo apt-get install python3-pip -y

# Verify that the 1000 GB partition is fully mounted and available
df -h /

# Install Python ML dependencies (bypassing PEP 668 OS protection)
pip3 install torch transformers accelerate peft safetensors --break-system-packages

# Create a workspace directory and take ownership
sudo mkdir -p /workspace
sudo chown -R $USER:$USER /workspace

```

---

## Step 2: Create the Merge Script

Create the bash script that will handle downloading, generating the dummy LoRA weights, merging them into the base model, and uploading the result back to GCS.

```bash
nano merge_lora.sh

```

Paste the following code into the file:

```bash

#!/bin/bash
set -ex

# --- CONFIGURE YOUR PATHS ---
GCS_BASE_MODEL="gs://ank-qwen-serving-314837540096/qwen35-122b-weights"
GCS_MERGED_OUTPUT="gs://ank-qwen-serving-314837540096/qwen35-122b-merged-dummy"

mkdir -p /workspace/base_model
mkdir -p /workspace/dummy_adapter
mkdir -p /workspace/merged_model

echo "1. Fast-downloading 240GB base model from GCS (Intra-region)..."
gcloud storage cp -r ${GCS_BASE_MODEL}/* /workspace/base_model/

echo "2. Running the Python Generation and Merging logic..."
python3 - <<EOF
import torch
from transformers import AutoModelForCausalLM
from peft import LoraConfig, get_peft_model

print("Loading the massive 240GB base model into CPU RAM...")
# The n4-highmem-64 has 512GB RAM, so this will fit comfortably.
model = AutoModelForCausalLM.from_pretrained(
    "/workspace/base_model",
    torch_dtype=torch.bfloat16,
    device_map="cpu",
    low_cpu_mem_usage=True,
    trust_remote_code=True
)

print("Injecting empty LoRA adapters (A=random, B=zeros)...")
peft_config = LoraConfig(
    r=16,
    lora_alpha=32,
    target_modules=["q_proj", "k_proj", "v_proj", "o_proj", "gate_proj", "up_proj", "down_proj"],
    bias="none",
    task_type="CAUSAL_LM"
)
peft_model = get_peft_model(model, peft_config)

print("Saving the standalone adapter files for your records...")
peft_model.save_pretrained("/workspace/dummy_adapter")

print("Mathematically fusing the LoRA weights into the base model...")
# Because matrix B is initialized to 0, A * B = 0.
# The math here is literally W_new = W_base + 0.
merged_model = peft_model.merge_and_unload()

print("Saving the newly fused 240GB model to disk...")
merged_model.save_pretrained("/workspace/merged_model", safe_serialization=True)
print("Matrix math complete!")
EOF

echo "3. Copying tokenizer, remote-code, and original config files to the merged directory..."
# Ensure original configs and chat templates are fully preserved
cp /workspace/base_model/*.json /workspace/merged_model/ 2>/dev/null || true
cp /workspace/base_model/*.py /workspace/merged_model/ 2>/dev/null || true
cp /workspace/base_model/*.jinja /workspace/merged_model/ 2>/dev/null || true
cp /workspace/base_model/token* /workspace/merged_model/ 2>/dev/null || true

echo "4. Fast-uploading the merged model back to GCS..."
gcloud storage cp -r /workspace/merged_model/* ${GCS_MERGED_OUTPUT}/

echo "5. Uploading the standalone dummy adapter config just in case you need it..."
gcloud storage cp -r /workspace/dummy_adapter/* ${GCS_MERGED_OUTPUT}_adapter_files/

echo "PIPELINE COMPLETE!"

```

---

## Step 3: Execute the Pipeline

Make the script executable and run it. The process will take a while as it moves and mathematically processes roughly 500 GB of data.

```bash
chmod +x merge_lora.sh
./merge_lora.sh

```


## Appendix

### Troubleshooting

If you get a Hugging Face transformers naming mismatch
- ValueError: There is no module or parameter named 'language_model' in Qwen3_5Model:

#### 1. Run this block of code to fix the file prefixes on your N4 VM:

```bash
cd /workspace

echo "1. Stripping incorrect prefixes from safetensors..."
python3 - << 'EOF'
import glob
from safetensors import safe_open
from safetensors.torch import save_file

for file in glob.glob("/workspace/merged_model/*.safetensors"):
    print(f"Fixing prefixes in {file}...")
    with safe_open(file, framework="pt") as f:
        # Create a new dictionary with the corrected keys
        tensors = {k.replace("language_model.", ""): f.get_tensor(k) for k in f.keys()}
    # Overwrite the file with the corrected keys
    save_file(tensors, file)
print("Prefixes stripped successfully!")
EOF

echo "2. Restoring the mathematically exact original config files..."
cp /workspace/base_model/*.json /workspace/merged_model/

echo "3. Overwriting the broken GCS files with the fixed ones..."
gcloud storage cp -r /workspace/merged_model/* gs://ank-qwen-serving-314837540096/qwen35-122b-merged-dummy/
```
(Note: If you already deleted the N4 VM, you will need to quickly spin it back up, run gcloud storage cp -r gs://ank-qwen-serving-314837540096/qwen35-122b-merged-dummy/* /workspace/merged_model/, run the python snippet above to fix the keys, and re-upload.)

#### 2. Restart the TPU Cluster
Once the fast upload finishes, you just need to bounce your TPU pods so the initContainer downloads the newly fixed weights. Run this from your workstation:
```bash
kubectl delete pod -l leaderworkerset.sigs.k8s.io/name=vllm-tpu-qwen-bench
```
The cluster will automatically recreate the pods, pull the corrected .safetensors, and the vLLM engine will boot successfully!
