# 🥜 PeanutGuard AI | Intelligent Pest Detection for Peanut Farming

<p align="center">
  <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black" /> 
  <img src="https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/AI-Google%20Gemini%202.5%20Flash-4285F4?logo=google&logoColor=white" />
  <img src="https://img.shields.io/badge/Supabase-Backend-3FCF8E?logo=supabase&logoColor=white" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white" />
  <img src="https://img.shields.io/badge/Vite-5.4-646CFF?logo=vite&logoColor=white" />
</p>
  
<p align="center">
  <strong>Project Domain:</strong> Artificial Intelligence | Smart Agriculture | Computer Vision<br/>
  <strong>Programming Languages:</strong> TypeScript, JavaScript, SQL<br/>
  <strong>Frontend:</strong> React 18, Vite, Tailwind CSS, shadcn/ui, Radix UI<br/>
  <strong>Backend & Database:</strong> Supabase, PostgreSQL, Deno Edge Functions<br/>
  <strong>AI Technology:</strong> Google Gemini 2.5 Flash, Lovable AI Gateway, Multimodal AI<br/>
  <strong>Techniques:</strong> Image Upload, Image Analysis, Insect Identification, Damage Symptom Analysis, AI-Based Classification<br/>
  <strong>Methods:</strong> Base64 Image Encoding, Prompt Engineering, JSON Response Parsing, API Integration, Database Storage<br/>
  <strong>Development Tools:</strong> Visual Studio Code, Git, GitHub, Lovable
</p>

---

## 📌 1. About This Project

**PeanutGuard AI** is an AI-powered pest detection and damage analysis application designed specifically for peanut farming.

Agriculture is affected by different types of pests that damage crops and reduce productivity. Traditional pest identification often depends on manual inspection, which can be time-consuming and may delay pest management decisions.

This project provides a digital solution that allows users to upload images of peanut plants and analyze them using a multimodal AI model.

The application supports three types of analysis:

1. **Insect Identification** – Identifies visible insects and pests on peanut plants.
2. **Damage Symptom Analysis** – Analyzes visible crop damage, even when the pest itself is not present in the image.
3. **Comprehensive Analysis** – Examines both visible pests and damage symptoms.

The system provides a detection result containing pest information, damage details, confidence score, severity level, analysis description, and recommendations.

It also stores detection records and uploaded images using Supabase services.

## 🎯 2. Problem Statement

Peanut crops can be affected by various pests, including aphids, thrips, jassids, caterpillars, white grubs, and termites.

Identifying these pests at an early stage is important for protecting crop health and reducing agricultural losses.

However, manual inspection can be difficult, especially when farmers need to examine large areas of farmland.

The objective of this project is to develop an intelligent pest detection application that analyzes peanut crop images, identifies visible pests and damage symptoms, and provides useful recommendations to support agricultural pest management.

## 🎯 3. Project Objectives

- Develop an easy-to-use pest detection application for peanut farming.
- Allow users to upload crop images for AI-based analysis.
- Identify visible insects and common peanut crop pests.
- Analyze damage symptoms such as holes, discoloration, curling, and wilting.
- Provide comprehensive analysis of pests and crop damage.
- Display confidence scores and severity levels.
- Generate recommendations for integrated pest management. 
- Maintain a history of previously analyzed images.
- Store detection information in a cloud database.
- Provide technical and research documentation through the application.

## 🌱 4. Key Features

### 4.1 Home Page

The home page introduces the PeanutGuard AI application and explains its purpose.

Features: 

- Project introduction
- AI-based pest management overview
- Application highlights
- Navigation to different sections
- Start Detection option
- Learn More option

### 4.2 Image Upload

Users can upload images of peanut plants through:

- Drag-and-drop functionality
- File selection interface

The application reads the selected image using the browser's FileReader API and generates an image preview.

The user can remove the selected image and choose another image before analysis.

### 4.3 Insect Identification

This feature focuses on identifying visible insects and pests present in peanut crop images.

The application analyzes possible pests such as:

- Aphids
- Thrips
- Jassids
- Spodoptera (Armyworms)
- Caterpillars
- White grubs
- Termites

### 4.4 Damage Symptom Analysis

Sometimes pests may not be visible in an image, but their damage can still be observed.

This option analyzes symptoms such as:

- Bite marks
- Holes in leaves
- Leaf discoloration
- Leaf curling
- Wilting
- Necrosis
- Pod damage
- Root damage

It also attempts to identify the likely pest responsible for the observed damage.

### 4.5 Comprehensive Analysis

The comprehensive analysis option combines insect identification and damage symptom analysis.

It examines both visible pests and damage symptoms in the uploaded peanut crop image.

### 4.6 Detection Results

After the image is analyzed, the application displays:

| Result | Description |
|---|---|
| Pest Detection | Indicates whether a pest was identified. |
| Pest Name | Displays the identified pest, when available. |
| Damage Detection | Indicates whether damage symptoms were detected. |
| Damage Type | Displays the observed damage type. |
| Likely Pest | Shows a possible cause of the damage when available. |
| Confidence Score | Displays the AI-generated confidence value. |
| Severity | Displays Low, Medium, High, or Critical severity. |
| Analysis | Provides a description of the findings. |
| Recommendations | Provides suggested pest management actions. |

### 4.7 Detection History

The application maintains a history of previous detection records.

It displays:

- Uploaded image thumbnail
- Detection type
- Pest name or damage type
- Severity level
- Date and time of analysis

The history component retrieves the latest 10 records from the Supabase database.

### 4.8 Technical Documentation

The application includes separate pages for:

- Research abstract
- Project objectives
- Methodology
- System architecture
- AI detection pipeline
- Database structure
- Technology stack

## 🐛 5. Types of Pest Detection

The application provides three analysis options.

| Detection Type | Purpose |
|---|---|
| Insect Identification | Identifies visible pests in peanut crop images. |
| Damage Symptom Analysis | Identifies symptoms caused by pests. |
| Comprehensive Analysis | Analyzes both visible pests and damage symptoms. |

## 🧠 6. AI Technology and Methodology

### 6.1 Multimodal AI

The implemented application uses **Google Gemini 2.5 Flash**, a multimodal AI model, through the Lovable AI Gateway.

Multimodal AI can process different types of information, including text and images.

In this project, the uploaded crop image is sent to the AI model along with instructions describing the selected detection type.

The model analyzes the image and returns structured information about possible pests and crop damage.

### 6.2 Prompt Engineering

Prompt engineering is the process of designing instructions that guide an AI model to perform a particular task.

This project uses different system prompts based on the selected detection type.

**Insect Identification Prompt:**

Instructs the AI model to examine the image for visible insects and identify possible peanut crop pests.

**Damage Analysis Prompt:**

Instructs the AI model to examine damage symptoms such as leaf holes, discoloration, curling, wilting, and necrosis.

**Comprehensive Analysis Prompt:**

Instructs the AI model to examine both visible insects and damage symptoms.

### 6.3 Base64 Image Encoding

Base64 is a method of converting binary data into a text-based representation.

The uploaded image is converted into a Base64 data URL using the browser's FileReader API.

The Base64 content is extracted and sent to the backend Edge Function for AI analysis.

### 6.4 JSON Response Processing

The AI model is instructed to return a JSON object containing the analysis.

The backend attempts to parse the response using JavaScript's `JSON.parse()` method.

The parsed result is returned to the frontend and displayed through the detection results component.

### 6.5 Important Research Distinction

The research abstract describes a proposed methodology involving:

- Convolutional Neural Networks (CNN)
- Moth Flame Optimization (MFO)
- Evita Algorithm
- Feature extraction and optimization

However, the currently implemented detection pipeline calls Google Gemini 2.5 Flash through the Lovable AI Gateway.

Therefore, CNN training, MFO-based hyperparameter optimization, and Evita-based feature selection should be treated as research concepts described in the abstract, not as verified implemented components of the current application.

## ⚙️ 7. End-to-End Application Workflow

The application follows this sequence:

```text
                 USER
                   |
                   v
          Open PeanutGuard AI
                   |
                   v
            Upload Plant Image
                   |
                   v
          Select Detection Type
                   |
         +---------+----------+
         |         |          |
         v         v          v
       Insect    Damage      Both
         |         |          |
         +---------+----------+
                   |
                   v
            Click Analyze
                   |
                   v
        Upload Image to Supabase
                   |
                   v
         Generate Public Image URL
                   |
                   v
          Convert Image to Base64
                   |
                   v
       Call Supabase Edge Function
                   |
                   v
          Lovable AI Gateway
                   |
                   v
          Google Gemini 2.5 Flash
                   |
                   v
           Analyze Crop Image
                   |
                   v
           Generate JSON Result
                   |
                   v
          Parse AI Response
                   |
                   v
        Return Result to Frontend
                   |
                   v
        Save Detection in Database
                   |
                   v
        Display Detection Results
                   |
                   v
           Update Detection History
```

## 🏗️ 8. System Architecture

The application is organized into frontend, backend, AI processing, database, and storage layers.

### 8.1 Frontend Layer

The frontend provides the user interface and manages interactions.

Technologies:

- React 18
- TypeScript
- Vite
- Tailwind CSS
- shadcn/ui
- Radix UI
- Lucide React

Responsibilities:

- Display application pages
- Upload and preview images
- Allow detection type selection
- Send requests to backend services
- Display analysis results
- Retrieve and display detection history

### 8.2 Backend Layer

The backend uses Supabase and Deno-based Edge Functions.

Responsibilities:

- Receive image analysis requests
- Process AI API requests
- Handle AI response parsing
- Store detection records
- Manage uploaded image storage

### 8.3 AI Processing Layer

The AI processing layer uses:

- Google Gemini 2.5 Flash
- Lovable AI Gateway
- Prompt engineering
- Multimodal image analysis
- Structured JSON responses

### 8.4 Database Layer

PostgreSQL is used through Supabase to store pest detection records.

### 8.5 Storage Layer

Supabase Storage stores uploaded crop images in the `pest-images` bucket.

## 🗄️ 9. Database Design

The project uses a PostgreSQL table named `pest_detections`.

### Table: `pest_detections`

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key for each detection record. |
| user_id | UUID | Optional user reference for future authentication. |
| image_url | TEXT | URL of the uploaded image. |
| detection_type | TEXT | Selected detection option. |
| pest_name | TEXT | Identified pest name. |
| damage_type | TEXT | Observed damage type. |
| confidence_score | DECIMAL(5,2) | AI-generated confidence score. |
| severity | TEXT | Severity level. |
| recommendations | TEXT | Suggested management actions. |
| location_lat | DECIMAL(10,8) | Optional latitude. |
| location_lng | DECIMAL(11,8) | Optional longitude. |
| created_at | TIMESTAMP | Record creation time. |
| updated_at | TIMESTAMP | Last update time. |

### Detection Type Constraints

The database allows:

- `insect`
- `damage`
- `both`

### Severity Constraints

The database allows:

- `low`
- `medium`
- `high`
- `critical`

### Row Level Security (RLS)

Row Level Security is enabled on the `pest_detections` table.

The current migration defines public SELECT and INSERT policies for the application's MVP workflow.

The image storage bucket is named `pest-images`, with public read and upload policies.

**Security consideration:** These policies allow public access. A production deployment should review access controls, image privacy, upload validation, and user-specific data policies before handling sensitive or private data.

## 🔌 10. Supabase Edge Function

The project includes an Edge Function named:

`detect-pest`

**Runtime:** Deno

**Language:** TypeScript

**Purpose:** Process crop images using the AI gateway and return structured pest detection results.

### Input Parameters

| Parameter | Description |
|---|---|
| `imageBase64` | Base64-encoded crop image. |
| `detectType` | Selected detection type: insect, damage, or both. |

### Processing Steps

1. Receive the request from the frontend.
2. Extract image and detection type from the request body.
3. Read the `LOVABLE_API_KEY` from server-side environment variables.
4. Select the appropriate system prompt.
5. Send the image and prompt to the Lovable AI Gateway.
6. Use the Google Gemini 2.5 Flash model.
7. Receive the AI-generated response.
8. Extract and parse JSON content.
9. Return the structured analysis to the frontend.
10. Handle errors such as missing API configuration, rate limits, and usage limits.

### AI Model Configuration

```typescript
model: "google/gemini-2.5-flash"
```

### Environment Variable

```text
LOVABLE_API_KEY
```

The API key must be configured securely in the backend environment. It should never be committed to GitHub or exposed in frontend code.

## 🧰 11. Technology Stack

| Technology | Purpose |
|---|---|
| React 18 | Building the user interface. |
| TypeScript | Type-safe application development. |
| JavaScript | Application logic and image processing. |
| Vite | Development server and production build tool. |
| Tailwind CSS | Utility-first styling. |
| shadcn/ui | Reusable interface components. |
| Radix UI | Accessible UI primitives. |
| Lucide React | Icons. |
| React Router | Application navigation. |
| TanStack React Query | Server-state management and data fetching. |
| Supabase | Backend services. |
| PostgreSQL | Relational database. |
| Supabase Storage | Image storage. |
| Deno | Edge Function runtime. |
| Google Gemini 2.5 Flash | Multimodal AI image analysis. |
| Lovable AI Gateway | AI model API access. |
| Git | Version control. |
| GitHub | Source code hosting. |
| Lovable | Application development platform. |

## 📂 12. Repository Structure

```text
pest-detection/
│
├── public/
│   ├── favicon.ico
│   ├── placeholder.svg
│   └── robots.txt
│
├── src/
│   ├── assets/
│   │
│   ├── components/
│   │   ├── DetectionHistory.tsx
│   │   ├── DetectionResult.tsx
│   │   ├── DetectionTypeSelector.tsx
│   │   ├── ImageUpload.tsx
│   │   ├── Navigation.tsx
│   │   └── ui/
│   │
│   ├── hooks/
│   │
│   ├── integrations/
│   │   └── supabase/
│   │       ├── client.ts
│   │       └── types.ts
│   │
│   ├── lib/
│   │   └── utils.ts
│   │
│   ├── pages/
│   │   ├── Abstract.tsx
│   │   ├── Detection.tsx
│   │   ├── Home.tsx
│   │   ├── Index.tsx
│   │   ├── NotFound.tsx
│   │   └── Technical.tsx
│   │
│   ├── App.css
│   ├── App.tsx
│   ├── index.css
│   ├── main.tsx
│   └── vite-env.d.ts
│
├── supabase/
│   ├── functions/
│   │   └── detect-pest/
│   │       └── index.ts
│   │
│   ├── migrations/
│   │   └── database migration.sql
│   │
│   └── config.toml
│
├── .env
├── .gitignore
├── .npmrc
├── components.json
├── eslint.config.js
├── index.html
├── package.json
├── package-lock.json
├── postcss.config.js
├── tailwind.config.ts
├── tsconfig.app.json
├── tsconfig.json
├── tsconfig.node.json
├── vite.config.ts
├── bun.lockb
└── README.md
```

## 🚀 13. Installation and Setup

### Prerequisites

Install the following before running the application:

- Node.js
- npm
- Git
- Visual Studio Code (recommended)

### Step 1: Clone the Repository

```bash
git clone https://github.com/Bhuvaneshwari244/pest-detection.git
```

### Step 2: Navigate to the Project Folder

```bash
cd pest-detection
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Configure Environment Variables

Create a `.env` file in the project root with the required frontend Supabase configuration:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_key
```

The `LOVABLE_API_KEY` must be configured securely for the Supabase Edge Function. Do not place this secret in the frontend `.env` file.

### Step 5: Start the Development Server

```bash
npm run dev
```

### Step 6: Open the Application

Open the local URL displayed by Vite in your browser.

The default Vite development address is usually:

```text
http://localhost:5173
```

### Step 7: Build for Production

```bash
npm run build
```

### Step 8: Run the Linter

```bash
npm run lint
```

### Step 9: Preview the Production Build

```bash
npm run preview
```

**Note:** Running the frontend locally is not sufficient by itself. The Supabase project, database migration, `pest-images` storage bucket, Edge Function, and required API configuration must also be available for the full detection workflow.

## 📱 14. Application Pages

| Page | Route | Purpose |
|---|---|---|
| Home | `/` | Introduces PeanutGuard AI and its features. |
| Abstract | `/abstract` | Explains the research background, objectives, and methodology. |
| Pest Detection | `/detection` | Provides image upload and AI-based analysis. |
| Technical Details | `/technical` | Explains system architecture and implementation. |

## 📈 15. Expected Benefits

The project is designed to support agricultural pest management through:

- Faster initial inspection of crop images.
- AI-assisted identification of visible pests.
- Analysis of crop damage symptoms.
- Structured detection reports.
- Suggested pest management actions.
- Historical detection records.
- An accessible web-based interface.

The AI-generated results are intended as decision-support information and should be verified by qualified agricultural experts before treatment decisions are made.

## 🔮 16. Future Enhancements

Potential improvements for future versions include:

- Train and integrate a dedicated CNN-based pest classification model.
- Implement the proposed Moth Flame Optimization technique.
- Investigate and implement the proposed Evita feature-selection approach.
- Add object detection with bounding-box localization.
- Expand the dataset with more peanut crop images.
- Evaluate the system using a labeled test dataset and standard performance metrics.
- Add user authentication and role-based access.
- Provide location-based pest monitoring.
- Add dashboards for pest trends and detection statistics.
- Support additional crops beyond peanut farming.
- Improve image validation and upload security.
- Add multilingual support for farmers.
- Deploy the application for wider accessibility.

## 🎓 17. Skills Demonstrated

This project demonstrates practical exposure to:

- Artificial Intelligence
- Multimodal AI
- Computer Vision concepts
- Image upload and processing
- Prompt Engineering
- React Development
- TypeScript
- JavaScript
- Frontend Development
- API Integration
- Supabase Backend Integration
- PostgreSQL
- Database Design
- Cloud Storage
- Edge Functions
- JSON Processing
- Application Architecture
- Git and GitHub
- Smart Agriculture

## 🏁 18. Conclusion

PeanutGuard AI demonstrates how modern AI technologies can be applied to agricultural challenges.

The application provides an interface for uploading peanut crop images and analyzing them for visible insects and pest-related damage symptoms.

By combining React, TypeScript, Supabase, and Google Gemini 2.5 Flash, the project demonstrates an end-to-end AI-powered web application workflow, including image upload, backend processing, AI integration, structured result generation, and detection history.

The project also provides a foundation for future improvements involving dedicated CNN models, optimization algorithms, and advanced agricultural monitoring capabilities.

## 👩‍💻 19. About Me

**Bhuvaneshwari Rebba**

Aspiring Data Analyst | Machine Learning | Data Science | Artificial Intelligence | Python | SQL | Power BI

I am passionate about developing practical technology solutions and exploring how Artificial Intelligence and Machine Learning can solve real-world problems.

This project reflects my interest in applying AI technologies to agriculture through intelligent image analysis and user-friendly applications.

🔗 **GitHub Profile:** [Bhuvaneshwari244](https://github.com/Bhuvaneshwari244)

🔗 **Project Repository:** [PeanutGuard AI – Pest Detection](https://github.com/Bhuvaneshwari244/pest-detection)

---

⭐ If you find this project interesting, feel free to explore the repository and give it a star!

**Innovate | Build | Analyze | Improve**

#ArtificialIntelligence #MachineLearning #SmartAgriculture #PestDetection #ComputerVision #React #TypeScript #Supabase #GoogleGemini #InnomaticsResearchLabs
