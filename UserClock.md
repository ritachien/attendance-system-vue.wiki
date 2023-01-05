![clock in](assets/UserClock.png)

## 使用元件  
1. [ClockRecord](https://github.com/ritachien/attendance-system-vue/wiki/ClockRecord)  
2. [GoogleMap](https://github.com/ritachien/attendance-system-vue/wiki/GoogleMap)  
   
## 說明  
為兩個子元件的溝通橋樑，由父層元件定義 methods 跟狀態，同步更新兩個子元件的內容。  

## 功能  
此畫面為 user 登入後的預設畫面，除了顯示當天的打卡記錄外，也顯示目前定位位置。  
1. 定義取得定位的 function，傳遞給 ClockRecord 按鈕使用。  
2. 當 ClockRecord 定位按鈕被點選時，重新取得訂位並計算距離，並將定位值傳給 GoogleMap 重新渲染。  
3. 依照計算後的距離決定是否可以進行 GPS 打卡，由 ClockRecord 顯示相關的狀態按鈕。  
