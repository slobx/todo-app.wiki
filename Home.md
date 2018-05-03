# General Programming
- Opisati standardnu arhitekturu racunara.

**_Computer architecture is a specification detailing how a set of software and hardware technology standards interact to form a computer system or platform. In short, computer architecture refers to how a computer system is designed and what technologies it is compatible with. The main components in a typical computer system are the processor, memory, input/output devices, and the communication channels that connect them._**


_**The processor is the workhorse of the system; it is the component that executes a program by performing arithmetic and logical operations on data. It is the only component that creates new information by combining or modifying current information. In a typical system there will be only one processor, known at the central processing unit, or CPU. Modern high performance systems, for example vector processors and parallel processors, often have more than one processor. Systems with only one processor are serial processors, or, especially among computational scientists, scalar processors.**_
_**Memory is a passive component that simply stores information until it is requested by another part of the system. During normal operations it feeds instructions and data to the processor, and at other times it is the source or destination of data transferred by I/O devices. Information in a memory is accessed by its address. In programming language terms, one can view memory as a one-dimensional array M. A processor's request to the memory might be send the instruction at location M[1000] or a disk controller's request might be store the following block of data in locations M[0] through M[255].**_

**_Input/output (I/O) devices transfer information without altering it between the external world and one or more internal components. I/O devices can be secondary memories, for example disks and tapes, or devices used to communicate directly with users, such as video displays, keyboards, and mouses._**

**_The communication channels that tie the system together can either be simple links that connect two devices or more complex switches that interconnect several components and allow any two of them to communicate at a given point in time. When a switch is configured to allow two devices to exchange information, all other devices that rely on the switch are blocked, i.e. they must wait until the switch can be reconfigured._**

- Navesti tipove memorija koje su u upotrebi pri radu racunara.
- Opisati ciklus izvrsavanja instrukcija u procesoru.
- Sta se desava kada se na kucistu racunara pritisne "power" dugme?
- Sta se desava kada se pritisne tipka na tastaturi?

The keyboard has its own processor and circuitry, a majority of which forms an important component called key matrix. The key matrix is a collection of circuits under the keyboard, which is broken at a specific point under every key, which results in making the circuit incomplete. When you press any particular key, it completes this circuit, thus, enabling the processor to determine the location of the key that was pressed.
The key matrix has a corresponding chart or character map that is stored in the read-only memory (ROM) of the computer. When you press a key, a switch is pressed, which completes the circuit and allows a tiny amount of current to flow.The processor looks up the position of the circuit that was closed, or completed, with the character map, and determines which key was pressed.
A microprocessor analyzes the position of the keys pressed and sends this information to the computer, where it is sent to something called the 'keyboard controller'. A keyboard controller is a device that interfaces a keyboard to a computer. Its main function is to inform the computer when a key is pressed or released. When data from the keyboard arrives, the controller raises an interrupt (a keyboard interrupt) to allow the CPU to handle the input.

![](https://cdn4.explainthatstuff.com/how-computer-keyboard-works.gif)


- Sta je to `virtuelna memorija`?
- Opisati razliku izmedju **process**-a i **thread**-a.
- Koja je razlika izmedju **multiprocessing**-a i **multithreading**-a?
- Sta je to **spooling**?
- Opisati razliku izmedju **TCP/IP** i **UDP** protokola.
- Koja je razlika izmedju **IP4** i **IP6** protokola?
- Sta je to **DNS**?
- Sta se desava kada se u _Web browser_-u u _address bar_ unese https://www.google.rs/search?q=example i pritisne `ENTER`?
- Sta je to **ephemeral port**?
- Sta je to **HTTPS**?
- Sta je to "kriptografija"?
- Navesti osnovne elemente web security-ja.
- Koji su glavni problemi _networking_-a?
- Sta je to **Garbage Collector**?
- Koja je razlika izmedju "Pass by Value" i "Pass by Reference"?
- Koja je razlika izmedju interpretera i kompajlera?
- SOLID
- DRY
- KISS
- Programske paradigme (procedularno programiranje, objektno orjentisano programiranje, funkcionalno programiranje, deklerativno programiranje)
- Abstract class vs interface
- Virtual method
- Static method vs instance method
- Method overload vs override
- Design patterns (singleton, factory, decorator)
- Sta je to `unit testing`?
- Sta je to Continuous Integration / Continuous Delivery? Kako se `unit testing` uklapa u CI/CD?
- https://www.d.umn.edu/~gshute/softeng/principles.html
- https://en.wikipedia.org/wiki/Scrum_(software_development)
- https://try.github.io/levels/1/challenges/1

# Algorithms and Data Structures
- min/max of two numbers
- is positive/negative number
- sum of numbers array
- min/max of numbers array
- bubble sort
- min/max of numbers array using sort
- swap two numbers
- swap two numbers without using third variable
- string to integer conversion
- string reversal
- string reversal in place
- check if string is a palindrome
- check if string is an anagram
- binary search
- word counter (count number of words in a file)
- fizz-buzz
- custom implementation of linked list
- custom implementation of stack
- linked list vs array
- Euclidean algorithm
- Fibonacci numbers
- Sta je to algorithm complexity?

# Technical Interview Questions
- https://www.toptal.com/html5/interview-questions  
- https://www.toptal.com/css/interview-questions  
- https://www.toptal.com/javascript/interview-questions  
- https://www.toptal.com/react/interview-questions  
- https://www.toptal.com/web/interview-questions  
- https://www.thesoftwareguild.com/faq/common-interview-questions-for-programmers/ 