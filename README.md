# 卷積影像修圖程式

教學用的網頁版影像處理工具，用瀏覽器開啟即可使用，不需安裝。

使用網址：https://cyztriangle.github.io/convolution-image-editor/

## 功能

- 卷積核 3×3 至 11×11，內建常用濾波器，也可自行輸入係數
- 方框或圓圈圈選，局部修圖
- 貼圖與文字，可指定座標或拖曳
- 旋轉、縮放、鏡射、RGB 色彩、直方圖均衡化
- 處理紀錄：可附在輸出圖片下方，或存成 .txt
- 同步產生對應的 Python（OpenCV）程式碼

圖片只在使用者的瀏覽器中處理，不會上傳到伺服器。

## 執行產生的 Python 程式碼

```
pip install opencv-python numpy pillow
python image_process.py
```
