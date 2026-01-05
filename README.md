#  SELLAOUTI Backend API

<p align="center">
  <a href="http://nestjs.com/" target="blank"><img src="https://nestjs.com/img/logo-small.svg" width="120" alt="Nest Logo" /></a>
</p>

<p align="center">
  <strong>A robust and scalable backend API built with NestJS</strong>
</p>

---

##  Description

This is the backend API for the **SELLAOUTI** project, built with [NestJS](https://nestjs.com) - a progressive Node.js framework for building efficient and scalable server-side applications.

###  Key Features
-  **Authentication & Authorization** - Secure user authentication and role-based access control
-  **User Management** - Complete user management system with profile handling
-  **TypeScript** - Full TypeScript support for type safety and better development experience
-  **Testing** - Unit and E2E tests included
-  **Production-Ready** - Optimized for deployment

---

##  Installation

### Prerequisites
- Node.js (v18 or higher)
- npm or yarn

### Setup

Install project dependencies:

\\\ash
npm install
\\\

---

##  Running the Application

### Development Mode
Watch mode with hot reload:
\\\ash
npm run start:dev
\\\

### Start the Server
\\\ash
npm run start
\\\

### Production Mode
Optimized build for production:
\\\ash
npm run start:prod
\\\

---

##  Testing

### Unit Tests
\\\ash
npm run test
\\\

### E2E Tests
End-to-end testing:
\\\ash
npm run test:e2e
\\\

### Test Coverage
Generate coverage report:
\\\ash
npm run test:cov
\\\

---

##  Project Structure

\\\
src/
 app.controller.ts       # Main app controller
 app.module.ts           # App module configuration
 app.service.ts          # App service
 main.ts                 # Application entry point
 auth/                   # Authentication module
    auth.controller.ts
    auth.module.ts
    auth.service.ts
 users/                  # User management module
     users.controller.ts
     users.module.ts
     users.service.ts
\\\

---

##  Learning Resources

Learn more about NestJS:

-  [NestJS Documentation](https://docs.nestjs.com)
-  [Official NestJS Courses](https://courses.nestjs.com/)
-  [Discord Community](https://discord.gg/G7Qnnhy)
-  [NestJS Devtools](https://devtools.nestjs.com)

---

##  Deployment

When ready to deploy, check out the [NestJS deployment documentation](https://docs.nestjs.com/deployment) for best practices and strategies.

---

##  License

This project is licensed under the MIT License.

---

##  Development

### Built with
- **NestJS** - Progressive Node.js framework
- **TypeScript** - Typed JavaScript
- **Express** - Underlying HTTP server

### Additional Packages
- \@types/bcrypt\ - Password hashing types

---

**Happy coding! **
