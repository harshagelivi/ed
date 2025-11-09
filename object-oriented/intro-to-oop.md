# Introduction to Object-Oriented Programming

This quick reference explains the OOP terms we will reuse across tutorials in this folder. Read it once to get the vocabulary, then jump to the deep dives (SOLID, patterns, etc.) whenever you need more detail. For every term we include a short example so you can connect the jargon to real Java code.

## Core Ideas
- **Object:** A bundle of *state* (fields) plus *behavior* (methods). Think of an object as a tiny machine that remembers data and knows how to act on it.
  ```java
  Student alex = new Student("Alex", "Math");
  alex.enrollCourse("CS101");   // behavior acting on state
  alex.dropCourse("HIST201");   // same object, different action
  ```
  When we say “this object knows X,” it simply means its fields store that data. When we say “this object can do Y,” it means the method is defined on the class. Keeping both state and behavior together is what differentiates objects from plain structs.

  **Counter-example:** If we kept `Student` fields in a `Map` and passed it around with utility methods, the data and behavior would drift apart, and we would lose the encapsulation benefits described below.

- **Class:** The blueprint that defines what objects of that type can store and do. Instantiating a class (`new Student(...)`) creates an object, and multiple objects of the same class share the same behavior but maintain different state.
  ```java
  class Student {
      private final String name;
      private final String major;
      private final List<String> plannedCourses = new ArrayList<>();

      Student(String name, String major) {
          this.name = name;
          this.major = major;
      }

      void enrollCourse(String code) {
          plannedCourses.add(code);
          // update plan, notify registrar, etc.
      }

      List<String> plannedCourses() {
          return Collections.unmodifiableList(plannedCourses);
      }
  }
  ```
  Creating `new Student("Maria", "Physics")` yields another object with its own `plannedCourses` list. The blueprint (class) stays the same, but each object’s state differs.

- **Encapsulation:** Hiding implementation details behind a public API so other code can only interact with well-defined methods. Encapsulation protects invariants (rules you want to keep true).
  ```java
  class GradeBook {
      private final Map<String, Integer> grades = new HashMap<>();

      public void record(String courseCode, int score) {
          if (score < 0 || score > 100) {
              throw new IllegalArgumentException("Score must be 0-100");
          }
          grades.put(courseCode, score);
      }

      public double average() {
          return grades.values().stream().mapToInt(x -> x).average().orElse(0);
      }
  }
  ```
  The map stays private; callers only see `record` and `average`, so no one can insert invalid data or bypass validation. A non-encapsulated anti-example would be making `grades` public: any class could then put negative scores into the map, breaking the average calculation.

- **Abstraction:** Highlighting what something does, not how. Interfaces, abstract classes, or well-documented public methods offer abstractions that let callers focus on the “what” and swap implementations without editing the call site.
  ```java
  interface TranscriptPrinter {
      void print(Student student);
  }

  class PdfTranscriptPrinter implements TranscriptPrinter {
      public void print(Student student) { /* render as PDF */ }
  }

  class HtmlTranscriptPrinter implements TranscriptPrinter {
      public void print(Student student) { /* render as HTML */ }
  }

  class TranscriptController {
      private final TranscriptPrinter printer;
      TranscriptController(TranscriptPrinter printer) { this.printer = printer; }
      void handleRequest(Student student) { printer.print(student); }
  }
  ```
  The controller only cares that printing happens. Whether the printer uses PDF, HTML, or even an email body is abstracted away. This separation is crucial for the Open/Closed Principle because new printer types can be added without modifying the controller.

- **Inheritance:** A class (“subclass”) reuses and extends behavior from another class (“superclass”). The subclass automatically gains the fields/methods of the superclass and can override specific behaviors.
  ```java
  class User {
      String email;
      void resetPassword() { /* shared logic */ }
  }

  class Faculty extends User {
      void approveEnrollment(Request request) { /* faculty-only behavior */ }

      @Override
      void resetPassword() {
          super.resetPassword();
          // extra logging for faculty accounts
      }
  }
  ```
  Use carefully: if the subclass cannot honor the parent’s promises, switch to composition. For instance, if `Faculty` should never expose `resetPassword`, inheritance may be the wrong tool.

- **Polymorphism:** Treating objects through a shared type so the runtime chooses the correct method. This allows you to extend behavior by plugging in new implementations rather than branching with `if/else`.
  ```java
  interface Shape { void draw(); }

  class Circle implements Shape {
      public void draw() { System.out.println("Drawing circle"); }
  }

  class Rectangle implements Shape {
      public void draw() { System.out.println("Drawing rectangle"); }
  }

  class Triangle implements Shape {
      public void draw() { System.out.println("Drawing triangle"); }
  }

  void paintAll(List<Shape> shapes) {
      for (Shape shape : shapes) {
          shape.draw(); // works regardless of the concrete class
      }
  }
  ```
  Adding `Triangle` required no changes to `paintAll`. This is polymorphism in action: callers depend on the interface, and each implementation provides its own behavior.

## Supporting Concepts
- **Interface:** A contract (method list with no implementation). Interfaces describe *capabilities* rather than concrete details.
  ```java
  interface PaymentGateway {
      void charge(String studentId, BigDecimal amount);
  }

  class StripeGateway implements PaymentGateway {
      public void charge(String studentId, BigDecimal amount) { /* invoke Stripe */ }
  }

  class MockGateway implements PaymentGateway {
      public void charge(String studentId, BigDecimal amount) { /* store call for tests */ }
  }
  ```
  Calling code depends on `PaymentGateway`, not on Stripe directly. We can swap in new gateways (PayPal, Razorpay) without changing the caller.

- **Abstract Class:** Mixes shared code with abstract methods; cannot be instantiated. Think “template with blanks.”
  ```java
  abstract class UniversityMember {
      private final String id;
      UniversityMember(String id) { this.id = id; }
      public String getId() { return id; }
      abstract String role();           // subclasses must define

      public String badgeLabel() {
          return role() + " #" + id;
      }
  }

  class StudentMember extends UniversityMember {
      StudentMember(String id) { super(id); }
      String role() { return "Student"; }
  }
  ```
  `badgeLabel()` is real code shared across subclasses, while `role()` is abstract and forces each subclass to provide its own wording.

- **Composition:** Building objects by combining other objects (a “has-a” relationship) and delegating work to them.
  ```java
  class Course {
      private final Schedule schedule;
      private final Instructor instructor;

      Course(Schedule schedule, Instructor instructor) {
          this.schedule = schedule;
          this.instructor = instructor;
      }

      boolean conflictsWith(Course other) {
          return schedule.overlaps(other.schedule);
      }
  }
  ```
  The `Course` does not inherit from `Schedule`; it simply holds one and delegates `overlaps` checks to it.

- **Aggregation vs Composition:** Aggregation is a weaker relationship where each part can live independently.
  ```java
  class Cohort {
      private final List<Student> students; // students survive even if cohort dissolves
  }
  ```
  Composition implies strict ownership.
  ```java
  class Order {
      private final List<OrderLine> lines = new ArrayList<>();
      void addLine(OrderLine line) { lines.add(line); }
      // removing Order should delete its OrderLines
  }
  ```
  When you hear “aggregate,” think “grouping of peers.” When you hear “composed of,” think “whole controls the lifecycle.”

- **Constructor & Injection:** Constructors set up required state or dependencies. “Dependency injection” simply means we pass collaborators in rather than creating them inside the class.
  ```java
  class EnrollmentService {
      private final PaymentGateway paymentGateway;
      private final EnrollmentRepository repository;

      EnrollmentService(PaymentGateway paymentGateway,
                        EnrollmentRepository repository) {
          this.paymentGateway = paymentGateway; // dependency injection
          this.repository = repository;
      }
  }
  ```
  Because dependencies arrive via the constructor, we can supply fakes in tests or replace implementations later without editing `EnrollmentService`.

- **Access Modifiers:** Control visibility to enforce encapsulation.
  ```java
  public class Transcript {}          // visible everywhere
  class TranscriptFormatter {}        // package-private (no modifier)

  class RegistrarService {
      protected void audit() {}       // subclasses can call
      private void recalcGpa() {}     // same class only
  }
  ```
  Choosing a narrower modifier prevents accidental coupling: if a method is only for helpers within the package, keep it package-private so other modules cannot call it.

- **Static vs Instance:** `static` fields/methods belong to the class (shared), while instance members belong to each object (unique per instance).
  ```java
  class StudentIdGenerator {
      private static int sequence = 0;        // shared across instances
      static String nextId() { return "S" + (++sequence); }
  }

  class Student {
      private final String id = StudentIdGenerator.nextId(); // instance field
  }
  ```
  Use static for shared utilities or configuration; prefer instance members for per-object data so tests can isolate state.

- **Method Overloading vs Overriding:** Overloading = same method name, different parameter list (decided at compile time). Overriding = subclass providing a new implementation (decided at runtime).
  ```java
  class MessageSender {
      void send(String email) { /* overload #1 */ }
      void send(String email, Attachment attachment) { /* overload #2 */ }
  }

  class FancySender extends MessageSender {
      @Override
      void send(String email) { /* overriding parent behavior */ }
  }
  ```
  Remember: overloading lives in a single class; overriding crosses class boundaries (parent → child).

- **Mutability:** Decide whether an object can change. Immutable objects never change after construction, which makes reasoning and sharing across threads easier.
  ```java
  final class ImmutableGrade {
      private final String course;
      private final int score;

      ImmutableGrade(String course, int score) {
          this.course = course;
          this.score = score;
      }

      public int score() { return score; }
  }

  class MutableGrade {
      private int score;
      void updateScore(int newScore) { this.score = newScore; }
  }
  ```
  Immutable objects simplify reasoning but may require builders or copy methods to “change” values (by creating new instances).

## Collaboration Vocabulary
- **Dependency:** Another class or service this class needs to get work done.
  ```java
  class TranscriptService {
      private final TranscriptRepository repository; // dependency

      TranscriptService(TranscriptRepository repository) {
          this.repository = repository;
      }

      Transcript fetch(String studentId) {
          return repository.findByStudentId(studentId);
      }
  }
  ```
  Drawing dependencies as arrows on a diagram helps ensure we do not create cycles (A depends on B depends on A), which are hard to test.

- **Responsibility:** The single cohesive job of a class. If `NotificationService` suddenly starts parsing transcripts, it carries two responsibilities and likely violates SRP. Ask “which team would call me if this feature broke?” If the answer is “multiple teams,” the class probably has too many responsibilities.

- **Message / Method Call:** Objects “talk” by sending messages (method calls). Thinking in messages keeps APIs intention-revealing.
  ```java
  notifier.send("Enrollment confirmed");
  receiptEmail.deliverTo(student.getEmail());
  ```
  In diagrams you may see UML arrows labeled with method names—those represent messages between collaborators.

- **Contract:** The promises a class or interface makes: valid inputs, expected outputs, side effects allowed, and exceptions thrown.
  ```java
  interface Notifier {
      // contract: send should not throw on empty message and must deliver once
      void send(String message);
  }
  ```
  Breaking the contract (throwing unchecked exceptions, changing meanings) causes LSP issues and surprises callers.

- **Module vs Package:** In this repo, a *module* is a folder like `src/billing` that groups code by feature. Inside Java files we still declare packages such as `package com.edu.billing;`. Different modules can share a package, but keeping module boundaries aligned with package names avoids accidental cross-dependencies.

- **API Surface:** The public classes/methods other teams can call. Minimizing the surface (e.g., only exposing `RegistrationFacade` with a handful of methods) allows internal refactors without breaking consumers. Whenever you add `public` members, ask whether they truly belong in the shared API.

## Design Heuristics & Jargon You Will See
- **Cohesion:** Do the members of a class relate to one idea?
  ```java
  class ScheduleCalculator {
      Duration totalLabTime(List<Course> courses) { /* ... */ }
      Duration totalLectureTime(List<Course> courses) { /* ... */ }
  }
  ```
  Both methods manipulate schedules, so cohesion is high. A low-cohesion example would be a `CampusUtils` class that formats dates, calculates tuition, and sends emails—three unrelated topics.

- **Coupling:** How strongly classes depend on each other.
  ```java
  class HardCoupledService {
      private final MongoClient client = new MongoClient(...); // tight coupling
  }

  class LooseCoupledService {
      private final CourseRepository repository; // interface -> loose
  }
  ```
  Lower coupling (especially via interfaces) improves testability and aligns with Dependency Inversion.

- **Layering:** Structuring code in tiers (controllers, services, repositories). Each layer depends on the one below.
  ```java
  class EnrollmentController {
      private final EnrollmentService service;
      Response enroll(EnrollmentRequestDto dto) {
          service.enroll(dto.studentId, dto.courseCodes);
          return Response.accepted();
      }
  }
  ```
  Controllers handle HTTP, services implement business rules, repositories deal with storage. Skipping layers (e.g., controller using repository directly) usually increases coupling.

- **Data Transfer Object (DTO):**
  ```java
  class EnrollmentRequestDto {
      public String studentId;
      public List<String> courseCodes;
      // no domain logic; just carries data between API and service layers
  }
  ```
  DTOs protect the domain model from external schemas. If the API changes, you update the DTO without touching core domain classes.

- **Domain Model:** Core concepts represented in code, often rich with behavior.
  ```java
  class Enrollment {
      private final Student student;
      private final Course course;
      private final LocalDate date;

      void drop(LocalDate onDate) { /* enforce rules */ }
      boolean isActive() { /* ... */ }
  }
  ```
  Domain classes should read like the language your stakeholders use (e.g., registrar, finance).

- **Service / Manager:** Coordinates other components.
  ```java
  class EnrollmentService {
      private final TuitionStrategy strategy;
      private final PaymentGateway gateway;
      private final EnrollmentRepository repository;

      void enroll(Student student, Course course) {
          BigDecimal tuition = strategy.calculate(student);
          gateway.charge(student.getId(), tuition);
          repository.save(new Enrollment(student, course));
      }
  }
  ```
  Notice how the service delegates actual persistence and billing to other abstractions.

- **Repository / DAO:** Encapsulates persistence and shields the domain from SQL/HTTP specifics.
  ```java
  interface EnrollmentRepository {
      void save(Enrollment enrollment);
      List<Enrollment> findByStudent(String studentId);
  }
  ```
  Implementation examples might include `JpaEnrollmentRepository`, `MongoEnrollmentRepository`, or an in-memory fake for tests.

- **Factory:** Creates complex objects so construction logic stays in one place.
  ```java
  class TranscriptFactory {
      Transcript create(Student student, List<Course> courses) {
          Transcript transcript = new Transcript(student);
          for (Course course : courses) {
              transcript.addLine(course.code(), course.grade());
          }
          return transcript;
      }
  }
  ```
  Factories can also enforce invariants (e.g., ensuring required dependencies are present) before returning the object.

- **Strategy / Policy:** A pluggable algorithm packaged as an object.
  ```java
  interface TuitionStrategy { BigDecimal calculate(Student student); }
  class InStateStrategy implements TuitionStrategy { /* cheaper */ }
  class InternationalStrategy implements TuitionStrategy { /* higher */ }
  class ScholarshipStrategy implements TuitionStrategy { /* subtract award */ }
  ```
  Plug different strategies into services to follow OCP and avoid massive `switch` statements.

- **Adapter:** Wraps a third-party API so the rest of the codebase uses our own interface.
  ```java
  class LegacySmsAdapter implements MessageChannel {
      private final LegacySmsClient client;
      public LegacySmsAdapter(LegacySmsClient client) { this.client = client; }
      public void send(String message) { client.queueSms(message); }
  }
  ```
  Without an adapter, the legacy client’s API might leak through the system, forcing every caller to know about its quirks.

- **Anti-patterns:** Warning labels.
  - **God Object:** `CampusService` with 2,000 lines handling billing, dorms, and cafeteria indicates low cohesion and often violates SRP, ISP, and DIP.
  - **Shotgun Surgery:** Need to add a new fee? If it forces edits to ten unrelated classes, coupling is too high. Refactor toward strategies or modular responsibilities to localize change.

## How to Use This Doc
When later guides mention “inject the dependency,” “split the responsibilities,” or “swap the strategy,” revisit this page if any term feels fuzzy. Treat it as your personal glossary; feel free to add new terms or Java examples as you explore more advanced topics such as design patterns, concurrency, or domain-driven design.
