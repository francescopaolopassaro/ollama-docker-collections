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
🛠️ Performance Tuning for CPUTo ensure smooth generation on systems without a GPU, we use the following optimizations in our docker-compose files:VariableDescriptionRecommended ValueOLLAMA_LLM_LIBRARYForces CPU executioncpuOMP_NUM_THREADSSets parallel processing threads4 to 8 (Matches physical cores)OLLAMA_CONTEXT_LENGTHLimits memory usage for long chats2048🤖 Recommended ModelsModel NameTagMemory Req.Best Use CaseGemma 2 2Bgemma2:2b~2GBFast, lightweight Italian chat.Qwen 2.5 3Bqwen2.5:3b~3GBHigh reasoning, great multilingual.Qwen2-VL 7Bqwen2-vl~8GBImage analysis and vision tasks.📝 PrerequisitesDocker Desktop installed.WSL2 (for Windows users) with at least 8GB RAM allocated.🤝 ContributingFeel free to open an issue or submit a pull request if you have a specific stack for NVIDIA GPUs or Mac M-series chips!Maintained by [Your Name/Username]
---

### 3. Folder Setup Tip
When you push this to GitHub, make sure your `.gitignore` file includes the data folders so you don't accidentally try to upload 10GB of AI models to Git:

**File: `.gitignore`**
```text
# Ignore local AI model weights and data
ollama/
open-webui/
.env
