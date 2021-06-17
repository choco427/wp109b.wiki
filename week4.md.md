# CSS overflow
overflow: auto;　//預設會自動使用捲軸

overflow:visible;　 //顯示的文字或圖片會直接超出範圍，不使用捲軸。

overflow:hidden;　//自動隱藏超出的文字或圖片。

overflow:scroll;　//自動產生捲軸。

overflow:inherit;　//繼承自父元素的可見性

# CSS float 
用來定義區塊的浮動，可以設定為靠左浮動或靠右浮動，常見用法像是文字繞圖片的特效或是 DIV 區塊排版上使用，在 CSS 設計上任何元素都是可以浮動的，像是 DIV 區塊、span、圖片 ... 等。也許你常常看到這樣的版面配置，淡紫色的部分可以是圖片、影片、或其他你想放的東西，要做出這樣文字內容繞的圖片的效果，就可以使用 CSS float 的語法，此範例用的是 float:left，也就是淡紫色區塊靠左浮動，其他文字則在淡紫色區塊旁邊呈現，當文字量超過淡紫色區塊的高度時，就自動跑到區塊的下方繼續呈現。

![float](https://www.wibibi.com/upload/20140318172220.png)


# CSS Pseudo-classes
在特殊狀態下被選取的話，會作為關鍵字被加到選擇器裡面。例如 :hover (en-US) 會讓用戶的滑鼠停在某個元素的時候，套用指定選擇器的樣式。

虛擬類別與 pseudo-elements (en-US) 能讓你不只能給文件樹（document tree）本身的相關內容套用樣式，還能給諸如瀏覽歷史（:visited (en-US)）、內容的狀態（:checked (en-US)）、還有滑鼠的位置（像 :hover (en-US) 就能讓偵測滑鼠是否在元件上）之類的外部相關因素套用樣式。
基本虛擬類別的目錄
:active (en-US)     :any (en-US)       :checked (en-US)       :default (en-US):dir() (en-US)

:disabled (en-US)   :empty (en-US)     :enabled (en-US)       :first (en-US)

:first-child        :first-of-type     :fullscreen (en-US)    :focus (en-US)

:hover (en-US)  :indeterminate (en-US) :in-range (en-US)      :invalid (en-US)

:lang()         :last-child (en-US)    :last-of-type (en-US)  :left (en-US)

:link (en-US)   :not() (en-US)         :nth-child() (en-US)   :nth-last-child() (en-US)

:nth-last-of-type() (en-US)            :nth-of-type() (en-US) :only-child (en-US)

:only-of-type (en-US)                  :optional (en-US)      :out-of-range (en-US)

:read-only (en-US)                     :read-write (en-US)    :required (en-US)

:right (en-US)      :root (en-US)      :scope (en-US)         :target

:valid (en-US)      :visited (en-US)


