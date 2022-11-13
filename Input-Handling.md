# Input Handling

FRIDAY handles user requests in a unique and extremely modular way. Input from the user gets sent to the assistant, which handles it to an interpreter. The interpreter is tasked with identifying the type of input (whether it was a debug command or a regular request). If it turns out to be a debug command, the input is handled to the command handler which will take care of it and give back an output. If it turns out to be a request instead, the input is handled to the request handler. An additional handler called a context handler runs ahead of these two and redirects inputs to either the command handler or directly to a response engine based on contextual information it has stored that matches with the input.

## Flow

- Input → **[Input Interpreter]** → **[Context Handler]** → **[Command Handler]** → Output
  - _Input is identified to contain contextual information and is recognized as a debug command and handled to the command handler which produces an output._
- Input → **[Input Interpreter]** → **[Context Handler]** → **[Response Engine]** → Output
  - _Input is identified to contain contextual information and is recognized as a request and handled directly to the response engine which produces an output._
- Input → **[Input Interpreter]** → **[Command Handler]** → Output
  - _Input is recognized as a debug command and handled by the command handler which produces an output._
- Input → **[Input Interpreter]** → **[Request Handler]** → **[Response Engine]** → Output
  - _Input is recognized as a request and handled by the request handler, which gives it to the proper response engine, producing an output._
- Input → **[Input Interpreter]** → Output/Exit
  - _A special case for the input interpreter that realizes that the user input requests to terminate the assistant, fulfilling the request._

![Screen](https://github.com/waterrmalann/friday/blob/main/documentation/input_flow.jpg)

## **Driver / Interface**

The interface available to the user as a software application that allows for communication with the assistant is the driver/interface. Almost any kind of user interface is supported as the assistant has a simple API which allows for easy setup of instances. The interface is also responsible for implementing additional non-core features like text-to-speech and speech-to-text, translations (will be built into the core in the future), accessibility and shortcuts, etc...

There is one functional interface available to the assistant, with additional interfaces being worked on.

- **Console Driver [Windows / Linux]**
    - A Command Line Interface (CLI) that uses an active command line to communicate with the assistant through text. Text-2-Speech and Voice Recognition are planned features.
- **Desktop Driver [Windows / Linux]** (Work In Progress)
    - A Graphical User Interface (GUI) written in Qt for Python that is similar to the Console Driver in terms of functionality but much more nicer looking and presentable.  
- **Web Driver [Windows / Linux / OSX / Android / iOS]** (Work In Progress)
    - A web interface in HTML, CSS, and JavaScript that runs an instance of the assistant on the cloud instead of the local machine, allowing for use on any platform. 

### **Intent Interpreter**

A component that is plugged into the assistant that attempts to understand and identify what kind of input was given to it by the driver/interface. It matches the input against the active input handlers and given to the handler that passes the check.

The benefit of having an intent interpreter is that user input can be intercepted and pre-processed or sent to various handlers before it is actually processed for an output.

#### **Input Handlers**

Input handlers are responsible for the actual processing done on the user input which is then given an output.

The primary handlers built-into Friday are:

- **Command Handler:** Handles slash-commands intended for debugging/development purposes. Commands may be defined and attached to the handler which is then attached to the input interpreter.
- **Response Handler:** Responsible for actual interactions done with the user such as listening to requests, providing assistance to the user, and doing all kinds of activities that the assistant can perform.
    - Response Handlers are further complicated with swappable **"Response Engines"** such as the **"Skill Based Response Engine (or SBRE)"** or the **"Simpleton Response Engine (or SRE)"**. *They will be further explained in detail below.*
- **Context Handler:** A special handler that has the privillege of taking priority over other handlers and redirecting inputs to any input handler it wishes. This handler helps the assistant stay realistic and keep track of chained-inputs that may be related to each other. For example a user may ask "Who is Alan Turing?" followed by "What was he known for?". The assistant won't understand the relation between the two inputs without the help of a context handler that can process them and hand them to the right part of the right handler.

Potential input handlers that can be added in the future:

- **Chat Handler:** An AIML or chatbot database assisted handler that can have meaningless but realistic conversations with the user like a chatbot.

- **Query Handler:** A separate handler to handle informational questions like "What is my name?" or "How old are you?" allowing for dynamically processed answers.

#### **Response Engines of Response Handlers**

There are two functional and stable response engines already available to the assistant.

- **Skill Based Response Engine (SBRE) *[default]***
    - Heavily modular and extendable response engine that depends on individual "skill files" for each ability of the assistant. Skill files are python files that inherit from the Skill class and plugs into the assistant to provide a certain functionality triggered by specified commands that match in the user input. A skill may be something as simple as telling the assistant to flip a coin to something complex as a password manager or an AI image enhancer.
- **Simpleton Response Engine (SRE)**
    - Super simple response engine used mainly for demonstration and debugging purposes. Doesn't take advantage of modular skills functionality and instead opts for the old school long chain of if-else statements to check for specific content in user input to perform actions. Useful for demonstration and testing purposes, not recommended for normal usage.
