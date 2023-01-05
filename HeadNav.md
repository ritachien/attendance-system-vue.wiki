![HeadNav](assets/HeadNav.png)

## 功能  
1. Navbar，內含登出按鈕、user 頁面切換按鈕。  
2. 當登入成功時，會顯示登出按鈕；登出後則不會顯示。  
3. 以 user 身分登入時，會出現「修改個人資料」及「打卡記錄頁面」按鈕。  

## 說明  
登入狀態及當前使用者由 pinia 進行狀態管理。  
從 stores 取得 `isAuthenticated` 及 `currentUser` 資料，並依取得資料判定狀態後，重新渲染按鈕(及 router-link)。
