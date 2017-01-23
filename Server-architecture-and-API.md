The architecture of the platform is structured as follow:

![server entities](https://cloud.githubusercontent.com/assets/2306585/22187849/827c03c2-e10d-11e6-9757-ba5bd2444d6a.png)


The platform handles many objects and entities (badges, point scales, rules, ...), and each one has an id. However, since it could be easier for a gamified application to directly use the name instead of the id (for example badge names since the application has them anyway), it is the name that is used to do CRUD operations (for example, GET `/api/badges/{name}`).

It also means that if you change the name of any of the entities referencable by its name, the url to access and modify the entity will also change and can be reached with its new name. For example, if you change the name of a badge `b` to `c` by doing a `PUT`on `/api/badges/b`, the badge can be retrieved and modified on `/api/badges/c`.