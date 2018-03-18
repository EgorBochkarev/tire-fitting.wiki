# Cascade properties:
* ALL - All cascade operations will be applied to the parent entity's related entity. ALL is equivalent to specifying cascade={DETACH, MERGE, PERSIS, REFRESH, REMOVE}
* DETACH - If the parent entity is deatached from the persistence context, the related entity will also be detached.
* MERGE - If the parent entity is merged into the persistence context, the related entity will also be merged. 
* PERSIST - If the parent entity is persisted into the persistence context, the related entity will also be persisted.
* REFRESH - If the parent entity is refreshed in the current persistence context, the related entity will also be refreshed. 
* REMOVE - If the parent entity is removed from the current persistence context, the related entity will also be removed. 

## Example:
@OneToOne(cascade=CascadeType.ALL)

# Fetch properties:
Fetch may be EAGER or LAZY. The EAGER strategy is a requirement on the persistence provider runtime that data must be eagerly fetched. The LAZY strategy is a hint to the persistence provider runtime that data should be fetched lazily when it is first accessed.
For example, University may have thousands of students, and EAGER fetching may cause perfomance issues. On the other hand, LAZY fetch requires JDBC session to be open every call. 
## Example: 
@OneToOne(fetch=FetchType.LAZY)