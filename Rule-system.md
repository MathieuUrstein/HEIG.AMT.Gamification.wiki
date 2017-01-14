# Rule system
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
POST /rules/
{
    "name": "3 points given on comment creation",
    "type": "event",
    "event_type": "comment_created",
    "point_scale": "activity",
    "n_points": "3"
}
```

- After that, add another rule to specify when the badge will be awarded. Here, the badge was 
created previously and named "Active member". The awarding of the badge will be automatically triggered 
when the user has 100 points or more on the scale.
```
POST /rules/
{
    "name": "'active member' badge awarded when 100 points on 'activity' scale",
    "type": "trigger",
    "awards": "Active member",
    "limit": "100",
    "context": "above"
}
```

You can find more details about the API [there](/#).