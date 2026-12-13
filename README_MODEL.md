# Viero Dev — jonli AI model (tekin, GitHub Actions)

Viero Dev endi `Ollama` modelidan javob oladi. Model GitHub Actions'da ishlaydi,
har ~5 soat 15 daqiqada o'zini qayta ishga tushiradi. Model ishlamasa, sayt
avtomatik ravishda eski lokal bilimlar bazasiga (`inferResponse`) qaytadi.

## Ishga tushirish
1. Loyihani GitHub repoga yuklang (`pythondevoloper/viero_ai`, **public** bo'lishi kerak).
2. Repo → Settings → Actions → General → Workflow permissions → **Read and write permissions**.
3. Repo → Actions → **Viero Dev model server** → **Run workflow**.
4. 2–4 daqiqadan keyin `current_url.txt` da `https://....trycloudflare.com` paydo bo'ladi.
5. Saytda **Viero Dev** modelini tanlab yozing.

## Sozlamalar
- Model: `.github/workflows/viero-model.yml` dagi `MODEL` va `dev_v1_ai.html` / `viero_ai_studio.html`
  ichidagi `VIERO_LLM.model` **bir xil** bo'lishi kerak (`qwen2.5:3b`, `llama3.2:3b`, `qwen2.5:7b`).
- Repo egasi/nomi boshqacha bo'lsa: HTML ichidagi `VIERO_LLM.owner` va `VIERO_LLM.repo` ni o'zgartiring.
- Xarakter (system prompt): HTML ichida `VIERO_LLM.systemPrompt`.

## Muhim
- Tunnel manzili parolsiz: manzilni bilgan odam modeldan foydalana oladi.
- `current_url.txt` har 5 soatda commit bo'ladi (commit tarixi to'lib boradi).
- Sayt hosting provayderi (Firebase, S3, nginx) CSP sarlavhalarini alohida qo'ysa, `connect-src` ga
  `https://*.trycloudflare.com` va `https://api.github.com` qo'shing.
- GitHub Actions'ni doimiy server qilish shartlarni cheklaydi — asosiy hisobda emas, sinov uchun ishlating.
- `viero_llm_client.py` — shu modelga Python'dan (Telegram bot, CLI) ulanish uchun klient.
