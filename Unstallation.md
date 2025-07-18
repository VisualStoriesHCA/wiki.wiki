## HCA Backend

### Prerequisites

To use the `gpt-image-1` model in this project, ensure you have:

1. **A valid OpenAI API key**  
    - Your OpenAI profile must be verified.  
    - Visit [OpenAI Organization Settings](https://platform.openai.com/settings/organization/general) and check the "Verifications" section for a "Verified" status.

2. **Sufficient account balance**  
    - Make sure your balance covers usage of the `gpt-image-1` model.

3. **Export your API token**  
    - Obtain your token from [OpenAI API Keys](https://platform.openai.com/settings/organization/api-keys).
    - Export the token as an environment variable before running the backend:

      ```bash
      export OPENAI_API_TOKEN="your_token_here"
      ```

**Note:** The backend will not work without a verified profile and a valid API token.

### Linux/MacOs
Only use sudo if nothing else works!!

```
sudo docker build -t backend .
export OPENAI_API_TOKEN="my_token"
sudo docker  run -it -p 8080:8080 -e OPENAI_API_TOKEN=$OPENAI_API_TOKEN -v ./app:/app/app -v  ./data:/app/data -v ./images:/etc/images -v ./logs:/etc/logs -v ./audio:/etc/audio backend
```

### Windows
```
docker build -t backend .
set OPENAI_API_TOKEN="my_token"
docker  run -it -p 8080:8080 -e OPENAI_API_TOKEN=%OPENAI_API_TOKEN% -v ./app:/app/app -v  ./data:/app/data -v ./images:/etc/images -v ./logs:/etc/logs -v ./audio:/etc/audio backend
```

### WSL
If you're using **WSL (Windows Subsystem for Linux)** on Windows, make sure to install the **Docker Desktop** application toprovide the Docker Engine and necessary integrations.

> 🔗 **Download Docker Desktop**: [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop)

# HCA Frontend

Frontend for the most amazing HCA Project to date.

## Tech Stack

- **Framework**: React with TypeScript
- **Styling**: TailwindCSS with Radix UI components
- **Package Manager**: Bun (recommended) / npm
- **API Client**: OpenAPI generated client

## Prerequisites

- **Node.js** 18+ 
- **Bun** (recommended) or npm
- **Chrome** browser (recommended)

### Installing Bun

```bash
# macOS/Linux
curl -fsSL https://bun.sh/install | bash

# Windows
powershell -c "irm bun.sh/install.ps1 | iex"
```

## Getting Started

### 1. Install Dependencies

**Using Bun (recommended):**
```bash
bun install
```

**Using npm:**
```bash
npm install
```

### 2. Start Development Server

**Using Bun:**
```bash
bun dev
```

**Using npm:**
```bash
npm run dev
```

The application will be available at `http://localhost:3000`

## API Integration

This project uses an OpenAPI generated client to communicate with the backend server.

### Prerequisites
- Backend server running on `http://localhost:8080`

### Generating API Client

When the backend is running, generate the API client:

```bash
# Generate the OpenAPI specification
bash gen_yaml.bash

# Generate the TypeScript client
bun x openapi --input api-spec.yaml --output ./src/lib/api
```

**With npm:**
```bash
# Generate the OpenAPI specification
bash gen_yaml.bash

# Generate the TypeScript client  
npx openapi --input api-spec.yaml --output ./src/lib/api
```

The generated client will be available in `./src/lib/api` and can be imported throughout the application.

## Development

### Available Scripts

**Using Bun:**
- `bun dev` - Start development server
- `bun build` - Build for production
- `bun preview` - Preview production build locally

**Using npm:**
- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build locally

### Development Setup

1. Ensure backend is running on port 8080
2. Frontend runs on port 3000
3. Use Chrome browser for optimal experience
4. Regenerate API client when backend schema changes

## Project Structure

```
src/
├── lib/
│   └── api/          # Generated OpenAPI client
├── components/       # React components (subdirectory /ui contains radix ui components)
├── pages/           # Application pages
└── styles/          # TailwindCSS styles
```

## UI Components

This project primarily uses Radix UI components styled with TailwindCSS. When building new components, prefer Radix UI primitives over custom Tailwind implementations for accessibility and consistency.

## Browser Support

Chrome is the recommended browser for development and optimal user experience.

