## About the Appendix

In this appendix, I will introduce and teach you some key points for finishing the interesting IoT project. Don't be afraid when you encounter problems, because there are so many solutions buried in the Internet waiting for your visit. If you are overwhelmed while reading so much data search from the Internet, you can just take a rest and restart later. For me, I like to watch animation while taking a rest. 

> "Life is like a box of chocolates. You never know what you're gonna get."

![](https://i.imgur.com/wkomiWx.jpg)

## How to send flex message with FLEX MESSAGE SIMULATOR?

### FLEX MESSAGE SIMULATOR

You can use [FLEX MESSAGE SIMULATOR](https://developers.line.biz/flex-simulator/?status=success) to create your own flex message template. 

Let's follow the steps:

1. Click the link above, then go to the website. You may need to log in to your Line account before using it.
![](https://i.imgur.com/er10trE.png)
![](https://i.imgur.com/StaoTOI.png)
![](https://i.imgur.com/QnfMYxI.png)

2. Click on the component you want to configure. If you are familiar with the CSS flexbox, it may be quilt easier for you to use it.  
![](https://i.imgur.com/f4zkUEC.png)

3. After finishing the design of the flex message template, you can click "View as JSON" and store it for future use.
![](https://i.imgur.com/Jkqei7h.png)

### Reference

https://developers.line.biz/en/docs/messaging-api/using-flex-messages/

https://developers.line.biz/flex-simulator/

## How to send local image with Line Bot?

### Image Sending Restriction

While using Line Messaging API to send images, the image  URLs must use HTTPS over TLS 1.2 or later. If you don't follow the rule, the sending process won't be completed.

![](https://i.imgur.com/rCGykHA.png)


So, we need to use Ngrok to make the image we want to send follow the rule with HTTPS. 

![](https://i.imgur.com/RGH8b8o.png)

Let's follow two simple steps:

1. Change Directory to where the Ngrok file exists and run this in CMD:
```
./ngrok http "your image directory"
```
2. Result: Your local folder will be forwarded to the Internet

![](https://i.imgur.com/aPIqXEZ.png)
( **localhost:80** will change to your folder directory )

### Reference

https://ngrok.com/docs

https://developers.line.biz/en/docs/messaging-api/message-types/#image-messages

## Where to get the required components?

### Physical Store

大洋國際電子材料有限公司
地址： 320桃園市中壢區中平路59號
電話： 03-4252593
<iframe src="https://www.google.com/maps/embed?pb=!1m14!1m8!1m3!1d14469.328177399053!2d121.224617!3d24.9548151!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x9e026ed864b010da!2z5aSn5rSL5ZyL6Zqb6Zu75a2Q5p2Q5paZ5pyJ6ZmQ5YWs5Y-4!5e0!3m2!1szh-TW!2stw!4v1641677400102!5m2!1szh-TW!2stw" width="600" height="450" style="border:0;" allowfullscreen="" loading="lazy"></iframe>

### Web Store

[TAIWANIOT](https://www.taiwaniot.com.tw/)

![](https://i.imgur.com/ioTe3Vn.png)

[AMAZON](https://www.amazon.com/)

![](https://i.imgur.com/eSQ369Y.png)

[SHOPEE](https://shopee.tw/)

![](https://i.imgur.com/oH0sdPO.png)

[RUTEN](https://www.ruten.com.tw/)

![](https://i.imgur.com/JpRICIo.png)

other...

### Reference

https://goo.gl/maps/evT8tWF7uzT12ZCJ8

https://www.taiwaniot.com.tw/

https://www.amazon.com/

https://shopee.tw/

https://www.ruten.com.tw/

## How to draw the circuit diagram?

### Tinkercad
[Tinkercad](https://www.tinkercad.com/) is a free, easy-to-use web app that equips the next generation of designers and engineers with the foundational skills for innovation: 3D design, electronics, and coding!

![](https://i.imgur.com/86Qbz6G.jpg)

One problem will happen when you use Tinkercad to draw circuits diagram. Tinkercad doesn't provide Raspberry Pi as its drawable component. So, if you want to place Raspberry Pi in your circuit diagram, you need to find a tool or platform that supports Raspberry Pi.

![](https://i.imgur.com/BkAeP38.png)

### Fritzing

[Fritzing](https://fritzing.org/) is an open-source hardware initiative that makes electronics accessible as a creative material for anyone. We offer a software tool, a community website and services in the spirit of Processing and Arduino, fostering a creative ecosystem that allows users to document their prototypes, share them with others, teach electronics in a classroom, and layout and manufacture professional PCBs.

![](https://i.imgur.com/u2z13Uv.png)

You can't download Fritzing Application on their website without pay. Then you can download it from other websites, but I can't tell you where to download it because this may cause legal problems.

The first time you open the application, the window you will see just like the following picture. Then search the Raspberry Pi components, and you could find so many kinds of them. We choose **Raspberry Pi B+** from them. 

![](https://i.imgur.com/NeIyJLi.png)

Click and drag **Raspberry Pi B+** to the main blank area, you can start to draw your circuit diagram smoothly.

![](https://i.imgur.com/Li8jlbC.png)

### Reference

https://www.tinkercad.com/

https://fritzing.org/

https://github.com/adafruit/Fritzing-Library

https://blog.cavedu.com/2013/09/21/%E5%9C%A8fritzing%E6%96%B0%E5%A2%9Eraspberry-pi%E6%A8%A1%E7%B5%84/

## Other useful tools while developing your own IoT project

### [Google Codelabs](https://colab.research.google.com/notebooks/welcome.ipynb?hl=en-US#scrollTo=5fCEDCU_qrC0)
![](https://i.imgur.com/6UJPE4q.png)

What is Colab?

Colab, or "Colaboratory", allows you to write and execute Python in your browser, with:

* Zero configuration required
* Free access to GPUs
* Easy sharing

Whether you're a student, a data scientist or an AI researcher, Colab can make your work easier. Watch Introduction to Colab to learn more, or just get started below!

While training the image classification model, you can use GPUs from google codelabs to accelerate the computation. 

### [Microsoft Visual Studio Code](https://code.visualstudio.com/)

Visual Studio Code is a lightweight but powerful source code editor which runs on your desktop and is available for Windows, macOS and Linux. It comes with built-in support for JavaScript, TypeScript and Node.js and has a rich ecosystem of extensions for other languages (such as C++, C#, Java, Python, PHP, Go) and runtimes (such as .NET and Unity).

![](https://i.imgur.com/4lg88E7.jpg)

The Raspbian OS built-in code editors like Geany or Thonny is not convenient while coding for a long time. You can download Microsoft Visual Studio Code as your code editor, then copy and paste the code to Raspberry Pi.

### [Jupyter Notebook](https://jupyter.org/)

The Jupyter Notebook is the original web application for creating and sharing computational documents. It offers a simple, streamlined, document-centric experience.

![](https://i.imgur.com/A1WyRkh.png)

The best characteristic of Jupyter Notebook is that it allows running the code section separately. This may be helpful while debugging

### [SocketXP](https://www.socketxp.com/)

What is SocketXP?

SocketXP is a cloud based IoT Device Management and Remote Access Platform that empowers you to remotely connect, login, configure, debug, upgrade, track, monitor and manage millions of IoT, IIoT devices or Raspberry Pi or any Linux machines installed in your customer's local network behind NAT router and firewall.

![](https://i.imgur.com/ixRb6Pe.png)

Note that we need a webhook to start our Line Bot, then you can use SocketXP as a webhook and take the place of ngrok.

### Reference

https://colab.research.google.com/notebooks/welcome.ipynb?hl=en-US#scrollTo=5fCEDCU_qrC0

https://code.visualstudio.com/

https://jupyter.org/

https://www.socketxp.com/