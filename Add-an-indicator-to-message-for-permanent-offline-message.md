## Problem Description
In current Ejabberd's implementation, the offline messages will be automatically deleted after a certain days.
We want to have a feature like this:

For messages contain persist event, the message won't be deleted the existing offline message deletion mechanism. 
```
<message to='juliet@capulet.com' id='GabberMessage43'>
      <body>Neither, fair saint, if either thee dislike.</body>
      <x xmlns='jabber:x:event'>
        <persist/>
      </x>
    </message>
```


## Implementation Detail
We need to extends the x event 


Add a module to 
