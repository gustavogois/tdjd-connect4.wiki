# Welcome to the tdjd-connect4 wiki!

## Design – If It's Not Testable, It's Not Designed Well

Good applications in terms of quality are those that have been well designed. A good design means scalability, security, maintainability, and many other desired attributes.

We will explore how TDD leads developers to good design and best practices by implementing the same application using both the traditional and TDD approaches.

The following topics will be covered:

- Design considerations and principles
- The traditional development process
- The TDD approach using Hamcrest

### Design Principles

A software design principle is a rule or set of rules that work as a guide for software developers and push them towards smart and maintainable solutions. In other words, design principles are conditions that code must fulfill to be considered objectively well designed.

Most senior developers and experienced programmers know about software design principles and it's very likely that, independently of whether they practice TDD, they are applying them to their daily work. The TDD philosophy encourages programmers—even beginners—to follow some principles and good practices that make code cleaner and more readable. Those practices are enforced by the Red-Green-Refactor cycle.

The Red-Green-Refactor cycle advocates for small feature increments by introducing one test that fails at a time. Programmers add code fragments, as concise and short as possible, so neither the new test or the old ones do not fail anymore. And ultimately, they refactor the code, which consists of cleanup and improvement tasks such as duplication removal or code optimization.

As a result of the process, the code becomes easier to understand and safer to modify in the future. Let's take a look at some of the most popular software design principles.

#### You Ain't Gonna Need It
YAGNI is the acronym for the You Ain't Gonna Need It principle. It aims to erase all unnecessary code and focuses on the current functionalities, not the future ones. The less code you have, the less code you're going to maintain and the lower the probability that bugs will be introduced.

For more information on YAGNI, visit Martin Fowler's article available at http://martinfowler.com/bliki/Yagni.html

#### Don't Repeat Yourself
The idea behind the Don't Repeat Yourself (DRY) principle is to reuse the code you previously wrote instead of repeating it. The benefits are less code to maintain and the use of code that you know that already works, which is a great thing. It helps you to discover new abstraction levels inside your code.

For additional information, visit http://en.wikipedia.org/wiki/Don%27t_repeat_yourself.

#### Keep it simple, stupid
This principle has the confusing acronym of keep it simple, stupid (KISS) and states that things perform their function better if they are kept simple rather than complicated. It was coined by Kelly Johnson.

To read about the story behind this principle, visit http://en.wikipedia.org/wiki/KISS_principle.

#### Occam's razor
Although Occam's razor is a philosophical principle, not a software engineering one, it is still applicable to what we do. It is very similar to the previous principle, with the main statement being as follows:

"When you have two competing solutions to the same problem, the simpler one is the better."
– William of Ockham
For more information on Occam's razor, visit http://en.wikipedia.org/wiki/Occam%27s_razor.

#### SOLID principles
The word SOLID is an acronym invented by Robert C. Martin for the five basic principles of object-oriented programming. By following these five principles, a developer is more likely to create a great, durable, and maintainable application:

- Single Responsibility Principle: A class should have only a single reason to change.
- Open-Closed Principle: A class should be open for extension and closed for modification. This is attributed to Bertrand Meyer.
- Liskov Substitution Principle: This was created by Barbara Liskov, and she says a class should be replaceable by others that extend that class.
- Interface Segregation Principle: A few specific interfaces are preferable to one general-purpose interface.
- Dependency Inversion Principle: A class should depend on abstraction instead of implementation. This means that class dependencies must be focused on what is done and forget about how it is done.

For further information on SOLID or other related principles, visit http://butunclebob.com/ArticleS.UncleBob.PrinciplesOfOod.

The first four principles are part of the core of TDD thinking, since they aim to simplify the code we write. The last one is focused on classes construction and dependency relationships in the application assembly process.

All of these principles are applicable and desirable in both test and non-test driven development, because, apart from other benefits, they make our code more maintainable. The proper practical application of them is worth a whole book by itself. While we won't have time to go deep into it, we encourage you to investigate further.

We will see how TDD induces developers to put some of these principles into practice effortlessly. We will implement a small but fully functional version of the famous game Connect 4 with both the TDD and non-TDD approaches. 

## Connect 4

Connect 4 is a popular, very easy-to-play board game. The rules are limited and simple.

*Connect 4 is a two-player connection game in which the players first choose a color and then take turns dropping colored discs from the top into a seven column, six row, vertically suspended grid. The pieces fall straight down, occupying the next available space within the column. The objective of the game is to connect four of your own discs of the same color next to one another vertically, horizontally, or diagonally, before your opponent connects four of theirs.*

For further information on the game, visit Wikipedia (http://en.wikipedia.org/wiki/Connect_Four).

### Requirements
To code the two implementations of Connect 4, the game rules are transcribed as follows in the form of requirements. These requirements are the starting point for both the developments. We will go through the code with some explanations and compare both implementations at the end:

1. The board is composed of seven columns and six rows; all positions are empty.
2. Players introduce discs on the top of the columns. The introduced disc drops down the board if the column is empty. Future discs introduced in the same column will stack over the previous ones.
3. It is a two-person game, so there is one color for each player. One player uses red (R) and the other one uses green (G). Players alternate turns, inserting one disc every time.
4. We want feedback when either an event or an error occurs within the game. The output shows the status of the board after every move.
5. When no more discs can be inserted, the game finishes, and it is considered a draw.
6. If a player inserts a disc and connects more than three discs of his color in a straight vertical line, then that player wins.
7. The same happens in a horizontal line direction.
8. The same happens in a diagonal line direction.

### Test-last implementation of Connect 4

This is the traditional approach, focusing on problem-solving code rather than tests. Some people and companies forget about the value of automated testing and rely on users in what are called user acceptance tests.

This kind of user acceptance test consists of recreating real-world scenarios in a controlled environment, ideally identical to production. Some users perform a lot of different tasks to verify the correctness of the application. If any of these actions fail, then the code is not accepted, as it is breaking some functionality or it is not working as expected.

Moreover, a great number of these companies also use unit testing as a way to perform early regression checks. These unit tests are created after the development process and they try to cover as much code as possible. Last of all, code coverage analysis is executed to get a trace of what is actually covered by those unit tests. These companies follow a single rule of thumb: the bigger the code coverage, the better the quality delivered.

The main problem of this approach is that writing tests afterwards does nothing but demonstrates that the code behaves the way it has been programmed, which is not necessarily the way code is expected to behave. Also, focusing on code coverage leads to bad tests that turn our production code into immutable entities. Every modification we may want to add may cause several tests from different, unrelated parts of the code to fail. That fact means the cost of introducing changes becomes really high and performing any slight modification could end up being a nightmare and very expensive.

To demonstrate some points described earlier, let's implement the Connect 4 game using a TDD and not-TDD approach. The relevant code for each of the identified requirements is presented as we proceed further. This code isn't written incrementally, so some code snippets might contain a few code lines unrelated to the mentioned requirement. 

### The TDD or test-first implementation

At this time, we know how TDD works—writing tests before, implementation after tests, and refactoring later on. We are going to pass through the process and only show the final result for each requirement. It is left to you to figure out the iterative Red-Green-Refactor process. Let's make this more interesting, if possible, by using a Hamcrest framework in our tests.

#### Hamcrest

As described before, Tools, Frameworks, and Environment, Hamcrest improves our test's readability. It makes assertions more semantic and comprehensive when complexity is reduced by using matchers. When a test fails, the error shown becomes more expressive by interpreting the matchers used in the assertion. A message could also be added by the developer.

The Hamcrest library is full of different matchers for different object types and collections. Let's start coding and get a taste of it.