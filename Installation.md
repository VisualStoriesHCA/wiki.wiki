# 🧠 HCA Backend
## ✅ Prerequisites

To use the `gpt-image-1` model in this project, make sure you have the following ready:

1. 🔑 **A valid OpenAI API key**  
   - Your OpenAI profile **must be verified**.  
   - Check your status here 👉 [OpenAI Organization Settings](https://platform.openai.com/settings/organization/general)

2. 💰 **Sufficient account balance**  
   - Ensure you have enough balance to use the `gpt-image-1` model.

3. 🌐 **Export your API token**  
   - Get your key from [OpenAI API Keys](https://platform.openai.com/settings/organization/api-keys)  
   - Export the token to your environment:

   ```bash
   export OPENAI_API_TOKEN="your_token_here"
   ```
4. 📥 Clone the Backend [repo](https://github.com/VisualStoriesHCA/HCABackend)
   ```bash
   git clone git@github.com:VisualStoriesHCA/HCABackend.git
   ```

> ⚠️ **Note:** The backend won’t work without a verified profile **and** a valid API token!

---

## 🐧 Linux / 🍎 macOS

> 🛑 Only use `sudo` if absolutely necessary!

```bash
sudo docker build -t backend .
export OPENAI_API_TOKEN="my_token"
sudo docker run -it -p 8080:8080 -e OPENAI_API_TOKEN=$OPENAI_API_TOKEN \
-v ./app:/app/app -v ./data:/app/data -v ./images:/etc/images \
-v ./logs:/etc/logs -v ./audio:/etc/audio backend
```

---

## 🪟 Windows

```cmd
docker build -t backend .
set OPENAI_API_TOKEN="my_token"
docker run -it -p 8080:8080 -e OPENAI_API_TOKEN=%OPENAI_API_TOKEN% ^
-v ./app:/app/app -v ./data:/app/data -v ./images:/etc/images ^
-v ./logs:/etc/logs -v ./audio:/etc/audio backend
```

---

## 🐧 Windows Subsystem for Linux (WSL)

If you're using **WSL**, make sure to install **Docker Desktop** to enable Docker Engine support and integrations.

> 🔗 [Download Docker Desktop](https://www.docker.com/products/docker-desktop)

---

# 🎨 HCA Frontend

Frontend for the most amazing HCA Project to date 🚀

## 📥 Clone the Frontend [repo](https://github.com/VisualStoriesHCA/HCAFrontend)
   ```bash
   git clone git@github.com:VisualStoriesHCA/HCAFrontend.git
   ```

## 🧰 Tech Stack

- ⚛️ **Framework**: React + TypeScript  
- 🎨 **Styling**: TailwindCSS + Radix UI  
- 📦 **Package Manager**: Bun (recommended) / npm  
- 🔌 **API Client**: OpenAPI-generated client

---

## 🛠️ Prerequisites

- 📦 Node.js `18+`  
- 🍞 Bun (recommended) or npm  
- 🌐 Chrome browser (recommended)

### 🍞 Installing Bun

```bash
# macOS/Linux
curl -fsSL https://bun.sh/install | bash

# Windows
powershell -c "irm bun.sh/install.ps1 | iex"
```

---

## 🚀 Getting Started

### 1️⃣ Install Dependencies

**Using Bun (recommended):**
```bash
bun install
```

**Using npm:**
```bash
npm install
```

---

### 2️⃣ Start Development Server

**Using Bun:**
```bash
bun dev
```

**Using npm:**
```bash
npm run dev
```

🌍 App will be running at `http://localhost:3000`

---

## 🔌 API Integration

This project uses an **OpenAPI-generated client** to communicate with the backend.

### ✅ Prerequisite
Backend must be running on `http://localhost:8080`

### 🔄 Generating API Client

```bash
# Generate OpenAPI spec
bash gen_yaml.bash

# Generate TypeScript client
bun x openapi --input api-spec.yaml --output ./src/lib/api
```

**Using npm:**
```bash
bash gen_yaml.bash
npx openapi --input api-spec.yaml --output ./src/lib/api
```

📁 Generated client is located in `./src/lib/api`

---

## 🧪 Development

### ⚙️ Available Scripts

**Using Bun:**
- `bun dev` – Start dev server  
- `bun build` – Build for production  
- `bun preview` – Preview production build locally  

**Using npm:**
- `npm run dev`  
- `npm run build`  
- `npm run preview`  

---

### 🔧 Dev Setup Tips

1. ✅ Backend on port `8080`  
2. 🌐 Frontend on port `3000`  
3. 🧪 Use Chrome for best compatibility  
4. 🔄 Regenerate API client when backend schema changes

---

## 🗂️ Project Structure

```
src/
├── lib/
│   └── api/          # Generated OpenAPI client
├── components/       # React components
│   └── ui/           # Radix UI primitives
├── pages/            # App routes/pages
└── styles/           # TailwindCSS styles
```

---

## 🧩 UI Components

This project heavily uses **Radix UI** for accessibility and consistency.  
✨ Prefer Radix over custom Tailwind components where possible.

---

## 🌐 Browser Support

🔍 **Chrome** is the recommended browser for development and best user experience.
