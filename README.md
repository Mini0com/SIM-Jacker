# SIMJacker – S@T Browser Vulnerability

**SIMJacker** is a SIM-based attack technique publicly disclosed in 2019 that exploits insufficiently protected S@T Browser functionality on vulnerable SIM cards. It allows specially formatted OTA (Over-The-Air) binary SMS messages to deliver instructions to the SIM card, which can then trigger SIM Toolkit (STK) commands on the connected mobile device.

### How It Works

SIMJacker exploits the **SIM Toolkit (STK)** and **S@T Browser (SIMalliance Toolbox Browser)** technology present on affected SIM cards.

An attacker sends a specially formatted binary SMS containing S@T Browser instructions to the target mobile device.

The SIM processes these instructions and can trigger proactive STK commands on the handset without requiring explicit user interaction. The requested information can then be returned through another binary SMS to a designated recipient.

### STK Commands & Payloads

**PROVIDE LOCAL INFORMATION** – Retrieves mobile network and device information, including Location Area Code (LAC), Cell Identity (Cell ID), Mobile Country Code (MCC), Mobile Network Code (MNC), and other available information.

**GET IMEI** – Retrieves the device's International Mobile Equipment Identity.

**GET INKEY** – Requests a character or key input from the user.

**DISPLAY TEXT** – Displays a specified message directly on the mobile device screen.

**LAUNCH BROWSER** – Requests the mobile device to launch its built-in browser and open a specified URL.

**SET UP CALL** – Initiates a call through the mobile device.

**SEND USSD** – Executes a USSD request through the mobile network.

**SEND SHORT MESSAGE** – Instructs the mobile device to send an SMS using predefined message content.

**UI LANGUAGE** – Retrieves the device's user interface language.

**CELL TECHNOLOGY** – Retrieves information about the current mobile network technology, such as GSM, UMTS, or LTE.

### EVILPDU SMS & Binary SMS Analysis

The demonstration also introduces **EVILPDU SMS**, exploring binary SMS communication in PDU format, receiving SIM-generated responses, and decoding the returned data into readable information.

Additional analysis is performed using **SnoopSnitch** to examine binary SMS traffic associated with the demonstration.

### 0-Click SIM Exploitation

One of the most significant characteristics of SIMJacker is its ability to perform certain operations without requiring the subscriber to click a link, open a message, or interact with the phone. The subscriber may receive no visible notification of the activity.

### Video Demonstrations

**SIMJacker – First Video(POC)**

https://www.youtube.com/watch?v=IpgypEw1bkw&t=2s

**SIMJacker – S@T Provide Location Information & STK Demonstration (POC)**

https://www.youtube.com/watch?v=bjJXB9Z5Ddw

### Contact Information

**Telegram:** Mini0com

**Email:** mini0com.x@gmail.com
![image alt](https://github.com/Mini0com/SIM-Jacker/blob/6a4ea2da2d1c5cde13c855e08ca2650f10426632/Screenshot%20from%202026-12-15%2019-59-45.jpg)
![image alt](https://github.com/Mini0com/SIM-Jacker/blob/6a4ea2da2d1c5cde13c855e08ca2650f10426632/Screenshot%20from%202026-12-10%2012-13-44(1).jpg)
![image alt](https://github.com/Mini0com/SIM-Jacker/blob/a5df308ab0473d8e132b1db537c09dc425a22d91/Screenshot%20from%202025-07-09%2022-18-54.png)
![image alt](https://github.com/Mini0com/SIM-Jacker/blob/a5df308ab0473d8e132b1db537c09dc425a22d91/Screenshot%20from%202025-07-09%2022-19-42.png)
