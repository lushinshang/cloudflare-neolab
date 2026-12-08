---
title: 押錯「模型會變小」之後：Cloudflare 為什麼自己訓練模型，成了 neolab
subtitle: AI Engineer Code Summit：Michelle Chen（Cloudflare），2026-11-27 上傳，20:05
date: 2026-12-08
description: Cloudflare 當年押注模型會變小、網路延遲會變重要，結果模型一路變大。Michelle Chen 講兩次轉向：先提供兆級參數的大模型，再在 System 1 模型出現後，自己訓練出決策模型 Clef（一個週末訓練完）與抽取模型 Clairic，並用一場 CI 排查示範比較成本與速度。
language: zh-Hant-TW
sources:
  - type: 影片
    title: 'Why Cloudflare Became a Neolab — Michelle Chen, Cloudflare（AI Engineer，2026-11-27 上傳，20:05）'
    url: https://www.youtube.com/watch?v=cYcYfM9Mvwo
---

# 押錯「模型會變小」之後：Cloudflare 為什麼自己訓練模型，成了 neolab

> 本導讀的分析與撰稿由 AI 模型完成，不是人類分析，也沒有經過人工逐句校稿，見〈製作說明〉。

引言附影片時間戳，可點開對照原音；全文中譯見[繁中譯文頁](translation-zh.html)，中英對照可用[雙語播放器](player.html)。

2023 年，Cloudflare 把 GPU 裝進遍布全球的機房，推出 Workers AI。背後的假設寫在投影片上，只有一句：Models get smaller，模型會變小（[04:53](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=293s)）。模型小、推論快，等待時間裡占比最大的就會是網路來回；而 Cloudflare 最大的本錢，正是離使用者很近的機房。

結果模型一路變大。講者 Michelle Chen 是 Cloudflare 負責 Workers AI 的群組產品經理，她這場 20 分鐘的演講講的是公司怎麼在押錯之後轉了兩次彎：先低頭去提供兆級參數的大模型，等到一種一次傳遞就給答案的小模型出現，再回頭自己訓練模型。她開場就說，今天要聊「為什麼 Cloudflare 會成為一間 neolab」（[00:14](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=14s)）；neolab 指新成立、自己研發模型的實驗室。一家做 CDN（內容傳遞網路，把網站內容放在離使用者近的伺服器上）起家的公司，怎麼會這樣自稱？

## 三十秒版

- **原本的押注**：Workers AI 以小模型起步，賭模型會變小，網路延遲會越來越重要（[04:56](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=296s)）。
- **押錯了**：模型從約 70 億參數長到兆級，網路延遲變得越來越不重要（[05:56](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=356s)）。她說 Cloudflare 2026 年 3 月起也開始提供 Kimi、GLM、DeepSeek 等大模型，也坦言這「算很晚」（[06:10](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=370s)、[06:26](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=386s)）。
- **東風來了**：2026 年 9 月出現所謂 System 1 模型，把輸入整個算過一次就直接輸出可用來做決策的結果，不必像一般大模型逐字生成（[08:21](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=501s)）。她說 Cloudflare 當初並沒有錯，只是走得太早（[09:26](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=566s)）。
- **自己訓練**：對方的模型閉源，Cloudflare 無法託管，就自己做：一個週末訓練出決策模型 Clef（[10:24](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=624s)），之後又推出抽取模型 Clairic，她說三週內推出了四個模型（[11:49](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=709s)）。
- **示範數字**：她讓一個 agent（會自己呼叫工具做事的 AI 程式）排查失敗的 CI（程式碼提交後自動跑的建置與測試），先讓小模型挑工具、讀日誌，最後只呼叫一次大模型。事前測得約 9.2 秒對 17.2 秒，成本少 72%，token（模型計費的文字單位）少約 94%（[17:13](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=1033s)、[17:24](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=1044s)、[17:26](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=1046s)）。這是 Cloudflare 自家的示範。

![流程圖：2023 押注模型會變小；2023–2026 模型越變越大；2026 年 3 月第一次轉向，提供兆級參數大模型；2026 年 9 月 System 1 模型出現；2026 年 10 月第二次轉向，自己訓練 Clef、Clairic。](images/fig-bet-zh.svg)
*圖：Cloudflare 的兩次轉向（本文依演講與投影片整理）。*

## 講者是誰，這是什麼場合

Michelle Chen 自我介紹是 Cloudflare 的群組產品經理，負責 Workers AI、AI Search、AI Gateway 等產品（[00:20](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=20s)）。演講在 AI Engineer Code Summit，台下是開發者。

先說清楚立場：這是一場廠商講自家產品的演講。Clef、Clairic 是 Cloudflare 的模型，示範跑在 Cloudflare 的平台上，所有效能與成本數字都來自 Cloudflare 自己的測試，片中沒有第三方比較，測試方法只有投影片上的幾行小字。值得聽的是她把哪些工作不該丟給大模型講得很具體；數字當成一次示範來讀就好。

她用三句引言串起整場。第一句是開頭引的齊克果：「人生只能向後理解，卻必須向前活」，所以前半段「向後看」，講 Cloudflare 為什麼走到這一步；後半段「向前看」，示範開發者可以拿這些模型做什麼（[00:58](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=58s)）。

## 一、原本的押注：把電腦放到使用者旁邊

Cloudflare 2010 年以 CDN 起家。CDN 坐在使用者和原始伺服器之間，把內容快取在離使用者近的地方，順便做安全防護（[01:56](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=116s)）；投影片上寫著：「CDN 有多快，取決於它離使用者多近。」所以它的機房散在全球，和把運算集中在 us-east-1 這類區域的大型雲端業者是兩種路線（[02:19](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=139s)）。

機房蓋好了，下一個問題是這些電腦還能拿來做什麼（[02:39](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=159s)）。答案是一層一層往上疊：

| 年份 | 產品 | 一句話 |
|---|---|---|
| 2017 | Workers | 無伺服器函式，執行完就消失，毫秒級啟動 |
| 2018 | KV | 全球分散的鍵值儲存 |
| 2020 | Durable Objects | 有狀態的運算 |
| 2021 | R2 | 物件儲存 |
| 2022 | D1 | 無伺服器 SQL 資料庫 |
| 2023 | Workers AI | 把 GPU 放進網路裡 |
| 2025 | Containers | 給需要類似虛擬機環境的工作 |

*表：演講投影片上的時間線（02:44–04:36），年份為投影片所列。*

Workers AI 是 ChatGPT 爆紅後的產物。她回憶，那年 Birthday Week 前三週，一群人坐在房間裡討論 Cloudflare 能怎麼加入這場賽局（[04:19](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=259s)），答案是把 GPU 放進同樣分散的網路裡，盡量貼近使用者（[04:36](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=276s)）。

也因為押的是「模型會變小」，Workers AI 一開始提供的，就是放得進各地小型硬體的小模型（[05:04](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=304s)）。

## 二、押錯了：模型變大，只好去做大模型

「結果實際上發生了相反的事，模型變得越來越大。」（[05:18](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=318s)）投影片列出開放權重模型公布的總參數：Llama 2 的 70 億、Llama 3.1 的 4,050 億、DeepSeek-V3 的 6,710 億、Kimi K2 的 1 兆，到投影片標為「today」的 Kimi K3 的 2.8 兆；口頭上她講的是「3 兆參數的模型」（[05:22](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=322s)）。

她不覺得這該令人意外：照規模定律，資料越多、模型越大，泛化能力越好，通往 AGI 的路上本來就會往更大推（[05:37](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=337s)）。但對 Cloudflare 來說，這等於假設被推翻，網路延遲變得越來越不重要（[05:56](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=356s)）。

於是第一次轉向：「所以 Cloudflare 也變得非常擅長提供這些大型模型的推論服務。」（[06:06](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=366s)）2026 年 3 月推出 Kimi，接著是 GLM、DeepSeek，開發者呼叫 API、拿回 token（[06:10](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=370s)）。她坦白說這個決定花了好一陣子，3 月才開始提供「其實算很晚了」，因為團隊一直在想，由 Cloudflare 來提供大模型到底合不合理（[06:26](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=386s)）。結論是：**這不太符合他們的基礎架構故事，但很符合開發者平台**（[06:35](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=395s)）。

到 2026 年，Cloudflare 對外講的故事叫 agent cloud：agent 部署在 Workers 與 Durable Objects 上，需要時醒來做事、沒事就休眠，用 Cloudflare 的儲存，由 Cloudflare 上的模型驅動，全部跑在它的網路上（[07:16](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=436s)）。投影片把這幾塊畫成五個格子：基礎架構、運算、儲存、模型，第五格是一個問號。她說：「但這從來都感覺不太對。」他們一直覺得少了一塊拼圖，因為這種基礎架構模式並不完全符合 Workers AI 當初的設計（[07:26](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=446s)）。

## 三、東風：一次傳遞就給答案的模型

這裡她換上第二句引言，一句中文俗語：「萬事俱備，只欠東風。」她的解讀是：風會從哪裡來、會怎麼來都無法預測，但風來的時候要反應得夠快（[07:56](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=476s)）。

東風在 2026 年 9 月吹來。她說 TypeSafe AI 推出一個叫 Jev 的模型，帶出了「System 1 模型」這個說法（[08:08](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=488s)；[TypeSafe AI 發布文](https://typesafe.ai/blog/introducing-system-one-models-and-jev)）。一般的大型語言模型（LLM）是自迴歸的：根據前文生成下一個 token，一個接一個，花時間也花錢；System 1 模型則只做一次前向傳遞，也就是把輸入整個算過一次，直接輸出一個可以拿來做決策的結果（[08:21](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=501s)）。投影片的對照很直觀：同樣問「這張工單緊急嗎」，LLM 一個字一個字寫出答案，以秒計；System 1 模型一次替每個允許的答案打分，以毫秒計。

她說時機剛好，因為她覺得大家開始有點受夠把所有事都丟給 LLM：太貴、太耗 token、太慢，「當我讀推理過程紀錄時，看到 LLM 沒把事情做對，有時血壓真的會飆高」（[08:43](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=523s)）。投影片列了一串客服工單上常見的問題：這是急件嗎？該哪個團隊處理？總金額多少？到貨幾天了？最後才是「寫回覆」。前四題的答案是「是或否」或一個數字，卻要付完整 LLM 的時間和價錢。

這套說法借用了心理學「系統一、系統二」的分法：

| | System 1（小而快的模型） | System 2（大型 LLM） |
|---|---|---|
| 做什麼 | 決定、分類、抽取 | 寫作、推理、規劃 |
| 時間尺度 | 毫秒 | 秒 |

*表：演講投影片的分工（09:04）。*

她強調兩者是搭配，不是取代：小模型把工作從大模型身上接走，**兩者協同，更快到終點**（[09:05](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=545s)）。這一步也讓 Cloudflare 原本的押注回到桌上：推論只要幾毫秒，網路來回就又變成等待時間的大頭。「所以 Cloudflare 當初並沒有錯。我們其實只是走得太早。」（[09:26](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=566s)）

## 四、一個週末訓練出 Clef

問題是她說 Jev 閉源，Cloudflare 沒辦法把它放到自己的機房（[09:42](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=582s)）。於是他們決定自己做一個（[09:52](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=592s)）。投影片上的時間線：

| 日期（2026） | 事件 |
|---|---|
| 9 月 15 日 | Jev 發布 |
| 9 月 18 日 | Cloudflare 第一次實驗 |
| 9 月 25 日 | 決定要做 |
| 9 月 26–27 日 | 訓練 |
| 10 月 1 日 | 推出 Clef |

*表：演講投影片的時間線（09:51）。*

中間那一週的猶豫，她講得很坦白：要不要跨進 neolab 的領域？「我們甚至不知道自己還欠缺哪些知識」，一旦對外說要做模型，能不能撐得起那個期待（[10:03](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=603s)）？最後某個週五晚上，大家說「就衝吧」（[10:20](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=620s)），她說團隊用週末 48 小時把模型訓練完，隔週推出，取名 Clef（[10:24](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=624s)）。Cloudflare 的發布文日期是 10 月 1 日，官方文字只寫「訓練了一個週末」，沒有提 48 小時（[Cloudflare 發布文，2026-10-01](https://blog.cloudflare.com/clef-decision-models/)、[Clef-omni 發布文](https://blog.cloudflare.com/clef-faster-cheaper-multimodal/)）。

Clef 的用途是讓 agent 自己做有限選項的決定：不必讓 LLM 推理好幾分鐘才決定要不要做某件事，也不必為了一個判斷把人拉進迴路、等人睡醒（[10:40](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=640s)）。投影片上的程式範例把一則客訴「結帳一直失敗」丟給 Clef，問兩件事：這是急件嗎？該交給帳務、技術還是業務？回傳的是每個答案的機率。同一頁註明 Clef 是開放權重、Apache 2.0 授權。

下一張投影片拿同一個決策比 Clef 和 glm-5.3：0.29 秒對 6.06 秒，快 20 倍；每百萬 input token 0.24 美元對 1.40 美元，便宜 83%，而且 Clef 不收 output 費用（價格與 [Workers AI 定價頁](https://developers.cloudflare.com/workers-ai/platform/pricing/)一致）。她也從推論服務商的角度講：這樣大模型的負擔變輕，可以留給真正需要它的工作（[11:06](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=666s)）。

## 五、Clairic：答案無法事先列出時

決策模型處理的是「答案可以列出來」的問題：急或不急、三個團隊選一個。但 agent 收到的東西常常是一封 email、一則推文、一則 Slack 訊息，沒有人替你填好表格（[12:15](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=735s)）。這類問題的答案是數字、日期、編號，無法事先列舉。

Clairic 就是為這類問題做的。她說三週內推出了四個模型（[11:49](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=709s)）；Clairic 是一種「抽取模型」，但同樣只做一次前向傳遞，一樣快、一樣便宜（[11:59](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=719s)）。它吃非結構化輸入，包括圖片（[12:50](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=770s)），回傳有型別的 JSON，裡面的值可以是：

| 類型 | 投影片的例子 |
|---|---|
| 抽取 | 發票編號「INV-20419」 |
| 計算 | 14 × 95 美元 ＋ 120 美元 ＝ 1,450.00 美元 |
| 估計 | 依附近成交估房價 41.5 萬美元（80% 區間 37 萬–47 萬） |
| 預測 | 依時間序列預測明天的值，給中位數與 80% 區間 |

*表：演講投影片（11:46）。投影片註明每個答案都附信心分數。*

她描述的分工是：Clairic 讀懂輸入、把值抽出來，交給 Clef 決定怎麼處理，再交給 LLM 決定 agent 下一步做什麼（[12:52](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=772s)）。投影片上的 agent cloud 第五格，問號換成了「neolab：Clef、Clairic」。她的說法是：**成為 neolab 的意思是，缺什麼就自己做**，不必因為某個模型閉源或有法規風險就卡住（[13:26](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=806s)）。

## 六、示範：一個排查失敗 CI 的 agent

後半場她換成「向前看」，示範開發者能怎麼用。題目是：PR #4182 的 CI 紅了，為什麼失敗？該重跑還是改程式碼？agent 手上有 40 個工具（GitHub、CI、issue、部署、日誌），跑在 Durable Object 裡的開源 agent 外殼 Pi 上（[14:15](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=855s)）。投影片先交代了正確答案：兩個失敗的工作，一個是真的 bug，一個是不穩定的測試。

兩條路徑這樣比：

| | 一般做法：全交給 LLM | 先用 System 1 模型 |
|---|---|---|
| 誰挑工具 | glm-5.3 每一輪自己挑 | Clef Flash 先把 40 個工具篩到 10 個 |
| 每輪帶進上下文的工具定義 | 40 個 | 10 個 |
| 日誌怎麼處理 | 原始日誌整段貼進去（投影片寫約 8k token） | Clairic 讀日誌，只抽出錯誤、錯誤訊息、受影響的程式碼行等 6 個欄位 |
| 呼叫大模型 | 約 5 輪來回 | 最後 1 次 |

*表：依演講口述（[14:40](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=880s)、[15:06](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=906s)、[15:38](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=938s)）與投影片（14:28、14:55）整理。*

![流程圖：一般做法由 glm-5.3 每輪挑工具、讀回結果，約 5 輪；先用 System 1 模型時，Clef Flash 把 40 個工具篩到 10 個、Clairic 抽出 PR 編號、程式呼叫工具、Clairic 讀日誌抽 6 個欄位，最後 glm-5.3 只呼叫一次。](images/fig-ci-zh.svg)
*圖：CI 排查 agent 的兩條路徑（本文依投影片整理）。*

一般做法的問題她講得很直白：每一輪都把 40 個工具送出去，又把同樣的東西來回傳給 LLM，可能把上下文（每次送給模型讀的全部內容）撐爆（[14:44](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=884s)）。日誌動輒三百到六百行，大家習慣整段貼給 LLM（[15:36](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=936s)）；換成先讓 Clairic 讀，只交出錯誤在哪、錯誤訊息是什麼、影響哪幾行，上下文就縮小很多（[15:38](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=938s)）。PR 編號這種東西，也交給 Clairic 從問題裡直接抽出來，不必讓模型推理（[15:10](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=910s)）。

她當場按下「兩邊同時跑」，先打了預防針：Workers AI 的用量白天晚上差很多，現在是上班時段，又是研討會 Wi-Fi（[16:04](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=964s)）。結果 System 1 那邊先跑完，全 LLM 那邊還在跑（[16:23](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=983s)）；瀑布圖上，System 1 各步驟的時間遠比紫色的 LLM 生成長條短（[16:35](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=995s)）。她認為兩邊最後都得出了答案，品質沒有受影響（[16:45](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=1005s)），現場是 6 次 LLM 呼叫對 1 次、4 萬個 token 對 1,800 個（[16:53](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=1013s)）。

接著她秀出事前在研討會 Wi-Fi 以外跑的數字：大約 9.2 秒對 17.2 秒，快將近 2 倍，便宜 72%，LLM 呼叫從 5 次降到 1 次，token 少約 94%（[17:13](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=1033s)、[17:24](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=1044s)、[17:26](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=1046s)）。

這組數字有幾個讀法上的限制：

- **是一題的示範**：同一個 CI 失敗案例，同一組 40 個工具。投影片小字註明是「每種模式各跑 10 次的中位數」。
- **同一張投影片上有兩組時間**：長條圖標 17.2 秒對 9.2 秒（她口述的也是這組），下方小字是「16.6 秒 → 8.7 秒，快 1.9 倍」。72% 與 94% 可以從同一頁的小字算回來：每次成本 0.0215 美元 → 0.0060 美元，LLM token 約 31k → 1.9k。
- **省下的主要是大模型的部分**：94% 指的是 LLM token；72% 的成本是否包含 Clef、Clairic 的呼叫費用，投影片沒有寫明。
- **診斷結果和題目設定不完全一樣**：題目設定兩個失敗一個是真 bug、一個是不穩定測試；現場畫面上 System 1 那邊的結論是真 bug、「不是不穩定測試」，另一個失敗「可能是連帶影響」。她說兩邊都得出答案，片中沒有拿正解逐項對照，也沒有更多案例。

她自己也把話說在前面：**這不是要完全取代 LLM，而是讓它更好用**，把時間和運算留給更重要的工作（[17:39](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=1059s)）。

## 七、接下來：開發者拿它做什麼

最後一張示範投影片列了大家正在做的事：擋下不安全的工具呼叫、偵測 agent 行為偏移、註冊詐騙、程式碼審查分類、搜尋路由、把網頁內容變成資料、維運工單、客服理賠（[18:03](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=1083s)）。她口頭上提了路由、詐騙（垃圾訊息、網路釣魚），以及用 Clairic 從網頁或客服工單抽資料（[18:10](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=1090s)）。Clairic 當時還是搶先預覽版，新版即將推出（[18:22](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=1102s)）。

收尾她說：「我們回顧了過去，也展望了未來，但我認為這裡最重要的是我們要繼續向前邁進」（[18:42](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=1122s)）。這個產業說變就變，Cloudflare 的假設錯了就去提供大模型，東風來了就去做決策模型（[18:55](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=1135s)、[19:10](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=1150s)）。第三句引言是托爾斯泰：「記住，只有一個時刻是重要的：現在。」並問台下：你今天要打造什麼（[19:35](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=1175s)）？

## 八、講者說法與官方資料對照

產品時間線、Clef 的開放權重與 Apache 2.0 授權、定價、講者職稱，都和官方資料對得上。對不上、查不到或有後續的是這幾點：

- **Jev 是否閉源**：她說 Jev 閉源、所以 Cloudflare 無法託管；TypeSafe AI 的發布文寫的是「今天以 early access 提供」，沒有用「閉源」這個詞（[TypeSafe AI](https://typesafe.ai/blog/introducing-system-one-models-and-jev)）。
- **「三週四個模型」**：官方沒有這句話；依各篇發布日期，應是 Clef、Clef Flash（10/1）、Clef-omni（10/9）與 Clairic（10/19）（[Clef 發布文](https://blog.cloudflare.com/clef-decision-models/)、[Clef-omni 發布文](https://blog.cloudflare.com/clef-faster-cheaper-multimodal/)、[Clairic 發布文](https://blog.cloudflare.com/clairic-extraction-model/)）。這是依日期推算，不是官方的說法。
- **0.29 秒對 6.06 秒**：價格可在定價頁查到，延遲數字只出現在投影片上，沒有官方書面說明。CI 示範的 1.9 倍、72%、94% 同樣只有投影片與口述。
- **Clairic 的後續**：她說的新版已經推出。2026-11-18 Cloudflare 宣布 Clairic 結束預覽並開放權重，同時推出 Clairic-flash；那篇文章的第一句就是「Cloudflare has become a neolab.」（[Cloudflare，2026-11-18](https://blog.cloudflare.com/open-clairic/)）

## 讀完可以帶走的事

撇開 Cloudflare 的公司史，這場演講留下一個很實際的問題：**agent 的工作流程裡，哪些步驟其實不需要大模型？**

- **先分辨答案的形狀**。答案能列出來（急不急、交給誰、工具該不該呼叫）的，可以交給決策型模型；答案是數字、日期、編號的，可以交給抽取型模型；真的需要寫、推理、規劃的，才交給 LLM。
- **省錢省時間的地方在上下文**。示範裡最大的節省來自兩件事：不再每輪帶著 40 個工具定義，以及不再把整段原始日誌塞給 LLM。即使不用 Cloudflare 的模型，這兩件事在自己的 agent 裡也能檢查。
- **數字當示範讀**。換成自己的任務，先確認抽取這一步會不會漏掉關鍵細節，再談省多少。
- **押錯之後還轉得動**。分散式 GPU 一度押錯方向，兩次轉向靠的都是早就鋪好的機房、運算與儲存。

## 製作說明

本導讀由 AI 模型完成，不是人類分析，未經人工逐句校稿：Claude Sonnet 5.5 統籌、撰稿與修詞，Sonnet 子代理查證與審稿，Gemini 4 Hydrogen 翻譯字幕。字幕為機器產生，專名已依官方投影片校正，仍可能有誤；7:45 前後的中文俗語沒有字幕，依講者的英文轉述補上。

[繁中譯文](translation-zh.html)　[雙語字幕播放器](player.html)

## 來源清單

- 影片：[Why Cloudflare Became a Neolab — Michelle Chen, Cloudflare](https://www.youtube.com/watch?v=cYcYfM9Mvwo)（AI Engineer，2026-11-27 上傳）
- 官方 talk 頁（含投影片與逐字稿）：[AI Engineer talk page](https://ai.engineer/talks/cYcYfM9Mvwo-why-cloudflare-became-neolab)
- 講者頁：[Michelle Chen，AI Engineer CODE 2026](https://ai.engineer/code/2026/talks/michelle-chen)
- [Introducing System One Models & Jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev)（TypeSafe AI，2026-09-15）
- [Clef 發布文](https://blog.cloudflare.com/clef-decision-models/)（Cloudflare Blog，2026-10-01）
- [Clef-omni 與訓練時程](https://blog.cloudflare.com/clef-faster-cheaper-multimodal/)（Cloudflare Blog，2026-10-09）
- [Clairic 發布文](https://blog.cloudflare.com/clairic-extraction-model/)（Cloudflare Blog，2026-10-19）
- [Clairic 開放權重](https://blog.cloudflare.com/open-clairic/)（Cloudflare Blog，2026-11-18）
- [Workers AI 定價](https://developers.cloudflare.com/workers-ai/platform/pricing/)（Cloudflare Docs，2026-12-08 查閱）
- [Kimi K3 模型卡](https://huggingface.co/moonshotai/Kimi-K3)（Moonshot AI，Hugging Face，2026-12-08 查閱）
