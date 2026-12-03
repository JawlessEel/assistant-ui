## aui-perf nightly record

_47 points · 2026-09-03T05:27:14.273Z to 2026-12-03T04:37:51.567Z · latest runner: Intel(R) Xeon(R) 6975P-C · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 569.39µs | -9.6% | -9.6% | 535.28µs | 855.97µs | 6 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 854.10µs | +20.3% | +20.3% ⚠︎ | 774.85µs | 1.235ms | 6 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 34.55µs | -1.0% | -1.0% | 31.05µs | 55.24µs | 6 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 369.94µs | -4.3% | -4.3% | 348.70µs | 618.49µs | 6 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 5.775ms | -4.7% | -4.7% | 5.437ms | 9.663ms | 6 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 155.63µs | -1.4% | -1.4% | 146.68µs | 274.52µs | 6 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.406ms | -2.3% | -2.3% | 1.351ms | 2.432ms | 6 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.705ms | -0.9% | -0.9% | 5.365ms | 9.622ms | 6 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 6.64µs | -1.8% | -1.8% | 6.15µs | 9.68µs | 6 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 55.92µs | +2.2% | +2.2% | 52.20µs | 86.78µs | 6 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 218.56µs | +1.6% | +1.6% | 205.72µs | 343.33µs | 6 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 68.77µs |  |  | 55.75µs | 138.68µs | 6 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 32.66µs |  |  | 29.13µs | 85.65µs | 6 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 32.98µs |  |  | 32.29µs | 86.74µs | 6 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 200.42µs |  |  | 192.32µs | 325.93µs | 6 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 47.51µs | +34.3% | +34.3% ⚠︎ | 42.97µs | 75.31µs | 6 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 484.71µs | +40.1% | +40.1% ⚠︎ | 474.62µs | 692.71µs | 6 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 6.38µs | +37.9% | +37.9% ⚠︎ | 6.04µs | 10.22µs | 6 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 54.56µs | +41.2% | +41.2% ⚠︎ | 50.77µs | 84.33µs | 6 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 451.80µs | -15.8% | -15.8% ⚠︎ | 434.59µs | 765.17µs | 6 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.760ms | -21.7% | -21.7% ⚠︎ | 3.653ms | 6.101ms | 6 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 14.682ms | -23.4% | -23.4% ⚠︎ | 14.184ms | 24.208ms | 6 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 2.899ms |  |  | 2.395ms | 4.247ms | 6 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 68.064ms |  |  | 60.109ms | 106.254ms | 6 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 13.275ms |  |  | 11.771ms | 18.727ms | 6 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 210.27µs | -36.8% | -36.8% ⚠︎ | 202.93µs | 347.33µs | 6 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.049ms | -33.7% | -33.7% ⚠︎ | 2.018ms | 3.312ms | 6 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 8.301ms | -33.7% | -33.7% ⚠︎ | 8.008ms | 13.067ms | 6 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 207.53µs |  |  | 204.92µs | 277.33µs | 6 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.958ms |  |  | 1.473ms | 2.298ms | 6 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 43.39µs | +54.7% | +54.7% ⚠︎ | 41.56µs | 69.04µs | 6 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 437.47µs | +40.7% | +40.7% ⚠︎ | 413.06µs | 689.90µs | 6 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.324ms | +39.9% | +39.9% ⚠︎ | 2.247ms | 3.640ms | 6 |
| external-message-conversion › core: external message tool results › 100 matches | 54.29µs | +61.4% | +61.4% ⚠︎ | 52.71µs | 81.51µs | 6 |
| external-message-conversion › core: external message tool results › 1000 matches | 549.71µs | +60.5% | +60.5% ⚠︎ | 523.29µs | 801.18µs | 6 |
| external-message-conversion › core: external message tool results › 5000 matches | 2.987ms | +63.0% | +63.0% ⚠︎ | 2.777ms | 4.239ms | 6 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 28.14µs | +38.7% | +38.7% ⚠︎ | 27.30µs | 42.95µs | 6 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 273.97µs | +37.8% | +37.8% ⚠︎ | 255.83µs | 420.99µs | 6 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.481ms | +37.6% | +37.6% ⚠︎ | 1.372ms | 2.211ms | 6 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.18µs | +70.0% | +70.0% ⚠︎ | 0.17µs | 0.27µs | 6 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.30µs | +47.4% | +47.4% ⚠︎ | 0.30µs | 0.47µs | 6 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.59µs | +32.0% | +32.0% ⚠︎ | 1.57µs | 2.45µs | 6 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.39µs | +8.1% | +8.1% | 0.38µs | 0.67µs | 6 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.29µs | +31.6% | +31.6% ⚠︎ | 2.23µs | 3.60µs | 6 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 20.05µs | +29.0% | +29.0% ⚠︎ | 20.05µs | 32.63µs | 6 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 114.53µs | +52.7% | +52.7% ⚠︎ | 110.95µs | 144.40µs | 6 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 653.05µs | +36.2% | +36.2% ⚠︎ | 588.75µs | 846.48µs | 6 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.943ms | +68.7% | +68.7% ⚠︎ | 1.925ms | 2.818ms | 6 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 118.32µs | +20.5% | +20.5% ⚠︎ | 118.32µs | 206.85µs | 6 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.561ms | +73.8% | +73.8% ⚠︎ | 2.544ms | 3.835ms | 6 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 350.99µs | +62.0% | +62.0% ⚠︎ | 333.22µs | 495.75µs | 6 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 507.37µs | +59.0% | +59.0% ⚠︎ | 480.48µs | 726.60µs | 6 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.774ms | +90.6% | +90.6% ⚠︎ | 5.642ms | 7.217ms | 6 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 480.37µs | +3.5% | +3.5% | 467.67µs | 931.81µs | 6 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 15.121ms | +60.7% | +60.7% ⚠︎ | 14.109ms | 24.578ms | 6 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.417ms | +57.5% | +57.5% ⚠︎ | 2.289ms | 3.667ms | 6 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.802ms | +58.8% | +58.8% ⚠︎ | 1.707ms | 2.809ms | 6 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.090ms | +99.5% | +99.5% ⚠︎ | 2.042ms | 3.359ms | 6 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.226ms | +54.3% | +54.3% ⚠︎ | 2.197ms | 3.471ms | 6 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 13.592ms | +82.1% | +82.1% ⚠︎ | 13.356ms | 22.793ms | 6 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 14.719ms | +68.4% | +68.4% ⚠︎ | 14.509ms | 23.786ms | 6 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.263ms | +104.4% | +104.4% ⚠︎ | 1.124ms | 1.732ms | 6 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 2.115ms | +94.1% | +94.1% ⚠︎ | 1.981ms | 3.291ms | 6 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 6.895ms | +58.9% | +58.9% ⚠︎ | 6.424ms | 11.154ms | 6 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.589ms | +40.7% | +40.7% ⚠︎ | 1.569ms | 1.879ms | 6 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 2.005ms | +87.2% | +87.2% ⚠︎ | 1.888ms | 2.895ms | 6 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 6.108ms | +132.8% | +132.8% ⚠︎ | 5.924ms | 8.895ms | 6 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 211.53µs | +75.0% | +75.0% ⚠︎ | 183.80µs | 328.64µs | 6 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.769ms | +60.8% | +60.8% ⚠︎ | 1.529ms | 2.826ms | 6 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 186.981ms | +28.6% | +28.6% ⚠︎ | 179.637ms | 299.599ms | 6 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 8.630ms | +59.7% | +59.7% ⚠︎ | 7.653ms | 13.297ms | 6 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.27µs | +21.9% | +21.9% ⚠︎ | 1.17µs | 2.31µs | 6 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.77µs | -5.8% | -5.8% | 5.45µs | 9.61µs | 6 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 26.57µs | +16.7% | +16.7% ⚠︎ | 25.75µs | 39.02µs | 6 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.71µs | +78.0% | +78.0% ⚠︎ | 4.70µs | 7.32µs | 6 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 15.62µs | +33.1% | +33.1% ⚠︎ | 15.51µs | 21.13µs | 6 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 45.91µs | +81.3% | +81.3% ⚠︎ | 45.74µs | 63.72µs | 6 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 199.95µs | -19.6% | -19.6% ⚠︎ | 197.03µs | 287.90µs | 6 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.666ms | +109.4% | +109.4% ⚠︎ | 4.150ms | 7.379ms | 6 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 27.911ms | +83.3% | +83.3% ⚠︎ | 23.625ms | 46.847ms | 6 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 351.049ms | +49.3% | +49.3% ⚠︎ | 302.572ms | 487.823ms | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 357.46µs | +74.8% | +74.8% ⚠︎ | 355.04µs | 747.79µs | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 667.42µs | +87.4% | +87.4% ⚠︎ | 619.31µs | 1.004ms | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.149ms | +90.3% | +90.3% ⚠︎ | 2.794ms | 5.212ms | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 356.93µs | +66.0% | +66.0% ⚠︎ | 349.30µs | 680.40µs | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.259ms | +99.8% | +99.8% ⚠︎ | 1.175ms | 1.433ms | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 8.492ms | +55.7% | +55.7% ⚠︎ | 8.334ms | 16.487ms | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 387.77µs | +100.7% | +100.7% ⚠︎ | 370.39µs | 627.31µs | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 967.21µs | +160.3% | +160.3% ⚠︎ | 866.11µs | 1.136ms | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 5.922ms | +78.5% | +78.5% ⚠︎ | 5.381ms | 11.123ms | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 154.86µs | +62.3% | +62.3% ⚠︎ | 151.35µs | 350.41µs | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 385.54µs | +91.5% | +91.5% ⚠︎ | 355.63µs | 587.60µs | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.957ms | +117.0% | +117.0% ⚠︎ | 2.416ms | 3.552ms | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 15.94µs | +127.9% | +127.9% ⚠︎ | 14.95µs | 44.47µs | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 27.22µs | +83.1% | +83.1% ⚠︎ | 25.94µs | 55.26µs | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 203.56µs | +90.7% | +90.7% ⚠︎ | 201.34µs | 288.70µs | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 498.77µs | +172.4% | +172.4% ⚠︎ | 437.25µs | 787.65µs | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 1.007ms | +160.0% | +160.0% ⚠︎ | 910.29µs | 1.218ms | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 6.159ms | +115.4% | +115.4% ⚠︎ | 5.788ms | 10.599ms | 6 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 161.45µs | +15.0% | +15.0% ⚠︎ | 148.65µs | 255.49µs | 6 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.474ms | +16.1% | +16.1% ⚠︎ | 1.371ms | 2.244ms | 6 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 739.66µs | +13.9% | +13.9% ⚠︎ | 691.75µs | 1.117ms | 6 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 183.32µs | -22.4% | -22.4% ⚠︎ | 174.24µs | 318.43µs | 6 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.622ms | -21.2% | -21.2% ⚠︎ | 1.521ms | 2.633ms | 6 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 820.82µs | -21.3% | -21.3% ⚠︎ | 779.10µs | 1.343ms | 6 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 247.27µs | +72.3% | +72.3% ⚠︎ | 240.01µs | 352.78µs | 6 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 17.569ms | +31.8% | +31.8% ⚠︎ | 16.572ms | 26.337ms | 6 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 673.952ms | +106.0% | +106.0% ⚠︎ | 475.109ms | 673.952ms | 6 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 134.76µs | -36.2% | -36.2% ⚠︎ | 127.72µs | 239.43µs | 6 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.102ms | -37.7% | -37.7% ⚠︎ | 1.077ms | 1.879ms | 6 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 560.38µs | -37.4% | -37.4% ⚠︎ | 544.41µs | 949.11µs | 6 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 145.72µs |  |  | 141.60µs | 210.71µs | 6 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 684.88µs |  |  | 668.63µs | 944.07µs | 6 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 162.13µs |  |  | 152.93µs | 234.09µs | 6 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 752.09µs |  |  | 717.20µs | 1.025ms | 6 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.278ms | +52.3% | +52.3% ⚠︎ | 2.198ms | 3.647ms | 6 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.318ms | +55.5% | +55.5% ⚠︎ | 2.245ms | 3.678ms | 6 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.260ms | +57.7% | +57.7% ⚠︎ | 2.164ms | 3.617ms | 6 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.192ms | +52.6% | +52.6% ⚠︎ | 2.120ms | 3.889ms | 6 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.547ms | +74.2% | +74.2% ⚠︎ | 1.406ms | 2.275ms | 6 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.299ms | +63.7% | +63.7% ⚠︎ | 2.113ms | 3.477ms | 6 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.193ms | +60.6% | +60.6% ⚠︎ | 2.055ms | 3.339ms | 6 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 214.41µs | +72.3% | +72.3% ⚠︎ | 171.37µs | 248.39µs | 6 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 95.36µs | +53.0% | +53.0% ⚠︎ | 92.32µs | 144.85µs | 6 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.203ms | +67.1% | +67.1% ⚠︎ | 1.100ms | 1.784ms | 6 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.287ms | +73.6% | +73.6% ⚠︎ | 1.199ms | 1.989ms | 6 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.353ms | +80.0% | +80.0% ⚠︎ | 1.292ms | 2.082ms | 6 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 30.74µs | +41.7% | +41.7% ⚠︎ | 29.80µs | 54.17µs | 6 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 33.38µs | +51.9% | +51.9% ⚠︎ | 32.23µs | 55.00µs | 6 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 52.07µs | +51.5% | +51.5% ⚠︎ | 43.65µs | 72.20µs | 6 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.071ms | +66.2% | +66.2% ⚠︎ | 957.21µs | 1.540ms | 6 |

informational; points come from different runners of the same class, so read trends, not single deltas.
