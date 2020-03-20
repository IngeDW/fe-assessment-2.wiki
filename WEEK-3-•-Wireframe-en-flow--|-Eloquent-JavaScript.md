# Wireframes en flow

![wireflow](https://user-images.githubusercontent.com/58260360/75339055-10e1f480-5890-11ea-9f82-3e03b8973a4c.jpg)

***

# Eloquent JavaScript

### Chapter 13: JavaScript en de Browser
Bron: https://eloquentjavascript.net/13_browser.html

A network **protocol** describes a style of communication over a network. The **Hypertext Transfer Protocol (HTTP)** is a protocol for retrieving named resources (chunks of information, such as web pages or pictures).

TCP (Transmission Control Protocol) is a standard that defines how to establish and maintain a network conversation through which application programs can exchange data. TCP works with the Internet Protocol (IP), which defines how computers send packets of data to each other.

De server geeft aan naar welke poorten hij kan luisteren waardoor je kunt connecten met de client computer.

To become part of the Web, all you need to do is connect a machine to the Internet and have it listen on port 80 with the HTTP protocol so that other computers can ask it for documents. Each document on the Web is named by a **Uniform Resource Locator (URL)**.

http://google.com/2.browser.html

protocol -> server -> path

Include JavaScript in html:
`<script src="code/hello.js"></script>`

You can load ES modules (see Chapter 10) in the browser by giving your script tag a type="module" attribute. Such modules can depend on other modules by using URLs relative to themselves as module names in import declarations.

Isolating a programming environment in this way is called **sandboxing**, the idea being that the program is harmlessly playing in a sandbox. But you should imagine this particular kind of sandbox as having a cage of thick steel bars over it so that the programs playing in it can’t actually get out.

### Chapter 14: Document Opject Model
Bron: https://eloquentjavascript.net/14_dom.html

We call a data structure a **tree** when it has a branching structure, has no cycles (a node may not contain itself, directly or indirectly), and has a single, well-defined root.

Each DOM node object has a nodeType property, which contains a code (number) that identifies the type of node. Elements have code 1, which is also defined as the constant property Node.ELEMENT_NODE. Text nodes, representing a section of text in the document, get code 3 (Node.TEXT_NODE). Comments have code 8 (Node.COMMENT_NODE). ???

As an example of this poor integration, consider the childNodes property that element nodes in the DOM have. This property holds an array-like object, with a length property and properties labeled by numbers to access the child nodes. But it is an instance of the NodeList type, not a real array, so it does not have methods such as slice and map.


`function talksAbout(node, string) {
  if (node.nodeType == Node.ELEMENT_NODE) {
    for (let i = 0; i < node.childNodes.length; i++) {
      if (talksAbout(node.childNodes[i], string)) {
        return true;
      }
    }
    return false;
  } else if (node.nodeType == Node.TEXT_NODE) {
    return node.nodeValue.indexOf(string) > -1;
  }
}`

`console.log(talksAbout(document.body, "book"));
// → true`

dd