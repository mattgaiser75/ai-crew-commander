# AI Crew Commander (Hugging Face Spaces)

Multi-agent collaboration app using **Chainlit**, **LangChain**, and **Phi-3 Mini**.

## 🚀 Features
- Agents: @Alpha (Strategist), @Beta (Analyst), @Gamma (Writer)
- Persistent memory between sessions
- Export chat to PDF
- Free to host on Hugging Face Spaces

## 📦 How to Run
1. Create a new Space at [huggingface.co/spaces](https://huggingface.co/spaces).
2. Upload:
   - `app.py`
   - `requirements.txt`
   - `README.md`
3. Set **SDK = Docker** or **Python** (both work).
4. Deploy → Spaces gives you a public URL.

✅ No Ngrok/Cloudflare needed — Hugging Face provides hosting.

## 💡 Notes
- Model: `microsoft/phi-3-mini-4k-instruct` (lightweight but strong).
- Free tier: works on CPU.
- You can swap for `google/gemma-2b` or another lightweight model by editing `app.py`.
