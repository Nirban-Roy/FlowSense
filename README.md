<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:005c97,100:36d1dc&height=180&section=header&text=FlowSense&fontColor=ffffff&fontSize=42&fontAlignY=35&desc=Ultrasonic%20flow%20monitoring%20dashboard&descAlignY=58" alt="FlowSense" />

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![MQTT](https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white) ![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)

**[🚀 Live demo](https://nirban-roy.github.io/FlowSense-Ultrasonic-Flow-Monitoring/)**

</div>

A browser dashboard for ultrasonic time-of-flight flow measurement.

## ✨ Features

| | |
|---|---|
| 💧 **Live values** | Flow rate, velocity and time of flight |
| 📐 **Sensor setup** | Set the sensor angle and pipe diameter |
| 📈 **Charts and statistics** | Trends with alerts |
| 🎮 **Demo mode** | Try it without hardware |
| 📥 **Reports** | Download data for a chosen period |

## 🔄 How it works

```mermaid
flowchart LR
    A(["Ultrasonic sensors"]):::input --> B["MQTT"]:::process
    B --> C["Time of flight to flow"]:::process
    C --> D[/"Charts and reports"/]:::output
    classDef input fill:#1D4ED8,stroke:#0B2A6F,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef process fill:#6D28D9,stroke:#3B0F7A,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef data fill:#047857,stroke:#023D2C,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef output fill:#B45309,stroke:#5C2A04,color:#FFFFFF,stroke-width:2px,font-weight:bold
```

## ▶️ Run it

```bash
git clone https://github.com/Nirban-Roy/FlowSense-Ultrasonic-Flow-Monitoring.git
```

Then open `index.html` in a web browser.

## 🗂️ Directory structure

```text
FlowSense-Ultrasonic-Flow-Monitoring/
├── IEMA trademark logo.jpg
├── index.html
└── water.html
```

<div align="center">

Made by **[Nirban Roy](http://www.nirbanroy.com)**

</div>
