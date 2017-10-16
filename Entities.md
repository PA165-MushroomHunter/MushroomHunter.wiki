# Entities  
Minimal requirements for the entities in the project.

## Hunter
* ``first name``  
* ``surname``  
* ``personal info`` (optional): text description the hunter can enter

## Forest
* ``name``
* ``description``: description of location

## Mushroom
* ``name``
* ``type``: edible, unedible, poisonous
* ``interval of occurence``: string in format month - month

## Visit *(Hunter, Forest)*
* relation between a mushroom hunter and a forest
* ``date``: date of visit
* ``note``: text describing the visit
