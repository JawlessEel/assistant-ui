## aui-perf nightly record

_45 points · 2026-09-03T05:27:14.273Z to 2026-12-01T04:38:26.570Z · latest runner: Intel(R) Xeon(R) 6975P-C · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 577.32µs | -8.3% | -8.3% | 535.28µs | 693.12µs | 4 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 841.96µs | +18.5% | +18.5% ⚠︎ | 774.85µs | 1.023ms | 4 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 34.39µs | -1.5% | -1.5% | 31.05µs | 43.71µs | 4 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 362.50µs | -6.2% | -6.2% | 348.70µs | 502.71µs | 4 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 5.741ms | -5.3% | -5.3% | 5.437ms | 7.751ms | 4 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 156.01µs | -1.1% | -1.1% | 146.68µs | 212.24µs | 4 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.414ms | -1.8% | -1.8% | 1.351ms | 2.014ms | 4 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.650ms | -1.9% | -1.9% | 5.365ms | 7.710ms | 4 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 6.71µs | -0.7% | -0.7% | 6.15µs | 8.27µs | 4 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 56.73µs | +3.6% | +3.6% | 52.20µs | 69.75µs | 4 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 226.02µs | +5.0% | +5.0% | 205.72µs | 272.17µs | 4 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 69.61µs |  |  | 55.75µs | 83.20µs | 4 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 32.78µs |  |  | 29.13µs | 46.27µs | 4 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 33.32µs |  |  | 32.29µs | 44.50µs | 4 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 207.11µs |  |  | 192.32µs | 255.68µs | 4 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 46.32µs | +31.0% | +31.0% ⚠︎ | 42.97µs | 53.64µs | 4 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 497.51µs | +43.8% | +43.8% ⚠︎ | 474.62µs | 509.45µs | 4 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 6.48µs | +40.0% | +40.0% ⚠︎ | 6.04µs | 7.53µs | 4 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 53.37µs | +38.1% | +38.1% ⚠︎ | 50.77µs | 61.73µs | 4 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 448.51µs | -16.4% | -16.4% ⚠︎ | 434.59µs | 593.05µs | 4 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.782ms | -21.2% | -21.2% ⚠︎ | 3.653ms | 5.041ms | 4 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 14.944ms | -22.0% | -22.0% ⚠︎ | 14.184ms | 20.079ms | 4 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 2.829ms |  |  | 2.395ms | 2.910ms | 4 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 70.268ms |  |  | 60.109ms | 89.245ms | 4 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 13.479ms |  |  | 11.771ms | 14.644ms | 4 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 210.96µs | -36.6% | -36.6% ⚠︎ | 202.93µs | 284.02µs | 4 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.058ms | -33.4% | -33.4% ⚠︎ | 2.018ms | 2.734ms | 4 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 8.208ms | -34.4% | -34.4% ⚠︎ | 8.008ms | 10.889ms | 4 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 223.06µs |  |  | 204.92µs | 223.06µs | 4 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.479ms |  |  | 1.473ms | 1.783ms | 4 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 43.91µs | +56.5% | +56.5% ⚠︎ | 41.56µs | 50.35µs | 4 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 437.57µs | +40.7% | +40.7% ⚠︎ | 413.06µs | 509.74µs | 4 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.392ms | +44.0% | +44.0% ⚠︎ | 2.247ms | 2.674ms | 4 |
| external-message-conversion › core: external message tool results › 100 matches | 54.19µs | +61.0% | +61.0% ⚠︎ | 52.71µs | 59.62µs | 4 |
| external-message-conversion › core: external message tool results › 1000 matches | 553.41µs | +61.6% | +61.6% ⚠︎ | 523.29µs | 602.53µs | 4 |
| external-message-conversion › core: external message tool results › 5000 matches | 2.972ms | +62.2% | +62.2% ⚠︎ | 2.777ms | 3.157ms | 4 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 28.61µs | +41.1% | +41.1% ⚠︎ | 27.30µs | 31.31µs | 4 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 275.20µs | +38.4% | +38.4% ⚠︎ | 255.83µs | 303.10µs | 4 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.471ms | +36.7% | +36.7% ⚠︎ | 1.372ms | 1.624ms | 4 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.18µs | +76.0% | +76.0% ⚠︎ | 0.17µs | 0.22µs | 4 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.32µs | +55.4% | +55.4% ⚠︎ | 0.30µs | 0.37µs | 4 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.61µs | +33.8% | +33.8% ⚠︎ | 1.57µs | 2.13µs | 4 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.40µs | +11.7% | +11.7% ⚠︎ | 0.38µs | 0.50µs | 4 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.38µs | +36.7% | +36.7% ⚠︎ | 2.23µs | 2.52µs | 4 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 20.32µs | +30.7% | +30.7% ⚠︎ | 20.15µs | 22.99µs | 4 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 115.18µs | +53.6% | +53.6% ⚠︎ | 110.95µs | 115.18µs | 4 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 652.01µs | +36.0% | +36.0% ⚠︎ | 588.75µs | 652.01µs | 4 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.969ms | +70.9% | +70.9% ⚠︎ | 1.925ms | 2.115ms | 4 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 118.61µs | +20.8% | +20.8% ⚠︎ | 118.41µs | 160.64µs | 4 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.597ms | +76.3% | +76.3% ⚠︎ | 2.544ms | 2.743ms | 4 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 352.42µs | +62.6% | +62.6% ⚠︎ | 333.22µs | 389.99µs | 4 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 511.37µs | +60.2% | +60.2% ⚠︎ | 480.48µs | 511.37µs | 4 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.872ms | +93.8% | +93.8% ⚠︎ | 5.642ms | 5.872ms | 4 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 484.67µs | +4.4% | +4.4% | 467.67µs | 763.71µs | 4 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 15.305ms | +62.7% | +62.7% ⚠︎ | 14.109ms | 16.293ms | 4 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.382ms | +55.3% | +55.3% ⚠︎ | 2.289ms | 2.729ms | 4 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.787ms | +57.5% | +57.5% ⚠︎ | 1.707ms | 1.938ms | 4 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.066ms | +97.2% | +97.2% ⚠︎ | 2.042ms | 2.392ms | 4 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.220ms | +53.9% | +53.9% ⚠︎ | 2.197ms | 2.468ms | 4 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 13.690ms | +83.4% | +83.4% ⚠︎ | 13.356ms | 16.823ms | 4 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 14.825ms | +69.6% | +69.6% ⚠︎ | 14.509ms | 18.100ms | 4 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.241ms | +100.7% | +100.7% ⚠︎ | 1.124ms | 1.242ms | 4 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 2.066ms | +89.6% | +89.6% ⚠︎ | 1.981ms | 2.243ms | 4 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 6.677ms | +53.9% | +53.9% ⚠︎ | 6.424ms | 7.560ms | 4 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.643ms | +45.5% | +45.5% ⚠︎ | 1.569ms | 1.643ms | 4 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.956ms | +82.7% | +82.7% ⚠︎ | 1.888ms | 2.156ms | 4 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 6.107ms | +132.8% | +132.8% ⚠︎ | 5.924ms | 6.889ms | 4 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 211.89µs | +75.3% | +75.3% ⚠︎ | 183.80µs | 230.79µs | 4 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.763ms | +60.2% | +60.2% ⚠︎ | 1.529ms | 2.074ms | 4 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 186.913ms | +28.5% | +28.5% ⚠︎ | 179.637ms | 213.177ms | 4 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 8.692ms | +60.8% | +60.8% ⚠︎ | 7.653ms | 9.849ms | 4 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.33µs | +28.1% | +28.1% ⚠︎ | 1.17µs | 1.83µs | 4 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.97µs | -2.5% | -2.5% | 5.45µs | 9.34µs | 4 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 28.24µs | +24.0% | +24.0% ⚠︎ | 25.75µs | 36.04µs | 4 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.71µs | +78.0% | +78.0% ⚠︎ | 4.70µs | 7.32µs | 4 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 16.31µs | +39.0% | +39.0% ⚠︎ | 15.51µs | 19.68µs | 4 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 45.82µs | +81.0% | +81.0% ⚠︎ | 45.74µs | 63.72µs | 4 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 202.40µs | -18.6% | -18.6% ⚠︎ | 197.03µs | 242.39µs | 4 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.352ms | +95.3% | +95.3% ⚠︎ | 4.150ms | 4.815ms | 4 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 24.673ms | +62.0% | +62.0% ⚠︎ | 23.625ms | 32.722ms | 4 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 326.279ms | +38.7% | +38.7% ⚠︎ | 302.572ms | 382.140ms | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 355.04µs | +73.6% | +73.6% ⚠︎ | 355.04µs | 453.59µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 619.31µs | +73.9% | +73.9% ⚠︎ | 619.31µs | 685.92µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.039ms | +83.6% | +83.6% ⚠︎ | 2.794ms | 3.039ms | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 349.30µs | +62.4% | +62.4% ⚠︎ | 349.30µs | 443.22µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.175ms | +86.6% | +86.6% ⚠︎ | 1.175ms | 1.240ms | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 9.831ms | +80.3% | +80.3% ⚠︎ | 8.334ms | 11.009ms | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 372.06µs | +92.6% | +92.6% ⚠︎ | 370.39µs | 440.24µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 902.11µs | +142.8% | +142.8% ⚠︎ | 866.11µs | 979.05µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 5.991ms | +80.6% | +80.6% ⚠︎ | 5.381ms | 5.991ms | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 151.35µs | +58.6% | +58.6% ⚠︎ | 151.35µs | 226.97µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 355.63µs | +76.6% | +76.6% ⚠︎ | 355.63µs | 412.35µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.447ms | +79.5% | +79.5% ⚠︎ | 2.416ms | 2.703ms | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 15.94µs | +127.9% | +127.9% ⚠︎ | 14.95µs | 19.03µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 27.05µs | +81.9% | +81.9% ⚠︎ | 25.94µs | 33.05µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 210.51µs | +97.2% | +97.2% ⚠︎ | 201.34µs | 210.51µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 497.25µs | +171.6% | +171.6% ⚠︎ | 437.25µs | 546.10µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 957.21µs | +147.2% | +147.2% ⚠︎ | 910.29µs | 1.025ms | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 6.594ms | +130.6% | +130.6% ⚠︎ | 5.788ms | 6.594ms | 4 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 160.79µs | +14.6% | +14.6% ⚠︎ | 148.65µs | 198.55µs | 4 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.465ms | +15.4% | +15.4% ⚠︎ | 1.371ms | 1.762ms | 4 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 740.75µs | +14.1% | +14.1% ⚠︎ | 691.75µs | 888.64µs | 4 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 180.70µs | -23.5% | -23.5% ⚠︎ | 174.24µs | 237.53µs | 4 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.586ms | -22.9% | -22.9% ⚠︎ | 1.521ms | 2.123ms | 4 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 821.92µs | -21.2% | -21.2% ⚠︎ | 779.10µs | 1.070ms | 4 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 245.79µs | +71.3% | +71.3% ⚠︎ | 240.01µs | 266.66µs | 4 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 16.873ms | +26.6% | +26.6% ⚠︎ | 16.572ms | 20.606ms | 4 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 665.144ms | +103.3% | +103.3% ⚠︎ | 475.109ms | 665.144ms | 4 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 132.48µs | -37.3% | -37.3% ⚠︎ | 127.72µs | 187.92µs | 4 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.096ms | -38.1% | -38.1% ⚠︎ | 1.077ms | 1.553ms | 4 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 561.28µs | -37.3% | -37.3% ⚠︎ | 544.41µs | 795.29µs | 4 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 160.78µs |  |  | 141.60µs | 160.78µs | 4 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 736.51µs |  |  | 668.63µs | 738.85µs | 4 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 170.25µs |  |  | 152.93µs | 174.19µs | 4 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 758.54µs |  |  | 717.20µs | 792.61µs | 4 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.395ms | +60.1% | +60.1% ⚠︎ | 2.198ms | 2.649ms | 4 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.452ms | +64.5% | +64.5% ⚠︎ | 2.245ms | 2.720ms | 4 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.359ms | +64.6% | +64.6% ⚠︎ | 2.164ms | 2.646ms | 4 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.184ms | +52.0% | +52.0% ⚠︎ | 2.120ms | 2.679ms | 4 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.552ms | +74.8% | +74.8% ⚠︎ | 1.406ms | 1.742ms | 4 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.127ms | +51.4% | +51.4% ⚠︎ | 2.113ms | 2.570ms | 4 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.133ms | +56.2% | +56.2% ⚠︎ | 2.055ms | 2.568ms | 4 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 248.39µs | +99.6% | +99.6% ⚠︎ | 171.37µs | 248.39µs | 4 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 96.45µs | +54.8% | +54.8% ⚠︎ | 92.32µs | 108.52µs | 4 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.100ms | +52.7% | +52.7% ⚠︎ | 1.100ms | 1.317ms | 4 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.295ms | +74.6% | +74.6% ⚠︎ | 1.199ms | 1.408ms | 4 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.358ms | +80.7% | +80.7% ⚠︎ | 1.292ms | 1.467ms | 4 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 31.29µs | +44.2% | +44.2% ⚠︎ | 29.80µs | 37.98µs | 4 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 33.36µs | +51.8% | +51.8% ⚠︎ | 32.23µs | 39.96µs | 4 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 55.19µs | +60.5% | +60.5% ⚠︎ | 43.65µs | 55.19µs | 4 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 973.84µs | +51.1% | +51.1% ⚠︎ | 957.21µs | 1.119ms | 4 |

informational; points come from different runners of the same class, so read trends, not single deltas.
