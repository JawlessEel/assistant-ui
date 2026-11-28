## aui-perf nightly record

_42 points · 2026-09-03T05:27:14.273Z to 2026-11-28T04:33:53.170Z · latest runner: Intel(R) Xeon(R) 6975P-C · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 565.43µs | -10.2% | -10.2% ⚠︎ | 565.43µs | 565.43µs | 1 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 819.97µs | +15.4% | +15.4% ⚠︎ | 819.97µs | 819.97µs | 1 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 34.97µs | +0.1% | +0.1% | 34.97µs | 34.97µs | 1 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 373.94µs | -3.3% | -3.3% | 373.94µs | 373.94µs | 1 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 5.849ms | -3.5% | -3.5% | 5.849ms | 5.849ms | 1 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 155.18µs | -1.7% | -1.7% | 155.18µs | 155.18µs | 1 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.411ms | -2.0% | -2.0% | 1.411ms | 1.411ms | 1 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.788ms | +0.5% | +0.5% | 5.788ms | 5.788ms | 1 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 6.42µs | -5.1% | -5.1% | 6.42µs | 6.42µs | 1 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 54.80µs | +0.1% | +0.1% | 54.80µs | 54.80µs | 1 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 217.08µs | +0.9% | +0.9% | 217.08µs | 217.08µs | 1 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 55.75µs |  |  | 55.75µs | 55.75µs | 1 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 29.15µs |  |  | 29.15µs | 29.15µs | 1 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 32.29µs |  |  | 32.29µs | 32.29µs | 1 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 197.12µs |  |  | 197.12µs | 197.12µs | 1 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 44.80µs | +26.7% | +26.7% ⚠︎ | 44.80µs | 44.80µs | 1 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 481.66µs | +39.2% | +39.2% ⚠︎ | 481.66µs | 481.66µs | 1 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 6.10µs | +31.8% | +31.8% ⚠︎ | 6.10µs | 6.10µs | 1 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 53.12µs | +37.5% | +37.5% ⚠︎ | 53.12µs | 53.12µs | 1 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 440.18µs | -18.0% | -18.0% ⚠︎ | 440.18µs | 440.18µs | 1 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.729ms | -22.4% | -22.4% ⚠︎ | 3.729ms | 3.729ms | 1 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 14.481ms | -24.4% | -24.4% ⚠︎ | 14.481ms | 14.481ms | 1 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 2.508ms |  |  | 2.508ms | 2.508ms | 1 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 61.670ms |  |  | 61.670ms | 61.670ms | 1 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 12.217ms |  |  | 12.217ms | 12.217ms | 1 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 206.80µs | -37.8% | -37.8% ⚠︎ | 206.80µs | 206.80µs | 1 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.023ms | -34.6% | -34.6% ⚠︎ | 2.023ms | 2.023ms | 1 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 8.029ms | -35.9% | -35.9% ⚠︎ | 8.029ms | 8.029ms | 1 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 212.55µs |  |  | 212.55µs | 212.55µs | 1 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.663ms |  |  | 1.663ms | 1.663ms | 1 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 42.66µs | +52.1% | +52.1% ⚠︎ | 42.66µs | 42.66µs | 1 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 432.80µs | +39.2% | +39.2% ⚠︎ | 432.80µs | 432.80µs | 1 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.317ms | +39.5% | +39.5% ⚠︎ | 2.317ms | 2.317ms | 1 |
| external-message-conversion › core: external message tool results › 100 matches | 53.52µs | +59.1% | +59.1% ⚠︎ | 53.52µs | 53.52µs | 1 |
| external-message-conversion › core: external message tool results › 1000 matches | 548.14µs | +60.0% | +60.0% ⚠︎ | 548.14µs | 548.14µs | 1 |
| external-message-conversion › core: external message tool results › 5000 matches | 2.937ms | +60.3% | +60.3% ⚠︎ | 2.937ms | 2.937ms | 1 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 28.28µs | +39.5% | +39.5% ⚠︎ | 28.28µs | 28.28µs | 1 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 269.18µs | +35.4% | +35.4% ⚠︎ | 269.18µs | 269.18µs | 1 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.459ms | +35.6% | +35.6% ⚠︎ | 1.459ms | 1.459ms | 1 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.17µs | +69.4% | +69.4% ⚠︎ | 0.17µs | 0.17µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.30µs | +49.7% | +49.7% ⚠︎ | 0.30µs | 0.30µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.59µs | +32.1% | +32.1% ⚠︎ | 1.59µs | 1.59µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.39µs | +8.6% | +8.6% | 0.39µs | 0.39µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.34µs | +34.2% | +34.2% ⚠︎ | 2.34µs | 2.34µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 22.09µs | +42.1% | +42.1% ⚠︎ | 22.09µs | 22.09µs | 1 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 111.54µs | +48.7% | +48.7% ⚠︎ | 111.54µs | 111.54µs | 1 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 625.85µs | +30.5% | +30.5% ⚠︎ | 625.85µs | 625.85µs | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.956ms | +69.8% | +69.8% ⚠︎ | 1.956ms | 1.956ms | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 118.57µs | +20.7% | +20.7% ⚠︎ | 118.57µs | 118.57µs | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.572ms | +74.6% | +74.6% ⚠︎ | 2.572ms | 2.572ms | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 352.59µs | +62.7% | +62.7% ⚠︎ | 352.59µs | 352.59µs | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 510.54µs | +60.0% | +60.0% ⚠︎ | 510.54µs | 510.54µs | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.757ms | +90.0% | +90.0% ⚠︎ | 5.757ms | 5.757ms | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 482.46µs | +4.0% | +4.0% | 482.46µs | 482.46µs | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 14.859ms | +57.9% | +57.9% ⚠︎ | 14.859ms | 14.859ms | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.367ms | +54.3% | +54.3% ⚠︎ | 2.367ms | 2.367ms | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.751ms | +54.4% | +54.4% ⚠︎ | 1.751ms | 1.751ms | 1 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.042ms | +94.9% | +94.9% ⚠︎ | 2.042ms | 2.042ms | 1 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.197ms | +52.3% | +52.3% ⚠︎ | 2.197ms | 2.197ms | 1 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 13.356ms | +78.9% | +78.9% ⚠︎ | 13.356ms | 13.356ms | 1 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 14.509ms | +66.0% | +66.0% ⚠︎ | 14.509ms | 14.509ms | 1 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.242ms | +101.0% | +101.0% ⚠︎ | 1.242ms | 1.242ms | 1 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 2.050ms | +88.2% | +88.2% ⚠︎ | 2.050ms | 2.050ms | 1 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 6.757ms | +55.8% | +55.8% ⚠︎ | 6.757ms | 6.757ms | 1 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.572ms | +39.2% | +39.2% ⚠︎ | 1.572ms | 1.572ms | 1 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.941ms | +81.2% | +81.2% ⚠︎ | 1.941ms | 1.941ms | 1 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 5.998ms | +128.6% | +128.6% ⚠︎ | 5.998ms | 5.998ms | 1 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 202.97µs | +68.0% | +68.0% ⚠︎ | 202.97µs | 202.97µs | 1 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.686ms | +53.3% | +53.3% ⚠︎ | 1.686ms | 1.686ms | 1 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 182.118ms | +25.2% | +25.2% ⚠︎ | 182.118ms | 182.118ms | 1 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 8.062ms | +49.1% | +49.1% ⚠︎ | 8.062ms | 8.062ms | 1 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.20µs | +15.7% | +15.7% ⚠︎ | 1.20µs | 1.20µs | 1 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.45µs | -11.0% | -11.0% ⚠︎ | 5.45µs | 5.45µs | 1 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 25.75µs | +13.1% | +13.1% ⚠︎ | 25.75µs | 25.75µs | 1 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.71µs | +78.2% | +78.2% ⚠︎ | 4.71µs | 4.71µs | 1 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 15.51µs | +32.2% | +32.2% ⚠︎ | 15.51µs | 15.51µs | 1 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 45.91µs | +81.4% | +81.4% ⚠︎ | 45.91µs | 45.91µs | 1 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 199.09µs | -20.0% | -20.0% ⚠︎ | 199.09µs | 199.09µs | 1 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.433ms | +98.9% | +98.9% ⚠︎ | 4.433ms | 4.433ms | 1 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 25.959ms | +70.5% | +70.5% ⚠︎ | 25.959ms | 25.959ms | 1 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 334.411ms | +42.2% | +42.2% ⚠︎ | 334.411ms | 334.411ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 374.46µs | +83.1% | +83.1% ⚠︎ | 374.46µs | 374.46µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 653.70µs | +83.5% | +83.5% ⚠︎ | 653.70µs | 653.70µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 2.794ms | +68.8% | +68.8% ⚠︎ | 2.794ms | 2.794ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 368.41µs | +71.3% | +71.3% ⚠︎ | 368.41µs | 368.41µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.240ms | +96.9% | +96.9% ⚠︎ | 1.240ms | 1.240ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 8.334ms | +52.8% | +52.8% ⚠︎ | 8.334ms | 8.334ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 383.77µs | +98.6% | +98.6% ⚠︎ | 383.77µs | 383.77µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 917.19µs | +146.8% | +146.8% ⚠︎ | 917.19µs | 917.19µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 5.486ms | +65.4% | +65.4% ⚠︎ | 5.486ms | 5.486ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 155.81µs | +63.2% | +63.2% ⚠︎ | 155.81µs | 155.81µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 384.60µs | +91.0% | +91.0% ⚠︎ | 384.60µs | 384.60µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.416ms | +77.3% | +77.3% ⚠︎ | 2.416ms | 2.416ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 15.57µs | +122.7% | +122.7% ⚠︎ | 15.57µs | 15.57µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 26.59µs | +78.8% | +78.8% ⚠︎ | 26.59µs | 26.59µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 207.31µs | +94.2% | +94.2% ⚠︎ | 207.31µs | 207.31µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 546.10µs | +198.3% | +198.3% ⚠︎ | 546.10µs | 546.10µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 1.025ms | +164.7% | +164.7% ⚠︎ | 1.025ms | 1.025ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 6.010ms | +110.2% | +110.2% ⚠︎ | 6.010ms | 6.010ms | 1 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 161.02µs | +14.7% | +14.7% ⚠︎ | 161.02µs | 161.02µs | 1 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.444ms | +13.7% | +13.7% ⚠︎ | 1.444ms | 1.444ms | 1 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 728.56µs | +12.2% | +12.2% ⚠︎ | 728.56µs | 728.56µs | 1 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 181.21µs | -23.3% | -23.3% ⚠︎ | 181.21µs | 181.21µs | 1 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.580ms | -23.2% | -23.2% ⚠︎ | 1.580ms | 1.580ms | 1 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 814.09µs | -22.0% | -22.0% ⚠︎ | 814.09µs | 814.09µs | 1 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 248.44µs | +73.1% | +73.1% ⚠︎ | 248.44µs | 248.44µs | 1 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 16.980ms | +27.4% | +27.4% ⚠︎ | 16.980ms | 16.980ms | 1 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 658.508ms | +101.3% | +101.3% ⚠︎ | 658.508ms | 658.508ms | 1 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 130.73µs | -38.1% | -38.1% ⚠︎ | 130.73µs | 130.73µs | 1 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.091ms | -38.3% | -38.3% ⚠︎ | 1.091ms | 1.091ms | 1 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 546.65µs | -38.9% | -38.9% ⚠︎ | 546.65µs | 546.65µs | 1 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 156.79µs |  |  | 156.79µs | 156.79µs | 1 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 730.41µs |  |  | 730.41µs | 730.41µs | 1 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 165.66µs |  |  | 165.66µs | 165.66µs | 1 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 781.00µs |  |  | 781.00µs | 781.00µs | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.258ms | +50.9% | +50.9% ⚠︎ | 2.258ms | 2.258ms | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.295ms | +53.9% | +53.9% ⚠︎ | 2.295ms | 2.295ms | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.187ms | +52.6% | +52.6% ⚠︎ | 2.187ms | 2.187ms | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.154ms | +49.9% | +49.9% ⚠︎ | 2.154ms | 2.154ms | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.419ms | +59.8% | +59.8% ⚠︎ | 1.419ms | 1.419ms | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.173ms | +54.7% | +54.7% ⚠︎ | 2.173ms | 2.173ms | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.182ms | +59.8% | +59.8% ⚠︎ | 2.182ms | 2.182ms | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 228.07µs | +83.2% | +83.2% ⚠︎ | 228.07µs | 228.07µs | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 94.90µs | +52.3% | +52.3% ⚠︎ | 94.90µs | 94.90µs | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.154ms | +60.2% | +60.2% ⚠︎ | 1.154ms | 1.154ms | 1 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.230ms | +65.8% | +65.8% ⚠︎ | 1.230ms | 1.230ms | 1 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.294ms | +72.1% | +72.1% ⚠︎ | 1.294ms | 1.294ms | 1 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 30.04µs | +38.4% | +38.4% ⚠︎ | 30.04µs | 30.04µs | 1 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 33.29µs | +51.5% | +51.5% ⚠︎ | 33.29µs | 33.29µs | 1 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 51.01µs | +48.4% | +48.4% ⚠︎ | 51.01µs | 51.01µs | 1 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 957.21µs | +48.5% | +48.5% ⚠︎ | 957.21µs | 957.21µs | 1 |

informational; points come from different runners of the same class, so read trends, not single deltas.
