## Introduction 
**‘내 손안의 장보기’** is an application that helps reasonable shopping by comparing prices in offline and online markets. <br/><br/>
Briefly, if you take a picture of an item you want to compare prices offline, You can find the product by recognizing the product and price tag from the image you shot. It's a way to compare the lowest price in the online market with the offline price list. <br/><br/>

## Motivation & Objective
Unlike in the past, there are tens of thousands of online markets in addition to numerous offline markets. In the offline market, the price of goods varies widely from market brand to market, and the online market is also the same.<br/><br/>
In this situation, even though it is sometimes the same brand, online prices may be higher than offline prices or vice versa. In this case, for reasonable consumption of consumers, we considered comparing the price of goods in the offline market with online. <br/><br/>
**Therefore, ‘내 손안의 장보기’ helps consumers make reasonable choices even in offline markets.**
<br/><br/>


## Key Features & Technology
### (1) Key Features
* **If you take a barcode or image with a camera, you can check the information of the online shopping mall about the product.**
* **Searching history, Check product information etc.**<br/>

### (2) Technology
* **Barcode scan**<br/>
Using zxing library, you can extract barcode numbers from photos taken with the camera.

* **Web Crawling**<br/>
(1) Web crawling by barcode number to find out the name of the product.<br/>
(2) Web crawling by product name to find out the lowest price among other shopping malls.<br/>

* **OCR**<br/>
Recognizing English sentences using Python's tesseract (information on products)<br/>

* **Image Recognition**<br/>
If you take a picture of a product with a camera, you can check what product it is.<br/>