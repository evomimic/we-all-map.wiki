## Values Expressed:
* User-Centric Identity

## Design Principles:
* Single Sign On (SSO)
* Two-Stage Account Verification

## Overview:

MAP requires its own identity management solution, in order to offer the privacy protections required by the MAP principles and because identities are so fundamental to crypto-agreements and information sharing.
MAP identity supports single-sign-on.
All MAP services rely on MAP identity, so a single MAP identity should be all that is needed to access any MAP service.

## The Opportunity
The preponderance of applications on the internet (Facebook, Amazon, Netflix, Google, Uber, Twitter, Slack, etc.) are designed around the _primacy of the application_ over the individual. They serve the companies that have created them. Each application offers individual user accounts and maintains its own information about that individual. The current model of identity is application-centric. Each application has some kind of registration process where I establish my identity for the purposes of using that application. Want to use Uber? First establish a Uber user id. Google? First establish a Google account. 
Typically, the registration process involves establishing a _UserId_. The very terminology used here is symptomatic of the problem, because it objectifies complex, multi-dimensional people, equating their identity with their very narrow role as “users” of the application.
(Actually, your _application-centric identity_ starts even before you register for an account through the use of cookies).

If an individual interacts with multiple such applications, information about them is fragmented into each of these applications' identity stores. The burden of keeping such information consistent, accurate and up-to-date across their various application-centric identities falls to the individual (i.e., by updating each profile individually). 

Individuals have limited control over what information is gathered, how it is used and/or who it is shared with. Increasingly, applications are using ever-more sophisticated techniques for using the information they have gathered about a person to push recommendations, products, or services at them. 

Simply stated, _**my identity is not mine**_. It is a fractured identity distributed over a plethora of application-specific identities over which I have very limited control. 

Over the past few years, _Bring My Own Identity_ (BYOI) solutions have emerged that might seem to offer a solution. BYOI solutions allow people to use one of a handful of common identities (e.g., Facebook, Google, LinkedIn) in lieu of establishing a separate identity. While this potentially reduces the number of distinct identities I need to manage, it is merely trading one application identity for another. And it exacerbates the privacy concerns, because it allows aggregation of more and more information about me by the BYOI provider (Facebook, Google, etc.).
 
Large corporations went through the evolution from application-specific identities years ago through the introduction of _Single Sign On_ infrastructures. In the world of application-specific identities, when an employee left the company, their individual identities needed to be removed from each application – an expensive and unreliable operation. Instead of a different identity for each application used within the corporation, a single identity was created for each employee. Individuals authenticated (i.e., signed in) once, and then could access any application for which their identity has been authorized. With a single identity management system, the HR department can simply revoke that one identity and (almost) instantaneously block access to all applications.
While this solves some of the issues raise above, it merely substitutes _primacy of the company_ for _primacy of the application_ over the individual. My identity is still not mine. And my identity “goes away” when my employment ends. 
 
MyOneId reverses this picture by first and foremost serving the individual. Consider each element of MyOneId. 
* **My** – My identity and the personal information associated with it are mine – independent of any application, location or device.
* **One** – One (secure!) place to maintain my personal information. I am in control of what attributes in my profile I choose to share with other agents and applications. Updates made to MyOneId profile are propagated to application-specific identities based on policies I control and the agreements into which I have entered. 
* **Id** – MyOneId is a non-forgeable identifier for an individual. MAP allows this identifier to be used to cryptographically-sign agreements, offers, and exchanges – that is, it provides the infrastructure to establish trusted relationships. 

## Essential Characteristics of MyOneId
* _**Durable**_ – Once committed, updates to MyOneId and its associated information continue to persist despite subsequent software or hardware failures and natural or human-caused disasters per MAP quality-of-service guarantees.
* _**Available**_ – MyOneId services need to be highly available (>99.99% per MAP quality-of-service guarantees)
* _**Secure**_ – adherence to the core principles of the MAP demands highly secure identities and their associated information across a broad degree of threat vectors. 
* _**Identity Sovereignty**_ – the rights of an individual to their own identity and the information associated with it are supreme, preeminent, indisputable. This represents a radical commitment to the rights of the individual over corporations and governments when it comes to their personal information. Fundamentally, my personal information is mine.
* _**Device-independent**_ – MyOneId information should be available on any properly authenticated and authorized device I choose. For example, updates to any of my profile information made on, say, my smartphone, are available on my tablet, laptop, desktop, etc. 
* _**Location-independent**_ – MyOneId information should be available from any location. 
* _**Application-independent**_ – MyOneId information is associated with me as an individual, irrespective of any agreements or roles I may engage in with other agents or applications. 
* _**Employment-independent**_ – MyOneId persists across employment agreements. Instead of me acquiring a new online identity when I join a company, my existing MyOneId acquires additional authorizations. 