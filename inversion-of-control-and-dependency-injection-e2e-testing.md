# Inversion of Control & Dependency Injection in End-to-End Testing

I'll discuss the concepts of inversion of control and dependency injection, and more specifically how they relate to the end-to-end testing of a web application.

Inversion of control is a design pattern where instead of a class orchestrating everything, its control is "inverted" and it instead recieves its requirements from an external service. Dependency injection extends this concept, and is a technique where objects recieve dependencies rather than creating them.

An example may be when you are testing a sign up flow, where the UserService normally sends a real welcome email via an API. But in an E2E test, we don't want to spam real inboxes. In this example, the service is tightly coupled and the service hits a real API even during testing:

```typescript
// EmailService.ts
class EmailService {
  sendWelcomeEmail(email: string) {
    // Imagine complex logic hitting a real SendGrid/AWS API
    console.log(`Sending real email to ${email}...`);
  }
}

// SignupManager.ts
class SignupManager {
  private emailService: EmailService;

  constructor() {
    // PROBLEM: The dependency is hardcoded inside the constructor
    this.emailService = new EmailService();
  }

  signup(email: string) {
    // logic...
    this.emailService.sendWelcomeEmail(email);
  }
}
```

Instead, we can use dependency injection and tell the SignupManager what tool to use. The class only cares about the sendWelcomeEmail method, not how it is implemented. This way, we can switch it out for a mock function when writing tests, like this:

```typescript
// 1. Define an Interface
interface IEmailService {
  sendWelcomeEmail(email: string): void;
}

// 2. The Real Implementation
class RealEmailService implements IEmailService {
  sendWelcomeEmail(email: string) {
    console.log("Sending real email...");
  }
}

// 3. The Class with DI
class SignupManager {
  // The dependency is "injected" through the constructor
  constructor(private emailService: IEmailService) {}

  signup(email: string) {
    this.emailService.sendWelcomeEmail(email);
  }
}
```

This is another way to write loosely coupled code that is easily testable and maintanable, allows you to swap service functions without changing business logic.
