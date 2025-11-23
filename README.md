# 🐜 AI Ants Farm

> **Your personal AI ants: tiny helpers that tidy your digital chaos — 100% local, 0% cloud**


*(illustration: digital ants organizing files like real ants carry leaves)*

Ever feel like your Downloads folder is a black hole?  
Your Pictures folder — a landfill of screenshots?  
Your Books directory — a jungle of unread PDFs?

**Meet your new team: a colony of smart, local AI ants** that crawl through your files, classify them, and put everything in order — without sending a single byte to the cloud.

---

## 🌟 What can they do?

- 🕵️ **Scout Ant**: scans your filesystem and logs everything  
- 📚 **Bibliophile Ant**: reads books (PDF/EPUB) and tags them: *“textbook”*, *“sci-fi”*, *“manual”*  
- 🖼️ **Artist Ant**: uses CLIP to tell screenshots from vacation photos  
- 🧹 **Janitor Ant**: finds duplicates, temp files, and digital clutter  
- 🚚 **Mover Ant**: gently relocates files to the right folders  
- 👑 **Queen Ant**: understands your natural language commands like:  
  > _“Find all physics textbooks and put them in ‘My Physics Books’”_

All models run **locally** on your machine (even on CPU!). No internet required.

---

## 🛠️ Tech stack

- **LLM**: `Phi-3-mini` (GGUF, 4-bit quantized) via `llama-cpp-python`
- **VLM**: `CLIP` (`openai/clip-vit-base-patch32`) for zero-shot image classification
- **Storage**: SQLite (lightweight, portable)
- **Language**: Python 3.10+
- **OS**: Linux (tested on Ubuntu/Arch), macOS (with tweaks), Windows (WIP)

> ✅ Designed for machines like **Ryzen 7 + 32GB RAM** (no GPU needed!)

---

## 🚀 Quick start

```bash
git clone https://github.com/yourname/ai-ants-farm.git
cd ai-ants-farm
pip install -r requirements.txt
python main.py