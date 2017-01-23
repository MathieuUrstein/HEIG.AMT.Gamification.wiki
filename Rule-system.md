On this page, you'll see how our rule system works and how to use it.

## How it works
On /events/, only events with their type are sent.
example: 
```
POST /events/
{
    "username": "example",
    "type": "comment"
}
```

On /rules/, what to do according to the event type is defined. The rules are separated in two types: 
- event rules
- trigger rules

The first type of rules is used when handling an event and gives a specified number of points to an user 
on a point scale. The second type defines what to do when there is a change on a given point scale, for
example awarding a badge. 

Whenever there is an event, the rules related to this event (the "event"-type rules) are first applied 
then the "trigger"-type rules are applied and award badges according to the changes made.

## Example
Let's say we want to specify a rule that automatically awards a badge to an user if he goes above 100
points in the activity scale. An user can gain 3 points on this scale if he creates a comment on the site.
We would do the following:

- First, specify a rule that gives 3 points on the "activity" point scale (let's admit the "activity" scale
has been created previously) when a comment is created by the user:
```
POST /rules/events/
{
    "name": "3 points given on comment creation",
    "event": "comment created",
    "pointScale": "activity",
    "pointsGiven": "3"
}
```

- After that, add another rule to specify when the badge will be awarded. Here, the badge was 
created previously and named "Active member". The awarding of the badge will be automatically triggered 
when the user has 100 points or above on the scale.
```
POST /rules/triggers/
{
    "name": "'active member' badge awarded when 100 points on 'activity' scale",
    "badgeAwarded": "Active member",
    "pointScale": "activity",
    "limit": "100",
    "aboveLimit": "true"
}
```

You can find more details about the API on the /api endpoint when the server is running.

## About trigger rules created

If a trigger rule is created regarding a given point scale, if a given user has enough points on this scale to gain the badge, it will not be awarded at the rule creation but at the next event created for this user.