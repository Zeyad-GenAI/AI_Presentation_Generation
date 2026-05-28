# AI_Presentation_Generation

# 🚀 AI Presentation Generation

> Generate stunning, professional PowerPoint presentations using AI-powered prompts and modern design templates.

[![GitHub repo size](https://img.shields.io/github/repo-size/Zeyad-GenAI/AI_Presentation_Generation)](https://github.com/Zeyad-GenAI/AI_Presentation_Generation)
[![GitHub stars](https://img.shields.io/github/stars/Zeyad-GenAI/AI_Presentation_Generation)](https://github.com/Zeyad-GenAI/AI_Presentation_Generation)
[![GitHub forks](https://img.shields.io/github/forks/Zeyad-GenAI/AI_Presentation_Generation)](https://github.com/Zeyad-GenAI/AI_Presentation_Generation)
[![License](https://img.shields.io/badge/License-MIT-orange.svg)](https://github.com/Zeyad-GenAI/AI_Presentation_Generation/blob/main/LICENSE)
![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![AI](https://img.shields.io/badge/AI-Deep%20Learning-green.svg)

---

## 📖 Table of Contents

- [Overview](#overview)
- [Featured Projects](#featured-projects)
- [Repository Structure](#repository-structure)
- [AI Presentation Workflow](#ai-presentation-workflow)
- [Getting Started](#getting-started)
- [Technology Stack](#technology-stack)
- [Design Guidelines](#design-guidelines)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Author](#author)

---

## 🎯 Overview

**AI Presentation Generation** is a curated collection of production-ready AI prompts designed to automate the creation of professional PowerPoint presentations using state-of-the-art AI tools. This repository demonstrates how to leverage Large Language Models (LLMs), Computer Vision, and RAG (Retrieval-Augmented Generation) systems to generate stunning, visually impressive presentations for various domains.

The repository features **two showcase projects** that demonstrate the capabilities of AI-generated presentations, serving as reference implementations for developers, researchers, and students looking to integrate AI-powered presentation generation into their workflow.

---

## 🏆 Featured Projects

### 🌿 AgroSense — Intelligent Plant Disease Detection

An AI-powered system that detects plant diseases from leaf images and provides smart agricultural guidance through web and mobile applications.

#### Key Performance Metrics

| Metric | Value | Description |
|--------|-------|-------------|
| **Accuracy** | 93.91% | Overall classification accuracy |
| **AUC Score** | 0.9974 | Area Under ROC Curve |
| **F1-Score** | 0.94 | Harmonic mean of precision and recall |
| **Classes Supported** | 38+ | Disease classes across all crops |
| **Supported Crops** | 4 | Banana, Wheat, Cucumber, Beans |

#### System Architecture

```mermaid
graph TD
    A[User Upload Leaf Image] --> B[Image Preprocessing]
    B --> C[CNN Feature Extraction]
    C --> D{Model Selection}
    D --> E[ResNet50]
    D --> F[VGG16]
    D --> G[MobileNetV2]
    E --> H[Disease Classification]
    F --> H
    G --> H
    H --> I[Results & Treatment Recommendations]
    
    J[User Query] --> K[RAG Pipeline]
    K --> L[LangChain]
    L --> M[Llama 3.3 70B]
    M --> N[Agricultural Guidance Chatbot]
    
    O[Multi-language Support] --> P[Arabic]
    O --> Q[English]
```

#### Deep Learning Models Used

| Model | Architecture | Use Case |
|-------|--------------|----------|
| **ResNet50** | Residual Network | High-accuracy classification |
| **VGG16** | Visual Geometry Group | Feature extraction |
| **MobileNetV2** | Efficient Mobile | Lightweight inference |
| **Custom CNN** | Convolutional Neural Network | Disease-specific detection |

#### Training Datasets

| Dataset | Classes | Images | Crop Type |
|---------|--------|--------|-----------|
| PlantVillage | 38 | 162,000+ | Multiple |
| BananaLSD | 4 | 2,537 | Banana |
| Wheat Disease | 4 | 4,383 | Wheat |
| Cucumber Disease | 3 | 3,754 | Cucumber |
| Bean Disease | 3 | 990 | Beans |

#### Key Features

- AI-powered plant disease detection with 93.91% accuracy
- Deep learning image classification using CNN architectures
- RAG-based agricultural chatbot powered by LangChain and Llama 3.3 70B
- Bilingual support for Arabic and English treatment recommendations
- Responsive web application built with Flask
- Cross-platform mobile application support

---

### 🎓 DULMS Bot — University LMS Assistant

Your 24/7 intelligent university assistant that never sleeps. A Telegram bot that monitors the university LMS platform and delivers real-time notifications directly to your device.

#### Features Overview

| Feature | Description | Icon |
|---------|-------------|------|
| **Attendance Tracking** | Automated attendance monitoring and reports | 📋 |
| **Deadline Hunter** | Real-time deadline and assignment notifications | ⏰ |
| **Radar System** | Proactive announcement scanning | 🔍 |
| **24/7 Availability** | Round-the-clock technical assistant | 🤖 |
| **Telegram Integration** | Instant push notifications to your device | 📱 |
| **Free to Use** | No cost, open-source solution | 💚 |

#### How It Works

```mermaid
flowchart LR
    A[Python Script] --> B[Selenium Web Scraper]
    B --> C[GitHub Actions Scheduler]
    C --> D[Telegram Bot API]
    D --> E[User Notifications]
    
    F[Automated Schedule] --> A
    G[GitHub Secrets] --> B
    H[University Credentials] --> B
```

#### Technology Stack

| Tool | Role | Purpose |
|------|------|---------|
| **Python** | Core Language | Backend logic and automation |
| **Selenium** | Web Automation | Scraping university LMS data |
| **GitHub Actions** | CI/CD Pipeline | Scheduled task execution |
| **Telegram Bot API** | Messaging | User notification delivery |

---

## 📂 Repository Structure

```
AI_Presentation_Generation/
│
├── AgroSense/
│   ├── AgroSense_PPT_Prompt.txt          # AI prompt for presentation generation
│   ├── AgroSense_Presentation_Final.pptx # Generated PowerPoint file
│   └── AgroSense_Presentation_Final.pdf   # PDF export of presentation
│
├── DULMS_Bot/
│   ├── DULMS_PPT_Prompt.txt              # AI prompt for presentation generation
│   ├── DULMS Bot.pptx                    # Generated PowerPoint file
│   └── DULMS Bot.pdf                     # PDF export of presentation
│
└── README.md                              # This documentation file
```

---

## 🧠 AI Presentation Workflow

### Complete Generation Pipeline

```mermaid
graph LR
    A[Project Information] --> B[Prompt Engineering]
    B --> C[LLM Processing]
    C --> D[Content Generation]
    D --> E[Design Application]
    E --> F[Visual Refinement]
    F --> G[Final Presentation Output]
    
    H[Style Guidelines] --> B
    I[Visual Assets] --> E
    J[Brand Colors] --> E
```

### Prompt Engineering Components

A well-crafted AI presentation prompt includes the following essential components:

1. **Project Overview** — Define the core purpose, scope, and objectives
2. **Key Features** — List all implemented functionality and capabilities
3. **Design Requirements** — Specify visual style, color scheme, and theme
4. **Slide Structure** — Outline content hierarchy and flow
5. **Technology Stack** — Document technical components and tools used
6. **Performance Metrics** — Include accuracy, benchmarks, and achievements
7. **Target Audience** — Define who the presentation is designed for

---

## 🚀 Getting Started

### Quick Start Guide

1. **Browse the Repository**
   ```bash
   git clone https://github.com/Zeyad-GenAI/AI_Presentation_Generation.git
   cd AI_Presentation_Generation
   ```

2. **Select a Project Prompt**
   ```bash
   # For agricultural AI project
   cat AgroSense/AgroSense_PPT_Prompt.txt
   
   # For university bot project
   cat DULMS_Bot/DULMS_PPT_Prompt.txt
   ```

3. **Customize for Your Project**
   - Replace project details with your information
   - Update technology stack to match your tools
   - Adjust design colors to fit your brand
   - Modify slide structure as needed

4. **Generate Your Presentation**
   - Copy the prompt to your preferred AI tool
   - Review and refine the generated content
   - Export to PowerPoint or PDF format

### Compatible AI Tools

| Tool | Platform | Best For |
|------|----------|----------|
| **ChatGPT** | OpenAI | General purpose, creative prompts |
| **Claude** | Anthropic | Long-form content, technical accuracy |
| **Gamma.app** | Web | Automated presentation generation |
| **Beautiful.ai** | Web | Design templates, smart layouts |
| **Google Slides** | Google | Integration with Google ecosystem |

---

## 💻 Technology Stack

### AgroSense Technology Matrix

| Category | Technologies | Purpose |
|----------|--------------|---------|
| **AI/ML Frameworks** | TensorFlow, Keras, PyTorch | Deep learning model development |
| **Computer Vision** | OpenCV, Scikit-learn | Image processing and analysis |
| **RAG Pipeline** | LangChain, ChromaDB | Retrieval-augmented generation |
| **LLM Integration** | Hugging Face, Groq API | Large language model access |
| **Web Development** | Python, Flask, JavaScript | Web application backend and frontend |
| **Mobile Development** | Flutter/React Native | Cross-platform mobile app |

### DULMS Bot Technology Matrix

| Category | Technologies | Purpose |
|----------|--------------|---------|
| **Programming Language** | Python 3.8+ | Core development language |
| **Web Automation** | Selenium | Browser automation for scraping |
| **CI/CD Pipeline** | GitHub Actions | Scheduled task execution |
| **Messaging API** | Telegram Bot API | User notification delivery |
| **Security** | GitHub Secrets | Credential management |

---

## 🎨 Design Guidelines

### AgroSense Visual Theme

| Element | Color Code | Usage |
|---------|------------|-------|
| **Primary Background** | `#0D2818` | Dark forest green |
| **Secondary Background** | `#000000` | Pure black |
| **Accent Color** | `#00FF88` | Vibrant neon green |
| **Text Primary** | `#FFFFFF` | White for headings |
| **Text Secondary** | `#A0A0A0` | Gray for body text |
| **Design Style** | Glassmorphism | Frosted glass effect UI |

### DULMS Bot Visual Theme

| Element | Color Code | Usage |
|---------|------------|-------|
| **Primary Background** | Gradient Navy Blue | Futuristic gradient |
| **Accent Color** | `#00BFFF` / `#00D1FF` | Neon blue highlights |
| **Text Primary** | `#FFFFFF` | White for main text |
| **Text Secondary** | `#E0E0E0` | Light gray |
| **Design Style** | Modern Minimal | Clean, high-end UI |
| **Language** | Arabic Primary | RTL support |

---

## 🛣️ Roadmap

### Planned Enhancements

- [ ] Add more project examples across different domains
- [ ] Include video demo links for each project
- [ ] Add animated presentation templates
- [ ] Create video tutorials for prompt customization
- [ ] Develop GitHub Action for automated presentation generation
- [ ] Add more design templates for various industries
- [ ] Implement AI-powered slide content suggestions

---

## 🤝 Contributing

Contributions are welcome! If you have a project that demonstrates AI presentation generation, feel free to submit a pull request.

### Contribution Steps

1. Fork the repository
2. Create your feature branch
   ```bash
   git checkout -b feature/AmazingPresentation
   ```
3. Commit your changes
   ```bash
   git commit -m 'Add amazing presentation template'
   ```
4. Push to the branch
   ```bash
   git push origin feature/AmazingPresentation
   ```
5. Open a Pull Request


---

## 👨‍💻 Author

### Zeyad-GenAI

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-Zeyad--GenAI-181717?style=for-the-badge&logo=github)](https://github.com/Zeyad-GenAI)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/zeyad-el-faramawy-900547342)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail)](mailto:zeyadelfaramawy@gmail.com)

</div>

---

<div align="center">

⭐ **Star this repository if you find it useful!** ⭐

📢 **Share it with others who might benefit from AI-powered presentation generation!** 📢

</div>
