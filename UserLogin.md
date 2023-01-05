![loginpage img](assets/login_page.png)

## 功能  
1. 使用者輸入帳號、密碼登入。  
2. user/admin 共用登入頁面。

## 頁面說明  
由於後端有將 user 及 admin 登入分成兩支 API ，所以我這邊利用 `checkBox` 來讓使用者決定要以哪個身分登入。如果有勾選 `Login as Admin` 則會向 admin 登入 API 發出請求，反之則向 user 登入 API 發出請求。  

登入成功後，會將將後端回傳的 Token 存入 localStorage ，讓後續頁面跳轉時能進行身分驗證。  
