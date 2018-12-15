The authorization and ACL functions can be used optional.
 
The basic concept of the authorization / ACL :
- Users are member of groups. Users themself can create groups and invite other users to join their group. The groups are managed by the admins of the group - all other members are only members which cannot invite new members but have full access to the ressources of the group (without further ACL checks). A user can be member of multiple groups.
- Groups can grant access to other groups. This access is granted with reference to a ruleset, where a detailed ACL can be defined.
- The protected data is stored in a data store. This can be any kind of store. The single records in the store called ressource must be assigned to an owner, which is an existing group. Therefore newly created data must be assigned to group of the user. The data store must implement the ACL calls to this service, but the data store must not need to know the details of the authorization checks. The parameter of the ACL call contains JSON representations with the predefined objects { store, ressource, owner, user, operation }. The ACL service answers with "granted" or "denied".  
