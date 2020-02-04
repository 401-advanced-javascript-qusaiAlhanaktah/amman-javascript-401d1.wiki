# An access-control list
**An access-control list (ACL), with respect to a computer file system, is a list of permissions attached to an object. An ACL specifies which users or system processes are granted access to objects, as well as what operations are allowed on given objects.[1] Each entry in a typical ACL specifies a subject and an operation. For instance, if a file object has an ACL that contains (Alice: read,write; Bob: read), this would give Alice permission to read and write the file and Bob to only read it.**
## Active Directory ACLs
**Microsoft's Active Directory Directory Service implements an LDAP server that store and disseminate configuration information about users and computers in a domain.[12] Active Directory extends the LDAP specification by adding the same type of access-control list mechanism as Windows NT uses for the NTFS filesystem. Windows 2000 then extended the syntax for access control entries such that they could not only grant or deny access to entire LDAP objects, but also to individual attributes within these objects**
## Application Flow and Access Control
_Applications of all types have varying degrees of access based on user type and UI requirements._
_A CMS might …_

* Allow admin users to create categories, content, manage user accounts, and run reports
* Allow editor users to create, edit and delete existing content, but not see or manage user accounts
* Allow guest users to access (read) content
* Allow user users (logged in users) to access (read) content and apply a thumbs-up/down to content, but not change the actual content.