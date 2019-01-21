
#### create [dsType] [[label]]
This command is used to instantiate data structures and makes it easy to configure many options at once. 
Newly created data structures can be given a label or otherwise will be given a random label.
The create command can be executed as a single line or multiple lines delimited by curly braces. 

```
create array myarr123
```

```
create array myarr456 {
  fontFamily: Verdana
  fontSize: 18
}
```

#### delete [label]
Deletes the object with name 'label'.

#### snap
Take a screenshot of the canvas.

#### truncate
Truncate recording from current time. Video will automatically be updated.

#### export [clipId, ]
Merge and export clips as .webm file.