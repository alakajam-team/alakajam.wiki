You can find below an overview of the database model. Note that it is quite incomplete, the goal here is to give a general idea of the terms and general structure you will find throughout the code.

For instance, there is no such thing as a "team" in the data base, just "user roles" given to an "entry".

### See also: [complete DB models reference](https://alakajam-team.github.io/alakajam/modules/_core_models_.html)

[[images/model-v2.png]]

Some important tables like `entry` or `event` have `entry_details` and `event_details` counterparts with additional data we only want to fetch in certain cases.