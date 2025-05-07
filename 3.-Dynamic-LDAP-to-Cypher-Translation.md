To take full advantage of Neo4LDAP’s LDAP search capabilities, there are several important considerations to keep in mind. This section outlines the key factors, helping users construct effective queries.

The topics covered here aim to provide both context and practical guidance for making the most of the LDAP-driven interface.
## OU, Container and GPO Handling
When working with Organizational Units (OUs), Containers or Group Policy Objects (GPOs), it is important to understand that LDAP queries can target two different goals:

1. **Retrieve the OU, Container or GPO object itself**
2. **Retrieve objects contained within an OU, Container or linked to a GPO**

To support both use cases, Neo4LDAP distinguishes between them using specific `key` values for each case in the query.

---

#### 1. Querying the OU, Container or GPO Object itself
To retrieve the object that represents the OU, Container or GPO itself, the `key` used must be **objectClass** with the following values:

```ldap
# OU
(&(objectClass=OrganizationalUnit)(cn=<OU CN>))

# Container
(&(objectClass=Container)(cn=<Container CN>))

# GPO
(&(objectClass=GroupPolicyContainer)(cn=<GPO CN>))
```
These filters will return the Active Directory object representing the OU, Container or GPO directly.

#### 2. Querying Objects Contained in an OU, Container or Linked to a GPO
To list objects within an OU, Container or linked to a GPO, the `key` used must be **OU**, **Container** or **GPO**:

```ldap
# OU
(&(OU=<OU CN>)(cn=<Target CN>))

# Container
(&(Container=<Container CN>)(cn=<Target CN>))

# GPO
(&(GPO=<GPO CN>)(cn=<Target CN>))
```

These filters will return the objects contained or linked to the respective OU, Container or GPO.
## Delegation Cases
When enumerating Kerberos delegation (either **constrained** or **unconstrained**), the query logic in Neo4LDAP differs slightly from how it would be performed in a live Active Directory environment.

Tools like **SharpHound**, **BloodHound-python**, and similar ingestors preprocess delegation information and insert it into Neo4j using specific node attributes. Neo4LDAP leverages those attributes to support simple LDAP queries for delegation analysis.

---

#### Unconstrained Delegation
Objects with unconstrained delegation are marked using the `unconstraineddelegation` attribute. To list all objects with unconstrained delegation:

```ldap
(unconstraineddelegation=true)
```

#### Constrained Delegation
Constrained delegation is represented using the `trustedtoauth` attribute. To list all objects with constrained delegation:

```ldap
(trustedtoauth=true)
```

This attributes can be combined with others in order to fine tune the search and make it more complex

```ldap
(&(objectClass=Computer)(serviceprincipalnames=*HOST*)(unconstraineddelegation=true))
```

## Query Examples
This section provides a collection of example queries supported by Neo4LDAP. The goal is to highlight useful filters and query patterns that may not be immediately obvious but can significantly enhance analysis workflows.

These examples demonstrate how to take advantage of LDAP syntax to retrieve relevant objects, explore relationships, and uncover key insights in Active Directory environments.

---

Retrieve all the *Computer* objects with either a `servicePrincipalName` equal to *HOST/COMPUTER01* or starting with *LDAP*
```ldap
(&(objectClass=Computer)(|(serviceprincipalnames=HOST/COMPUTER01)(serviceprincipalnames=LDAP*)))
```

---

Retrieve all the object that are members of a group whose name starts with *Administrators* and contain a member whose name starts with *Administrator*
```ldap
(&(memberOf=Administrators*)(member=Administrator*))
```

---

Retrieve the object with samAccountName equal to *epic.user* that is maked as *enabled*
```ldap
(&(samaccountname=epic.user)(enabled=true))
```

---

Retrieve all the objects within the *Domain Controllers* OU that are members of *Domain Computers* and have samAccountName *DC03* 
```ldap
(&(OU=Domain Controllers)(memberof=Domain Computers)(samaccountname=DC03))
```
---

Retrieve all *User* objects that have a *objectsid* bigger than *S-1-5-21-3113573011-3484067465-2652361396-1000*
```ldap
(&(objectClass=User)(objectid > S-1-5-21-3113573011-3484067465-2652361396-1000))
```
*Note: Neo4LDAP supports >,>=,<=,<,= comparison operators and &,|,! logical filters*

---

Retrieve all *User* objects that have a *objectsid* contained between *S-1-5-21-3113573011-3484067465-2652361396-1000* and *S-1-5-21-3113573011-3484067465-2652361396-2000*
```ldap
(&(objectClass=User)(objectid > S-1-5-21-3113573011-3484067465-2652361396-1000)(objectid > S-1-5-21-3113573011-3484067465-2652361396-2000))
```

---

Retrieve all *User* objects that are *NOT* member of any group whose name ends with *DEV*
```ldap
(&(objectClass=User)(!(memberOf=*DEV)))
```