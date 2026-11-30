## aui-perf nightly record

_44 points · 2026-09-03T05:27:14.273Z to 2026-11-30T04:33:38.460Z · latest runner: AMD EPYC 9V74 80-Core Processor · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 693.12µs | +10.0% | +10.0% ⚠︎ | 535.28µs | 693.12µs | 3 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 1.023ms | +44.0% | +44.0% ⚠︎ | 774.85µs | 1.023ms | 3 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 43.71µs | +25.2% | +25.2% ⚠︎ | 31.05µs | 43.71µs | 3 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 502.71µs | +30.1% | +30.1% ⚠︎ | 348.70µs | 502.71µs | 3 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 7.751ms | +27.9% | +27.9% ⚠︎ | 5.437ms | 7.751ms | 3 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 212.24µs | +34.5% | +34.5% ⚠︎ | 146.68µs | 212.24µs | 3 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 2.014ms | +39.9% | +39.9% ⚠︎ | 1.351ms | 2.014ms | 3 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 7.710ms | +33.9% | +33.9% ⚠︎ | 5.365ms | 7.710ms | 3 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 8.27µs | +22.4% | +22.4% ⚠︎ | 6.15µs | 8.27µs | 3 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 69.75µs | +27.4% | +27.4% ⚠︎ | 52.20µs | 69.75µs | 3 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 272.17µs | +26.5% | +26.5% ⚠︎ | 205.72µs | 272.17µs | 3 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 83.20µs |  |  | 55.75µs | 83.20µs | 3 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 46.27µs |  |  | 29.13µs | 46.27µs | 3 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 44.50µs |  |  | 32.29µs | 44.50µs | 3 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 255.68µs |  |  | 192.32µs | 255.68µs | 3 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 53.64µs | +51.7% | +51.7% ⚠︎ | 42.97µs | 53.64µs | 3 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 509.45µs | +47.2% | +47.2% ⚠︎ | 474.62µs | 509.45µs | 3 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 7.53µs | +62.7% | +62.7% ⚠︎ | 6.04µs | 7.53µs | 3 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 61.73µs | +59.7% | +59.7% ⚠︎ | 50.77µs | 61.73µs | 3 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 593.05µs | +10.5% | +10.5% ⚠︎ | 434.59µs | 593.05µs | 3 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 5.041ms | +5.0% | +5.0% | 3.653ms | 5.041ms | 3 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 20.079ms | +4.8% | +4.8% | 14.184ms | 20.079ms | 3 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 2.910ms |  |  | 2.395ms | 2.910ms | 3 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 89.245ms |  |  | 60.109ms | 89.245ms | 3 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 14.644ms |  |  | 11.771ms | 14.644ms | 3 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 284.02µs | -14.6% | -14.6% ⚠︎ | 202.93µs | 284.02µs | 3 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.734ms | -11.6% | -11.6% ⚠︎ | 2.018ms | 2.734ms | 3 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 10.889ms | -13.0% | -13.0% ⚠︎ | 8.008ms | 10.889ms | 3 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 217.06µs |  |  | 204.92µs | 217.06µs | 3 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.473ms |  |  | 1.473ms | 1.783ms | 3 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 50.35µs | +79.5% | +79.5% ⚠︎ | 41.56µs | 50.35µs | 3 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 509.74µs | +63.9% | +63.9% ⚠︎ | 413.06µs | 509.74µs | 3 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.674ms | +61.0% | +61.0% ⚠︎ | 2.247ms | 2.674ms | 3 |
| external-message-conversion › core: external message tool results › 100 matches | 59.62µs | +77.2% | +77.2% ⚠︎ | 52.71µs | 59.62µs | 3 |
| external-message-conversion › core: external message tool results › 1000 matches | 602.53µs | +75.9% | +75.9% ⚠︎ | 523.29µs | 602.53µs | 3 |
| external-message-conversion › core: external message tool results › 5000 matches | 3.157ms | +72.3% | +72.3% ⚠︎ | 2.777ms | 3.157ms | 3 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 31.31µs | +54.3% | +54.3% ⚠︎ | 27.30µs | 31.31µs | 3 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 303.10µs | +52.5% | +52.5% ⚠︎ | 255.83µs | 303.10µs | 3 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.624ms | +50.9% | +50.9% ⚠︎ | 1.372ms | 1.624ms | 3 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.22µs | +110.5% | +110.5% ⚠︎ | 0.17µs | 0.22µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.37µs | +83.2% | +83.2% ⚠︎ | 0.30µs | 0.37µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 2.13µs | +77.3% | +77.3% ⚠︎ | 1.57µs | 2.13µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.50µs | +40.2% | +40.2% ⚠︎ | 0.38µs | 0.50µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.52µs | +44.5% | +44.5% ⚠︎ | 2.23µs | 2.52µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 22.99µs | +47.9% | +47.9% ⚠︎ | 20.15µs | 22.99µs | 3 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 113.64µs | +51.5% | +51.5% ⚠︎ | 110.95µs | 113.64µs | 3 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 588.75µs | +22.8% | +22.8% ⚠︎ | 588.75µs | 625.85µs | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 2.115ms | +83.6% | +83.6% ⚠︎ | 1.925ms | 2.115ms | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 160.64µs | +63.6% | +63.6% ⚠︎ | 118.41µs | 160.64µs | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.743ms | +86.2% | +86.2% ⚠︎ | 2.544ms | 2.743ms | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 389.99µs | +79.9% | +79.9% ⚠︎ | 333.22µs | 389.99µs | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 504.88µs | +58.2% | +58.2% ⚠︎ | 480.48µs | 510.54µs | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.642ms | +86.2% | +86.2% ⚠︎ | 5.642ms | 5.757ms | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 763.71µs | +64.6% | +64.6% ⚠︎ | 467.67µs | 763.71µs | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 16.293ms | +73.2% | +73.2% ⚠︎ | 14.109ms | 16.293ms | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.729ms | +77.9% | +77.9% ⚠︎ | 2.289ms | 2.729ms | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.938ms | +70.8% | +70.8% ⚠︎ | 1.707ms | 1.938ms | 3 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.392ms | +128.3% | +128.3% ⚠︎ | 2.042ms | 2.392ms | 3 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.468ms | +71.1% | +71.1% ⚠︎ | 2.197ms | 2.468ms | 3 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 16.823ms | +125.3% | +125.3% ⚠︎ | 13.356ms | 16.823ms | 3 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 18.100ms | +107.1% | +107.1% ⚠︎ | 14.509ms | 18.100ms | 3 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.124ms | +81.8% | +81.8% ⚠︎ | 1.124ms | 1.242ms | 3 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 2.243ms | +105.9% | +105.9% ⚠︎ | 1.981ms | 2.243ms | 3 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 7.560ms | +74.3% | +74.3% ⚠︎ | 6.424ms | 7.560ms | 3 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.625ms | +43.9% | +43.9% ⚠︎ | 1.569ms | 1.625ms | 3 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 2.156ms | +101.3% | +101.3% ⚠︎ | 1.888ms | 2.156ms | 3 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 6.889ms | +162.6% | +162.6% ⚠︎ | 5.924ms | 6.889ms | 3 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 230.79µs | +91.0% | +91.0% ⚠︎ | 183.80µs | 230.79µs | 3 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.074ms | +88.6% | +88.6% ⚠︎ | 1.529ms | 2.074ms | 3 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 213.177ms | +46.6% | +46.6% ⚠︎ | 179.637ms | 213.177ms | 3 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 9.849ms | +82.2% | +82.2% ⚠︎ | 7.653ms | 9.849ms | 3 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.83µs | +76.2% | +76.2% ⚠︎ | 1.17µs | 1.83µs | 3 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 9.34µs | +52.4% | +52.4% ⚠︎ | 5.45µs | 9.34µs | 3 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 36.04µs | +58.3% | +58.3% ⚠︎ | 25.75µs | 36.04µs | 3 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 7.32µs | +176.9% | +176.9% ⚠︎ | 4.70µs | 7.32µs | 3 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 19.68µs | +67.6% | +67.6% ⚠︎ | 15.51µs | 19.68µs | 3 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 63.72µs | +151.7% | +151.7% ⚠︎ | 45.74µs | 63.72µs | 3 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 242.39µs | -2.6% | -2.6% | 197.03µs | 242.39µs | 3 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.815ms | +116.1% | +116.1% ⚠︎ | 4.150ms | 4.815ms | 3 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 32.722ms | +114.9% | +114.9% ⚠︎ | 23.625ms | 32.722ms | 3 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 382.140ms | +62.5% | +62.5% ⚠︎ | 302.572ms | 382.140ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 453.59µs | +121.8% | +121.8% ⚠︎ | 374.46µs | 453.59µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 685.92µs | +92.6% | +92.6% ⚠︎ | 653.70µs | 685.92µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 2.941ms | +77.7% | +77.7% ⚠︎ | 2.794ms | 2.941ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 443.22µs | +106.1% | +106.1% ⚠︎ | 368.41µs | 443.22µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.192ms | +89.3% | +89.3% ⚠︎ | 1.190ms | 1.240ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 11.009ms | +101.9% | +101.9% ⚠︎ | 8.334ms | 11.009ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 440.24µs | +127.9% | +127.9% ⚠︎ | 370.39µs | 440.24µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 866.11µs | +133.1% | +133.1% ⚠︎ | 866.11µs | 979.05µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 5.902ms | +77.9% | +77.9% ⚠︎ | 5.381ms | 5.902ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 226.97µs | +137.8% | +137.8% ⚠︎ | 155.81µs | 226.97µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 412.35µs | +104.8% | +104.8% ⚠︎ | 384.60µs | 412.35µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.703ms | +98.4% | +98.4% ⚠︎ | 2.416ms | 2.703ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 19.03µs | +172.1% | +172.1% ⚠︎ | 14.95µs | 19.03µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 33.05µs | +122.3% | +122.3% ⚠︎ | 25.94µs | 33.05µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 206.19µs | +93.2% | +93.2% ⚠︎ | 201.34µs | 207.31µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 526.15µs | +187.4% | +187.4% ⚠︎ | 437.25µs | 546.10µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 910.29µs | +135.1% | +135.1% ⚠︎ | 910.29µs | 1.025ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 6.139ms | +114.7% | +114.7% ⚠︎ | 5.788ms | 6.139ms | 3 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 198.55µs | +41.5% | +41.5% ⚠︎ | 148.65µs | 198.55µs | 3 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.762ms | +38.7% | +38.7% ⚠︎ | 1.371ms | 1.762ms | 3 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 888.64µs | +36.8% | +36.8% ⚠︎ | 691.75µs | 888.64µs | 3 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 237.53µs | +0.5% | +0.5% | 174.24µs | 237.53µs | 3 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 2.123ms | +3.2% | +3.2% | 1.521ms | 2.123ms | 3 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 1.070ms | +2.5% | +2.5% | 779.10µs | 1.070ms | 3 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 266.66µs | +85.8% | +85.8% ⚠︎ | 240.01µs | 266.66µs | 3 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 20.606ms | +54.6% | +54.6% ⚠︎ | 16.572ms | 20.606ms | 3 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 475.109ms | +45.2% | +45.2% ⚠︎ | 475.109ms | 658.508ms | 3 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 187.92µs | -11.0% | -11.0% ⚠︎ | 127.72µs | 187.92µs | 3 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.553ms | -12.2% | -12.2% ⚠︎ | 1.077ms | 1.553ms | 3 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 795.29µs | -11.1% | -11.1% ⚠︎ | 544.41µs | 795.29µs | 3 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 160.30µs |  |  | 141.60µs | 160.30µs | 3 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 738.85µs |  |  | 668.63µs | 738.85µs | 3 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 174.19µs |  |  | 152.93µs | 174.19µs | 3 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 792.61µs |  |  | 717.20µs | 792.61µs | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.649ms | +77.0% | +77.0% ⚠︎ | 2.198ms | 2.649ms | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.720ms | +82.5% | +82.5% ⚠︎ | 2.245ms | 2.720ms | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.646ms | +84.6% | +84.6% ⚠︎ | 2.164ms | 2.646ms | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.679ms | +86.4% | +86.4% ⚠︎ | 2.120ms | 2.679ms | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.742ms | +96.2% | +96.2% ⚠︎ | 1.406ms | 1.742ms | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.570ms | +82.9% | +82.9% ⚠︎ | 2.113ms | 2.570ms | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.568ms | +88.0% | +88.0% ⚠︎ | 2.055ms | 2.568ms | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 194.43µs | +56.2% | +56.2% ⚠︎ | 171.37µs | 228.07µs | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 108.52µs | +74.1% | +74.1% ⚠︎ | 92.32µs | 108.52µs | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.317ms | +82.9% | +82.9% ⚠︎ | 1.113ms | 1.317ms | 3 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.408ms | +89.8% | +89.8% ⚠︎ | 1.199ms | 1.408ms | 3 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.467ms | +95.2% | +95.2% ⚠︎ | 1.292ms | 1.467ms | 3 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 37.98µs | +75.0% | +75.0% ⚠︎ | 29.80µs | 37.98µs | 3 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 39.96µs | +81.8% | +81.8% ⚠︎ | 32.23µs | 39.96µs | 3 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 53.03µs | +54.3% | +54.3% ⚠︎ | 43.65µs | 53.03µs | 3 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.119ms | +73.6% | +73.6% ⚠︎ | 957.21µs | 1.119ms | 3 |

informational; points come from different runners of the same class, so read trends, not single deltas.
