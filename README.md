# 押錯「模型會變小」之後：Cloudflare 為什麼自己訓練模型，成了 neolab

Michelle Chen（Cloudflare）在 AI Engineer Code Summit 演講〈Why Cloudflare Became a Neolab〉的非官方深度導讀，繁體中文。

**本導讀由 AI 模型完成，不是人類分析，未經人工逐句校稿。** 字幕為機器產生，專名已依官方 talk 頁投影片校正，仍可能有誤。

## 檔案
| 檔案 | 內容 |
|---|---|
| `index.html` | 深度導讀 |
| `cloudflare-neolab.md` | 導讀 Markdown（由 `research/draft.md.in` 經 `research/resolve_ts.py` 產生） |
| `translation-zh.html` | 全文繁中譯文 |
| `player.html` | 中英雙語字幕播放器 |
| `share_post.md` | 分享文 |
| `images/` | SVG 示意圖（桌面／手機版） |
| `research/`、`qa/`、`workflow-log.md` | 研究與查證紀錄、投影片影像、QA 截圖、實際用的模型與次數 |

## 來源
- 影片：<https://www.youtube.com/watch?v=cYcYfM9Mvwo>（AI Engineer，2026-11-27 上傳，20:05），版權屬 AI Engineer 與講者。
- 官方 talk 頁（投影片與逐字稿）：<https://ai.engineer/talks/cYcYfM9Mvwo-why-cloudflare-became-neolab>
- 其他來源見導讀文末〈來源清單〉；逐項查證見 `research/source-ledger.md`。

## AI 分工
| 工作 | 模型 |
|---|---|
| 統籌、校對、逐句修詞、撰稿、修稿、總編輯審查、SVG、QA | Claude Sonnet 5.5 |
| 查證、事實審、編輯審、驗收、複驗 | Claude Sonnet（subagent） |
| 字幕翻譯 | Gemini 4 Hydrogen（agy） |

本案未使用 Opus，未生圖，未做聽音校對（單一講者；以官方 talk 頁的投影片與逐字稿校對專名）。查證採計：至少一個官方或第一手來源才標為已確認；講者自述與官方有實質落差者，集中在導讀第八節，每項一句。

## 版本狀態
2026-12-08 發布：<https://lushinshang.github.io/cloudflare-neolab/>（repo lushinshang/cloudflare-neolab，commit 31bb6b9）。同日補上分享預覽封面 images/og-hero.jpg（HTML 模板截圖，依 banner-design 方法；未使用生圖 API）。同日以修正後的 deep-guide-html 重建：圖片放大檢視不再輸出空的 `<img src="">`，正文未變。同日改寫分享文 share_post.md，補上 CDN、押注理由、System 1 模型與示範比較基準的白話說明（修前 research/share_post_before_plain.md）。
