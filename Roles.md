Directly from the [lab rules draft v0.01][proj_rules], here we have the list of assignable tasks inside the project.

**Roles in bold are primary roles**, which are optional for a developer to be assigned to, but required inside the whole team.  
*Names in italics* are not full-time responsible for that role but should help in resolving issues, if any.

The first 3 primary and first 3 secondary roles are required to be filled in by the [draft][proj_rules].

 Role | Assignee(s)
:----:| -----------
**[[Components analyst|Roles#components-analyst]]** | [Vittorio Ferrari]
**[[Standards and DPs|Roles#standards-and-design-patterns]]** | _[Luca Zanussi]_
**[[Software testing|Roles#software-testing]]** | [Marco Villagomez]
**[[Network protocols|Roles#network-protocols]]** | [Luca DeFilippi]
**[[Software libraries|Roles#software-libraries]]** | [Luca Zanussi]
**[[Integration tools|Roles#integration-tools]]** | [Luca Zanussi]
**[[Server side functionalities|Roles#server-side-functionalities]]** | [Luca Zanussi]
**[[Native code (JNI/C++) ref.|Roles#native-code-ref]]** | [Luca DeFilippi], _[Luca Zanussi]_
**[[JavaScript ref.|Roles#javascript-ref]]** | [Luca Zanussi]
[[User Stories & UML|Roles#user-stories--uml]] | [Luca DeFilippi]
[[Repository & Team Services|Roles#repository--team-services]] | [Luca Zanussi], _[Luca DeFilippi]_
[[Documentation|Roles#documentation]] | [Vittorio Ferrari]
[[Licenses|Roles#licenses]] | [Vittorio Ferrari]
[[Web interface|Roles#web-interface]] | [Luca Zanussi]
[[Mobile platforms|Roles#mobile-platforms]] | [Marco Villagomez], :sparkles:*Frankie*:sparkles:
[[Database ref.|Roles#database-ref]] | [Luca DeFilippi], [Vittorio Ferrari]

**The following roles are defined in the [draft][proj_rules] but not applicable in this scope:**
- [[Open Source refactoring and integration|Roles#open-source-refactoring-and-integration]]
<br><br>

> _Roles are not settled in any way, to propose changes or to add or remove yourself in a role, take a look at [[Where do I post questions?|Where-do-I-post-questions?]], send us an email or change the page yourself._

## Points?
**Each student** can get as much as 19 points from the [on-site customer][prof]:
- **9 points** *(opt)* in a primary role
- **5 points** in a secondary role
- **5 points** *(opt)* for a poor website describing your activity on the secondary role at the exam



# 'bout your job...
> _What should I do? What should I do... Kyle? &nbsp;&nbsp;&nbsp;&nbsp; You should **fuck off**, Cartman!  
> ~ South Park, season 14_

Here we have a list of all the available roles, describing ~~in detail~~ what is expected for you to do.

#### Components analyst
<sup><i>Described as: "Analista dei Componenti"</i></sup><br>
Measures cohesion, dependencies, smell codes and SOLID principles in order to determine the quality of software components.

#### Standards and Design Patterns
<sup><i>Described as: "Responsabile degli Standard e dei Design Pattern"</i></sup><br>
Checks code quality by suggesting and applying different design patterns.
Applies standards to code; also does research about Design Patterns and distributes knowledge with the team.

#### Software testing
<sup><i>Described as: "Responsabile delle procedure di Testing automatico dei Componenti"</i></sup><br>
Increases code coverage by creating and deploying unit, integration and system tests.

#### Open Source refactoring and integration
<sup><i>Described as: "Responsabile dell'Integrazione, e del Refactoring, di eventuale Software Open Source"</i></sup><br>
While rewriting an Open Source library, this is a relevant task that ensures that good programming principles are applied during refactoring.

#### Network protocols
<sup><i>Described as: "Responsabile del codice Sorgente per la Gestione dei Protocolli di Rete"</i></sup><br>
Defines specifications and code for network interfaces, deciding how to transfer data on the cable.  
Let me suggest a RESTful APIs with JSON data over HTTP, AJAX requests from the web side.

#### Software libraries
<sup><i>Described as: "Responsabile della Gestione di Specifiche (e contestuali) librerie Software"</i></sup><br>
Should be able to retrieve software libraries useful for the project, for example [slf4j] or [Slick], learn their usage and manage them. She/He should also be able to teach the rest of the team on how to use these libraries.

#### Integration tools
<sup><i>Described as: "Responsabile dei Tool integrativi"</i></sup><br>
Finds, learns and builds additional software and services that may make the team happy. [Gradle] may automate your builds and tests, [Travis]' Continuous Integration run them automatically, and you may also make some additional little tools for, as an example, interact with a specific file format.

#### Server side functionalities
<sup><i>Described as: "Responsabile della codifica delle funzionalità lato Server"</i></sup><br>
_This section was intentionally left blank._

#### Native code ref.
<sup><i>Described as: "Responsabile della codifica JNI e/o Cpp"</i></sup><br>
_The Hacker_ lives in the wild and must be tamed in order to respect the Java (JW) Language conventions. In its natural state, it regularly expresses himself in x86 Assembly or C++ Metaprogramming.

#### JavaScript ref.
<sup><i>Described as: "Responsabile della codifica in linguaggio Javascript"</i></sup><br>
Referred to as _The Geek_, _Bad Coder_ or _Nerd_ when talking about JavaScript.  
See also: [[Web interface|Roles#web-interface]]

##### *User Stories & UML*
<sup><i>Described as: "Responsabile Storie Utente e Diagrammi Casi D'Uso e Sequenza"</i></sup><br>
User Stories describe what the final user (or stakeholder) should be able to do (remember cit. at the beginning of this section) with our software. It's the role of the team to make that happen. User stories need to be simple and short yet descriptive, while Use Case diagrams are the graphic version of that.  
You may also do sketches of user interfaces; for that, let me suggest you [Balsamiq Mockups].

##### *Repository & Team Services*
<sup><i>Described as: "Responsabile del Repository SVN e del suo utilizzo; Responsabile della Gestione del Server"</i></sup><br>
Management of [GitHub], [Travis], [Waffle] and so on...

##### *Documentation*
<sup><i>Described as: "Responsabile della documentazione Javadoc"</i></sup><br>
Y U NO PUT ONLY DOC IN INTERFACES? Documenting complex algorithms can also be useful. Remember that implementations inherit documentation of their interfaces and you can write HTML in JavaDoc, but I would not recommend it.

##### *Licenses*
<sup><i>Described as: "Responsabile delle Licenze Software (per progetti in cui abbia senso)"</i></sup><br>
The one who will make us end up in jail for non reading that _I Sue You!_ license. If I were him, I would apply the [WTFPL](http://www.wtfpl.net/) to our little project!

##### *Web interface*
<sup><i>Described as: "Responsabile Stili e Contenuti Web"</i></sup><br>
HTML5 + CSS3 + Reactive = Awesomeness
See also: [[JavaScript ref.|Roles#javascript-ref]]

##### *Mobile platforms*
<sup><i>Described as: "Responsabile Stili e Contenuti dei Layout Android o delle App Java"</i></sup><br>
Android? Windows/iPhon<sub>(typo intentional)</sub>? MIPS? You should always lend little problems with little devices to these little people in order for them to handle these in the _littlest_ way possible!

##### *Database ref.*
<sup><i>Described as: "Responsabile dei dati (o delle Basi di Dati) lato Server"</i></sup><br>
The one who should stay at home and communicating with us via Skype with a pink filter on the camera.


[proj_rules]:https://docs.google.com/a/unipv.it/file/d/0B-JtK9bX61p1TFVkaWNzaVc5ejA
[prof]:http://www.shadowframework.com/
[slf4j]:http://www.slf4j.org/
[Slick]:http://slick.typesafe.com/
[GitHub]:https://github.com
[Gradle]:http://gradle.org/
[Travis]:https://travis-ci.org
[Balsamiq Mockups]:http://balsamiq.com/products/mockups/
[Waffle]:https://waffle.io

[Luca DeFilippi]:https://github.com/lucad93
[Luca Zanussi]:https://github.com/lczx
[Marco Villagomez]:https://github.com/donmarcolino
[Vittorio Ferrari]:https://github.com/Vik28