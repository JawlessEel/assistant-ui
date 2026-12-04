## aui-perf nightly record

_48 points · 2026-09-03T05:27:14.273Z to 2026-12-04T04:29:42.170Z · latest runner: AMD EPYC 9V74 80-Core Processor · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 703.60µs | +11.7% | +11.7% ⚠︎ | 535.28µs | 855.97µs | 7 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 1.034ms | +45.6% | +45.6% ⚠︎ | 774.85µs | 1.235ms | 7 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 43.67µs | +25.1% | +25.1% ⚠︎ | 31.05µs | 55.24µs | 7 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 514.09µs | +33.0% | +33.0% ⚠︎ | 348.70µs | 618.49µs | 7 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 8.031ms | +32.5% | +32.5% ⚠︎ | 5.437ms | 9.663ms | 7 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 214.70µs | +36.0% | +36.0% ⚠︎ | 146.68µs | 274.52µs | 7 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 2.010ms | +39.7% | +39.7% ⚠︎ | 1.351ms | 2.432ms | 7 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 7.954ms | +38.1% | +38.1% ⚠︎ | 5.365ms | 9.622ms | 7 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 8.34µs | +23.3% | +23.3% ⚠︎ | 6.15µs | 9.68µs | 7 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 70.49µs | +28.8% | +28.8% ⚠︎ | 52.20µs | 86.78µs | 7 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 275.38µs | +28.0% | +28.0% ⚠︎ | 205.72µs | 343.33µs | 7 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 85.68µs |  |  | 55.75µs | 138.68µs | 7 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 45.54µs |  |  | 29.13µs | 85.65µs | 7 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 45.09µs |  |  | 32.29µs | 86.74µs | 7 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 257.65µs |  |  | 192.32µs | 325.93µs | 7 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 53.16µs | +50.3% | +50.3% ⚠︎ | 42.97µs | 75.31µs | 7 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 537.96µs | +55.5% | +55.5% ⚠︎ | 474.62µs | 692.71µs | 7 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 7.49µs | +61.9% | +61.9% ⚠︎ | 6.04µs | 10.22µs | 7 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 62.31µs | +61.2% | +61.2% ⚠︎ | 50.77µs | 84.33µs | 7 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 604.27µs | +12.6% | +12.6% ⚠︎ | 434.59µs | 765.17µs | 7 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 5.151ms | +7.3% | +7.3% | 3.653ms | 6.101ms | 7 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 20.419ms | +6.5% | +6.5% | 14.184ms | 24.208ms | 7 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 2.986ms |  |  | 2.395ms | 4.247ms | 7 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 99.235ms |  |  | 60.109ms | 106.254ms | 7 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 15.010ms |  |  | 11.771ms | 18.727ms | 7 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 292.83µs | -12.0% | -12.0% ⚠︎ | 202.93µs | 347.33µs | 7 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.872ms | -7.1% | -7.1% | 2.018ms | 3.312ms | 7 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 11.451ms | -8.5% | -8.5% | 8.008ms | 13.067ms | 7 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 220.65µs |  |  | 204.92µs | 277.33µs | 7 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.437ms |  |  | 1.437ms | 2.298ms | 7 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 50.83µs | +81.2% | +81.2% ⚠︎ | 41.56µs | 69.04µs | 7 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 511.31µs | +64.4% | +64.4% ⚠︎ | 413.06µs | 689.90µs | 7 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.707ms | +62.9% | +62.9% ⚠︎ | 2.247ms | 3.640ms | 7 |
| external-message-conversion › core: external message tool results › 100 matches | 60.62µs | +80.1% | +80.1% ⚠︎ | 52.71µs | 81.51µs | 7 |
| external-message-conversion › core: external message tool results › 1000 matches | 612.89µs | +78.9% | +78.9% ⚠︎ | 523.29µs | 801.18µs | 7 |
| external-message-conversion › core: external message tool results › 5000 matches | 3.173ms | +73.1% | +73.1% ⚠︎ | 2.777ms | 4.239ms | 7 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 31.63µs | +55.9% | +55.9% ⚠︎ | 27.30µs | 42.95µs | 7 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 303.97µs | +52.9% | +52.9% ⚠︎ | 255.83µs | 420.99µs | 7 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.632ms | +51.6% | +51.6% ⚠︎ | 1.372ms | 2.211ms | 7 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.21µs | +101.3% | +101.3% ⚠︎ | 0.17µs | 0.27µs | 7 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.36µs | +79.9% | +79.9% ⚠︎ | 0.30µs | 0.47µs | 7 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 2.17µs | +79.9% | +79.9% ⚠︎ | 1.57µs | 2.45µs | 7 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.49µs | +38.4% | +38.4% ⚠︎ | 0.38µs | 0.67µs | 7 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.55µs | +46.3% | +46.3% ⚠︎ | 2.23µs | 3.60µs | 7 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 23.33µs | +50.1% | +50.1% ⚠︎ | 20.05µs | 32.63µs | 7 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 113.85µs | +51.8% | +51.8% ⚠︎ | 110.95µs | 144.40µs | 7 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 630.71µs | +31.5% | +31.5% ⚠︎ | 588.75µs | 846.48µs | 7 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 2.124ms | +84.4% | +84.4% ⚠︎ | 1.925ms | 2.818ms | 7 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 160.95µs | +63.9% | +63.9% ⚠︎ | 118.32µs | 206.85µs | 7 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.757ms | +87.1% | +87.1% ⚠︎ | 2.544ms | 3.835ms | 7 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 393.63µs | +81.6% | +81.6% ⚠︎ | 333.22µs | 495.75µs | 7 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 503.94µs | +57.9% | +57.9% ⚠︎ | 480.48µs | 726.60µs | 7 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.870ms | +93.7% | +93.7% ⚠︎ | 5.642ms | 7.217ms | 7 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 761.78µs | +64.1% | +64.1% ⚠︎ | 467.67µs | 931.81µs | 7 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 16.565ms | +76.1% | +76.1% ⚠︎ | 14.109ms | 24.578ms | 7 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.761ms | +80.0% | +80.0% ⚠︎ | 2.289ms | 3.667ms | 7 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.960ms | +72.8% | +72.8% ⚠︎ | 1.707ms | 2.809ms | 7 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.417ms | +130.7% | +130.7% ⚠︎ | 2.042ms | 3.359ms | 7 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.486ms | +72.3% | +72.3% ⚠︎ | 2.197ms | 3.471ms | 7 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 17.142ms | +129.6% | +129.6% ⚠︎ | 13.356ms | 22.793ms | 7 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 18.049ms | +106.5% | +106.5% ⚠︎ | 14.509ms | 23.786ms | 7 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.123ms | +81.6% | +81.6% ⚠︎ | 1.123ms | 1.732ms | 7 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 2.270ms | +108.4% | +108.4% ⚠︎ | 1.981ms | 3.291ms | 7 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 7.682ms | +77.1% | +77.1% ⚠︎ | 6.424ms | 11.154ms | 7 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.414ms | +25.2% | +25.2% ⚠︎ | 1.414ms | 1.879ms | 7 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 2.141ms | +99.9% | +99.9% ⚠︎ | 1.888ms | 2.895ms | 7 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 6.733ms | +156.6% | +156.6% ⚠︎ | 5.924ms | 8.895ms | 7 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 261.12µs | +116.1% | +116.1% ⚠︎ | 183.80µs | 328.64µs | 7 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.176ms | +97.8% | +97.8% ⚠︎ | 1.529ms | 2.826ms | 7 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 215.456ms | +48.1% | +48.1% ⚠︎ | 179.637ms | 299.599ms | 7 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 10.934ms | +102.3% | +102.3% ⚠︎ | 7.653ms | 13.297ms | 7 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.90µs | +82.9% | +82.9% ⚠︎ | 1.17µs | 2.31µs | 7 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 9.75µs | +59.3% | +59.3% ⚠︎ | 5.45µs | 9.75µs | 7 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 38.64µs | +69.7% | +69.7% ⚠︎ | 25.75µs | 39.02µs | 7 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 7.16µs | +170.9% | +170.9% ⚠︎ | 4.70µs | 7.32µs | 7 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 20.18µs | +72.0% | +72.0% ⚠︎ | 15.51µs | 21.13µs | 7 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 63.71µs | +151.7% | +151.7% ⚠︎ | 45.74µs | 63.72µs | 7 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 242.26µs | -2.6% | -2.6% | 197.03µs | 287.90µs | 7 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.786ms | +114.8% | +114.8% ⚠︎ | 4.150ms | 7.379ms | 7 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 33.363ms | +119.1% | +119.1% ⚠︎ | 23.625ms | 46.847ms | 7 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 402.447ms | +71.1% | +71.1% ⚠︎ | 302.572ms | 487.823ms | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 447.66µs | +118.9% | +118.9% ⚠︎ | 355.04µs | 747.79µs | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 680.86µs | +91.1% | +91.1% ⚠︎ | 619.31µs | 1.004ms | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.696ms | +123.3% | +123.3% ⚠︎ | 2.794ms | 5.212ms | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 465.40µs | +116.4% | +116.4% ⚠︎ | 349.30µs | 680.40µs | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.182ms | +87.7% | +87.7% ⚠︎ | 1.175ms | 1.433ms | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 13.559ms | +148.6% | +148.6% ⚠︎ | 8.334ms | 16.487ms | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 403.26µs | +108.7% | +108.7% ⚠︎ | 370.39µs | 627.31µs | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 813.46µs | +118.9% | +118.9% ⚠︎ | 813.46µs | 1.136ms | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 8.081ms | +143.6% | +143.6% ⚠︎ | 5.381ms | 11.123ms | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 263.51µs | +176.1% | +176.1% ⚠︎ | 151.35µs | 350.41µs | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 400.42µs | +98.8% | +98.8% ⚠︎ | 355.63µs | 587.60µs | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.663ms | +95.4% | +95.4% ⚠︎ | 2.416ms | 3.552ms | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 19.93µs | +185.0% | +185.0% ⚠︎ | 14.95µs | 44.47µs | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 33.74µs | +126.9% | +126.9% ⚠︎ | 25.94µs | 55.26µs | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 208.54µs | +95.4% | +95.4% ⚠︎ | 201.34µs | 288.70µs | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 552.26µs | +201.7% | +201.7% ⚠︎ | 437.25µs | 787.65µs | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 913.20µs | +135.9% | +135.9% ⚠︎ | 910.29µs | 1.218ms | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 9.123ms | +219.1% | +219.1% ⚠︎ | 5.788ms | 10.599ms | 7 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 196.72µs | +40.2% | +40.2% ⚠︎ | 148.65µs | 255.49µs | 7 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.796ms | +41.4% | +41.4% ⚠︎ | 1.371ms | 2.244ms | 7 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 900.15µs | +38.6% | +38.6% ⚠︎ | 691.75µs | 1.117ms | 7 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 243.48µs | +3.1% | +3.1% | 174.24µs | 318.43µs | 7 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 2.170ms | +5.5% | +5.5% | 1.521ms | 2.633ms | 7 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 1.093ms | +4.8% | +4.8% | 779.10µs | 1.343ms | 7 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 268.89µs | +87.4% | +87.4% ⚠︎ | 240.01µs | 352.78µs | 7 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 21.229ms | +59.3% | +59.3% ⚠︎ | 16.572ms | 26.337ms | 7 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 483.278ms | +47.7% | +47.7% ⚠︎ | 475.109ms | 673.952ms | 7 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 189.39µs | -10.3% | -10.3% ⚠︎ | 127.72µs | 239.43µs | 7 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.581ms | -10.7% | -10.7% ⚠︎ | 1.077ms | 1.879ms | 7 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 808.75µs | -9.6% | -9.6% | 544.41µs | 949.11µs | 7 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 162.25µs |  |  | 141.60µs | 210.71µs | 7 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 744.64µs |  |  | 668.63µs | 944.07µs | 7 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 178.52µs |  |  | 152.93µs | 234.09µs | 7 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 786.93µs |  |  | 717.20µs | 1.025ms | 7 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.654ms | +77.4% | +77.4% ⚠︎ | 2.198ms | 3.647ms | 7 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.721ms | +82.5% | +82.5% ⚠︎ | 2.245ms | 3.678ms | 7 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.619ms | +82.7% | +82.7% ⚠︎ | 2.164ms | 3.617ms | 7 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.671ms | +85.9% | +85.9% ⚠︎ | 2.120ms | 3.889ms | 7 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.705ms | +92.0% | +92.0% ⚠︎ | 1.406ms | 2.275ms | 7 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.524ms | +79.7% | +79.7% ⚠︎ | 2.113ms | 3.477ms | 7 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.523ms | +84.7% | +84.7% ⚠︎ | 2.055ms | 3.339ms | 7 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 199.06µs | +59.9% | +59.9% ⚠︎ | 171.37µs | 248.39µs | 7 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 108.21µs | +73.7% | +73.7% ⚠︎ | 92.32µs | 144.85µs | 7 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.315ms | +82.6% | +82.6% ⚠︎ | 1.100ms | 1.784ms | 7 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.420ms | +91.4% | +91.4% ⚠︎ | 1.199ms | 1.989ms | 7 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.483ms | +97.3% | +97.3% ⚠︎ | 1.292ms | 2.082ms | 7 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 38.52µs | +77.5% | +77.5% ⚠︎ | 29.80µs | 54.17µs | 7 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 40.78µs | +85.5% | +85.5% ⚠︎ | 32.23µs | 55.00µs | 7 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 53.88µs | +56.7% | +56.7% ⚠︎ | 43.65µs | 72.20µs | 7 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.142ms | +77.1% | +77.1% ⚠︎ | 957.21µs | 1.540ms | 7 |

informational; points come from different runners of the same class, so read trends, not single deltas.
