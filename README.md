# Multimodal Autism Platform

Multimodal AI-based detection and tracking of autistic behavioral and communication patterns.
Graduation Project – Systems & Biomedical Engineering, Cairo University.

---

## 📌 Overview
Autism Spectrum Disorder (ASD) is a complex neurodevelopmental condition that affects communication, social interaction, and behavior. Traditional diagnosis relies on lengthy clinical assessments and specialist observation, making early intervention difficult.

The **Multimodal Autism Platform** is an AI-powered, web-based system designed to support early, contactless, and objective autism screening. By integrating computer vision, speech analysis, gaze estimation, and socio-emotional cues, it produces clinician-friendly reports to assist in timely ASD assessment. Its outputs support, and do not replace, expert evaluation.

### Objectives
- Enable early autism detection through multimodal AI analysis.
- Provide remote and accessible screening tools for parents and clinicians.
- Generate interpretable reports to support expert validation and intervention planning.
- Combine multiple behavioral and developmental indicators into a unified platform.

---

## ✨ Key Features
- **Stereotypical Behavior Recognition**: MViT-v2 + Detectron2 for action recognition.
- **Graphomotor Skills Analysis**: CNNs, MobileNet, and Sketch-RNN on handwriting/drawing tasks.
- **Audio-Visual Behavior Analysis**: PaliGemma with Whisper & CoNeTTE for multimodal classification.
- **Early Risk Screening**: Ensemble ML applied to Q-CHAT-10 questionnaires.
- **Gaze Estimation & Eye Contact**: Gaze-LLE with DINOv2 for joint attention and mutual gaze.
- **Socio-Emotional Features**: MediaPipe & DeepFace for attention, emotions, blink rate, and head pose.
- **Web platform**: bilingual interface (English & Arabic), modular microservices for the heavy AI models, clinician-friendly PDF reports with quantitative metrics, visualizations, and risk assessments, and dashboards for both parents and clinicians.

---

## ⚙️ Tech Stack
- **Backend**: Python, PyTorch, Django REST Framework
- **Frontend**: Next.js, Tailwind CSS
- **Models**: MViT-v2, PaliGemma, Whisper, CoNeTTE, Gaze-LLE, DINOv2, MediaPipe, DeepFace
- **Deployment**: Containerized microservices for scalable inference

---

## 🗂️ Repository Structure
```
.
├── README.md        Project overview, achievements, media coverage, team
└── assets/
    ├── bbc-4tech-thumbnail.png   Thumbnail for the BBC Arabic 4Tech coverage
    └── team.jpg                  Team photo
```
This repository is an information hub only; see the note below on code and data.

---

## 📌 Impact
- Reduces reliance on lengthy clinical observation.
- Expands accessibility to early autism screening, especially in under-resourced regions.
- Provides objective, multimodal insights that support, but do not replace, expert evaluation.

---

## 🏆 Achievements & Funding  
- 🥇 **Dell Technologies – Envision the Future Competition (2025)**  
   1st place out of 259 projects across 14 countries in the Middle East, Africa & Turkey  
   - [🔗 Official Dell Announcement](https://www.dell.com/en-ae/dt/campaigns/ecs-internet-things/envision-the-future/winners.htm#tab0=0)  
   - [🔗 LinkedIn Post](https://www.linkedin.com/posts/ziyad-el-fayoumy_delltechnologies-envisionthefuture-ai-activity-7368651017564962820--pH6)  

- 💰 **ITIDA Grant – ITAC Graduation Projects Support Program**  
   Officially funded and supported by the Information Technology Industry Development Agency (ITIDA)  
   [🔗 See announcement](https://www.linkedin.com/posts/ziyad-el-fayoumy_itida-itac-graduationabrprojects-activity-7330945809389191168-1Yo6)  

---

## 📰 Media Coverage  

Our project received wide recognition in both Egyptian and international media after winning **1st place** in the Dell Technologies competition.  

### 📄 News Articles
- [اليوم السابع](https://share.google/T358GmN6dTkYOzvLd)  
- [مصراوي](https://www.masrawy.com/news/education-universityeducation/details/2025/9/10/2851441/-%D9%86%D8%A8%D8%AA%D8%A9-%D9%85%D8%B4%D8%B1%D9%88%D8%B9-%D8%B7%D9%84%D8%A7%D8%A8%D9%8A-%D9%8A%D9%81%D9%88%D8%B2-%D8%A8%D8%A7%D9%84%D9%85%D8%B1%D9%83%D8%B2-%D8%A7%D9%84%D8%A3%D9%88%D9%84-%D8%A5%D9%81%D8%B1%D9%8A%D9%82%D9%8A-%D8%A7-%D9%81%D9%8A-%D9%85%D8%B3%D8%A7%D8%A8%D9%82%D8%A9-%D8%AA%D8%B5%D9%88%D8%B1-%D8%A7%D9%84%D9%85%D8%B3%D8%AA%D9%82%D8%A8%D9%84-)  
- [فيتو](https://www.vetogate.com/5487444)  
- [الوطن](https://www.elwatannews.com/news/details/8130312)  
- [الجمهورية](https://algomhuria.gomhuriaonline.com/157913/)  
- [الدستور](https://www.dostor.org/5208816)  
- [مجلة الفصلة](https://www.facebook.com/share/p/1GGkqofHuV/)  
- [الصفحة الثانية من جريدة الأهرام – 22 سبتمبر 2025](https://gate.ahram.org.eg/daily/News/993827.aspx)  
- [مجلة الشباب – الأهرام](https://www.facebook.com/share/1BDe2L32bb/)  

### 🏛️ Official Announcements  
- [صفحة جامعة القاهرة الرسمية على فيسبوك](https://www.facebook.com/share/p/1GNXCyYPTJ/)  
- [وزارة التعليم العالي والبحث العلمي – تهنئة](https://www.facebook.com/100044185308658/posts/pfbid02sCQb4snLJMbTbupbZ9w5na5vx2Lr1p5Apqnz9WsmRRFEHs3TKPEJk7JDPc5wj9h7l/?mibextid=CDWPTG)  
- [قسم الهندسة الحيوية الطبية والمنظومات – جامعة القاهرة (SBME)](https://www.linkedin.com/posts/systems-and-biomedical-engineering-department-cairo-university_biomedicalengineering-systemsengineering-activity-7373103522407587840-merD?utm_source=social_share_send&utm_medium=android_app&rcm=ACoAADlltjYBEcFRugRLr3tsrzwplwl1fHCOMUQ&utm_campaign=copy_link)  

### 📺 TV Program Coverage  
Our project was featured in multiple TV programs, including:  

- **برنامج "الخلاصة" – قناة المحور**  
  [![Watch on YouTube](https://img.youtube.com/vi/FwhOQz8wDzc/0.jpg)](https://youtu.be/FwhOQz8wDzc?feature=shared)  

- **لقاء مع برنامج 4Tech – قناة BBC عربي**  
  [![4Tech Program with BBC Arabic](assets/bbc-4tech-thumbnail.png)](https://www.bbc.com/arabic/bbc_arabic_tv/tv/n12t24w97)


---

## 👥 Team <a name = "team"></a>  

![Team Photo](assets/team.jpg)  

<table>
  <tr>
    <td align="center">
    <a href="https://github.com/AbdulrahmanGhitani" target="_blank">
    <img src="https://avatars.githubusercontent.com/u/114954706?v=4" width="150px;" alt="Abdulrahman Ghitani"/>
    <br />
    <sub><b>Abdulrahman Ghitani</b></sub></a>
    </td>
    
  <td align="center">
    <a href="https://github.com/amg-eng" target="_blank">
    <img src="https://avatars.githubusercontent.com/u/114669748?v=4" width="150px;" alt="Amgad Shaban"/>
    <br />
    <sub><b>Amgad Shaban</b></sub></a>
    </td>
    
  <td align="center">
    <a href="https://github.com/Mahmoudm007" target="_blank">
    <img src="https://avatars.githubusercontent.com/u/120218155?v=4" width="150px;" alt="Mahmoud Abdelaty"/>
    <br />
    <sub><b>Mahmoud Abdelaty</b></sub></a>
    </td>
    
  <td align="center">
    <a href="https://github.com/omarnasser0" target="_blank">
    <img src="https://avatars.githubusercontent.com/u/100535160?v=4" width="150px;" alt="Omar Shaban"/>
    <br />
    <sub><b>Omar Shaban</b></sub></a>
    </td>
    
  <td align="center">
    <a href="https://github.com/Ziyad-HF" target="_blank">
    <img src="https://avatars.githubusercontent.com/u/99608059?v=4" width="150px;" alt="Ziyad El-Fayoumy"/>
    <br />
    <sub><b>Ziyad El-Fayoumy</b></sub></a>
    </td>
  </tr>
</table>

**Supervised by:** Prof. Muhammad Rushdi & Dr. Eman Marzban  

---

## 🚧 Project Status
- ✅ Models trained and validated on multiple datasets.
- ✅ Web platform prototype developed and tested.
- 🔄 Ongoing collaboration with **Kasr Al-Ainy Hospital** for dataset expansion and clinical validation.
- 🔮 Future enhancements: sensory processing analysis, language development modules, and clinician training tools.

---

## 📌 Disclaimer
This repository serves as a public information hub for the graduation project. Due to privacy, ethical, and clinical validation requirements, **datasets and implementation code are not publicly released** at this stage. For that reason there are no installation or usage instructions here.

---

## 📜 License
The project is currently research-only. No open-source license is granted for this repository.

---

## 📬 Contact
Ziyad El-Fayoumy – [LinkedIn](https://www.linkedin.com/in/ziyad-el-fayoumy)
