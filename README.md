## aui-perf nightly record

_46 points · 2026-09-03T05:27:14.273Z to 2026-12-02T04:39:38.675Z · latest runner: AMD EPYC 7763 64-Core Processor · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 855.97µs | +35.9% | +35.9% ⚠︎ | 535.28µs | 855.97µs | 5 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 1.235ms | +73.8% | +73.8% ⚠︎ | 774.85µs | 1.235ms | 5 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 55.24µs | +58.2% | +58.2% ⚠︎ | 31.05µs | 55.24µs | 5 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 618.49µs | +60.0% | +60.0% ⚠︎ | 348.70µs | 618.49µs | 5 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 9.663ms | +59.5% | +59.5% ⚠︎ | 5.437ms | 9.663ms | 5 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 274.52µs | +73.9% | +73.9% ⚠︎ | 146.68µs | 274.52µs | 5 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 2.432ms | +69.0% | +69.0% ⚠︎ | 1.351ms | 2.432ms | 5 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 9.622ms | +67.1% | +67.1% ⚠︎ | 5.365ms | 9.622ms | 5 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 9.68µs | +43.2% | +43.2% ⚠︎ | 6.15µs | 9.68µs | 5 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 86.78µs | +58.6% | +58.6% ⚠︎ | 52.20µs | 86.78µs | 5 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 343.33µs | +59.5% | +59.5% ⚠︎ | 205.72µs | 343.33µs | 5 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 138.68µs |  |  | 55.75µs | 138.68µs | 5 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 85.65µs |  |  | 29.13µs | 85.65µs | 5 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 86.74µs |  |  | 32.29µs | 86.74µs | 5 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 325.93µs |  |  | 192.32µs | 325.93µs | 5 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 75.31µs | +112.9% | +112.9% ⚠︎ | 42.97µs | 75.31µs | 5 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 692.71µs | +100.2% | +100.2% ⚠︎ | 474.62µs | 692.71µs | 5 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 10.22µs | +120.7% | +120.7% ⚠︎ | 6.04µs | 10.22µs | 5 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 84.33µs | +118.2% | +118.2% ⚠︎ | 50.77µs | 84.33µs | 5 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 765.17µs | +42.6% | +42.6% ⚠︎ | 434.59µs | 765.17µs | 5 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 6.101ms | +27.0% | +27.0% ⚠︎ | 3.653ms | 6.101ms | 5 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 24.208ms | +26.3% | +26.3% ⚠︎ | 14.184ms | 24.208ms | 5 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 4.247ms |  |  | 2.395ms | 4.247ms | 5 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 106.254ms |  |  | 60.109ms | 106.254ms | 5 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 18.727ms |  |  | 11.771ms | 18.727ms | 5 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 347.33µs | +4.4% | +4.4% | 202.93µs | 347.33µs | 5 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 3.312ms | +7.1% | +7.1% | 2.018ms | 3.312ms | 5 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 13.067ms | +4.4% | +4.4% | 8.008ms | 13.067ms | 5 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 277.33µs |  |  | 204.92µs | 277.33µs | 5 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 2.298ms |  |  | 1.473ms | 2.298ms | 5 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 69.04µs | +146.1% | +146.1% ⚠︎ | 41.56µs | 69.04µs | 5 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 689.90µs | +121.8% | +121.8% ⚠︎ | 413.06µs | 689.90µs | 5 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 3.640ms | +119.1% | +119.1% ⚠︎ | 2.247ms | 3.640ms | 5 |
| external-message-conversion › core: external message tool results › 100 matches | 81.51µs | +142.2% | +142.2% ⚠︎ | 52.71µs | 81.51µs | 5 |
| external-message-conversion › core: external message tool results › 1000 matches | 801.18µs | +133.9% | +133.9% ⚠︎ | 523.29µs | 801.18µs | 5 |
| external-message-conversion › core: external message tool results › 5000 matches | 4.239ms | +131.3% | +131.3% ⚠︎ | 2.777ms | 4.239ms | 5 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 42.95µs | +111.7% | +111.7% ⚠︎ | 27.30µs | 42.95µs | 5 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 420.99µs | +111.8% | +111.8% ⚠︎ | 255.83µs | 420.99µs | 5 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 2.211ms | +105.4% | +105.4% ⚠︎ | 1.372ms | 2.211ms | 5 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.27µs | +166.0% | +166.0% ⚠︎ | 0.17µs | 0.27µs | 5 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.47µs | +133.5% | +133.5% ⚠︎ | 0.30µs | 0.47µs | 5 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 2.45µs | +103.5% | +103.5% ⚠︎ | 1.57µs | 2.45µs | 5 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.67µs | +87.8% | +87.8% ⚠︎ | 0.38µs | 0.67µs | 5 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 3.60µs | +106.7% | +106.7% ⚠︎ | 2.23µs | 3.60µs | 5 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 32.63µs | +109.9% | +109.9% ⚠︎ | 20.15µs | 32.63µs | 5 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 144.40µs | +92.5% | +92.5% ⚠︎ | 110.95µs | 144.40µs | 5 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 846.48µs | +76.5% | +76.5% ⚠︎ | 588.75µs | 846.48µs | 5 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 2.818ms | +144.6% | +144.6% ⚠︎ | 1.925ms | 2.818ms | 5 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 206.85µs | +110.6% | +110.6% ⚠︎ | 118.41µs | 206.85µs | 5 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 3.835ms | +160.3% | +160.3% ⚠︎ | 2.544ms | 3.835ms | 5 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 495.75µs | +128.7% | +128.7% ⚠︎ | 333.22µs | 495.75µs | 5 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 726.60µs | +127.6% | +127.6% ⚠︎ | 480.48µs | 726.60µs | 5 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 7.217ms | +138.2% | +138.2% ⚠︎ | 5.642ms | 7.217ms | 5 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 931.81µs | +100.8% | +100.8% ⚠︎ | 467.67µs | 931.81µs | 5 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 24.578ms | +161.2% | +161.2% ⚠︎ | 14.109ms | 24.578ms | 5 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 3.667ms | +139.0% | +139.0% ⚠︎ | 2.289ms | 3.667ms | 5 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 2.809ms | +147.6% | +147.6% ⚠︎ | 1.707ms | 2.809ms | 5 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 3.359ms | +220.6% | +220.6% ⚠︎ | 2.042ms | 3.359ms | 5 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 3.471ms | +140.6% | +140.6% ⚠︎ | 2.197ms | 3.471ms | 5 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 22.793ms | +205.3% | +205.3% ⚠︎ | 13.356ms | 22.793ms | 5 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 23.786ms | +172.1% | +172.1% ⚠︎ | 14.509ms | 23.786ms | 5 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.732ms | +180.1% | +180.1% ⚠︎ | 1.124ms | 1.732ms | 5 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 3.291ms | +202.1% | +202.1% ⚠︎ | 1.981ms | 3.291ms | 5 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 11.154ms | +157.1% | +157.1% ⚠︎ | 6.424ms | 11.154ms | 5 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.879ms | +66.4% | +66.4% ⚠︎ | 1.569ms | 1.879ms | 5 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 2.895ms | +170.3% | +170.3% ⚠︎ | 1.888ms | 2.895ms | 5 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 8.895ms | +239.0% | +239.0% ⚠︎ | 5.924ms | 8.895ms | 5 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 328.64µs | +172.0% | +172.0% ⚠︎ | 183.80µs | 328.64µs | 5 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.826ms | +156.9% | +156.9% ⚠︎ | 1.529ms | 2.826ms | 5 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 299.599ms | +106.0% | +106.0% ⚠︎ | 179.637ms | 299.599ms | 5 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 13.297ms | +146.0% | +146.0% ⚠︎ | 7.653ms | 13.297ms | 5 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 2.31µs | +122.8% | +122.8% ⚠︎ | 1.17µs | 2.31µs | 5 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 9.61µs | +56.9% | +56.9% ⚠︎ | 5.45µs | 9.61µs | 5 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 39.02µs | +71.4% | +71.4% ⚠︎ | 25.75µs | 39.02µs | 5 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 6.43µs | +143.1% | +143.1% ⚠︎ | 4.70µs | 7.32µs | 5 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 21.13µs | +80.0% | +80.0% ⚠︎ | 15.51µs | 21.13µs | 5 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 62.73µs | +147.8% | +147.8% ⚠︎ | 45.74µs | 63.72µs | 5 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 287.90µs | +15.7% | +15.7% ⚠︎ | 197.03µs | 287.90µs | 5 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 7.379ms | +231.1% | +231.1% ⚠︎ | 4.150ms | 7.379ms | 5 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 46.847ms | +207.6% | +207.6% ⚠︎ | 23.625ms | 46.847ms | 5 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 487.823ms | +107.4% | +107.4% ⚠︎ | 302.572ms | 487.823ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 747.79µs | +265.7% | +265.7% ⚠︎ | 355.04µs | 747.79µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 1.004ms | +181.8% | +181.8% ⚠︎ | 619.31µs | 1.004ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 5.212ms | +214.9% | +214.9% ⚠︎ | 2.794ms | 5.212ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 680.40µs | +216.4% | +216.4% ⚠︎ | 349.30µs | 680.40µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.433ms | +127.5% | +127.5% ⚠︎ | 1.175ms | 1.433ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 16.487ms | +202.3% | +202.3% ⚠︎ | 8.334ms | 16.487ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 627.31µs | +224.7% | +224.7% ⚠︎ | 370.39µs | 627.31µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 1.136ms | +205.8% | +205.8% ⚠︎ | 866.11µs | 1.136ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 11.123ms | +235.3% | +235.3% ⚠︎ | 5.381ms | 11.123ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 350.41µs | +267.1% | +267.1% ⚠︎ | 151.35µs | 350.41µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 587.60µs | +191.8% | +191.8% ⚠︎ | 355.63µs | 587.60µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 3.552ms | +160.6% | +160.6% ⚠︎ | 2.416ms | 3.552ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 44.47µs | +535.9% | +535.9% ⚠︎ | 14.95µs | 44.47µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 55.26µs | +271.7% | +271.7% ⚠︎ | 25.94µs | 55.26µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 288.70µs | +170.4% | +170.4% ⚠︎ | 201.34µs | 288.70µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 787.65µs | +330.2% | +330.2% ⚠︎ | 437.25µs | 787.65µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 1.218ms | +214.5% | +214.5% ⚠︎ | 910.29µs | 1.218ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 10.599ms | +270.7% | +270.7% ⚠︎ | 5.788ms | 10.599ms | 5 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 255.49µs | +82.0% | +82.0% ⚠︎ | 148.65µs | 255.49µs | 5 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 2.244ms | +76.7% | +76.7% ⚠︎ | 1.371ms | 2.244ms | 5 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 1.117ms | +71.9% | +71.9% ⚠︎ | 691.75µs | 1.117ms | 5 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 318.43µs | +34.8% | +34.8% ⚠︎ | 174.24µs | 318.43µs | 5 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 2.633ms | +28.0% | +28.0% ⚠︎ | 1.521ms | 2.633ms | 5 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 1.343ms | +28.7% | +28.7% ⚠︎ | 779.10µs | 1.343ms | 5 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 352.78µs | +145.9% | +145.9% ⚠︎ | 240.01µs | 352.78µs | 5 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 26.337ms | +97.6% | +97.6% ⚠︎ | 16.572ms | 26.337ms | 5 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 671.055ms | +105.1% | +105.1% ⚠︎ | 475.109ms | 671.055ms | 5 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 239.43µs | +13.4% | +13.4% ⚠︎ | 127.72µs | 239.43µs | 5 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.879ms | +6.2% | +6.2% | 1.077ms | 1.879ms | 5 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 949.11µs | +6.0% | +6.0% | 544.41µs | 949.11µs | 5 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 210.71µs |  |  | 141.60µs | 210.71µs | 5 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 944.07µs |  |  | 668.63µs | 944.07µs | 5 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 234.09µs |  |  | 152.93µs | 234.09µs | 5 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 1.025ms |  |  | 717.20µs | 1.025ms | 5 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 3.647ms | +143.7% | +143.7% ⚠︎ | 2.198ms | 3.647ms | 5 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 3.678ms | +146.7% | +146.7% ⚠︎ | 2.245ms | 3.678ms | 5 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 3.617ms | +152.4% | +152.4% ⚠︎ | 2.164ms | 3.617ms | 5 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 3.889ms | +170.7% | +170.7% ⚠︎ | 2.120ms | 3.889ms | 5 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 2.275ms | +156.2% | +156.2% ⚠︎ | 1.406ms | 2.275ms | 5 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 3.477ms | +147.5% | +147.5% ⚠︎ | 2.113ms | 3.477ms | 5 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 3.339ms | +144.5% | +144.5% ⚠︎ | 2.055ms | 3.339ms | 5 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 246.76µs | +98.2% | +98.2% ⚠︎ | 171.37µs | 248.39µs | 5 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 144.85µs | +132.4% | +132.4% ⚠︎ | 92.32µs | 144.85µs | 5 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.784ms | +147.7% | +147.7% ⚠︎ | 1.100ms | 1.784ms | 5 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.989ms | +168.2% | +168.2% ⚠︎ | 1.199ms | 1.989ms | 5 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 2.082ms | +176.9% | +176.9% ⚠︎ | 1.292ms | 2.082ms | 5 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 54.17µs | +149.6% | +149.6% ⚠︎ | 29.80µs | 54.17µs | 5 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 55.00µs | +150.3% | +150.3% ⚠︎ | 32.23µs | 55.00µs | 5 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 72.20µs | +110.0% | +110.0% ⚠︎ | 43.65µs | 72.20µs | 5 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.540ms | +138.9% | +138.9% ⚠︎ | 957.21µs | 1.540ms | 5 |

informational; points come from different runners of the same class, so read trends, not single deltas.
