# Index

* [Glossary](https://github.com/bounswe/bounswe2018group9/wiki/Requirements-Specification#glossary)
  * [Definitions](https://github.com/bounswe/bounswe2018group9/wiki/Requirements-Specification#definitions)
  * [Technical Terms](https://github.com/bounswe/bounswe2018group9/wiki/Requirements-Specification#technical-terms)
* [Requirements](https://github.com/bounswe/bounswe2018group9/wiki/Requirements-Specification#requirements)
  * [Functional Requirements](https://github.com/bounswe/bounswe2018group9/wiki/Requirements-Specification#1-functional-requirements)
  * [Nonfunctional Requirements](https://github.com/bounswe/bounswe2018group9/wiki/Requirements-Specification#2-nonfunctional-requirements)

# **Glossary**

## Definitions

* **Guest**: A person who is not registered.
* **User**: A person who is signed in to the system.
* **Learner**: A user who select one language to learn.
* **Expert**: A user who accept essays in one language to review.
* **Chat**: Users shall contact other users in order to improve colloquial language.
* **Essay**: Writing assignment which is sent to experts.
* **HTTPS**: The secure version of the standard “hypertext transfer protocol” your web browser uses when communicating with websites.
* **Authorization**: Authorization is a security mechanism used to determine user/client privileges.

* **Header injection**: A general class of web application security vulnerability which occurs when Hypertext Transfer Protocol (HTTP) headers are dynamically generated based on user input.

* **HTML sanitization**: The process of examining an HTML document and producing a new HTML document that preserves only whatever tags are designated "safe" and desired.

* **GDPR**:General Data Protection Regulation  is to better protect the personal data of European Union data subjects.



# **Requirements**

## 1. Functional Requirements

<ul>
<details>
<summary>  <strong>1.1. User Requirements </strong> </summary>

* **1.1.1. Registration and Login**
    * **1.1.1.1.** Users shall be able to either create an account or continue as guest user.
    * **1.1.1.2.** If users select creating an account, then they shall be able to sign up by providing necessary personal information.
    * **1.1.1.3.** Users shall be able to login to application by providing his/her username or email and password.

* **1.1.2. Course Material**
  * **1.1.2.1.** Users shall be able to apply to any language he/she wants.
  * **1.1.2.2.** Users shall be able to take the proficiency exam for the chosen languages.
  * **1.1.2.3.** Users shall be able to suggest new material for a language.
  * **1.1.2.4.** Users shall be able to search material using keywords and tags.



 
</details>
</ul>

<ul>
<details>
<summary> <strong>1.2. System requirements</strong> </summary>

* **1.2.1. Sign Up**
  * **1.2.1.1.** Users shall be able to sign up by providing an appropriate password, an e-mail address, a name and a surname.

* **1.2.2. Communication System**
  * **1.2.2.1.** Users shall be able to communicate with other users.
 
* **1.2.3. Rating System**
  * **1.2.3.1.** Users shall be able to rate the other users.

* **1.2.4. Recommendation System**
  * **1.2.4.1.** Users shall be able to get recommendation for their needs.
 
</details>
</ul>

## 2. Nonfunctional Requirements

<ul>
<details>
<summary> <strong>2.1.Availability and Accessibility </strong> </summary>

* 2.1.1. The system should work on Android any web browsers except old versions of IE. 
  * 2.1.2 The system should be accessible everytime.
  * 2.1.3 If a failure happens, the problem should be fixed within 1 hour
  * 2.1.4 The application shall be provided for web, android and ios platforms


 
</details>
</ul>

<ul>
<details>
<summary> <strong>2.2. Performance </strong> </summary>

* 2.2.1. The system shall be able handle 1000 online users at any time. 
* 2.2.2  The system shall be able to respond to the requests at most within 5 seconds.
 
</details>
</ul>


<ul>
<details>
<summary> <strong>2.3. Annotations </strong> </summary>

* 2.3.1.  W3C Web Annotation Data Model shall be used for writing exercises which are annotated by learners and experts.

 
</details>
</ul>

<ul>
<details>
<summary> <strong>2.4. Security and Reliability </strong> </summary>

* 2.4.1. The system should encrypt the traffic between browser and web server by using HTTPS

* 2.4.2. The system should use input validation to prevent SQL injection
* 2.4.3. The system should be able to handle excessive amount of request in a moment
* 2.4.4
 
</details>
</ul>