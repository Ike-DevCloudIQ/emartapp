# E-MART Microservices E-Commerce Platform

[![Docker](https://img.shields.io/badge/Docker-Containerized-blue)](https://docker.com)
[![Angular](https://img.shields.io/badge/Angular-12+-red)](https://angular.io)
[![Node.js](https://img.shields.io/badge/Node.js-Express-green)](https://nodejs.org)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-2.3.1-brightgreen)](https://spring.io/projects/spring-boot)
[![MongoDB](https://img.shields.io/badge/MongoDB-4.x-green)](https://www.mongodb.com)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-blue)](https://www.mysql.com)

## 🚀 Project Overview

E-MART is a full-stack microservices-based e-commerce platform that demonstrates modern software architecture and containerization practices. The application provides a complete online shopping experience with user authentication, product catalog, shopping cart, and order management functionality.

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Nginx Load Balancer                     │
│                            Port 80                              │
└─────────────────────────┬───────────────────────────────────────┘
                          │
          ┌───────────────┼───────────────┐
          │               │               │
          ▼               ▼               ▼
    ┌─────────┐    ┌─────────────┐   ┌─────────────┐
    │ Angular │    │  Node.js    │   │ Java Spring │
    │Frontend │    │    API      │   │ Boot WebAPI │
    │:4200    │    │   :5000     │   │    :9000    │
    └─────────┘    └─────────────┘   └─────────────┘
                          │               │
                          ▼               ▼
                    ┌─────────┐    ┌─────────────┐
                    │MongoDB  │    │   MySQL     │
                    │:27017   │    │   :3306     │
                    └─────────┘    └─────────────┘
```

## 🛠️ Technology Stack

### **Frontend**
- **Angular 12+** - Modern TypeScript-based SPA framework
- **Bootstrap** - Responsive UI components
- **TypeScript** - Type-safe JavaScript
- **RxJS** - Reactive programming for HTTP requests

### **Backend Services**  
- **Node.js + Express.js** - RESTful API service for user management & product catalog
- **Java Spring Boot 2.3.1** - Microservice for books management  
- **JWT Authentication** - Secure token-based authentication
- **bcrypt** - Password hashing and security

### **Databases**
- **MongoDB 4.x** - Document store for users, products, and orders
- **MySQL 8.0** - Relational database for books inventory

### **Infrastructure & DevOps**
- **Docker & Docker Compose** - Containerization and orchestration
- **Nginx** - Load balancer and reverse proxy
- **Jenkins** - CI/CD pipeline automation
- **Kubernetes Helm Charts** - Container orchestration templates

### **Development Tools**
- **Git** - Version control
- **Maven** - Java dependency management  
- **npm** - Node.js package management

---

## 📦 Service Architecture

| Service | Technology | Port | Responsibility | Database |
|---------|------------|------|----------------|----------|
| **Frontend** | Angular 12 + Nginx | 4200 | User Interface, SPA | - |
| **User API** | Node.js + Express | 5000 | Authentication, User Management, Products | MongoDB |  
| **Books API** | Java Spring Boot | 9000 | Books Inventory Management | MySQL |
| **Load Balancer** | Nginx | 80 | Traffic Distribution, Routing | - |
| **Databases** | MongoDB + MySQL | 27017, 3306 | Data Persistence | - |

---

## 🚀 Quick Start Guide

### Prerequisites
- Docker Engine 20.10+
- Docker Compose 2.0+
- Node.js 14+ (for local development)
- Java 8+ (for local development)
- Git 2.30+

### 1️⃣ Clone Repository
```bash
git clone https://github.com/Ike-DevCloudIQ/emartapp.git
cd emartapp
```

### 2️⃣ Environment Setup
```bash
# Build all services
docker compose build

# Start the application stack  
docker compose up -d

# Verify all services are running
docker compose ps
```

### 3️⃣ Access Application
- **Frontend**: http://localhost:4200
- **Node.js API**: http://localhost:5000
- **Java Books API**: http://localhost:9000
- **Nginx Load Balancer**: http://localhost:80

---

## 🔧 Development Workflow

### Local Development Without Docker
```bash
# Frontend (Angular)
cd client
npm install
npm start  # Runs on http://localhost:4200

# Node.js API
cd nodeapi
npm install
npm run server  # Runs on http://localhost:5000

# Java API
cd javaapi
./mvnw spring-boot:run  # Runs on http://localhost:9000
```

### Docker Development
```bash
# Build and run specific service
docker compose up --build client

# View logs for specific service
docker compose logs -f api

# Restart specific service
docker compose restart webapi
```

---

## 🗂️ Project Structure

```
emartapp/
├── client/                    # Angular Frontend Application
│   ├── src/app/              # Angular components and services
│   │   ├── components/       # UI components (navbar, dashboard, etc.)
│   │   ├── models/           # TypeScript models
│   │   ├── services/         # HTTP services and guards
│   │   └── pipes/            # Custom Angular pipes
│   ├── Dockerfile            # Frontend container definition
│   ├── nginx.conf            # Nginx configuration for Angular
│   └── package.json          # Frontend dependencies
├── nodeapi/                   # Node.js Backend Service  
│   ├── models/               # Mongoose database models
│   │   ├── User.js           # User authentication model
│   │   ├── Product.js        # Product catalog model
│   │   ├── Category.js       # Product categories
│   │   └── Order.js          # Order management
│   ├── routes/               # API route definitions
│   │   ├── user.js           # Authentication routes
│   │   └── shop.js           # Product and order routes
│   ├── validation/           # Input validation logic
│   ├── config/               # Database configuration
│   ├── Dockerfile            # API container definition
│   └── server.js             # Express server entry point
├── javaapi/                  # Java Spring Boot Service
│   ├── src/main/java/        # Java application source
│   │   └── com/springwork/bookwork/
│   │       ├── controller/   # REST controllers
│   │       ├── model/        # JPA entities
│   │       └── repository/   # Data access layer
│   ├── pom.xml               # Maven dependencies  
│   └── Dockerfile            # Java API container definition
├── kkartchart/               # Kubernetes Helm Charts
│   ├── charts/               # Sub-charts for services
│   │   ├── frontend/         # Frontend deployment
│   │   ├── backend/          # Backend services
│   │   └── database/         # Database deployments
│   └── templates/            # Kubernetes manifests
├── nginx/                    # Nginx Configuration Files
│   ├── default.conf          # Main nginx configuration
│   └── apigateway/           # API gateway setup
├── docker-compose.yaml       # Local orchestration
├── Jenkinsfile              # CI/CD pipeline definition
└── README.md                # Project documentation
```

---

## 🔄 Features Implemented

### **User Management**
- ✅ User registration with email validation
- ✅ Secure login with JWT authentication
- ✅ Password encryption using bcrypt
- ✅ Admin role management
- ✅ Email notifications (registration/login alerts)

### **Product Management**
- ✅ Product catalog display
- ✅ Category-based product organization
- ✅ Product search and filtering
- ✅ Shopping cart functionality
- ✅ Product image management

### **Order Management**
- ✅ Order creation and processing
- ✅ Order history tracking
- ✅ Order status management

### **Books Module (Java API)**
- ✅ Books inventory management
- ✅ Books CRUD operations
- ✅ JPA/Hibernate integration
- ✅ MySQL database integration

### **Infrastructure**
- ✅ Full Docker containerization
- ✅ Multi-service orchestration with Docker Compose
- ✅ Nginx load balancing and reverse proxy
- ✅ Jenkins CI/CD pipeline setup
- ✅ Kubernetes deployment templates (Helm charts)

---

## 🔒 Security Features

### **Authentication & Authorization**
- JWT-based stateless authentication
- Role-based access control (User/Admin)
- Password hashing with bcrypt salt
- Protected API routes with middleware

### **Container Security**
- Multi-stage Docker builds for minimal attack surface
- Non-root user execution in containers
- Environment-based configuration
- Network isolation between services

### **Data Security**
- Input validation and sanitization
- SQL injection prevention (JPA/Hibernate)
- NoSQL injection prevention (Mongoose)
- CORS configuration for API security

---

## 🚀 API Endpoints

### **User API (Node.js - Port 5000)**
```
POST /user/register    # User registration
POST /user/login       # User authentication
GET  /shop/products    # Get all products
POST /shop/categories  # Create category
POST /shop/products    # Create product
POST /shop/orders      # Create order
```

### **Books API (Java Spring Boot - Port 9000)**
```
GET    /books          # Get all books
POST   /books          # Create new book
GET    /books/{id}     # Get book by ID
PUT    /books/{id}     # Update book
DELETE /books/{id}     # Delete book
```

---

## 🔧 Configuration

### **Database Configuration**
- **MongoDB**: Database `epoc`, Collection for users/products
- **MySQL**: Database `books`, Table for books inventory
- **Connection**: Services connect via Docker network

### **Environment Variables**
```env
# MongoDB
MONGO_INITDB_DATABASE=epoc

# MySQL  
MYSQL_ROOT_PASSWORD=emartdbpass
MYSQL_DATABASE=books

# JWT
JWT_SECRET=your_jwt_secret_key
```

---

## 📊 Performance & Monitoring

### **Container Metrics**
- Frontend: ~63MB compressed image
- Node.js API: ~355MB with dependencies  
- Java API: ~444MB with JRE
- Databases: Standard official images

### **Health Checks**
- Application startup monitoring
- Database connection verification
- Service dependency management
- Container restart policies configured

---

## 🐛 Troubleshooting

### **Common Issues**
```bash
# Service not starting
docker compose ps                    # Check service status
docker compose logs [service]       # Check service logs

# Database connection issues  
docker exec -it emongo mongosh      # MongoDB connection
docker exec -it emartdb mysql -u root -p  # MySQL connection

# Port conflicts
netstat -tulpn | grep :4200         # Check port usage
docker compose down && docker compose up -d  # Restart stack

# Container resource issues
docker system df                    # Check Docker disk usage  
docker system prune -a             # Clean up unused resources
```

### **Development Tips**
```bash
# Hot reload development
docker compose up --build [service]

# Database data persistence
# MongoDB data: Docker volume managed
# MySQL data: Docker volume managed

# Clear application data
docker compose down -v             # Removes volumes and data
```

---

## 🤝 Contributing

### **Development Setup**
1. Fork the repository
2. Create feature branch: `git checkout -b feature/new-feature`
3. Make changes and test locally
4. Commit changes: `git commit -m 'Add new feature'`  
5. Push to branch: `git push origin feature/new-feature`
6. Open Pull Request

### **Code Standards**
- Follow Angular style guide for frontend
- Use ESLint for Node.js code formatting
- Follow Java naming conventions for Spring Boot
- Write meaningful commit messages
- Add comments for complex business logic

---

## 📄 License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

---

## 📞 Technical Contact

**Project Repository**: [https://github.com/Ike-DevCloudIQ/emartapp](https://github.com/Ike-DevCloudIQ/emartapp)

**Technologies Demonstrated**: Microservices Architecture, Docker Containerization, Angular SPA Development, RESTful API Design, Database Integration, CI/CD Pipeline Setup

---

*Built with ❤️ demonstrating modern microservices architecture and DevOps practices for scalable e-commerce applications.*