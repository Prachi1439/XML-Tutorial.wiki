# Welcome to the XML-Tutorial wiki!

## Table of Contents
1. [What is XML ?](#What-is-XML-?)
1. [Working with XML](#Working-with-XML)
1. [XML Syntex](#XML-Syntex)
1. [XML Elements](#XML-Elements)
1. [XML Attributes](#XML-Attributes)
1. [XML Attribute Vs Element](#XML-Attribute-Vs-Element)
1. [XML Namespace](#XML-Namespace)
1. [Default Namespaces](#Default-Namespaces)
1. [XML Schema(XSD)](#XML-Scema(XSD) )
1. [References](#References)

## What is XML ?

**XML** stands for  **eXtensible Markup Language**

XML uses tags <> or marks to store data, hence **Markup**. These tags are not predefined and can be user-created hence **Extensible**
           
XML is - 
* W3C recommended 
* used to store and transport data 
* Self-descriptive
* information wrapped in text 
* independent of software or hardware
* Can be read by machine as well as human

## Working with XML

XML is a structured database that is used to communicate between two applications. 

![Data Transfer](https://github.com/Prachi1439/XML-Tutorial/blob/main/XML1.png)

To understand how it works let's go through some key terms associated with XML

### XML Syntex

let us consider the following example for creating a marksheet for a student named **John**. 

![marksheet](https://github.com/Prachi1439/XML-Tutorial/blob/main/xml2.png)

1. The document must contain a **root** element. In this case **< marksheet >**
1. All elements must have a closing tag. **< marks >**30/50**< /marks >**
1. XML tags are case-sensitive. So opening and closing tags must be written in the same case. < **marks** >30/50</ **marks** >
1. XML elements must be properly nested **< subject lang="en" >Science</ subject >**

[Top](#Table-of-Contents)

### XML Elements

An XML element is everything from the start tag to the end tag. 

An element can contain

* Text
* Attribute 
* other elements
* or mix of above like the given example 

> **< name >John< name >**

> **< subject lang="en" >Science</ subject >**

> **< marks >30/50</ marks >**

In the above example **< name >** and **< marks >** contain text such as **John** and **30/50**

**Subject** has an attribute **language** which shows it's in **English**                                              

[Top](#Table-of-Contents)

### XML Attributes

XML attributes must be within **("")** 

> **< subject lang="en" >Science</ subject >**

> **< book category='childern' >Fiction/ book>**

If the attribute value contains a double quote( "" ) in the original text then use single quote (' ').

For e.g

> **< book name='harry "The chosen one" Potter'>**

[Top](#Table-of-Contents)

### XML Attribute Vs Element

![differnce](https://github.com/Prachi1439/XML-Tutorial/blob/main/xml8.png)

In the above example, gender is used as an attribute and element both as there is no rule to define an element. 

This confusion can be avoided by understanding the basic differences between **Attribute** and **Element**

| Elements     | Attribute     |
|:-------------|---------------|
| Elements contains **multiple values** | Attributes cannot |
| Elements can contain **tree structure** | Attributes cannot |
| Can be easily expandable for future use | Attributes cannot be expandable |

[Top](#Table-of-Contents)

### XML Namespace

In XML, developers define elements Hence, it may result in conflicts if different XML documents are merged from different applications. 

XML Namespace helps in resolving this conflict using a **Prefix**

For E.g Both the tables mentioned below have the same element <table> but different content. 
        
![space](https://github.com/Prachi1439/XML-Tutorial/blob/main/xml3.png)

This may create conflict when the user or application tries to read it.

To avoid the conflict prefix **< h:td >** and **< f:table >** are used

![space1](https://github.com/Prachi1439/XML-Tutorial/blob/main/xml4.png)

This way both the tables will have different names.

[Top](#Table-of-Contents)

### The xmlns Attribute 

To use a prefix in XML, a namespace for the prefix must be defined.

Here xmlns:prefix="URI"

![prefix](https://github.com/Prachi1439/XML-Tutorial/blob/main/xml5.png)

A namespace defined for element associates all child elements with the same prefix. 

![prefixchild](https://github.com/Prachi1439/XML-Tutorial/blob/main/xml6.png)

[Top](#Table-of-Contents)

### Default Namespaces

Default namespace helps to avoid using all prefixes in all the child elements. 

> **xmlns="namespaceURI"**

![default](https://github.com/Prachi1439/XML-Tutorial/blob/main/xml7.png)

[Top](#Table-of-Contents)

### XML Schema(XSD)

AN XML schema describes a "well-formed" and " a valid" XML document. As XML Schema is written in XML, it eliminates the need to learn any new language. 

An XML Schema is an easier way to : 

* describe document content
* define restriction on data
* validate data
* Convert data between different data types.

So here is a "well-formed" XML document for a student's Marksheet 

![schema](https://github.com/Prachi1439/XML-Tutorial/blob/main/xml9.png)

This XML document when converted into XSD (XML schema Definition) will look like this. 

![XSD](https://github.com/Prachi1439/XML-Tutorial/blob/main/xml10.png)

### References 

[W3C ](https://www.w3schools.com/xml/default.asp)

[converter](https://www.freeformatter.com/xsd-generator.html#ad-output)

[Top](#Table-of-Contents)













   
   









