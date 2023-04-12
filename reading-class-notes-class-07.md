# reading notes class 07

 [SSH Protocol]

What is the Secure Shell (SSH) Protocol?a network protocol that gives users, particularly system administrators, a secure way to access a computer over an unsecured network. 

What are the typical uses of the SSH protocol?providing secure access for users and automated processes.
interactive and automated file transfers.
issuing remote commands.
managing network infrastructure and other mission-critical system components.

How does the SSH protocol work?SSH protocol uses public key cryptography to authenticate the server, meaning the server sends its public key to the client for confirmation. The client is able to authenticate the server by comparing this host key against a local database or by receiving the verification of a Certified Authority (CA).

How is the data kept safe when transmitted between the SSH client and server?The SSH client drives the connection setup process and uses public key cryptography to verify the identity of the SSH server. After the setup phase the SSH protocol uses strong symmetric encryption and hashing algorithms to ensure the privacy and integrity of the data that is exchanged between the client and server.

What is SFTP?Secure File Transfer Protocol, is a secure file transfer protocol that uses secure shell encryption to provide a high level of security for sending and receiving file transfers. 

What is RDP? And how to use it.RDP provides remote access through a dedicated network channel. An RDP-enabled application or service packages the data to be transmitted, and the Microsoft Communications Service directs the data to an RDP channel. From there, the OS encrypts the RDP data and adds it to a frame so that it can be transmitted.


What is Windows Remote Desktop Connection?Remote Desktop Connection (RDC) is a Microsoft technology that allows a local computer to connect to and control a remote PC over a network or the Internet.

What is RDP?Remote desktop protocol (RDP) is a secure network communications protocol developed by Microsoft. It enables network administrators to remotely diagnose problems that individual users encounter and gives users remote access to their physical work desktop computers.

What is the RDP port number? port 3389