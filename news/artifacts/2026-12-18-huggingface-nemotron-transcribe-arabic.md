---
company: Hugging Face
title: "Arabic ASR with NVIDIA Nemotron 3.5 Transcribe: Why the Prompt Language Matters"
url: https://huggingface.co/blog/nvidia/nemotron-transcribe-arabic-prompts
published: 2026-12-18
collected: 2026-12-18
---

NVIDIA shows that writing the transcription instruction prompt in Arabic (instead of English) substantially improves Arabic ASR accuracy with Nemotron 3.5 Transcribe, cutting WER on the SADA test set from 56.55% to 45.27%.

## card

**Що сталося:** NVIDIA публікує на блозі Hugging Face дослідження, що зміна мови промпту транскрипції з англійської на арабську суттєво покращує точність арабського ASR у моделі Nemotron 3.5 Transcribe.

**Контекст:** Технічна нотатка про чутливість інструкційного промпту до мови на прикладі моделі Nemotron 3.5 Transcribe (NVIDIA).

**Деталі:**
- На тестовому наборі SADA (6189 кліпів) WER впав з 56.55% до 45.27% (−11.28 п.п.) при арабському промпті.
- Середній WER по шести тестових наборах впав з 36.01% до 30.89%.
- Пост містить детальну методологію, опис scorer'а та нотатки для відтворюваності результатів.
