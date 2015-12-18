##Paas Enablement
###Overview
Many times you will go to a client environment, and they will need you to connect to an existing IDM server that is in place. Openshift supports TLS and Kerbos authentication.

###Class Exercise:

1.  Stand up LDAP server.  Instructions/playbook given.  Including Apache directory studio
    - https://github.com/zer0glitch/openshiftv31-ldap/wiki/Installing-ApacheDS-in-OSE-Lab
2.  Configure openshift for ldap authorization
3.  Add a user to ldap
4.  Constrain login to openshift users group

###Extra Credit:
1. Configure a secure conneciton with TLS or Kerbose



### References

  - [LDAP Provider Configuration](https://docs.openshift.com/enterprise/3.0/admin_guid/configuring_authentication.html#LDAPPasswordIdentityProvider)

  - [Modifying database with LDIF](https://access.redhat.com/documentation/en-US/Red_Hat_Directory_Server/8.2/html/Administration_Guide/Creating_Directory_Entries-LDIF_Update_Statements.html)
