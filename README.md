<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Guilherme%20Teixeira&fontSize=52&fontColor=ffffff&fontAlignY=36&desc=Full%20Stack%20%E2%80%A2%20Mobile%20%E2%80%A2%20IoT%20Engineer&descSize=18&descAlignY=58&animation=fadeIn" width="100%" alt="Guilherme Teixeira" />
</p>

<p align="center">
  <a href="https://github.com/Teixeiraass">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=4FC3F7&center=true&vCenter=true&width=640&lines=Building+APIs+in+Go+that+scale;Shipping+Flutter+apps+to+iOS+%26+Android;Connecting+embedded+devices+to+the+cloud;Turning+data+into+products+with+AI" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/guilherme-teixeira-aa35bb1ba/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:guist2017@hotmail.com"><img src="https://img.shields.io/badge/Email-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white" alt="Email" /></a>
  <a href="https://www.instagram.com/guiguisantost/"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" /></a>
  <img src="https://komarev.com/ghpvc/?username=Teixeiraass&style=for-the-badge&color=2c5364&label=PROFILE+VIEWS" alt="Profile views" />
</p>

---

## 👨‍💻 About me

```go
type Engineer struct {
    Name     string
    Role     string
    Focus    []string
    Shipping []string
    Motto    string
}

var me = Engineer{
    Name:     "Guilherme Teixeira",
    Role:     "Full Stack Developer · B.Sc. in Computer Science",
    Focus:    []string{"Backend in Go", "Flutter mobile", "IoT & embedded systems", "Data & AI"},
    Shipping: []string{"REST & real-time APIs", "Cross-platform apps", "Connected devices", "Data pipelines"},
    Motto:    "Never says no to a challenge 👊",
}
```

I build products end to end: from the **firmware on a microcontroller board** to the **Go API in the cloud** and the **Flutter app in your pocket**. I care about software that is fast, secure and actually tested: unit, integration and end-to-end, with coverage and mutation testing to prove it.

---

## 🚀 Featured projects

<table>
  <tr>
    <td colspan="2" valign="top">
      <h3>🌱 Ground Guard</h3>
      <p>Smart garden platform: soil sensors and an irrigation controller (microcontroller boards) talk to a Go API over MQTT, and a Flutter app monitors and waters the garden from anywhere.</p>
      <ul>
        <li>Soil health score, live telemetry and sensor map</li>
        <li>Signed over-the-air firmware updates with automatic rollback</li>
        <li>Rate limiting, per-device MQTT ACLs, full test pyramid with E2E</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" />
        <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" />
        <img src="https://img.shields.io/badge/Microcontrollers-E7352C?style=flat-square&logo=arduino&logoColor=white" />
        <img src="https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white" />
        <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
      </p>
      <a href="https://github.com/Teixeiraass/Ground_Guard_BE">API</a> ·
      <a href="https://github.com/Teixeiraass/Ground_Guard_Flutter_New">App</a> ·
      <a href="https://github.com/Teixeiraass/Ground-Guard-Arduino">Firmware</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📈 TokThreads</h3>
      <p>Market intelligence SaaS for TikTok Shop: a Go API that collects, enriches and analyzes products, creators and stores to show what is selling and why, with plans, billing and a referral program on top.</p>
      <ul>
        <li>Automated data collection pipelines with headless browsers, queues and scheduled jobs</li>
        <li>Historical metrics, trend tracking and AI-assisted insights</li>
        <li>Subscriptions with recurring billing, referral coupons, commissions and a wallet</li>
        <li>Unit, integration and end-to-end tests with 90%+ coverage on the critical packages</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" />
        <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
      </p>
      <sub>🔒 Private / company project</sub>
    </td>
    <td width="50%" valign="top">
      <h3>🧭 Dexter</h3>
      <p>Analytics and field-operations suite: web dashboards for managers and a mobile app for teams on the move.</p>
      <ul>
        <li>Angular dashboards and route management</li>
        <li>PHP API and Flutter mobile app</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white" />
        <img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" />
        <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" />
        <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
      </p>
      <sub>🔒 Private / company project</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3>🛴 LetsGo</h3>
      <p>Micromobility platform for shared e-scooters: a back-office web app and a PHP API that run day-to-day operations of the fleet, stations, riders and the field team across multiple cities.</p>
      <ul>
        <li>Trip heatmaps by origin and destination, plus a top-stations ranking over Google Maps</li>
        <li>Operations BI dashboard: trips, plans, vouchers and sales by promoter</li>
        <li>Scheduled and recurring push campaigns with audience targeting by city and age</li>
        <li>Fleet, station and field-team management with location history</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" />
        <img src="https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white" />
        <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
      </p>
      <sub>🔒 Private / company project</sub>
    </td>
  </tr>
</table>

---

## 🛠️ Tech stack

**Languages**
<p>
  <img src="https://skillicons.dev/icons?i=go,dart,ts,js,java,php,cpp&perline=9" />
</p>

**Frontend & Mobile**
<p>
  <img src="https://skillicons.dev/icons?i=angular,tailwind,flutter,html,css&perline=9" />
</p>

**Backend, Data & Cloud**
<p>
  <img src="https://skillicons.dev/icons?i=nodejs,spring,postgres,mysql,firebase,docker,linux,github&perline=9" />
</p>

**IoT**
<p>
  <img src="https://skillicons.dev/icons?i=arduino&perline=9" />
  <br/>
  <img src="https://img.shields.io/badge/Microcontrollers-E7352C?style=for-the-badge&logo=arduino&logoColor=white" />
  <img src="https://img.shields.io/badge/Embedded_C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" />
  <img src="https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white" />
  <img src="https://img.shields.io/badge/Mosquitto-3C5280?style=for-the-badge&logo=eclipsemosquitto&logoColor=white" />
  <img src="https://img.shields.io/badge/PlatformIO-F5822A?style=for-the-badge&logo=platformio&logoColor=white" />
</p>

---

## 📊 GitHub stats

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=Teixeiraass&show_icons=true&include_all_commits=true&count_private=true&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="GitHub stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Teixeiraass&layout=compact&langs_count=8&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="Top languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Teixeiraass&theme=tokyonight&hide_border=true&background=0D1117" alt="GitHub streak" />
</p>

<p align="center">
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=Teixeiraass&theme=tokyo-night&hide_border=true&bg_color=0d1117&area=true" alt="Contribution graph" />
</p>

---

## 🔭 Right now

- 🌱 Taking **Ground Guard** to production: signed OTA updates, secure MQTT and a full test pyramid
- 📈 Building data pipelines, billing and AI features for **TokThreads**
- 🛴 Building operations, analytics and engagement features for **LetsGo**
- 🧠 Going deeper into **distributed systems in Go** and **AI integrations**
- 📱 Shipping polished **Flutter** experiences for iOS and Android

<p align="center"><i>"Coding a little bit of everything, failing a lot, learning even more." 🚀</i></p>

<!-- Footer -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" width="100%" />
</p>
