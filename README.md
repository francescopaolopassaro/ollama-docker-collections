# Local-AI-Stacks 🚀

A collection of ready-to-use Docker Compose configurations to deploy Local AI environments. Optimized for privacy, local execution, and systems without dedicated GPUs.

## 🌟 Features
- **Zero-Cloud:** Everything stays on your machine.
- **CPU Optimized:** Pre-configured environment variables for OpenBLAS/MKL and thread management.
- **Vision Support:** Ready for Multimodal models like Qwen2-VL.
- **Clean Architecture:** Separated stacks for minimal resource usage.

## 📂 Project Structure

- `01-ollama-minimal/`: Only Ollama. Best for use with browser extensions (Page Assist) or CLI.
- `02-ollama-open-webui/`: The full experience with a ChatGPT-like interface and RAG support.
- `03-vision-stack/`: Configured specifically for high-memory multimodal models.

## 🚀 Quick Start (Minimal CPU Setup)

1. **Clone the repo:**
   ```bash
   git clone [https://github.com/your-username/local-ai-stacks.git](https://github.com/your-username/local-ai-stacks.git)
   cd local-ai-stacks/01-ollama-minimal
Launch the container:Bashdocker-compose up -d
Verify the model (Italian optimized):Bashdocker exec -it ollama ollama run gemma2:2b "Ciao, come puoi aiutarmi oggi?"
🛠️ Performance Tuning for CPUTo ensure smooth generation on systems without a GPU, we use the following optimizations in our docker-compose 
Variable

Recommended Value

Impact

OLLAMA_LLM_LIBRARY

cpu

Critical: Forces Ollama to bypass GPU detection and use CPU-optimized instructions (AVX/AVX2/AVX512).

OMP_NUM_THREADS

Physical Cores

Sets the number of threads for OpenMP. Match this to your physical CPU cores (not logical threads) for best stability.

OLLAMA_NUM_PARALLEL

1

Prevents the system from trying to process multiple requests at once, which would saturate your RAM and CPU.

OLLAMA_MAX_LOADED_MODELS

1

Ensures only one model is in memory at a time. Essential for systems with < 16GB RAM.

OLLAMA_CONTEXT_LENGTH

2048

Reduces the memory “footprint” of the chat history. Higher values (e.g., 8192) significantly slow down CPU inference.

---

### 3. Folder Setup Tip
When you push this to GitHub, make sure your `.gitignore` file includes the data folders so you don't accidentally try to upload 10GB of AI models to Git:

**File: `.gitignore`**
```text
# Ignore local AI model weights and data
ollama/
open-webui/
.env
