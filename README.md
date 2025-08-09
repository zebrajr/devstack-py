# Jupyter Development Environment with Docker Compose

## Overview

### Key Features

- 🐳 Docker Compose for easy environment management
- 📊 PostgreSQL for data persistence
- 📓 Jupyter Notebook for interactive development
- 🌐 Streamlit for web dashboards
- 🧪 Pytest for automated testing

## Prerequisites

- Docker
- Docker Compose 
- Git

## Project Structure

```
.
├── docker-compose.yml
├── dockerfiles/
│   ├── Dockerfile.postgres
│   ├── Dockerfile.notebook
│   ├── Dockerfile.streamlit
│   └── Dockerfile.pytest
├── src/
│   ├── notebooks/
│   ├── sql/
│   └── streamlit/
├── storage/
│   ├── notebooks/
│   └── sql/
├── requirements.txt
└── .env
```

## Getting Started

### 1. Clone the Repository
### 2. Environment Setup
- Run ``` setup_environment.sh``` 
-  **or** make the directories yourself
```
mkdir -p src/{notebooks,streamlit,pytest,sql}
mkdir -p storage/{notebook,sql}
```

### 3. Create and configure `.env` file:
```
cp .env.example .env
```

### 3. Build and Start Services
```# Build and start all services
docker compose up -d --build
```

## Service Access Points

- **Jupyter Notebook**: `http://localhost:18888`
  - Use token from `.env` file

- **Streamlit Dashboard**: `http://localhost:18501`

- **PostgreSQL**: `localhost:5432`
  - User: Defined in `.env`
  - Password: Defined in `.env`

## Development Workflow

### Adding Python Packages

1. Add packages to `requirements.txt`
2. Rebuild specific services:
```bash
docker compose build notebook streamlit
docker compose up -d
```

### Running Tests

```bash
# Run tests
docker compose --profile test run pytest

# For verbose output
docker compose --profile test run pytest -svv
```

### Database Initialization

- Place SQL initialization scripts in `src/sql/`
- Scripts will automatically run on first database startup

## Debugging

### View Logs

```bash
# All service logs
docker compose logs

# Specific service logs
docker compose logs notebook
```

### Interactive Shell

```bash
# Jupyter Notebook
docker compose exec notebook bash

# Streamlit
docker compose exec streamlit bash

# PostgreSQL
docker compose exec database psql -U postgres
```


## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

Distributed under the MIT License. See `LICENSE` for more information.
