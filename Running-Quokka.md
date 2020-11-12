Quokka is made up of two main applications:

* **Quokka server**: The quokka server is the "main" quokka application. It is running as a _Flask_ application, and it includes things such as a REST API (used by the UI), a database (used to store device, host, and service information), and the "business logic", which is basically the code that "does stuff", such as responding to UI requests, and monitoring devices, hosts, and service. The quokka server is written entirely in **Python**.
* **Quokka UI**: The quokka UI is the functionality that makes the nifty user interface work. It is built on things that you don't have to understand now, such as react, material-UI, nodejs, and others. It is written in **Javascript**.
