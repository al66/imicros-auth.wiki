The authorization and ACL functions can be used optional.
 
The basic concept of the authorization / ACL :
- Users are member of groups. Users themself can create new groups and invite other users to join their group. The groups are managed by the admins of the group - all other members are only members which cannot invite new members or grant access for other groups, but have full access to all ressources of the group (without further ACL checks). A user can be member of multiple groups. Admins of the group can assign the admin role also to other members of the group (at least each group will have one member with the admin role). 
- Groups can grant access to other groups. This access is granted with reference to a ruleset, where a detailed ACL can be defined.
- The protected data is stored in a data store. This can be any kind of store. The single records in the store called ressource must be assigned to an owner, which is an existing group. Therefore newly created records must be assigned to a group of the user. The data store must implement the ACL calls to this service, but the data store must not need to know the details of the authorization checks. The parameter of the ACL call contains JSON representations with the predefined objects { store, ressource, owner, user, operation }. The ACL service answers with "granted" or "denied".  
- The ACL is a set of rules which can allow access based on the attributes of the given objects in the call: store, ressource, group, operation, environment. The attributes of the store and the ressource depends on the type and implementation of the store - e.g. JSON representation of ressources of a file store can have the attribute path, filetype and so on - as an example: { ressource: { path: "/documents/outgoing/invoices/90000345 2018-12-15", filetype: "pdf" } }. For native JSON stores the whole ressource can be passed to the ACL check and all attributes can be accessed in the ruleset. The group has only two attributes - id and name. The ruleset is executed for each group the user is member of and which has access to the owner group of the ressource. The operation is also dependent of the store and can be a simple string { operation: "write" } but also a complex JSON object. 
- Rulesets are stored as compiled javascript functions under an unique id (owned by the group) and can be referenced by multiple access grants.
A ruleset is defined in a specific rules language (under development):  
<code> RULESET_  </code>  
<code> ~F store.name[string]; store.id[string]; > result.acl[string]:= 'decline'; > result.rule[number]:= 0"  </code>  
<code> @ store.name :: 'articles'; group.name :: 'authors','members'; operation :: 'read','write' => result.acl := 'allow'; result.rule := 1"  </code>  
<code> @ store.name :: 'articles'; group.name :: 'guests'; operation :: 'read' => result.acl := 'allow'; result.rule := 2"  </code>  
<code> _RULESET   </code>  
The ruleset function is called for each single ressource in combination with the groups the user is member of and which has granted access to the owner group of the ressource.

