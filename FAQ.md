## PRELIMINARY DRAFT
## Frequently Asked Questions 

### Installation

Q: What are the pre-requisites for compiling and installing jq from github?

A: To create a jq executable from source requires a C development environment with a recent version of bison. 

### Notable Differences between Versions

In the following:
* **"1.4+"** refers to a sufficiently recent version of jq since the release of Version 1.4.
* **"all versions"** refers to versions 1.3, 1.4, and 1.4+

Q: What alternatives are there to .["key"] for accessing the value of a key?

A: If "KEY" is an object key without special characters, then all versions of jq allow .KEY as an alternative to .["KEY"]. In addition, ."KEY" is supported in 1.4+.

Q: In which version are regular expressions available?

A: 1.4+


Q: How can I access the last element of an array?

A: If a is an array, then the most robust way of accessing the last element is: `a| .[length-1]`.
To set the last element, either of the following should work in all versions:
*  `a | .[(a|length) - 1] = value`
*  `a | setpath([length - 1]; value)`
 





 