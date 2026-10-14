中文 | [English](README.md)

# Hugo NexT 主題啟動器

這是 [Hugo NexT](https://github.com/hugo-next/hugo-theme-next) 的雙語範例站與起始範本，
包含示範文章、選單、資料及設定；主題本身以 Git submodule 固定版本。

## 環境需求

- Git
- Hugo **Extended 0.158.0 以上**。固定版本的主題本身要求 0.146.0 以上，
  但範本使用 Hugo 0.158.0 引入的新語言設定欄位。

儲存庫記錄的主題 pointer 目前對應 Hugo NexT v4.8.3，這是目前最新的穩定版。
截至 2026-10-07，範本亦已使用最新穩定版 Hugo Extended 0.167.0 成功建置。

固定的主題 v4.8.3 仍會因使用 `.Site.Data`、`.Site.LanguageCode`、
`.Language.LanguageName` 及 `.Language.LanguageCode` 而產生棄用警告。
這些警告來自主題上游範本；截至目前確認的最新穩定版仍為 v4.8.3，
因此範本不會複製或修改主題範本。

## 連同主題複製

`.gitmodules` 使用 SSH 網址，因此最直接的方式需要已設定 GitHub SSH key：

```bash
git clone --recurse-submodules https://github.com/iankingh/hugo-theme-next-starter.git
cd hugo-theme-next-starter
```

若先前未取得 submodule：

```bash
git submodule update --init --recursive
```

只使用 HTTPS 時，可先在本機覆寫 submodule 網址：

```bash
git config submodule.themes/hugo-theme-next.url https://github.com/hugo-next/hugo-theme-next.git
git submodule update --init --recursive
```

`startup.sh` 會讀取主題的 `VERSION` 檔，因此必須先完成 submodule 初始化。

## 預覽與建置

```bash
# 在 http://localhost:1414/ 預覽
sh startup.sh

# 不顯示啟動畫面的等效指令
hugo server --port 1414

# 正式建置，輸出至 public/
hugo --minify
```

`public/`、Hugo 產生的 resources 與 lock files 已由 Git 忽略。

## 自訂範本

- `config/_default/hugo.yaml`：網址、標題、語言、輸出格式及 Markdown 設定。
- `config/_default/languages.yaml`：中文與英文語言定義。
- `config/_default/menus*.yaml`：各語言的導覽選單。
- `config/_default/params*.yaml`：NexT 外觀與第三方整合設定。
- `content/`：雙語關於、歸檔、友情連結及功能範例文章。
- `data/flinks/`：各語言的友情連結資料。
- `static/`：直接複製的示範圖片、音訊與其他靜態檔案。
- `themes/hugo-theme-next/`：固定版本的上游主題；站點內容不應放入此目錄。

發布前至少要替換範例 `baseURL`、標題、作者資訊、選單、文章，以及所有已啟用的
第三方服務設定。

### Page bundle 圖片

雙語圖像瀏覽範例共用 `content/post/06-image-viewer/photos/` 中的八張圖片。
使用目前固定版本的主題建置時，Hugo 會把它們發布至
`/demo/image-viewer/photos/`，英文頁面不會另外產生 `/en-us/` 圖片副本。
圖片網址應指向這個共用目錄。檢查建置結果時，除了 `src` 也需驗證
`data-src`：主題為了延遲載入，會在 `src` 放置占位圖片。

## 部署與自動化

本儲存庫**沒有網站建置或 GitHub Pages 部署工作流程**。執行
`hugo --minify` 後，可將 `public/` 靜態檔交由自行選擇的託管服務發布。

唯一的工作流程 `.github/workflows/sync-2-gitee.yml` 只會在正式的
`hugo-next/hugo-theme-next-starter` 儲存庫 `main` 分支收到 push 時執行，再將
寫死的上游來源鏡像到指定的 Gitee 儲存庫。工作本身明確限制在該儲存庫，
因此 fork 無法透過此工作流程使用自己的 `GITEE_RSA_PRIVATE_KEY` secret；
Pull Request 也不會觸發它。此工作流程需要該 secret，且不會建置或部署範例
網站。鏡像 action 固定於經確認的上游 v1.3.1 commit。Fork 若不擁有該鏡像，
應檢查或停用此工作流程。

範例訂閱連結使用 `/rss.xml`。WeChat QR 圖片屬於站點專屬內容；新增自己的圖片前，
範本不會啟用該連結。

## 更新主題

submodule 設定追蹤上游主題的 `main`：

```bash
git submodule update --remote themes/hugo-theme-next
hugo --minify
git add themes/hugo-theme-next
```

提交新的 pointer 前，請先檢查主題版本說明與建置結果。

## 相關儲存庫

- `hugo-next/hugo-theme-next`：本範本使用的上游主題。
- `iankingh/blog`：使用相同主題、但獨立客製化的實際部落格。
- `iankingh/iankingh.github.io`：導向該部落格的轉址頁。
- `iankingh/iankingh`：GitHub 個人檔案 README，不參與本站建置。

## 授權

請參閱 [LICENSE](LICENSE)。
