---
title: 'Playpen: first video experiment with a local model'
description: 'A test of playpen''s video tools: a local Qwen 4 on my Mac downloaded a random YouTube video about its own settings and wrote them up. What failed on the way, and what came out.'
date: 2026-12-20
tags: ['playpen', 'local-ai', 'llama-cpp']
---

[Playpen](/log/playpen-first-version/) has a `--video` flag now, and I wanted to see if a local model could actually use it. The test: have the model download a YouTube video and write me a report on it, without me watching it.

For the video I went with a topic that has about a million of them: the best settings for running Qwen 4 locally. I picked one more or less at random: [Uncensored Qwen 4 + Hermes Agent Is a Beast: Full Setup](https://youtu.be/SnQwuHshhvg), by RepoChad. It's 18 minutes long with plenty of flags and numbers on screen, which makes it a good test. Then a local Qwen 4 downloaded it and wrote up every setting it recommends. So yes, the model was reading about how to run itself.

It took two tries, but it worked. The report has 40 rows of settings, each with a timestamp and whether it came from what was said, what was shown, or both. The funny part is that, going by the report, I was running the model wrong the whole time.

## The setup

- A MacBook Pro with an M1 Max and 32 GB of memory.
- The model: Qwen 4 35B-A3B, a 4-bit build (`SC117/Qwen4-35B-A3B-abliterated-UD-GGUF:UD-IQ4_XS`), served by llama.cpp's `llama-server` on the Mac. I didn't choose it myself: another agent, Claude Code, picked this build and its settings for me.
- Pi as the harness, inside a `pen` with the video tools (`yt-dlp`, `ffmpeg`, `tesseract`) and the internet turned on:

```sh
pen --video --internet --scratch --persist \
  --llamacpp=SC117/Qwen4-35B-A3B-abliterated-UD-GGUF:UD-IQ4_XS -- --no-lsp
```

`--scratch --persist` runs it in the current folder instead of a repo and keeps whatever the agent writes, so I could read the report afterwards and the second try could reuse the downloads.

## Why not just read the subtitles

The easy way would be to grab the subtitles and summarize them. But this video is all flags, quant names and numbers, which is exactly what auto-generated subtitles get wrong, and some things, like the model file, are only on screen. So I asked for both:

1. Download the video and its subtitles with `yt-dlp`.
2. Pull a frame every 2 seconds, plus one at each scene change, with `ffmpeg`.
3. Read the text in the frames with `tesseract` (OCR).
4. Line up what was said and what was shown, by timestamp.
5. Write `notes.md` with every setting, its timestamp and its source, and flag anywhere the two disagree.

## What went wrong

**No tesseract.** My first prompt said to use `tesseract` if it was installed. It wasn't, so the agent tried `apt-get install` and got "Permission denied". That's the sandbox doing its job, since the agent can't install anything. I added `tesseract-ocr` to my `video` tool group and rebuilt the image.

**538 frames.** A frame every 2 seconds adds up fast. Every image the model looks at costs it hundreds of tokens, and the first run's response got cut off.

**A 32k context.** I'd started `llama-server` with `-c 32768`. Then the agent printed 200 lines of raw subtitles in one go. YouTube's auto-captions repeat every line with a timing tag on every word, so that one command pushed the request to 47,044 tokens, and llama-server said no:

```
request (47044 tokens) exceeds the available context size (32768 tokens)
```

Pi compacts the conversation between turns, but this blew up inside a single turn, so the session was stuck.

**Second try.** I started a fresh session with a much stricter prompt and a bigger context. The prompt told it to reuse what was already downloaded, clean up the subtitles first, drop near-duplicate frames, OCR the rest into a file, `grep` that file for setting names, and never print more than 100 lines at once. It could look at a frame itself only where the OCR came out garbled, and 10 times at most. I also restarted `llama-server` with `-c 65536` and an 8-bit KV cache (`-ctk q8_0 -ctv q8_0`) to make room for it.

That one went through. It ran OCR on 81 frames, which came to 1,172 lines of text, and cleaned the subtitles down to 459 lines. It only looked at 4 frames itself, by its own count. It still compacted about five times along the way, but since the work lived in files and not in the chat, it kept going.

**Memory.** The Mac sat at yellow memory pressure the whole time, with 24 GB wired for the model and 4.7 GB in swap. Meanwhile the agent's container was using just 354 MB of the Podman machine's 4 GB, so I can give some of that back to the model next time.

## What the report says

The report, `notes.md`, has four parts: which build fits which machine, five settings for running the Hermes agent, the full `llama-server` command from the screen, and a list of where the speech and the screen disagreed. That last part is why I didn't trust the subtitles alone. They heard `--jinja` as "the ginger flag" and Qwen 4 as "Qwen 2", and the report caught both. It also noticed that the command on screen at 12:30 is cut off mid-typing, and put the full command back together from frames at 6:40 and 12:32.

Here's a shortened version of its first table, which build fits which machine:

| Machine | Build | At | Source |
|---|---|---|---|
| Mac, 16 GB | skip Hermes: not enough room | 8:49 | speech |
| Mac, 24 GB | IQ3_XXS, lookup table read from the SSD | 8:17 | both |
| **Mac, 32 GB** | **Unbound IQ4_XS** | 8:23 | both |
| Mac, 48 GB | Unbound Q4_K_M | 8:29 | both |
| Mac, 64 GB / 128 GB | Q5_K_M / Q8_0 | 8:39 | speech |
| GPU, 24 GB (3090, 4090) | Unbound IQ4_XS, 128k context | 6:17 | both |
| GPU, 32 GB (RTX 5090) | Unbound NVFP4 Basalt pack | 6:45 | speech |

For a 32 GB Mac, the video recommends Unbound v1.4 at IQ4_XS, which isn't the build I was running. On a Mac it uses an app called Splash instead of llama.cpp. The full `llama-server` command it shows is for a 24 GB graphics card at 128k:

```sh
llama-server -m <Unbound v1.4 IQ4_XS gguf> \
  --jinja -ngl 99 -ot per_layer_token_embd=CPU -fa on \
  -c 131072 -ctk q8_0 -ctv q8_0 --parallel 1 \
  --spec-type draft-mtp --spec-draft-n-max 2 \
  --temp 0.7 --top-p 0.95 --top-k 20 \
  --repeat-penalty 1.0 --presence-penalty 0 \
  --host 127.0.0.1 --port 8080
```

The second file, `summary.md`, adapts that command to my Mac with llama.cpp. It keeps every flag, with MTP drafting only if the build supports it, but drops the context to `-c 65536`. Its reasoning: 21 GB of model, 3–4 GB of 8-bit KV cache at 64k and 1–2 GB of buffers fit in the 28 GB left after Podman, and 128k would need about 30. For 128k it suggests the smaller IQ3_XXS build. Those are the model's estimates, not measurements, so I still need to test them.

<figure>
  <img src="/images/log/playpen-local-model-video-report/pi-report-done.webp" alt="Pi in a terminal, writing summary.md and then listing what notes.md and summary.md contain" width="3184" height="2058" />
  <figcaption>Pi's final message in the pen, after writing both files.</figcaption>
</figure>

One comment under the video says that with the Basalt engine, NVFP4, an RTX 5070 Ti and 32 GB of DDR5, they get 300 tokens a second of output, 16,000 a second of input and a 512k context, and asks why the video never mentions Basalt. The report says it does: at 6:45 it recommends Unbound's NVFP4 Basalt pack for a 32 GB RTX 5090. Those numbers are the commenter's, and I haven't tried them.

Holding my setup up against the report, I had a different build, `--temp 1.0` instead of 0.7, a first try with half the context the video calls the minimum for agents, and no `--parallel 1` or MTP drafting. So the model wrote its report while running in a way the video says it shouldn't.

The Hermes settings matter to me too, since Hermes is the next harness coming to playpen. The report has three that count: at least 64k of context (Hermes won't start with less), reasoning effort set to high, and code execution turned off. In the video's test, the agent passed 2 of 15 checks with code execution on, and 14 and 15 of 15 in two runs with it off.

## Next

- Try the video's settings first: the Unbound build, `--jinja`, `--temp 0.7`, MTP drafting, and as much context as fits. Then run more experiments with them.
- Have the Unbound build, running with the recommended settings, check this report against the video.
- Compare llama.cpp with the Basalt engine.
- Add the Hermes harness to playpen with those three settings.
