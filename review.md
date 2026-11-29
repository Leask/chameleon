# Chameleon 聯合審查意見 v16.0

`v16.0` 確實補掉了上一輪三個最核心的阻塞點：

1. `Verifier Time Semantics` 已經正式進入 `control_plane.md`
2. `Node Health Backoff` 與 `Current -> Next` rollover 已經被收斂到同一套狀態機
3. `0x06 / 0x07` 已經從概念拆分走到 wire-level recovery matrix

這代表規格從 `v15.0` 的「骨架收斂」進入了 `v16.0` 的「最後一公里精確化」。
本輪不再重複已解決的方向性批評，而是只攻擊仍會造成**互通分叉、運營誤恢復、
或控制面/資料面不同步**的點。

本輪最重要的結論有四個：

1. `Node Manifest` 仍然缺少與 `Auth Realm` 對等的 **Client Operational Contract**。
   這是目前最大的結構性缺口。
2. `protocol.md` 內部已經出現**自相矛盾的錯碼規範**：
   `CLIENT_AUTH` 小節仍把整個 `Not_Before / Not_After` 失效打進 `0x05`，
   但 recovery matrix 已經把 `Credential Not Yet Valid` 拆到 `0x06`。
3. `Verifier Time Semantics` 雖然已引入，但還沒有精確到能保證不同實作
   在時鐘跳變與 refresh 邊界上得到相同行為。
4. `0x07` 的 route-group taint 雖然方向正確，但 taint 的**作用域、TTL、
   清除條件與 Session Pool 互動**都還沒有被規範。

下面按嚴重程度展開。

---

## 0. 本輪已正式解決、可從主列表降級的問題

以下問題本輪可以正式降級，不應再作為主攻點重複：

1. **`Weight = 0` 與 backoff 公式**已經被規範化。
2. **`0x06 / 0x07` 不再共享同一條 client recovery**。
3. **Verifier 時鐘模型**不再完全缺席。
4. **Rollover 與 scheduling** 已不再是兩套平行但互不相知的狀態機。

這些變化都是真實的進步，應當被明確認可。

---

## 1. 阻塞級問題

### 1.1 `Node Manifest` 仍然缺少正式的 Client Operational Contract

這是我認為 `v16.0` 目前最大的剩餘結構問題，而且是設計層與控制面層
最容易被忽略的缺口。

`Auth Realm Manifest` 現在已經擁有完整的 verifier-side contract：

1. `Realm_Sequence` 持久化
2. `Soft Refresh Threshold`
3. `Retry Backoff`
4. `Fail-Closed`
5. 冷啟動無快取時拒絕服務

但與之對等的 `Node Manifest` 沒有任何 client-side operational contract。
這在 Chameleon 的設計裡不是小問題，因為 `Node Manifest` 並不是普通的
路由表，它同時承擔了：

1. `Node_ID -> Current/Next Static Pubkey` 的分發
2. `Route_Group -> Node/Endpoint` 的路由策略
3. `NK` 握手前的預期 responder key 綁定

也就是說，`Node Manifest` 一旦過期或滯後，影響的不是「之後某次授權」，
而是**連首包握手都可能不成立**。

#### 具體問題在哪裡

目前 `control_plane.md` 對 `Node Manifest` 有：

1. `Issued_At / Expires_At`
2. `Manifest_Sequence`
3. anti-rollback
4. rollover selection rules

但沒有回答下面這些會直接導致不同客戶端行為分叉的問題：

1. **何時刷新**
   - 客戶端是否也需要像 verifier 一樣在 `Expires_At - margin` 前刷新？
   - `margin` 是固定值、百分比，還是與 `Current_Not_After` 綁定？

2. **刷新失敗時怎麼辦**
   - 若 `Node Manifest` 已過期但本地仍有 warm session，客戶端可否繼續用
     現有 session？
   - 若需要新建 session，但 manifest 已過期，是否必須 fail-closed？
   - 是否允許使用小的 stale grace window？

3. **冷啟動怎麼辦**
   - 無有效 `Node Manifest` 時，是否禁止任何新撥號？
   - 還是允許使用持久化的最後快取直到 `MAX_CLOCK_SKEW` 內？

4. **與 `Config Refresh Required` 如何對接**
   - `Epoch Cert Expired`
   - `Epoch Cert Signature Invalid`
   - `Responder Key Mismatch`
   這些 client-side failure，哪些必須立即觸發 `Node Manifest` refresh，
   哪些只能 taint node，哪些應直接 hard stop route？

#### 為什麼這是阻塞級

因為若不補這塊，不同客戶端將在以下場景中作出不同決策：

1. **短期公鑰輪換邊界**
   - 客戶端 A 會積極刷新 manifest，成功使用 `Next`
   - 客戶端 B 會繼續拿過期 manifest 嘗試 `Current`，結果把普通配置滯後
     誤判成節點失敗

2. **Session Pool 補連**
   - pool 中已有老 session 可用，但需要 replenish 新 session 時，
     客戶端可能因 manifest 已過期而採取不同策略

3. **大規模 refresh lag**
   - 一部分客戶端會在 manifest 過期後立刻全面停撥
   - 一部分客戶端會長時間靠過期 manifest 繼續試，造成大量無效握手

#### 建議的具體修正方向

`Node Manifest` 應補上一段和 `Auth Realm` 對等的
`Client Operational Contract`，至少寫死：

1. **Client Refresh Threshold**
   - 例如：
     `Manifest_Refresh_At = Expires_At - max(MIN_MANIFEST_REFRESH_MARGIN, 10% of lifetime)`
   - 並要求加入 jitter

2. **Client Fail-Closed 規則**
   - 無有效 `Node Manifest` 時，禁止建立新的 session
   - 已完成 auth 的既有 session 允許繼續存活至自然 drain，不因 manifest
     過期被強制掐斷

3. **冷啟動規則**
   - 無有效 manifest + 無現有 session 時，直接 fail-closed
   - 不允許盲撥任何 endpoint

4. **與錯誤矩陣的映射**
   - `Epoch Cert Expired` -> `Refresh Node Manifest first`
   - `Epoch Cert Sig Invalid` -> `Refresh trust/config and stop same node`
   - `Responder Key Mismatch` -> `Security failure, do not silently retry same route`

5. **與 Session Pool 的互動**
   - `Node Manifest` refresh 不得中斷已建 session
   - 但 replenish / re-dial 必須使用最新 manifest

不補這一節，`control_plane.md` 其實仍然只完成了一半：Verifier 端有生命週期，
Client 端沒有。

---

### 1.2 `protocol.md` 內部對 `CLIENT_AUTH` 的錯碼規範仍然自相矛盾

這是一個純規格同步錯誤，但嚴重性很高，因為它會直接導致不同實作發不同的
`GOAWAY` code。

目前 `protocol.md` 有兩套互相衝突的說法：

1. **`CLIENT_AUTH` 小節的 frame-specific 規範**
   - 若驗證失敗，包含「不在 `Not_Before / Not_After` 有效期內」，
     一律發 `GOAWAY 0x05`

2. **Recovery Matrix**
   - `Credential Not Yet Valid` -> `GOAWAY 0x06`
   - `Client Auth Fail (Expired/Revoked)` -> `GOAWAY 0x05`

這不是語氣差異，而是**同一份文檔內的直接衝突**。

#### 實際會怎麼分叉

一個嚴格按 `5.0 CLIENT_AUTH` 寫的 server 會這樣做：

1. `Not_Before` 尚未到期 -> `0x05`
2. `Not_After` 已過 -> `0x05`
3. `Revoked` -> `0x05`

一個嚴格按 `Recovery Matrix` 寫的 server 會這樣做：

1. `Not_Before` 尚未到期 -> `0x06`
2. `Not_After` 已過 -> `0x05`
3. `Revoked` -> `0x05`

結果就是：

1. client 的 route switching 策略會不一致
2. `0x05 / 0x06` 的運營統計會失真
3. `design.md` 對 `0x06 / 0x07` 的語義分離會被這個同步錯誤直接打穿

#### 建議的具體修正方向

`protocol.md` 的 `CLIENT_AUTH` 小節不能再用「驗證失敗」這種大包說法，
應明確拆成三層：

1. **Realm-level verifier fault**
   - `Realm Signature Invalid`
   - `Realm Rollback Detected`
   - `Realm Expired / Freshness Lag`
   這些屬於 verifier 本地控制面狀態，不屬於 credential 驗證本身，
   不應放進通用的 `0x05`

2. **Credential validity fault**
   - `Credential Not Yet Valid` -> `0x06`
   - `Credential Expired` -> `0x05`

3. **Credential/auth proof fault**
   - ID 不存在
   - 簽名錯誤
   - `Status = Revoked / Suspended`
   這些 -> `0x05`

最乾淨的寫法是把 `CLIENT_AUTH` 小節的錯誤處置改成：

`具體錯誤碼映射以第 6 節 Recovery Matrix 為準；本小節僅約束驗證順序與
觸發點。`

若不這樣收斂，`protocol.md` 將不再是 single source of truth。

---

### 1.3 `Verifier Time Semantics` 方向正確，但還沒精確到不會分叉

`v16.0` 已經把 verifier time model 正式拉進規格，這是正確修正。
但現在仍有三個精確度不夠的點，足以讓不同實作在運營邊界上分叉。

#### 問題一：只處理了 backward jump，沒有處理 forward jump

目前規格說：

1. 若 Wall Clock 向後跳超過 `MAX_VERIFIER_CLOCK_SKEW`
2. 或早於編譯期最小可信值
3. 則清空快取並進入 fail-closed

但**向前跳變**同樣危險，因為它會導致：

1. verifier 突然把原本有效的 `Auth Realm` 視為過期
2. 將仍有效的 credential 誤判為 `Expired`
3. 提前進入 `0x06` 或 `0x05` 大量報錯

也就是說，forward jump 對資料面造成的是「大面積誤拒絕」，
它和 backward jump 一樣需要規格化處置。

#### 問題二：「編譯期最小可信值」會引入 build-dependent behavior

這個設計直覺上合理，但如果它真的被實作成 binary build time 或硬編碼常數，
就會帶來新的分叉：

1. 同版本不同 build time 的節點，最小可信值不同
2. 老二進位與新二進位在同一時鐘異常下可能做出不同決策
3. 這不是控制面資料帶來的差異，而是部署時間帶來的差異

這等於把 verifier 行為的一部分綁到了編譯產物，而不是協議或控制面。
這不夠乾淨。

#### 問題三：`Refresh_Margin` 仍然不是正式公式

你們已經定義了：

1. `MIN_REFRESH_MARGIN = 60s`
2. `MAX_REFRESH_JITTER_RATIO = 10%`

但 `Refresh State Machine` 仍然只寫：

`Expires_At - Refresh_Margin (例如提前 10%)`

這裡至少有三個未封口的點：

1. `Refresh_Margin` 到底是 lifetime 的 10%，還是固定值
2. 若 lifetime 很短，是否取 `max(MIN_REFRESH_MARGIN, 10%)`
3. `10% jitter` 是對整個 lifetime 抖動，還是對 margin 抖動

這些看似小，但會直接決定：

1. verifier 何時開始拉新 realm
2. 多大機率在接近 `Expires_At` 時仍拿不到新配置
3. 群集是否會在同一秒集中刷新

#### 建議的具體修正方向

應把這段正式改成數學化規範，例如：

1. `BaseMargin = max(MIN_REFRESH_MARGIN, floor((Expires_At - Issued_At) * 0.1))`
2. `JitteredMargin = BaseMargin * rand(1 - MAX_REFRESH_JITTER_RATIO, 1 + MAX_REFRESH_JITTER_RATIO)`
3. `RefreshAt = Expires_At - JitteredMargin`

同時補充：

1. `Forward Clock Step > MAX_VERIFIER_CLOCK_SKEW`
   的處置規則
2. 將「編譯期最小可信值」改為更穩定的概念：
   - `last_known_good_wallclock`
   - 或 `persisted_max_seen_time`
   - 或控制面物件的已驗證 `Issued_At`

只要這三點不補，`v16.0` 的 verifier time model 雖然存在，但還不是
真正可互通的 deterministic model。

---

## 2. 高優先級但非阻塞問題

### 2.1 `0x07` 的 route-group taint 還沒有完整的操作語義

`protocol.md` 現在要求 client 在收到 `0x07` 時：

1. 不可盲目 switch node
2. 必須 taint 當前 route-group
3. 壓制高頻重試
4. 提示 operator

方向完全正確，但現在還缺四個實作必須知道的要點：

1. **taint 的作用域**
   - 只 taint `Node_ID`？
   - taint `Route_Group_ID`？
   - 還是 taint 該 signer / CPSK 相關的所有路由？

2. **taint 的 TTL**
   - 是固定 5 分鐘、1 小時，還是直到下一次 control-plane refresh？

3. **taint 的解除條件**
   - 成功拿到新的 `Node Manifest` 就清除？
   - 還是需要連續 N 次成功握手？

4. **與 Session Pool 的關係**
   - 現有 warm sessions 是否立即禁止接新 channel？
   - 還是僅禁止 replenish 新 session？

#### 為什麼這很重要

因為 `0x07` 的本質是「安全事件」，不是單純的連線失敗。
如果 taint 邊界太窄，client 仍然會在有問題的範圍內高頻打轉；
如果 taint 邊界太寬，又可能把局部 verifier 損壞誤放大成整個群集不可用。

#### 建議的具體修正方向

在 `protocol.md` 或 `control_plane.md` 中補一個小節，例如
`Security Incident Suppression Contract`，至少寫死：

1. `0x07` 的最小 taint 單位
2. 預設 TTL
3. taint 清除條件
4. Session Pool 在 taint 狀態下的 admission rules

---

### 2.2 `Failure & Rollover State Machine` 還有一個關鍵 scope 沒有封口

`control_plane.md` 現在定義：

1. `Dial Attempt = (Node_ID, Endpoint, KeyChoice)`
2. timeout / pre-auth AEAD fail / silent drop 時，
   若尚未做過 `Current -> Next` 切換，允許在同 endpoint 上立即重試一次

這裡還殘留一個精確度問題：

`尚未做過一次 Current -> Next 切換`

這個「一次」到底是：

1. 每個 endpoint 一次？
2. 每個 node attempt round 一次？
3. 每個 `Node_ID` 在 TTL 內一次？

目前文句傾向於「同 endpoint 上可立即重試一次」，但因為前面又把
`Dial Attempt` 定義成固定 `KeyChoice` 的單次嘗試，嚴格來說，
`Current -> Next` 已經不是同一個 `Dial Attempt`。

這雖然不是大方向錯誤，但若不封口，實作者仍可能寫出三種不同的 budget model。

#### 建議的具體修正方向

最簡單的做法是新增一個明確旗標：

`RolloverRetryBudget = 1 per (Node_ID, Endpoint) within one Node Attempt Round`

然後把 `Dial Attempt` 改名為更不易誤解的：

`Transport Attempt = one physical connect + handshake with one fixed key choice`

這樣文義才會完全一致。

---

### 2.3 `Credential Not Yet Valid` 的 client 恢復建議仍然略粗

目前 recovery matrix 將：

`Credential Not Yet Valid` -> `GOAWAY 0x06` -> `Client: Switch Node`

這比上一版已經進步很多，但還是略粗，因為這個錯誤可能有兩種完全不同的來源：

1. **Verifier clock drift**
   - 換 node 可能有效

2. **Issuer misconfig / 控制面錯發**
   - 換 node 很可能完全無效，因為所有 node 都拿到同一份 future-dated realm

#### 建議的具體修正方向

可以不新增新的 wire code，但應補一條 client-side policy：

1. 若在同一 `Route_Group` 內連續從多個 `Node_ID` 收到同一類 `0x06`
   且對應同一 `Credential_ID`
2. 則 client 應降低「單點 verifier lag」的置信度
3. 轉而觸發更保守的全域 backoff / operator-visible warning

這樣可以避免把全域 misconfig 當成單點 lag 來無限制換點。

---

## 3. 建議的下一輪收斂順序

若目標是加快迭代，下一輪不應平均修補，而應按下面順序收口：

1. **先補 `Node Manifest Client Operational Contract`**
   - 這會同時穩住 OOB key distribution、session replenish、
     `Epoch Cert` 失敗後的刷新路徑

2. **再修 `CLIENT_AUTH` 小節與 recovery matrix 的錯碼衝突**
   - 這是最直接的 wire-level 分叉點

3. **然後把 verifier time semantics 數學化**
   - forward jump
   - refresh margin formula
   - replace compile-time minimum trusted value

4. **之後補 `0x07` taint contract**
   - 作用域
   - TTL
   - 清除條件
   - session pool admission

5. **最後封口 rollover retry scope**
   - 讓 `Dial Attempt`、`Transport Attempt`、`Node Attempt Round`
     三個概念完全無歧義

---

## 4. 總結

`v16.0` 是明顯前進的一版。上一輪最核心的批評基本都被正面吸收了，
這一點應當被承認。

但現在還不能說規格已經完備。剩下的問題已經不再是「缺少概念」，而是：

1. 控制面兩個核心物件的生命週期不對稱
2. 同一份 `protocol.md` 內仍有規範衝突
3. 時鐘、taint、refresh 這些運營邊界還沒有完全數學化

換句話說，現在的 Chameleon 已經離「可以開始穩定實作」很近，
但還沒有近到可以放鬆對精確性的要求。下一輪應該把重心徹底轉向
`Node Manifest` 的 client contract 與 `protocol.md` 的內部一致性，
而不是再增加新的名詞或新抽象。
