The structure of the platform is built using various entities as follow:

![server entities](https://cloud.githubusercontent.com/assets/2306585/22187960/b83f163c-e10f-11e6-971a-87787066fb82.png)

* An application has users, badges, point scales and rules to determine when to award points and badges to users
* Users can gain points on point scales, thus have points and badges awarded
* A point award represents a certain amount of points given to an user on a certain date
* A badge award represents which badge has been awarded to an user on a certain date
* Rules can be either event or trigger rules (see [rule system](https://github.com/MathieuUrstein/HEIG.AMT.Gamification/wiki/Rule-system))
* An event rule is applied when an event is created and awards points on a point scale
* A trigger rule is triggered by a change on a point scale and awards a badge


## Entities referenced by their name

The platform handles many objects and entities (badges, point scales, rules, ...), and each one has an id. However, since it could be easier for a gamified application to directly use the name instead of the id (for example badge names since the application has them anyway), it is the name that is used to do CRUD operations (for example, GET `/api/badges/{name}`).

It also means that if you change the name of any of the entities referencable by its name, the url to access and modify the entity will also change and can be reached with its new name. For example, if you change the name of a badge `b` to `c` by doing a `PUT`on `/api/badges/b`, the badge can be retrieved and modified on `/api/badges/c`.