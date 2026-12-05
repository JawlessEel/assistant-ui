## aui-perf nightly record

_49 points · 2026-09-03T05:27:14.273Z to 2026-12-05T04:30:21.732Z · latest runner: Intel(R) Xeon(R) 6975P-C · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 536.72µs | -14.8% | -14.8% ⚠︎ | 535.28µs | 855.97µs | 8 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 785.13µs | +10.5% | +10.5% ⚠︎ | 774.85µs | 1.235ms | 8 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 32.38µs | -7.3% | -7.3% | 31.05µs | 55.24µs | 8 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 352.88µs | -8.7% | -8.7% | 348.70µs | 618.49µs | 8 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 5.444ms | -10.2% | -10.2% ⚠︎ | 5.437ms | 9.663ms | 8 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 149.44µs | -5.3% | -5.3% | 146.68µs | 274.52µs | 8 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.372ms | -4.7% | -4.7% | 1.351ms | 2.432ms | 8 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.467ms | -5.0% | -5.0% | 5.365ms | 9.622ms | 8 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 6.25µs | -7.6% | -7.6% | 6.15µs | 9.68µs | 8 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 52.49µs | -4.1% | -4.1% | 52.20µs | 86.78µs | 8 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 207.02µs | -3.8% | -3.8% | 205.72µs | 343.33µs | 8 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 54.49µs |  |  | 54.49µs | 138.68µs | 8 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 31.05µs |  |  | 29.13µs | 85.65µs | 8 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 32.24µs |  |  | 32.24µs | 86.74µs | 8 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 202.81µs |  |  | 192.32µs | 325.93µs | 8 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 43.99µs | +24.4% | +24.4% ⚠︎ | 42.97µs | 75.31µs | 8 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 463.41µs | +33.9% | +33.9% ⚠︎ | 463.41µs | 692.71µs | 8 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 6.05µs | +30.7% | +30.7% ⚠︎ | 6.04µs | 10.22µs | 8 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 52.38µs | +35.5% | +35.5% ⚠︎ | 50.77µs | 84.33µs | 8 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 434.14µs | -19.1% | -19.1% ⚠︎ | 434.14µs | 765.17µs | 8 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.693ms | -23.1% | -23.1% ⚠︎ | 3.653ms | 6.101ms | 8 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 14.431ms | -24.7% | -24.7% ⚠︎ | 14.184ms | 24.208ms | 8 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 2.476ms |  |  | 2.395ms | 4.247ms | 8 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 60.749ms |  |  | 60.109ms | 106.254ms | 8 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 11.711ms |  |  | 11.711ms | 18.727ms | 8 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 203.42µs | -38.8% | -38.8% ⚠︎ | 202.93µs | 347.33µs | 8 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 1.986ms | -35.8% | -35.8% ⚠︎ | 1.986ms | 3.312ms | 8 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 7.935ms | -36.6% | -36.6% ⚠︎ | 7.935ms | 13.067ms | 8 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 202.15µs |  |  | 202.15µs | 277.33µs | 8 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.577ms |  |  | 1.437ms | 2.298ms | 8 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 42.03µs | +49.8% | +49.8% ⚠︎ | 41.56µs | 69.04µs | 8 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 417.58µs | +34.3% | +34.3% ⚠︎ | 413.06µs | 689.90µs | 8 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.254ms | +35.7% | +35.7% ⚠︎ | 2.247ms | 3.640ms | 8 |
| external-message-conversion › core: external message tool results › 100 matches | 52.61µs | +56.4% | +56.4% ⚠︎ | 52.61µs | 81.51µs | 8 |
| external-message-conversion › core: external message tool results › 1000 matches | 521.12µs | +52.1% | +52.1% ⚠︎ | 521.12µs | 801.18µs | 8 |
| external-message-conversion › core: external message tool results › 5000 matches | 2.735ms | +49.3% | +49.3% ⚠︎ | 2.735ms | 4.239ms | 8 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 27.04µs | +33.3% | +33.3% ⚠︎ | 27.04µs | 42.95µs | 8 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 256.65µs | +29.1% | +29.1% ⚠︎ | 255.83µs | 420.99µs | 8 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.378ms | +28.0% | +28.0% ⚠︎ | 1.372ms | 2.211ms | 8 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.17µs | +66.7% | +66.7% ⚠︎ | 0.17µs | 0.27µs | 8 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.30µs | +50.3% | +50.3% ⚠︎ | 0.30µs | 0.47µs | 8 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.58µs | +31.2% | +31.2% ⚠︎ | 1.57µs | 2.45µs | 8 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.38µs | +5.5% | +5.5% | 0.38µs | 0.67µs | 8 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.28µs | +31.2% | +31.2% ⚠︎ | 2.23µs | 3.60µs | 8 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 20.47µs | +31.7% | +31.7% ⚠︎ | 20.05µs | 32.63µs | 8 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 110.97µs | +48.0% | +48.0% ⚠︎ | 110.95µs | 144.40µs | 8 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 611.72µs | +27.6% | +27.6% ⚠︎ | 588.75µs | 846.48µs | 8 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.954ms | +69.7% | +69.7% ⚠︎ | 1.925ms | 2.818ms | 8 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 118.32µs | +20.5% | +20.5% ⚠︎ | 118.32µs | 206.85µs | 8 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.552ms | +73.2% | +73.2% ⚠︎ | 2.544ms | 3.835ms | 8 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 337.59µs | +55.8% | +55.8% ⚠︎ | 333.22µs | 495.75µs | 8 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 482.96µs | +51.3% | +51.3% ⚠︎ | 480.48µs | 726.60µs | 8 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.819ms | +92.1% | +92.1% ⚠︎ | 5.642ms | 7.217ms | 8 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 480.65µs | +3.6% | +3.6% | 467.67µs | 931.81µs | 8 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 14.358ms | +52.6% | +52.6% ⚠︎ | 14.109ms | 24.578ms | 8 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.272ms | +48.1% | +48.1% ⚠︎ | 2.272ms | 3.667ms | 8 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.754ms | +54.6% | +54.6% ⚠︎ | 1.707ms | 2.809ms | 8 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.034ms | +94.1% | +94.1% ⚠︎ | 2.034ms | 3.359ms | 8 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.171ms | +50.5% | +50.5% ⚠︎ | 2.171ms | 3.471ms | 8 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 13.386ms | +79.3% | +79.3% ⚠︎ | 13.356ms | 22.793ms | 8 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 14.505ms | +65.9% | +65.9% ⚠︎ | 14.505ms | 23.786ms | 8 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.218ms | +97.1% | +97.1% ⚠︎ | 1.123ms | 1.732ms | 8 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 1.996ms | +83.3% | +83.3% ⚠︎ | 1.981ms | 3.291ms | 8 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 6.494ms | +49.7% | +49.7% ⚠︎ | 6.424ms | 11.154ms | 8 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.656ms | +46.7% | +46.7% ⚠︎ | 1.414ms | 1.879ms | 8 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.924ms | +79.6% | +79.6% ⚠︎ | 1.888ms | 2.895ms | 8 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 5.956ms | +127.0% | +127.0% ⚠︎ | 5.924ms | 8.895ms | 8 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 182.35µs | +50.9% | +50.9% ⚠︎ | 182.35µs | 328.64µs | 8 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.541ms | +40.1% | +40.1% ⚠︎ | 1.529ms | 2.826ms | 8 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 181.029ms | +24.5% | +24.5% ⚠︎ | 179.637ms | 299.599ms | 8 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 7.614ms | +40.9% | +40.9% ⚠︎ | 7.614ms | 13.297ms | 8 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.19µs | +14.8% | +14.8% ⚠︎ | 1.17µs | 2.31µs | 8 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.39µs | -12.0% | -12.0% ⚠︎ | 5.39µs | 9.75µs | 8 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 26.03µs | +14.3% | +14.3% ⚠︎ | 25.75µs | 39.02µs | 8 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.70µs | +77.7% | +77.7% ⚠︎ | 4.70µs | 7.32µs | 8 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 15.36µs | +30.9% | +30.9% ⚠︎ | 15.36µs | 21.13µs | 8 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 45.85µs | +81.1% | +81.1% ⚠︎ | 45.74µs | 63.72µs | 8 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 192.95µs | -22.4% | -22.4% ⚠︎ | 192.95µs | 287.90µs | 8 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.257ms | +91.0% | +91.0% ⚠︎ | 4.150ms | 7.379ms | 8 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 26.365ms | +73.1% | +73.1% ⚠︎ | 23.625ms | 46.847ms | 8 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 305.694ms | +30.0% | +30.0% ⚠︎ | 302.572ms | 487.823ms | 8 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 382.94µs | +87.3% | +87.3% ⚠︎ | 355.04µs | 747.79µs | 8 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 714.49µs | +100.6% | +100.6% ⚠︎ | 619.31µs | 1.004ms | 8 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.077ms | +85.9% | +85.9% ⚠︎ | 2.794ms | 5.212ms | 8 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 343.05µs | +59.5% | +59.5% ⚠︎ | 343.05µs | 680.40µs | 8 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.163ms | +84.6% | +84.6% ⚠︎ | 1.163ms | 1.433ms | 8 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 8.490ms | +55.7% | +55.7% ⚠︎ | 8.334ms | 16.487ms | 8 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 346.03µs | +79.1% | +79.1% ⚠︎ | 346.03µs | 627.31µs | 8 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 884.80µs | +138.1% | +138.1% ⚠︎ | 813.46µs | 1.136ms | 8 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 5.963ms | +79.8% | +79.8% ⚠︎ | 5.381ms | 11.123ms | 8 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 155.00µs | +62.4% | +62.4% ⚠︎ | 151.35µs | 350.41µs | 8 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 411.99µs | +104.6% | +104.6% ⚠︎ | 355.63µs | 587.60µs | 8 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.794ms | +105.0% | +105.0% ⚠︎ | 2.416ms | 3.552ms | 8 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 14.98µs | +114.2% | +114.2% ⚠︎ | 14.95µs | 44.47µs | 8 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 26.20µs | +76.2% | +76.2% ⚠︎ | 25.94µs | 55.26µs | 8 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 207.48µs | +94.4% | +94.4% ⚠︎ | 201.34µs | 288.70µs | 8 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 430.44µs | +135.1% | +135.1% ⚠︎ | 430.44µs | 787.65µs | 8 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 908.04µs | +134.5% | +134.5% ⚠︎ | 908.04µs | 1.218ms | 8 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 6.243ms | +118.4% | +118.4% ⚠︎ | 5.788ms | 10.599ms | 8 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 156.64µs | +11.6% | +11.6% ⚠︎ | 148.65µs | 255.49µs | 8 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.436ms | +13.1% | +13.1% ⚠︎ | 1.371ms | 2.244ms | 8 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 728.25µs | +12.1% | +12.1% ⚠︎ | 691.75µs | 1.117ms | 8 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 177.21µs | -25.0% | -25.0% ⚠︎ | 174.24µs | 318.43µs | 8 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.546ms | -24.9% | -24.9% ⚠︎ | 1.521ms | 2.633ms | 8 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 795.90µs | -23.7% | -23.7% ⚠︎ | 779.10µs | 1.343ms | 8 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 243.01µs | +69.4% | +69.4% ⚠︎ | 240.01µs | 352.78µs | 8 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 16.570ms | +24.3% | +24.3% ⚠︎ | 16.570ms | 26.337ms | 8 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 623.001ms | +90.4% | +90.4% ⚠︎ | 475.109ms | 673.952ms | 8 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 129.84µs | -38.5% | -38.5% ⚠︎ | 127.72µs | 239.43µs | 8 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.078ms | -39.1% | -39.1% ⚠︎ | 1.077ms | 1.879ms | 8 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 545.28µs | -39.1% | -39.1% ⚠︎ | 544.41µs | 949.11µs | 8 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 146.87µs |  |  | 141.60µs | 210.71µs | 8 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 690.75µs |  |  | 668.63µs | 944.07µs | 8 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 153.95µs |  |  | 152.93µs | 234.09µs | 8 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 745.68µs |  |  | 717.20µs | 1.025ms | 8 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.300ms | +53.7% | +53.7% ⚠︎ | 2.198ms | 3.647ms | 8 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.347ms | +57.4% | +57.4% ⚠︎ | 2.245ms | 3.678ms | 8 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.266ms | +58.1% | +58.1% ⚠︎ | 2.164ms | 3.617ms | 8 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.214ms | +54.1% | +54.1% ⚠︎ | 2.120ms | 3.889ms | 8 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.460ms | +64.5% | +64.5% ⚠︎ | 1.406ms | 2.275ms | 8 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.243ms | +59.7% | +59.7% ⚠︎ | 2.113ms | 3.477ms | 8 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.249ms | +64.7% | +64.7% ⚠︎ | 2.055ms | 3.339ms | 8 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 193.25µs | +55.3% | +55.3% ⚠︎ | 171.37µs | 248.39µs | 8 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 95.38µs | +53.1% | +53.1% ⚠︎ | 92.32µs | 144.85µs | 8 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.185ms | +64.6% | +64.6% ⚠︎ | 1.100ms | 1.784ms | 8 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.216ms | +63.9% | +63.9% ⚠︎ | 1.199ms | 1.989ms | 8 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.299ms | +72.8% | +72.8% ⚠︎ | 1.292ms | 2.082ms | 8 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 29.43µs | +35.6% | +35.6% ⚠︎ | 29.43µs | 54.17µs | 8 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 31.91µs | +45.2% | +45.2% ⚠︎ | 31.91µs | 55.00µs | 8 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 43.77µs | +27.3% | +27.3% ⚠︎ | 43.65µs | 72.20µs | 8 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.034ms | +60.4% | +60.4% ⚠︎ | 957.21µs | 1.540ms | 8 |

informational; points come from different runners of the same class, so read trends, not single deltas.
