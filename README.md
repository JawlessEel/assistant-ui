## aui-perf nightly record

_43 points · 2026-09-03T05:27:14.273Z to 2026-11-29T04:31:16.794Z · latest runner: Intel(R) Xeon(R) 6975P-C · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 535.28µs | -15.0% | -15.0% ⚠︎ | 535.28µs | 565.43µs | 2 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 774.85µs | +9.1% | +9.1% | 774.85µs | 819.97µs | 2 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 31.05µs | -11.1% | -11.1% ⚠︎ | 31.05µs | 34.97µs | 2 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 348.70µs | -9.8% | -9.8% | 348.70µs | 373.94µs | 2 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 5.437ms | -10.3% | -10.3% ⚠︎ | 5.437ms | 5.849ms | 2 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 146.68µs | -7.1% | -7.1% | 146.68µs | 155.18µs | 2 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.351ms | -6.1% | -6.1% | 1.351ms | 1.411ms | 2 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.365ms | -6.8% | -6.8% | 5.365ms | 5.788ms | 2 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 6.15µs | -9.1% | -9.1% | 6.15µs | 6.42µs | 2 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 52.20µs | -4.6% | -4.6% | 52.20µs | 54.80µs | 2 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 205.72µs | -4.4% | -4.4% | 205.72µs | 217.08µs | 2 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 57.22µs |  |  | 55.75µs | 57.22µs | 2 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 29.13µs |  |  | 29.13µs | 29.15µs | 2 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 32.35µs |  |  | 32.29µs | 32.35µs | 2 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 192.32µs |  |  | 192.32µs | 197.12µs | 2 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 42.97µs | +21.5% | +21.5% ⚠︎ | 42.97µs | 44.80µs | 2 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 474.62µs | +37.2% | +37.2% ⚠︎ | 474.62µs | 481.66µs | 2 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 6.04µs | +30.4% | +30.4% ⚠︎ | 6.04µs | 6.10µs | 2 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 50.77µs | +31.4% | +31.4% ⚠︎ | 50.77µs | 53.12µs | 2 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 434.59µs | -19.0% | -19.0% ⚠︎ | 434.59µs | 440.18µs | 2 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.653ms | -23.9% | -23.9% ⚠︎ | 3.653ms | 3.729ms | 2 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 14.184ms | -26.0% | -26.0% ⚠︎ | 14.184ms | 14.481ms | 2 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 2.395ms |  |  | 2.395ms | 2.508ms | 2 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 60.109ms |  |  | 60.109ms | 61.670ms | 2 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 11.771ms |  |  | 11.771ms | 12.217ms | 2 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 202.93µs | -39.0% | -39.0% ⚠︎ | 202.93µs | 206.80µs | 2 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.018ms | -34.7% | -34.7% ⚠︎ | 2.018ms | 2.023ms | 2 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 8.008ms | -36.0% | -36.0% ⚠︎ | 8.008ms | 8.029ms | 2 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 204.92µs |  |  | 204.92µs | 212.55µs | 2 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.783ms |  |  | 1.663ms | 1.783ms | 2 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 41.56µs | +48.2% | +48.2% ⚠︎ | 41.56µs | 42.66µs | 2 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 413.06µs | +32.8% | +32.8% ⚠︎ | 413.06µs | 432.80µs | 2 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.247ms | +35.3% | +35.3% ⚠︎ | 2.247ms | 2.317ms | 2 |
| external-message-conversion › core: external message tool results › 100 matches | 52.71µs | +56.7% | +56.7% ⚠︎ | 52.71µs | 53.52µs | 2 |
| external-message-conversion › core: external message tool results › 1000 matches | 523.29µs | +52.8% | +52.8% ⚠︎ | 523.29µs | 548.14µs | 2 |
| external-message-conversion › core: external message tool results › 5000 matches | 2.777ms | +51.5% | +51.5% ⚠︎ | 2.777ms | 2.937ms | 2 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 27.30µs | +34.6% | +34.6% ⚠︎ | 27.30µs | 28.28µs | 2 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 255.83µs | +28.7% | +28.7% ⚠︎ | 255.83µs | 269.18µs | 2 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.372ms | +27.5% | +27.5% ⚠︎ | 1.372ms | 1.459ms | 2 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.18µs | +75.0% | +75.0% ⚠︎ | 0.17µs | 0.18µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.31µs | +52.8% | +52.8% ⚠︎ | 0.30µs | 0.31µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.57µs | +30.8% | +30.8% ⚠︎ | 1.57µs | 1.59µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.38µs | +6.8% | +6.8% | 0.38µs | 0.39µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.23µs | +27.9% | +27.9% ⚠︎ | 2.23µs | 2.34µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 20.15µs | +29.6% | +29.6% ⚠︎ | 20.15µs | 22.09µs | 2 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 110.95µs | +47.9% | +47.9% ⚠︎ | 110.95µs | 111.54µs | 2 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 602.85µs | +25.7% | +25.7% ⚠︎ | 602.85µs | 625.85µs | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.925ms | +67.1% | +67.1% ⚠︎ | 1.925ms | 1.956ms | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 118.41µs | +20.6% | +20.6% ⚠︎ | 118.41µs | 118.57µs | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.544ms | +72.7% | +72.7% ⚠︎ | 2.544ms | 2.572ms | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 333.22µs | +53.8% | +53.8% ⚠︎ | 333.22µs | 352.59µs | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 480.48µs | +50.5% | +50.5% ⚠︎ | 480.48µs | 510.54µs | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.738ms | +89.4% | +89.4% ⚠︎ | 5.738ms | 5.757ms | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 467.67µs | +0.8% | +0.8% | 467.67µs | 482.46µs | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 14.109ms | +50.0% | +50.0% ⚠︎ | 14.109ms | 14.859ms | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.289ms | +49.2% | +49.2% ⚠︎ | 2.289ms | 2.367ms | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.707ms | +50.4% | +50.4% ⚠︎ | 1.707ms | 1.751ms | 2 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.084ms | +98.9% | +98.9% ⚠︎ | 2.042ms | 2.084ms | 2 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.199ms | +52.4% | +52.4% ⚠︎ | 2.197ms | 2.199ms | 2 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 13.611ms | +82.3% | +82.3% ⚠︎ | 13.356ms | 13.611ms | 2 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 14.581ms | +66.8% | +66.8% ⚠︎ | 14.509ms | 14.581ms | 2 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.209ms | +95.6% | +95.6% ⚠︎ | 1.209ms | 1.242ms | 2 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 1.981ms | +81.9% | +81.9% ⚠︎ | 1.981ms | 2.050ms | 2 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 6.424ms | +48.1% | +48.1% ⚠︎ | 6.424ms | 6.757ms | 2 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.569ms | +38.9% | +38.9% ⚠︎ | 1.569ms | 1.572ms | 2 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.888ms | +76.3% | +76.3% ⚠︎ | 1.888ms | 1.941ms | 2 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 5.924ms | +125.8% | +125.8% ⚠︎ | 5.924ms | 5.998ms | 2 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 183.80µs | +52.1% | +52.1% ⚠︎ | 183.80µs | 202.97µs | 2 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.529ms | +39.0% | +39.0% ⚠︎ | 1.529ms | 1.686ms | 2 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 179.637ms | +23.5% | +23.5% ⚠︎ | 179.637ms | 182.118ms | 2 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 7.653ms | +41.6% | +41.6% ⚠︎ | 7.653ms | 8.062ms | 2 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.17µs | +12.4% | +12.4% ⚠︎ | 1.17µs | 1.20µs | 2 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.49µs | -10.4% | -10.4% ⚠︎ | 5.45µs | 5.49µs | 2 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 26.55µs | +16.6% | +16.6% ⚠︎ | 25.75µs | 26.55µs | 2 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.70µs | +77.9% | +77.9% ⚠︎ | 4.70µs | 4.71µs | 2 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 15.54µs | +32.4% | +32.4% ⚠︎ | 15.51µs | 15.54µs | 2 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 45.74µs | +80.7% | +80.7% ⚠︎ | 45.74µs | 45.91µs | 2 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 197.03µs | -20.8% | -20.8% ⚠︎ | 197.03µs | 199.09µs | 2 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.150ms | +86.2% | +86.2% ⚠︎ | 4.150ms | 4.433ms | 2 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 23.625ms | +55.1% | +55.1% ⚠︎ | 23.625ms | 25.959ms | 2 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 302.572ms | +28.7% | +28.7% ⚠︎ | 302.572ms | 334.411ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 405.86µs | +98.5% | +98.5% ⚠︎ | 374.46µs | 405.86µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 662.40µs | +86.0% | +86.0% ⚠︎ | 653.70µs | 662.40µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 2.864ms | +73.0% | +73.0% ⚠︎ | 2.794ms | 2.864ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 373.35µs | +73.6% | +73.6% ⚠︎ | 368.41µs | 373.35µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.190ms | +88.9% | +88.9% ⚠︎ | 1.190ms | 1.240ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 8.519ms | +56.2% | +56.2% ⚠︎ | 8.334ms | 8.519ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 370.39µs | +91.7% | +91.7% ⚠︎ | 370.39µs | 383.77µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 979.05µs | +163.5% | +163.5% ⚠︎ | 917.19µs | 979.05µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 5.381ms | +62.2% | +62.2% ⚠︎ | 5.381ms | 5.486ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 162.85µs | +70.6% | +70.6% ⚠︎ | 155.81µs | 162.85µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 399.06µs | +98.2% | +98.2% ⚠︎ | 384.60µs | 399.06µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.638ms | +93.6% | +93.6% ⚠︎ | 2.416ms | 2.638ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 14.95µs | +113.8% | +113.8% ⚠︎ | 14.95µs | 15.57µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 25.94µs | +74.4% | +74.4% ⚠︎ | 25.94µs | 26.59µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 201.34µs | +88.6% | +88.6% ⚠︎ | 201.34µs | 207.31µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 437.25µs | +138.8% | +138.8% ⚠︎ | 437.25µs | 546.10µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 989.50µs | +155.6% | +155.6% ⚠︎ | 989.50µs | 1.025ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 5.788ms | +102.5% | +102.5% ⚠︎ | 5.788ms | 6.010ms | 2 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 148.65µs | +5.9% | +5.9% | 148.65µs | 161.02µs | 2 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.371ms | +8.0% | +8.0% | 1.371ms | 1.444ms | 2 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 691.75µs | +6.5% | +6.5% | 691.75µs | 728.56µs | 2 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 174.24µs | -26.3% | -26.3% ⚠︎ | 174.24µs | 181.21µs | 2 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.521ms | -26.1% | -26.1% ⚠︎ | 1.521ms | 1.580ms | 2 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 779.10µs | -25.3% | -25.3% ⚠︎ | 779.10µs | 814.09µs | 2 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 240.01µs | +67.3% | +67.3% ⚠︎ | 240.01µs | 248.44µs | 2 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 16.572ms | +24.3% | +24.3% ⚠︎ | 16.572ms | 16.980ms | 2 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 621.990ms | +90.1% | +90.1% ⚠︎ | 621.990ms | 658.508ms | 2 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 127.72µs | -39.5% | -39.5% ⚠︎ | 127.72µs | 130.73µs | 2 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.077ms | -39.1% | -39.1% ⚠︎ | 1.077ms | 1.091ms | 2 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 544.41µs | -39.2% | -39.2% ⚠︎ | 544.41µs | 546.65µs | 2 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 141.60µs |  |  | 141.60µs | 156.79µs | 2 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 668.63µs |  |  | 668.63µs | 730.41µs | 2 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 152.93µs |  |  | 152.93µs | 165.66µs | 2 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 717.20µs |  |  | 717.20µs | 781.00µs | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.198ms | +46.9% | +46.9% ⚠︎ | 2.198ms | 2.258ms | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.245ms | +50.6% | +50.6% ⚠︎ | 2.245ms | 2.295ms | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.164ms | +50.9% | +50.9% ⚠︎ | 2.164ms | 2.187ms | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.120ms | +47.5% | +47.5% ⚠︎ | 2.120ms | 2.154ms | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.406ms | +58.4% | +58.4% ⚠︎ | 1.406ms | 1.419ms | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.113ms | +50.4% | +50.4% ⚠︎ | 2.113ms | 2.173ms | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.055ms | +50.5% | +50.5% ⚠︎ | 2.055ms | 2.182ms | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 171.37µs | +37.7% | +37.7% ⚠︎ | 171.37µs | 228.07µs | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 92.32µs | +48.1% | +48.1% ⚠︎ | 92.32µs | 94.90µs | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.113ms | +54.5% | +54.5% ⚠︎ | 1.113ms | 1.154ms | 2 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.199ms | +61.7% | +61.7% ⚠︎ | 1.199ms | 1.230ms | 2 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.292ms | +71.9% | +71.9% ⚠︎ | 1.292ms | 1.294ms | 2 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 29.80µs | +37.3% | +37.3% ⚠︎ | 29.80µs | 30.04µs | 2 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 32.23µs | +46.6% | +46.6% ⚠︎ | 32.23µs | 33.29µs | 2 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 43.65µs | +27.0% | +27.0% ⚠︎ | 43.65µs | 51.01µs | 2 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.027ms | +59.3% | +59.3% ⚠︎ | 957.21µs | 1.027ms | 2 |

informational; points come from different runners of the same class, so read trends, not single deltas.
