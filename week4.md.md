# CSS overflow
overflow: auto;　//預設會自動使用捲軸

overflow:visible;　 //顯示的文字或圖片會直接超出範圍，不使用捲軸。

overflow:hidden;　//自動隱藏超出的文字或圖片。

overflow:scroll;　//自動產生捲軸。

overflow:inherit;　//繼承自父元素的可見性

# CSS float 
用來定義區塊的浮動，可以設定為靠左浮動或靠右浮動，常見用法像是文字繞圖片的特效或是 DIV 區塊排版上使用，在 CSS 設計上任何元素都是可以浮動的，像是 DIV 區塊、span、圖片 ... 等。也許你常常看到這樣的版面配置，淡紫色的部分可以是圖片、影片、或其他你想放的東西，要做出這樣文字內容繞的圖片的效果，就可以使用 CSS float 的語法，此範例用的是 float:left，也就是淡紫色區塊靠左浮動，其他文字則在淡紫色區塊旁邊呈現，當文字量超過淡紫色區塊的高度時，就自動跑到區塊的下方繼續呈現。
![float](https://www.wibibi.com/upload/20140318172220.png)
