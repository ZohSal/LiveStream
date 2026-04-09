# Lab 2 – Real-Time Home Monitoring System (Video Streaming)
 
## Partner Roles
 
Since this lab was completed **solo** as I did not have a partner, both the sender and viewer roles were handled on the **same laptop**.
 
| Role | Person | Device |
|------|--------|--------|
| Sender / Camera | Zohaib Salman | Laptop A (this laptop) |
| Viewer | Zohaib Salman | Laptop B (same laptop, browser) |
 
---
 
## Sender IP Address
 
The sender IP address was found using `ipconfig` in Command Prompt.
 
Since both roles ran on the same machine, the stream was accessed via:
**http://127.0.0.1:5000**
 
---
 
## How the Stream Was Started
 
1. Installed required packages on the laptop:
    ```
    pip install opencv-python flask
    ```
 
2. Navigated to the project folder in PowerShell:
    ```
    cd "OneDrive\Desktop\Large Data Transfer Lab"
    ```
 
3. Ran the streaming program:
    ```
    python app.py
    ```
 
4. Flask started and the webcam opened automatically.
 
5. Opened a browser on the same laptop and visited:
    ```
    http://10.211.20.164:5000/
    ```
 
6. The live webcam stream appeared in the browser.
 
---
 
## Could the Viewer Watch the Live Stream?
 
**Yes.** The live stream was successfully viewed in the browser on the same laptop at `http://10.211.20.164:5000/`.
 
Since only one laptop was available, a second device could not be tested over WiFi. However, the Flask server was configured with `host='0.0.0.0'` and `port=5000`, which means any device on the same WiFi network could access the stream by visiting `http://<sender_IP>:5000` in their browser.
 
---
 
## Problems & Fixes
 
| Problem | Fix |
|---------|-----|
| Only one laptop available | Used `http://10.211.20.164:5000/` to view the stream in the browser on the same machine |
| Desktop path not found in CMD | Desktop was under `OneDrive\Desktop` due to OneDrive sync. Used full path with quotes |
 
---
 
## Screenshots
 
### Flask Server Running
![Flask Running](<Laptop A-1.png>)
 
### Live Stream in Browser
![Live stream result](<Laptop B-1.png>)