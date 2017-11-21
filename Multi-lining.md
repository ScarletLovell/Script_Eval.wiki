# Multi-lining is "simple"
Multi-lining lets you create a script, from just in game with ease. Lets say we wanted to create a command that responds "Hello!" to the user when they say `/hey`

We can do that by starting multi-lining by using (by default) the ++ discriminator in chat. <br/>
(or by `/eval ++`)

This is how the chat should look: <br/>
```CSharp
++function serverCmdHey(%client) {
++%client.sendMessage("Hello!);
++}
```

Sweet! We created our function!

## But it looks like we missed a quote <br/>
First, before we can fix it, we need to know what line to fix, to do this use `view` <br/>
```++view```

This should show up as follows:
```CSharp
1: function serverCmdHey(%client) {
2: %client.sendMessage("Hello!);
3: }
```

We now know that our error is on line 2. Lets edit it. <br/>
To edit a line, we need to use `edit`

```++edit 2 %client.sendMessage("Hello!");```

Now our line is fixed! <br/>
When we use `view` again it should show up as:
```CSharp
1: function serverCmdHey(%client) {
2: %client.sendMessage("Hello!");
3: }
```

## Now to end the multi-lining
We can do this by using either `cancel` or `end` <br/>
`cancel` will cancel everything you just did, and `end` will evaluate what you just did.

So lets use `end`:
```++end```

Once done, we can now use `/hey` in chat and it should respond: "Hello!"