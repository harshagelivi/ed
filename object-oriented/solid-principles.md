# SOLID Principles

SOLID is a memory trick for five habits that keep object-oriented code flexible. In this guide, **class** means “a Java file with state plus behavior,” **module** means “any grouping of code such as a package,” **interface** means “a contract describing methods,” and **policy/strategy** means “a class that encapsulates a rule.” Whenever a term sounds like jargon, assume it simply names the role a class plays. When you are unsure whether a design is “good,” ask which SOLID rule it may be breaking.

## Single Responsibility Principle (SRP)
**Big idea:** Give each class one job so that a change in requirements impacts only one place. A “reason to change” is tied to a stakeholder (registrar, finance office, etc.) or a behavior (formatting, emailing, storing).

**Violation**
```java
class StudentProfileService {
    void updateProfile(Student student) { /* writes to DB */ }
    void sendWelcomeEmail(Student student) { /* email logic */ }
    void exportTranscript(Student student) { /* PDF logic */ }
}
```
Changing how emails work forces a redeploy of database code and PDF code. That is three unrelated reasons to change one class.

**Better**
```java
class StudentProfileRepository {
    void updateProfile(Student student) { /* DB only */ }
}

class WelcomeEmailSender {
    void send(Student student) { /* email only */ }
}

class TranscriptExporter {
    void export(Student student) { /* PDF only */ }
}
```
Keep collaborators small and focused, then compose them inside a service or controller.

**Another example:** A `CourseReportBuilder` that calculates GPAs *and* renders HTML violates SRP. Split it into `GpaCalculator` (number crunching) and `CourseReportTemplate` (presentation) so designers and analysts can change their pieces independently.

## Open/Closed Principle (OCP)
**Big idea:** Add new behavior by writing new classes, not by rewriting stable ones. “Open” means we can extend via inheritance or composition; “closed” means the tested class does not need edits.

**Violation**
```java
class TuitionCalculator {
    double calculate(String program, double base) {
        if (program.equals("CS")) {
            return base * 1.1;
        }
        if (program.equals("ART")) {
            return base * 0.9;
        }
        // every new program means editing this method
        return base;
    }
}
```
Every new program means touching tested code, inviting bugs.

**Better**
```java
interface TuitionPolicy {
    double adjust(double base);
}

class CsPolicy implements TuitionPolicy {
    public double adjust(double base) {
        return base * 1.1;
    }
}

class ArtPolicy implements TuitionPolicy {
    public double adjust(double base) {
        return base * 0.9;
    }
}

class TuitionCalculator {
    double calculate(TuitionPolicy policy, double base) {
        return policy.adjust(base);
    }
}
```
Existing code stays closed; new behavior arrives through new policy classes.

**Another example:** Suppose `AlertService` switches on `alertType` (`EMAIL`, `SMS`, `PUSH`). Whenever a new channel appears, the switch grows. Refactor to an `AlertChannel` interface (`send(Alert alert)`) and register classes like `EmailChannel`, `SmsChannel`, or future ones such as `WhatsAppChannel` without touching `AlertService`.

## Liskov Substitution Principle (LSP)
**Big idea:** Subclasses must behave like the base type promises. Swapping them should not surprise callers. If the base contract says “this method saves data,” the subclass must truly save, not throw.

**Violation**
```java
class FileStore {
    void save(String data) { /* writes data */ }
}

class ReadOnlyFileStore extends FileStore {
    @Override
    void save(String data) {
        throw new UnsupportedOperationException();
    }
}
```
`ReadOnlyFileStore` cannot actually “save,” so any code expecting `FileStore` behavior now breaks.

**Better**
```java
interface WritableStore {
    void save(String data);
}

interface ReadableStore {
    String read();
}

class MutableFileStore implements WritableStore, ReadableStore {
    /* read + write */
}

class ArchiveFileStore implements ReadableStore {
    /* read only */
}
```
Split behaviors into the promises the class can satisfy, then implement only the ones that fit.

**Another example:** Imagine `class FastQueue extends Queue` that silently drops items when full. Callers relying on `Queue` semantics (e.g., blocking until space is available) now see lost messages. Instead of inheritance, expose a new `DroppingQueue` interface so expectations remain consistent.

## Interface Segregation Principle (ISP)
**Big idea:** Clients should depend on the smallest interface that meets their needs. When students see “fat interface,” think “menu with too many required options.”

**Violation**
```java
interface CampusMachine {
    void print(Document document);
    void scan();
    void fax(String number);
}

class LibraryPrinter implements CampusMachine {
    public void print(Document document) { /* ok */ }
    public void scan() { throw new UnsupportedOperationException(); }
    public void fax(String number) { throw new UnsupportedOperationException(); }
}
```
Consumers must handle exceptions or ignore methods they never wanted.

**Better**
```java
interface Printer {
    void print(Document document);
}

interface Scanner {
    void scan();
}

interface Fax {
    void fax(String number);
}

class LibraryPrinter implements Printer {
    public void print(Document document) { /* ... */ }
}
```
Now each client chooses exactly what it needs; no fake implementations required.

**Another example:** A `StudentPortalClient` interface with `payFees()`, `enrollCourses()`, and `submitHousingRequest()` forces kiosk software (which only pays fees) to depend on course enrollment code. Break it into `BillingClient`, `EnrollmentClient`, and `HousingClient` so deployments ship minimal functionality.

## Dependency Inversion Principle (DIP)
**Big idea:** High-level classes (business logic) should not depend on low-level details (frameworks or drivers); both should depend on abstractions. An “abstraction” can be an interface or an abstract class.

**Violation**
```java
class NotificationService {
    private final SmtpClient smtp = new SmtpClient("smtp.school.edu");

    void notify(Student student) {
        smtp.send("Welcome " + student.getName());
    }
}
```
If you later switch to a push notification provider, you must edit this class.

**Better**
```java
interface MessageChannel {
    void send(String message);
}

class SmtpChannel implements MessageChannel {
    public void send(String message) { /* uses SMTP */ }
}

class PushChannel implements MessageChannel {
    public void send(String message) { /* uses push API */ }
}

class NotificationService {
    private final MessageChannel channel;

    NotificationService(MessageChannel channel) {
        this.channel = channel;
    }

    void notify(Student student) {
        channel.send("Welcome " + student.getName());
    }
}
```
Tests can inject a fake channel, and future providers require new classes, not risky edits.

**Another example:** A `AttendanceReporter` that talks directly to `JdbcConnection` cannot run in-memory tests or switch databases without edits. Introduce a `AttendanceRepository` interface with methods such as `List<AttendanceRecord> findByCourse(...)`, then supply `JdbcAttendanceRepository`, `MongoAttendanceRepository`, or `FakeAttendanceRepository` depending on the environment.

## More Examples & Thought Experiments
- **SRP & Campus Life:** A `DormManager` class that both assigns rooms and schedules maintenance will be asked to change for unrelated reasons. Extract a `MaintenanceScheduler` even if it only calls a stored procedure; separation clarifies intent.
- **SRP & Lab Checkouts:** A `LabAssetService` that checks items in/out and prints overdue letters mixes two workflows. Separate a `LabInventory` (physical tracking) and a `LabNotificationService` (communication).
- **OCP & Scholarships:** Instead of editing a `ScholarshipService` every semester, design `ScholarshipRule` implementations (`MeritRule`, `AthleteRule`, `EmergencyFundRule`). Register them in a list and let the service loop over whatever the configuration supplies.
- **OCP & Cafeteria Pricing:** Hard-coding “Meatless Monday” discounts inside `CafeteriaBilling` forces edits every time the dining hall invents a promotion. Create `PricingModifier` implementations (`HolidayModifier`, `LoyaltyModifier`, etc.) and plug them in through configuration.
- **LSP & Sensors:** If `TemperatureSensor` promises readings every second, do not subclass it with `LazyTemperatureSensor` that buffers for a minute. Prefer composition: wrap the sensor and expose a new interface `AveragedTemperatureSource`.
- **LSP & Payments:** Subclassing `PaymentGateway` with `TestGateway` that always returns success breaks fraud detection. Instead, have `FakePaymentGateway` implement a separate `PaymentProcessor` interface used only in tests.
- **ISP & Mobile Apps:** A `CampusAppApi` that exposes `postGrades`, `downloadTranscript`, `issueParkingPermit`, and `reserveMealSlot` forces simple kiosk apps to depend on endpoints they cannot call. Provide smaller interfaces such as `GradePublishingApi` or `ParkingApi`.
- **ISP & Club Management:** A `ClubOperations` interface with `scheduleMeeting`, `collectFees`, `assignCoach` overloads volunteers. Break it into `MeetingScheduler`, `Treasury`, and `CoachingCoordinator` so each team consumes only what it needs.
- **DIP & Data Storage:** Suppose `CourseCatalog` writes straight to `MongoClient`. Introduce `CourseRepository` as an interface, then implement `MongoCourseRepository` and `InMemoryCourseRepository`. Integration tests can use the in-memory version, while production injects MongoDB.
- **DIP & Logging:** A `GradeService` that instantiates `new FileWriter("grades.log")` cannot be reused in cloud environments. Depend on a `Logger` interface so production injects CloudWatch, while tests inject a simple `ListLogger`.

When reading or writing Java, keep circling back to these questions: “Does this class have one reason to change? Can I extend behavior without edits? Can I swap implementations safely? Am I forcing clients to depend on things they do not use? Do high-level policies depend on concrete tools?” Answering those aloud is often enough to spot the SOLID violation you need to fix.
