##Paas Enablement
###Overview
Many times you will go to a client environment, and they will need you to connect to an existing IDM server that is in place. Openshift supports TLS and Kerbos authentication.

###Class Exercise:

1.  Stand up LDAP server.  Instructions/playbook given.  Including Apache directory studio
    - https://github.com/zer0glitch/openshiftv31-ldap/wiki/Installing-ApacheDS-in-OSE-Lab
2.  Configure openshift for ldap authorization
3.  Constrain login to openshift users group
4.  Add a user to ldap
 - copy the ldif below and add save it on your master as adduser.ldif
```
dn: cn=openshift,ou=People,dc=opentlc07a7,dc=com
changetype: add
objectclass: top
objectclass: person
objectclass: organizationalPerson
objectclass: inetOrgPerson
cn: Red Hat Open Shift
givenName: Red Hat
sn: openshift
ou: openshift
uid: openshift
userPassword: password
```
  - run the command
```
ldapadd -h localhost -p 10389 -D "uid=admin,ou=system" -w secret < /tmp/adduser.ldif
```

5.  Add the user to the Openshift group
 - Modify the file below and save it on the master as groupadd.ldif
```
dn: cn=openshift,ou=groups,dc=example,dc=com
changetype: modify
add: memberUid
memberUid: <dn from your user file above>

```
 - Run the command
```
ldapmodify -h localhost -p 10389 -D "uid=admin,ou=system" -w secret < /tmp/groupadd.ldif
```
###Extra Credit:
1. Configure a secure conneciton with TLS or Kerbose



### References

  - [LDAP Provider Configuration](https://docs.openshift.com/enterprise/3.0/admin_guid/configuring_authentication.html#LDAPPasswordIdentityProvider)

  - [Modifying database with LDIF](https://access.redhat.com/documentation/en-US/Red_Hat_Directory_Server/8.2/html/Administration_Guide/Creating_Directory_Entries-LDIF_Update_Statements.html)
  
  - [Syncing LDAP Groups](https://docs.openshift.com/enterprise/3.1/install_config/syncing_groups_with_ldap.html)
