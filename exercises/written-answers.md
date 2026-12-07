# Written exercise answers

## 3. Relationships between classes

### 1. UML to Java

The method bodies below illustrate the declarations. The constructor in each subclass passes the starting balance to Account.

~~~java
abstract class Account {
    protected double balance;

    public Account(double balance) {
        this.balance = balance;
    }

    public void deposit(double amount) {
        balance += amount;
    }

    public abstract boolean withdraw(double amount);
}

interface InterestBearing {
    void addInterest();
}

class ChequingAccount extends Account {
    private double overdraftLimit;

    public ChequingAccount(double balance) {
        super(balance);
    }

    @Override
    public boolean withdraw(double amount) {
        if (amount > balance + overdraftLimit) return false;
        balance -= amount;
        return true;
    }
}

class SavingsAccount extends Account implements InterestBearing {
    private double rate;

    public SavingsAccount(double balance) {
        super(balance);
    }

    @Override
    public boolean withdraw(double amount) {
        if (amount > balance) return false;
        balance -= amount;
        return true;
    }

    @Override
    public void addInterest() {
        balance += balance * rate;
    }
}
~~~

### 2. Java to UML

[Vehicle class diagram](../plantuml/exercises/vehicles-uml-starter.puml)

## 8. Program specification

### 1. Library noun–verb analysis

- **Classes.** <u>Member</u>, <u>item</u>, <u>catalogue</u>, <u>hold</u>, <u>loan</u>, and <u>librarian</u>. A member directory handles login. A hold records the requester, and a loan records the borrower and due date.
- **Other nouns.** <u>Title</u>, <u>catalogue number</u>, and <u>member number</u> are attributes. A <u>late fee</u> is an amount on the member for this specification. <u>Books</u> and <u>DVDs</u> are formats with loan periods of 21 and 7 <u>days</u>, respectively. The <u>library</u> is the system boundary. A <u>reference-only item</u> is an item that lacks lending behaviour.
- **Responsibilities.** The member directory handles <u>log in</u> by member number. A lending item handles <u>borrow</u> by starting a loan with the correct due date. A member requests to <u>place a hold</u>, and the lending item checks the loan and stores the hold. A librarian asks the catalogue to <u>add new items</u> and asks the member record to <u>waive a late fee</u>. The catalogue enforces unique catalogue numbers.
- **Types.** Lending and reference items share their title and catalogue number through Item. LendingItem implements Borrowable. The format and loan period distinguish books from DVDs. Member and Librarian have different operations and no shared data specified here.

[Library class diagram](../plantuml/exercises/library-uml-starter.puml)

### 2. Hold walk-through

1. MemberDirectory looks up the member by member number.
2. Catalogue looks up the item by catalogue number. The request can continue for a LendingItem.
3. Member calls LendingItem to place a hold. LendingItem consults its current Loan. If the item is available, the system declines the hold.
4. LendingItem creates a Hold pointing to the Member, adds it to its ordered holds, and returns it. The system confirms the request.

LendingItem can answer whether it is out on loan from its current Loan. That makes the hold check local to the object that stores the queue. A loan register could answer by looking up active loans by catalogue number, which would make system-wide loan searches easier and require the hold operation to consult the register.

### 3. Reserve a study room

**Primary actor** — Student

**Preconditions** — The student is signed in and has selected a room, date, and time.

**Trigger** — The student submits the reservation request.

**Success outcome** — The selected time is reserved for the student and the system displays a confirmation.

1. The student submits the chosen room and time.
2. The system checks availability and reserves the room for the student as one operation.
3. The system displays confirmation with the room, date, and time.

**2a. The room was booked in the meantime.** The system tells the student that the slot is unavailable and lets them select a different time. It creates no reservation for this request.

**2b. The selected time has passed.** The system tells the student to choose a future time. It creates no reservation.

## 9. Design principles

### Java and SOLID

- A subclass constructor calls a superclass constructor to establish the superclass state. This supports Liskov substitution when the subclass also preserves the superclass's behavioural contract.
- Generics let a collection work with different element types without changing how the collection works. A bound lets the collection rely on the operations it needs.
- Private fields keep implementation details behind public methods. This helps callers depend on the public contract when the implementation changes.
- An interface reference lets high-level code depend on an abstraction, as Manager does when it calls IWorker.

### Report responsibilities

Report violates the Single Responsibility Principle. Report generation can change when the content changes, file writing when the storage rules change, and emailing when delivery changes. Keep generation in Report and put delivery in ReportFileWriter and ReportEmailer.

## 12. Design patterns

- **Factory.** Separate object construction from use. An abstract factory lets callers depend on interfaces for a related set of objects.
- **Builder.** Separate the steps for assembling a complex object from the object that will be used.
- **Strategy.** Put interchangeable algorithms behind the same interface so callers can switch behaviours and add new ones independently.
- **Observer.** Let the subject notify an observer interface so publishers can work with different subscribers.
- **Façade.** Give callers one entry point for a common task so they depend on fewer parts of the subsystem.
- **Adapter.** Keep a caller's expected interface and translate its requests to the interface the existing implementation provides.
