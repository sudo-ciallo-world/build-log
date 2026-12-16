---
date: 2026-11-10
project: focusflow-browser-extension
takeaway_from: model-switch-clear-stuck-failures
tags: [llm, gemini, max-tokens, json]
---
# 2,000 failed LLM calls because thinking tokens count toward max_tokens

## Symptom
The extension's semantic parsing failed about 2,000 times with `SyntaxError: Unterminated string`.

## What I first assumed
Not written down at the time.

## Actual cause
When the main API channel was rate-limited, the extension fell back to Gemini on another channel.
Gemini counts its thinking toward `max_tokens`, and the extension only allowed 2,400 or 7,000.
Real tasks used 2.5k to 31k thinking tokens, about 12k on average, so the JSON stopped after a few hundred characters.
The main channel ignored `max_tokens`, which is why only the fallback broke. Every failure also triggered a full save and extra sync rounds.

## How I measured
Thinking = total tokens - input - answer, per call. Tried caps of 600 and 8,000; both still truncated.

## Numbers after the fix
Fallback cap raised to at least 65,536, since one call used 31.8k. A `finish_reason=length` now raises an explicit truncation error instead of a JSON parse error.

## Takeaway
When you switch model or channel, check in the same task what the new one breaks and what the old one left stuck. Don't stop at changing the config.
