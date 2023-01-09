![user edit](assets/UserEdit.png)  

## 功能  
1. 使用者可以修改自己的帳號、密碼、email。
2. placeholder 自動帶入修改前資訊。
3. 提交按鈕預設 disable，有任一欄位填入資料才能點擊。  
4. `name` 為員工真實姓名，因此只顯示不可更改。  
5. 當送出 API 請求還未處理完成時，按鈕恢復為 disable。  

## 說明  
```js
const accountReg = /^\w{5,12}$/
const emailReg = /^[-\w.]+@([-\w]+\.)+[-\w]{2,4}$/
const nameReg = /.{1,30}/
```

## 手動測試通過項目  
- [x] 所以欄位空白時，送出按鈕 disable。  
- [x] 任一欄位不符合格式，跳出錯誤訊息。  
- [x] submit 處理完成前，送出按鈕 disable。  
