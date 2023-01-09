![loginpage img](assets/login_page.png)

## 功能  
1. 使用者輸入帳號、密碼登入。  
2. user/admin 共用登入頁面。

## 頁面說明  
由於後端有將 user 及 admin 登入分成兩支 API ，所以我這邊利用 `checkBox` 來讓使用者決定要以哪個身分登入。如果有勾選 `Login as Admin` 則會向 admin 登入 API 發出請求，反之則向 user 登入 API 發出請求。使用錯誤的身分登入，會顯示「帳號不存在」。  

登入成功後，會將將後端回傳的 Token 存入 localStorage ，讓後續頁面跳轉時能進行身分驗證。  

## 手動測試通過項目  
### Admin
- [x] 未勾選 `login ad admin` 選項進行登入，提示「帳號不存在」。  
- [x] admin 不累計連續錯誤次數(因目前僅一位 admin，其他人沒有權限幫他解鎖)。

### User
- [x] 勾選 `login ad admin` 選項進行登入，提示「帳號不存在」。  
- [x] 輸入錯誤密碼登入，提示目前累計連續錯誤次數。  
- [x] 密碼連續錯誤 5 次，user 帳戶上鎖。  
- [x] 帳戶上鎖前輸入正確密碼，累計連續錯誤次數歸零。
