# General Programming

# - Opisati standardnu arhitekturu racunara.

**_Computer architecture is a specification detailing how a set of software and hardware technology standards interact to form a computer system or platform. In short, computer architecture refers to how a computer system is designed and what technologies it is compatible with. The main components in a typical computer system are the processor, memory, input/output devices, and the communication channels that connect them._**

![Computer architecture](http://cayfer.bilkent.edu.tr/~cayfer/ctp203/arch1.gif)


_**The processor is the workhorse of the system; it is the component that executes a program by performing arithmetic and logical operations on data. It is the only component that creates new information by combining or modifying current information. In a typical system there will be only one processor, known at the central processing unit, or CPU. Modern high performance systems, for example vector processors and parallel processors, often have more than one processor. Systems with only one processor are serial processors, or, especially among computational scientists, scalar processors.**_
_**Memory is a passive component that simply stores information until it is requested by another part of the system. During normal operations it feeds instructions and data to the processor, and at other times it is the source or destination of data transferred by I/O devices. Information in a memory is accessed by its address. In programming language terms, one can view memory as a one-dimensional array M. A processor's request to the memory might be send the instruction at location M[1000] or a disk controller's request might be store the following block of data in locations M[0] through M[255].**_

**_Input/output (I/O) devices transfer information without altering it between the external world and one or more internal components. I/O devices can be secondary memories, for example disks and tapes, or devices used to communicate directly with users, such as video displays, keyboards, and mouses._**

**_The communication channels that tie the system together can either be simple links that connect two devices or more complex switches that interconnect several components and allow any two of them to communicate at a given point in time. When a switch is configured to allow two devices to exchange information, all other devices that rely on the switch are blocked, i.e. they must wait until the switch can be reconfigured._**

# - Navesti tipove memorija koje su u upotrebi pri radu racunara.

_**Memory can be either volatile and non-volatile memory.**_
_**Volatile memory has several uses including as main memory. In addition to usually being faster than forms of mass storage such as a hard disk drive, volatility can protect sensitive information as it becomes unavailable on power-down. Most of the general-purpose random-access memory (RAM) is volatile**_

_**Non-volatile memory is typically used for the task of secondary storage, or long-term persistent storage. The most widely used form of primary storage today is a volatile form of random access memory (RAM), meaning that when the computer is shut down, anything contained in RAM is lost. However, most forms of non-volatile memory have limitations that make them unsuitable for use as primary storage. Typically, non-volatile memory costs more, provides lower performance, or has worse write endurance than volatile random access memory.
Non-volatile data storage can be categorized into electrically addressed systems (read-only memory) and mechanically addressed systems (hard disks, optical disc, magnetic tape, holographic memory, and such).Electrically addressed systems are expensive, but fast, whereas mechanically addressed systems have a low price per bit, but are slow.**_

![Types of memory](https://image.slidesharecdn.com/pdtvi-161014030427/95/memories-26-638.jpg?cb=1476414525)



# - Opisati ciklus izvrsavanja instrukcija u procesoru.

_**Each computer's CPU can have different cycles based on different instruction sets, but will be similar to the following cycle:**_

_**1. Fetch the instruction: The next instruction is fetched from the memory address that is currently stored in the program counter and stored into the instruction register. At the end of the fetch operation, the PC points to the next instruction that will be read at the next cycle.**_

_**2. Decode the instruction: During this cycle the encoded instruction present in the instruction register is interpreted by the decoder.**_

_**3. Read the effective address: In the case of a memory instruction (direct or indirect) the execution phase will be during the next clock pulse. If the instruction has an indirect address, the effective address is read from main memory, and any required data is fetched from main memory to be processed and then placed into data registers (clock pulse: T3). If the instruction is direct, nothing is done during this clock pulse. If this is an I/O instruction or a register instruction, the operation is performed during the clock pulse.**_

_**3. Execute the instruction: The control unit of the CPU passes the decoded information as a sequence of control signals to the relevant function units of the CPU to perform the actions required by the instruction such as reading values from registers, passing them to the ALU to perform mathematical or logic functions on them, and writing the result back to a register. If the ALU is involved, it sends a condition signal back to the CU. The result generated by the operation is stored in the main memory or sent to an output device. Based on the feedback from the ALU, the PC may be updated to a different address from which the next instruction will be fetched.**_

_**The cycle is then repeated.**_

![N/A](https://4.bp.blogspot.com/-jCBcenQK4mk/VyG3YpDMoeI/AAAAAAAAAW0/wXLHBDoHcyQIxu9WoQpMf1DpxWDIaAESACLcB/s1600/PKURoUB.png)

# - Sta se desava kada se na kucistu racunara pritisne "power" dugme?

_**When you first power up a PC, the machine goes through several  internal processes before it's ready for you to use. This is called the  boot process, or booting the PC. Boot is short for bootstrap, a  reference to the old adage, "Pull yourself up by the bootstraps," which  means to start something from the very beginning. The boot process is  controlled by the PC's basic input-output system (BIOS).**_
_**The BIOS is software stored on a flash memory chip. In a PC, the BIOS is  embedded on the motherboard. Occasionally, a PC manufacturer will  release an update for the BIOS, and you can carefully follow  instructions to "flash the BIOS" with the updated software.**_
_**Besides  controlling the boot process, the BIOS provides a basic configuration  interface for the PC's hardware components. In that interface, you can  configure such things as the order to read drives during boot and how  fast the processor should be allowed to run. Check your PC's  documentation to find out how to enter its BIOS interface. This  information is often displayed when you first boot the computer, too,  with a message such as, "Press DEL to enter Setup Menu."**_
_**The following is a summary of the boot process in a PC:**_

_**The power button activates the power supply in the PC, sending power to the motherboard and other components.**_
_**The  PC performs a power-on self-test (POST). The POST is a small computer  program within the BIOS that checks for hardware failures. A single beep  after the POST signals that everything's okay. Other beep sequences  signal a hardware failure, and PC repair specialists compare these  sequences with a chart to determine which component has failed.**_
_**The  PC displays information on the attached monitor showing details about  the boot process. These include the BIOS manufacturer and revision,  processor specs, the amount of RAM installed, and the drives detected.  Many PCs have replaced displaying this information with a splash screen  showing the manufacturer's logo. You can turn off the splash screen in  the BIOS settings if you'd rather see the text.**_
_**The BIOS  attempts to access the first sector of the drive designated as the boot  disk. The first sector is the first kilobytes of the disk in sequence,  if the drive is read sequentially starting with the first available  storage address. The boot disk is typically the same hard disk or  solid-state drive that contains your operating system. You can change  the boot disk by configuring the BIOS or interrupting the boot process  with a key sequence (often indicated on the boot screens).**_
_**The  BIOS confirms there's a bootstrap loader, or boot loader, in that first  sector of the boot disk, and it loads that boot loader into memory  (RAM). The boot loader is a small program designed to find and launch  the PC's operating system.**_
_**Once the boot loader is in memory,  the BIOS hands over its work to the boot loader, which in turn begins  loading the operating system into memory.**_
_**When the boot loader  finishes its task, it turns control of the PC over to the operating  system. Then, the OS is ready for user interaction.**_

# - Sta se desava kada se pritisne tipka na tastaturi?

**_The keyboard has its own processor and circuitry, a majority of which forms an important component called key matrix. The key matrix is a collection of circuits under the keyboard, which is broken at a specific point under every key, which results in making the circuit incomplete. When you press any particular key, it completes this circuit, thus, enabling the processor to determine the location of the key that was pressed.
The key matrix has a corresponding chart or character map that is stored in the read-only memory (ROM) of the computer. When you press a key, a switch is pressed, which completes the circuit and allows a tiny amount of current to flow.The processor looks up the position of the circuit that was closed, or completed, with the character map, and determines which key was pressed.
A microprocessor analyzes the position of the keys pressed and sends this information to the computer, where it is sent to something called the 'keyboard controller'. A keyboard controller is a device that interfaces a keyboard to a computer. Its main function is to inform the computer when a key is pressed or released. When data from the keyboard arrives, the controller raises an interrupt (a keyboard interrupt) to allow the CPU to handle the input._**

![](https://cdn4.explainthatstuff.com/how-computer-keyboard-works.gif)


# - Sta je to `virtuelna memorija`?

**_Because your computer has a finite amount of RAM, it is possible to run out of memory when too many programs are running at one time. This is where virtual memory comes in. Virtual memory increases the available memory your computer has by enlarging the "address space," or places in memory where data can be stored. It does this by using hard disk space for additional memory allocation. However, since the hard drive is much slower than the RAM, data stored in virtual memory must be mapped back to real memory in order to be used._**

**_The process of mapping data back and forth between the hard drive and the RAM takes longer than accessing it directly from the memory. This means that the more virtual memory is used, the more it will slow your computer down. While virtual memory enables your computer to run more programs than it could otherwise, it is best to have as much physical memory as possible. This allows your computer to run most programs directly from the RAM, avoiding the need to use virtual memory._**

![virtual memory](http://www.teach-ict.com/2016/images/diagrams/memory_virtualmemory.png)


# - Opisati razliku izmedju **process**-a i **thread**-a.

**_A process is an instance of a program that is being executed. It contains the program code and its current activity. A program is a collection of instructions; a process is the actual execution of those instructions. A thread is a component of a process.The threads are made of and exist within a process; every process has at least one. Multiple threads can also exist in a process and share resources such as memory, which helps in efficient communication between threads,  while each process has its own memory space._**

![process vs thread](http://www.differencebetween.info/sites/default/files/images/4/thread.jpg)


# - Koja je razlika izmedju **multiprocessing**-a i **multithreading**-a?

_**Multiprocessing and Multithreading both adds performance to the system. Multiprocessing is adding more number of or CPUs/processors to the system which increases the computing speed of the system. Multithreading is allowing a process to create more threads which increase the responsiveness of the system. I have figured some more differences between multiprocessing and multithreading which I have discussed with the help of comparison chart shown below.**_

![image](https://preview.ibb.co/b8L3on/1.png)

_**# Definition of Multiprocessing**_
_**A multiprocessing system is one which has more than two processors. The CPUs are added to the system to increase the computing speed of the system. Each CPU has its own set of registers and main memory. Just because CPUs are separate, it may happen that one CPU must not have anything to process and may sit idle and the other may be overloaded with the processes. In such cases, the processes and the resources are shared dynamically among the processors.**_

![image](https://techdifferences.com/wp-content/uploads/2017/01/multiprocessing.jpg)

_**Multiprocessing can be classified as symmetric multiprocessing and asymmetric multiprocessing. In symmetric multiprocessing, all processors are free to run any process in a system. In Asymmetric multiprocessing, there is a master-slave relationship among the processors. The master processor is responsible for allotting the process to slave processors.**_

_**If the processor has integrated memory controller then adding processor would increase the amount of addressable memory in the system. Multiprocessing can change the memory access model from uniform memory access to nonuniform memory access. The uniform memory access amounts the same time for accessing any RAM from any Processor. On the other hands, non-uniform memory access amounts longer time to access some part of memory than the other parts.**_

_**# Definition of Multithreading**_
_**Multithreading is the execution of multiple threads of a single process concurrently within the context of that process. Now let us first discuss what is a thread? A thread of a process means a code segment of a process, which has its own thread ID, program counter, registers and stack and can execute independently. But threads belonging to the same process has to share the belongings of that process like code, data, and system resources. Creating separate processes for each service request consumes time and exhaust system resources. Instead of incurring this overhead, it is more efficient to create threads of a process.**_

![image](https://techdifferences.com/wp-content/uploads/2017/01/Multithreading.jpg)

_**To understand the multithreading concept let us take an example of a word processor. A word processor, displays graphic, responds to keystrokes, and at the same time, it continues spelling and grammar checking. You do not have to open different word processors to do this concurrently. It does get happen in a single word processor with the help of multiple threads.**_
![image](https://techdifferences.com/wp-content/uploads/2017/01/multithreading.jpg)

_**Now let us take into consideration the benefits of multithreading. Multithreading increases the responsiveness as if one thread of a process is blocked or performing the lengthy operation, the process still continues. The second benefit of multithreading is resource sharing as several threads of a process share same code and data within the same address space.**_

_**Creating a thread is economical as it shares the code and data of the process to which they belong. So the system does not have to allocate resources separately for each thread. Multithreading can be increased on multiprocessing operating system. As multithreading on multiple CPUs increases parallelism.**_

![image](https://image.ibb.co/hGidM7/1.png)

# - Sta je to **spooling**?

_**Spooling is a process in which data is temporarily held to be used and executed by a device, program or the system. Data is sent to and stored in memory or other volatile storage until the program or computer requests it for execution.**_

_**"Spool" is technically an acronym for simultaneous peripheral operations online.**_

_**Spooling works like a typical request queue or spool where data, instructions and processes from multiple sources are accumulated for execution later on. Generally, the spool is maintained on the computer’s physical memory, buffers or the I/O device-specific interrupts. The spool is processed in ascending order, working on the basis of a FIFO (first in, first out) algorithm.**_

_**The most common implementation of spooling can be found in typical input/output devices such as the keyboard, mouse and printer. For example, in printer spooling, the documents/files that are sent to the printer are first stored in the memory or printer spooler. Once the printer is ready, it fetches the data from that spool and prints it.**_

# - Opisati razliku izmedju **TCP/IP** i **UDP** protokola.

**_Both TCP and UDP are protocols used for sending bits of data — known as packets — over the Internet. They both build on top of the Internet protocol._**
**_TCP stands for Transmission Control Protocol. It is a connection oriented and reliable protocol. Packets sent with TCP are tracked so no data is lost or corrupted in transit.TCP guarantees the recipient will receive the packets in order by numbering them. The recipient sends messages back to the sender saying it received the messages. If the sender does not get a correct response, it will resend the packets to ensure the recipient received them. Packets are also checked for errors. _**
**_UDP stands for User Datagram Protocol. The UDP protocol works similarly to TCP, but it throws all the error-checking stuff out. When using UDP, packets are just sent to the recipient. The sender will not wait to make sure the recipient received the packet — it will just continue sending the next packets. If some UDP packets is missing recipient can not ask for those packets again.There is no guarantee of getting all the packets and there is no way to ask for a packet again if some is missing, but losing all this overhead means the computers can communicate more quickly.UDP is used when speed is desirable and error correction is not necessary._**

![tcp vs udp](https://microchip.wdfiles.com/local--files/tcpip:tcp-vs-udp/TCP_vs_UDP.JPG)


# - Koja je razlika izmedju **IP4** i **IP6** protokola?

**_IPv4 stands for Internet Protocol version 4. IPv6 is the sixth revision to the Internet Protocol and the successor to IPv4. It functions similarly to IPv4 in that it provides the unique, numerical IP addresses necessary for Internet-enabled devices to communicate. However, it does sport one major difference: it utilizes 128-bit addresses.
IPv4 uses 32 bits for its Internet addresses. That means it can support 2^32 IP addresses in total — around 4.29 billion. That may seem like a lot, but all 4.29 billion IP addresses have now been assigned to various institutions, leading to the crisis we face today. IPv6 utilizes 128-bit Internet addresses. Therefore, it can support 2^128 Internet addresse.So there are more than enough IPv6 addresses to keep the Internet operational for a very, very long time._**

![ip4 vs ip6](https://www.juniper.net/assets/img/misc/ipv4-vs-ipv6.png)


# - Sta je to **DNS**?

_**Domain Name Servers (DNS) are the Internet's equivalent of a phone book. They maintain a directory of domain names and translate them to Internet Protocol (IP) addresses.**_

_**This is necessary because, although domain names are easy for people to remember, computers or machines, access websites based on IP addresses.**_

_**Information from all the domain name servers across the Internet are gathered together and housed at the Central Registry. Host companies and Internet Service Providers interact with the Central Registry on a regular schedule to get updated DNS information.**_

_**When you type in a web address, e.g., www.jimsbikes.com, your Internet Service Provider views the DNS associated with the domain name, translates it into a machine friendly IP address (for example 216.168.224.70 is the IP for jimsbikes.com) and directs your Internet connection to the correct website.**_

_**After you register a new domain name or when you update the DNS servers on your domain name, it usually takes about 12-36 hours for the domain name servers world-wide to be updated and able to access the information. This 36-hour period is referred to as propagation.**_

# - Sta se desava kada se u _Web browser_-u u _address bar_ unese https://www.google.rs/search?q=example i pritisne `ENTER`?

# - Sta je to **ephemeral port**?

_**An ephemeral port is a short-lived transport protocol port for Internet Protocol (IP) communications. Ephemeral ports are allocated automatically from a predefined range by the IP stack software. An ephemeral port is typically used by the Transmission Control Protocol (TCP), User Datagram Protocol (UDP), or the Stream Control Transmission Protocol (SCTP) as the port assignment for the client end of a client–server communication to a well-known port on a server.**_

_**On servers, ephemeral ports may also be used as the port assignment on the server end of a communication. This is done to continue communications with a client that initially connected to one of the server's well-known service listening ports. File Transfer Protocol (FTP) and Remote Procedure Call (RPC) applications are two protocols that can behave in this manner. Note that the term "server" here includes workstations running network services that receive connections initiated from other clients (e.g. Remote Desktop Protocol).**_

_**The allocations are temporary and only valid for the duration of the communication session. After completion (or timeout) of the communication session, the ports become available for reuse.[note 1] Since the ports are used on a per request basis they are also called dynamic ports.**_

# - Sta je to **HTTPS**?

**_Hyper Text Transfer Protocol Secure (HTTPS) is the secure version of HTTP, the protocol over which data is sent between your browser and the website that you are connected to. The 'S' at the end of HTTPS stands for 'Secure'. It means all communications between your browser and the website are encrypted. HTTPS is often used to protect highly confidential online transactions like online banking and online shopping order forms._**

![](https://www.instantssl.com/images/http-vs-https.png)

**_When a browser attempts to access a website that is secured by SSL, the browser and the web server establish an SSL connection using a process called an “SSL Handshake” (see diagram below). Note that the SSL Handshake is invisible to the user and happens instantaneously.
Essentially, three keys are used to set up the SSL connection: the public, private, and session keys. Anything encrypted with the public key can only be decrypted with the private key, and vice versa.
Because encrypting and decrypting with private and public key takes a lot of processing power, they are only used during the SSL Handshake to create a symmetric session key. After the secure connection is made, the session key is used to encrypt all transmitted data._**
 

**_1.	Browser connects to a web server (website) secured with SSL (https). Browser requests that the server identify itself._**

**_2.	Server sends a copy of its SSL Certificate, including the server’s public key._**

**_3.	Browser checks the certificate root against a list of trusted CAs and that the certificate is unexpired, unrevoked, and that its common name is valid for the website that it is connecting to. If the browser trusts the certificate, it creates, encrypts, and sends back a symmetric session key using the server’s public key._**

**_4.	Server decrypts the symmetric session key using its private key and sends back an acknowledgement encrypted with the session key to start the encrypted session._**

**_5.	Server and Browser now encrypt all transmitted data with the session key_**


# - Sta je to "kriptografija"?

**_Cryptography (from Greek kryptós - "hidden, secret" and graphein - "to write") is the practice and study of techniques for secure communication in the presence of third parties called adversaries. More generally, cryptography is about constructing and analyzing protocols that prevent third parties or the public from reading private messages. Applications of cryptography include electronic commerce, chip-based payment cards, digital currencies, computer passwords, and military communications._**

**_Encryption is a process through which information is secured by converting into a code to prevent unauthorized usage. Decryption is the process of decoding the information to read the original information._**

**_Symmetric-key cryptography refers to encryption methods in which both the sender and receiver share the same key (or, less commonly, in which their keys are different, but related in an easily computable way). Examples of popular symmetric-key algorithms include Twofish, Serpent, AES (Rijndael), Blowfish, CAST5, Kuznyechik, RC4, 3DES, Skipjack, Safer+/++ (Bluetooth), and IDEA._**



![symmetric key cryptography](https://www.ibm.com/support/knowledgecenter/en/SSB23S_1.1.0.14/gtps7/ssldig01.gif)

**_Asymmetric cryptography, also known as public key cryptography, uses public and private keys to encrypt and decrypt data. The keys are simply large numbers that have been paired together but are not identical (asymmetric). One key in the pair can be shared with everyone; it is called the public key. The other key in the pair is kept secret; it is called the private key. Either of the keys can be used to encrypt a message; the opposite key from the one used to encrypt the message is used for decryption. Examples of popular symmetric-key algorithms- RSA and DSA ( two of the most popular digital signature schemes)_**

![asymmetric cryptography](https://www.ibm.com/support/knowledgecenter/en/SSFKSJ_9.0.0/com.ibm.mq.sec.doc/q009800b.gif)

**_A cryptographic hash function is a kind of algorithm that can be run on a piece of data, like an individual file or a password, to produce a value called a checksum._**

**_The main use of a cryptographic hash function is to verify the authenticity of a piece of data. Two files can be assured to be identical only if the checksums generated from each file, using the same cryptographic hash function, are identical._**

**_Some commonly used cryptographic hash functions include MD5 and SHA-1, though many others also exist._**

![hash function](http://freecontent.manning.com/wp-content/uploads/Rosenbaum_CHaB_02.png)


# - Navesti osnovne elemente web security-ja.

# - Koji su glavni problemi _networking_-a?

# - Sta je to **Garbage Collector**?

**_Garbage collection is an automatic memory management feature in many modern programming languages. In older programming languages,  allocating and freeing memory is done manually by the programmer. Because this process is manually controlled, human error can introduce bugs in the code. Programs with an automatic garbage collector (GC) try to eliminate these bugs by automatically detecting when a piece of data is no longer needed. A GC has two goals: any unused memory should be freed, and no memory should be freed unless the program will not use it anymore._**


# - Koja je razlika izmedju "Pass by Value" i "Pass by Reference"?

_**Passing by value means that the value of the function parameter is copied into another location of your memory, and when accessing or modifying the variable within your function, only the copy is accessed/modified and the original value is left untouched. The value in the memory is copied to another location to be used within the function**_

_**Passing by reference means that the memory address of the variable (a pointer to the memory location) is passed to the function. This is unlike passing by value, where the value of a variable is passed on.**_

![](http://www.mathwarehouse.com/programming/images/pass-by-reference-vs-pass-by-value-animation.gif)

Links:

1. [Passing by value vs by reference](http://www.mathwarehouse.com/programming/passing-by-value-vs-by-reference-visual-explanation.php)
2. [JS-passing-by-value-vs-reference](https://codeburst.io/javascript-passing-by-value-vs-reference-explained-in-plain-english-8d00fd06a47c)

# - Koja je razlika izmedju interpretera i kompajlera?

**_A compiler is a software program that transforms high-level source code that is written by a developer in a high-level programming language into a low level object code (binary code) in machine language, which can be understood by the processor.
Interpreter is a program that directly executes instructions written in a programming language._**

![interpreter vs compiler](http://2.bp.blogspot.com/-52z40WcvZIg/T_fkh_8tREI/AAAAAAAAAF0/gL8ftE8FrP8/s1600/interpreter.gif)


# - SOLID

_**S - Single Responsibility Principle. A class should have one, and only one, reason to change, meaning that a class should have only one job **_

_**O - Open-Closed Principle. Objects or entities should be open for extension, but closed for modification.**_

_**L - Liskov Substitution Principle. Functions that use pointers to base classes must be able to use objects of derived classes without knowing it. Derived classes must be substitutable for their base classes.**_

_**I -  Interface Segregation Principle. A client should never be forced to implement an interface that it doesn't use or clients shouldn't be forced to depend on methods they do not use.**_

_**D - Dependency Inversion Principle. High level modules should not depend upon low level modules. Both should depend upon abstractions. Abstractions should not depend upon details. Details should depend upon abstractions.**_

Links:

1. [Solid-principles](https://hackernoon.com/solid-principles-made-easy-67b1246bcdf) 
2. [S-o-l-i-d the first five letters](https://scotch.io/bar-talk/s-o-l-i-d-the-first-five-principles-of-object-oriented-design)
3. [Solid class design](https://www.tomdalling.com/blog/software-design/solid-class-design-the-liskov-substitution-principle/)

# - DRY

_**Don't repeat yourself (DRY) is a principle of software development aimed at reducing repetition of software patterns. Every line of code that goes into an application must be maintained, and is a potential source of future bugs. Duplication needlessly bloats the codebase, resulting in more opportunities for bugs and adding accidental complexity to the system. DRY is achieved by introducing software patterns and abstraction into an application.**_

Links:

1. [DRY 1](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself) 
2. [DRY 2](http://programmer.97things.oreilly.com/wiki/index.php/Don't_Repeat_Yourself)

# - KISS

_**The "keep it simple stupid" (KISS) principle is a design rule that states that systems perform best when they have simple designs rather than complex ones. Applications that have too complicated designs eventually become difficult to maintain, expand and upgrade.**_

Links:

1. [KISS](https://www.techopedia.com/definition/20262/keep-it-simple-stupid-principle-kiss-principle)

# - Programske paradigme (procedularno programiranje, objektno orjentisano programiranje, funkcionalno programiranje, deklerativno programiranje)

_**Programming paradigms are a way to classify programming languages based on their features. Languages can be classified into multiple paradigms. Common programming paradigms are:**_

* _**Imperative which allows side effects (is a programming paradigm that uses statements that change a program's state). Imperative paradigm have two main features: they state the order in which operations occur, with constructs that explicitly control that order, and they allow side effects, in which state can be modified at one point in time, within one unit of code, and then later read at a different point in time inside a different unit of code.**_
   *    _**Object-oriented which groups code together with the state the code modifies. In object-oriented programming, code is organized into objects that contain state that is only modified by the code that is part of the object.**_
   *    _**Procedural which groups code into functions**_
* _**Declarative which does not state the order in which operations execute. Declarative paradigm do not state the order in which to execute operations. Instead, they supply a number of operations that are available in the system, along with the conditions under which each is allowed to execute.**_
   *    _**Functional which disallows side effects**_
   *    _**Logic which has a particular style of execution model coupled to a particular style of syntax and grammar**_
* _**Symbolic programming which has a particular style of syntax and grammar**_

Links:

1. [Programming paradigms 1](https://en.wikipedia.org/wiki/Programming_paradigm)
2. [Programming paradigms 2](https://www.mindmeister.com/36752844/programming-paradigms)

# - Abstract class vs interface

**_When we create an interface, we are basically creating a set of methods without any implementation that must be overridden by the implemented classes. The advantage is that it provides a way for a class to be a part of two classes: one from inheritance hierarchy and one from the interface._**

**_When we create an abstract class, we are creating a base class that might have one or more completed methods but at least one or more methods are left uncompleted and declared abstract. If all the methods of an abstract class are uncompleted then it is same as an interface. The purpose of an abstract class is to provide a base class definition for how a set of derived classes will work and then allow the programmers to fill the implementation in the derived classes._**


# - Virtual method

**_A virtual method is a declared class method that allows overriding by a method with the same derived class signature. Virtual methods are tools used to implement the polymorphism feature of an object-oriented language. A virtual method is used to override specified base class implementation when a runtime object is of the derived type. Thus, virtual methods facilitate the consistent functionality of a related object set.
An example of a virtual method implementation is classes Manager and Clerk, derived from the base class Employee with a CalculateSalary virtual method, which may be overridden in derived classes with the necessary logic for the appropriate type. A list of Employee type objects may be called at runtime to calculate a salary - without knowing the specific implementation type.
A pure virtual method is a virtual method that mandates a derived class to implement a method and does not allow instantiation of the base class, or abstract class._**


# - Static method vs instance method

_**Instance method are methods which require an object of its class to be created before it can be called. Static methods are the methods in Java that can be called without creating an object of class. Static method is declared with static keyword. Instance method is not with static keyword. Static method means which will exist as a single copy for a class. But instance methods exist as multiple copies depending on the number of instances created for that class. Instance method can be overridden since they are resolved using dynamic binding at run time. Static methods can not be overridden. But can be overloaded since they are resolved using static binding by compiler at compile time.**_

1. [Static methods vs Instance methods](https://www.geeksforgeeks.org/static-methods-vs-instance-methods-java/)
2. [Difference between static methods and instance methods](https://stackoverflow.com/questions/11993077/difference-between-static-methods-and-instance-methods)

# - Method overload vs override

_**Overloading occurs when two or more methods in one class have the same method name but different parameters.**_

_**Overriding means having two methods with the same method name and parameters. One of the methods is in the parent class and the other is in the child class. Overriding allows a child class to provide a specific implementation of a method that is already provided its parent class.**_

_**Overloaded method will be used at compile time, reference type determines which overloaded method will be used at compile time.Overloading happens at compile-time while Overriding happens at runtime: The binding of overloaded method call to its definition has happens at compile-time however binding of overridden method call to its definition happens at runtime.**_

Links:
 
1. [Overriding and overloading in java](https://www.programcreek.com/2009/02/overriding-and-overloading-in-java-with-examples/)
2. [Difference between method overloading and overriding](https://beginnersbook.com/2014/01/difference-between-method-overloading-and-overriding-in-java/)

# - Design patterns (singleton, factory, decorator)

_**Singleton pattern**_

_**Singleton pattern is a software design pattern that restricts the instantiation of a class to one object. An implementation of the singleton pattern must ensure that only one instance of the singleton class ever exists and**_
_**provide global access to that instance. The singleton design pattern describes how to solve problems like how to hide the constructor of the class or define a public static operation (getInstance()) that returns the sole instance of the class. State objects are often singletons**_

![](https://www.tutorialspoint.com/design_pattern/images/singleton_pattern_uml_diagram.jpg)

_**Factory pattern**_

_**Factory method pattern is a creational pattern that uses factory methods to deal with the problem of creating objects without having to specify the exact class of the object that will be created. This is done by creating objects by calling a factory method—either specified in an interface and implemented by child classes, or implemented in a base class and optionally overridden by derived classes—rather than by calling a constructor. The Factory Method design pattern solves problems like, how can an object be created so that subclasses can redefine which class to instantiate and how can a class defer instantiation to subclasses.**_

![](https://www.tutorialspoint.com/design_pattern/images/factory_pattern_uml_diagram.jpg)

_**Decorator pattern**_

_**Decorator pattern is a design pattern that allows behavior to be added to an individual object, either statically or dynamically, without affecting the behavior of other objects from the same class. The decorator pattern can be used to extend (decorate) the functionality of a certain object statically. This is achieved by designing a new Decorator class that wraps the original class. This pattern is designed so that multiple decorators can be stacked on top of each other, each time adding a new functionality to the overridden method(s). The decorator pattern is often useful for adhering to the Single Responsibility Principle, as it allows functionality to be divided between classes.**_

![](https://www.tutorialspoint.com/design_pattern/images/decorator_pattern_uml_diagram.jpg)

Links:

1. [Singleton pattern 1](https://en.wikipedia.org/wiki/Singleton_pattern)
2. [Singleton pattern 2](https://www.tutorialspoint.com/design_pattern/singleton_pattern.htm)
3. [Factory pattern 1](https://en.wikipedia.org/wiki/Factory_method_pattern)
4. [Factory pattern 2](https://www.tutorialspoint.com/design_pattern/factory_pattern.htm)
5. [Decorator pattern 1](https://en.wikipedia.org/wiki/Decorator_pattern)
6. [Decorator pattern 2](https://www.tutorialspoint.com/design_pattern/decorator_pattern.htm)

# - Sta je to `unit testing`?

_**Unit testing is a software development process in which the smallest testable parts of an application, called units, are individually and independently scrutinized for proper operation. Unit testing can be done manually but is often automated. Unit testing is a software testing method by which individual units of source code, sets of one or more computer program modules together with associated control data, usage procedures, and operating procedures, are tested to determine whether they are fit for use**_
_**Unit testing is a component of test-driven development (TDD), a pragmatic methodology that takes a meticulous approach to building a product by means of continual testing and revision.**_

![](https://www.tutorialspoint.com/software_testing_dictionary/images/unit_testing.jpg)

Links: 
1. [Unit-testing](https://searchsoftwarequality.techtarget.com/definition/unit-testing) 
2. [Unit-testing 2](https://www.tutorialspoint.com/software_testing_dictionary/unit_testing.htm)

# - Sta je to Continuous Integration / Continuous Delivery? Kako se `unit testing` uklapa u CI/CD?

_**Continuous integration - Developers practicing continuous integration merge their changes back to the main branch as often as possible. The developer's changes are validated by creating a build and running automated tests against the build. By doing so, you avoid the integration hell that usually happens when people wait for release day to merge their changes into the release branch. Continuous integration puts a great emphasis on testing automation to check that the application is not broken whenever new commits are integrated into the main branch.**_

_**Continuous delivery is an extension of continuous integration to make sure that you can release new changes to your customers quickly in a sustainable way. This means that on top of having automated your testing, you also have automated your release process and you can deploy your application at any point of time by clicking on a button.**_

_**Ideally in a CI/CD environment, the developer will receive a change request, make the requested changes to the code, and immediately run the associated unit tests for the impacted modules and classes. These unit tests should be easily accessible and searchable in a test script library and should be short and fast to run.**_

Links:
1. [Ci-vs-Ci-vs-Cd](https://www.atlassian.com/continuous-delivery/ci-vs-ci-vs-cd)
2. [Unit-testing enterprise environment](https://www.plutora.com/blog/unit-testing-enterprise-environment)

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