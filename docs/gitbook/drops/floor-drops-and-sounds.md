# Floor Drops And Sounds

## Floor Drops

Floor drops create a native BeastTokens note item instead of directly adding balance.

Example from a drop file:

```yml
Options:
  FloorDrop:
    Enabled: true
    Signature: "&2Mob Drop"
```

The note item uses the currency `NoteItem` settings.

## Sounds

Drops can play a sound to the rewarded player.

```yml
Options:
  Sound:
    Enabled: true
    Name: ENTITY_EXPERIENCE_ORB_PICKUP
    Volume: 1.0
    Pitch: 1.0
```

Invalid or unsupported sound names are logged and do not break drops.
