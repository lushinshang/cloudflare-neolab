「所以 Cloudflare 當初並沒有錯。我們其實只是走得太早。」

負責 Workers AI 的 Cloudflare 群組產品經理 Michelle Chen，在 AI Engineer 的演講上這樣說。2023 年，Cloudflare 把 GPU 放進遍布全球的機房，賭的是模型會變小、網路延遲會變重要。結果模型一路長到兆級參數，只好也去提供大模型。

2026 年 9 月，只算一次就給出決策的小模型出現，Cloudflare 用一個週末訓練出自己的 Clef。她示範一個排查 CI 失敗的 agent：小模型先把 40 個工具篩到 10 個、從日誌抽出錯誤，大模型只呼叫一次。自家測得快約 1.9 倍、成本少 72%。

值得回頭檢查的是：自己的 agent 流程裡，哪些步驟其實用不到大模型？

AI導讀：https://lushinshang.github.io/cloudflare-neolab/
影片（英文）：https://www.youtube.com/watch?v=cYcYfM9Mvwo
