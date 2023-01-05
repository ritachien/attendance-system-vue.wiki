![user record](assets/ClockRecord.png)  

## 功能  
1. 顯示打卡記錄日期(含早上 5 點換日判斷)  
2. 向後端取得打卡記錄，並顯示在畫面上。
3. 按鈕依定位是否允許打卡進行切換。  
4. 按鈕內文字則依照出勤狀態做變化，如果已滿 8 小時會顯示「可以下班囉~」提示。  

## Props  
1. getPosition()  
   一個重新取得定位的 function，因為 google map 是另外一個元件，這個 method 由兩個元件共用，所以用 props 方式傳入。  
2. isAllowed  
   由於判斷是否可以打卡的 function 在父層元件，因此將值用 props 方式傳入，用以判斷要顯示的是「定位」還是「打卡」按鈕。  
