## **How to give access to another/multiple groups?**


You'll need to assign every group under "inherited-groups:". Meaning if you have ranks e.g.Admin, Moderator and Default, this is how you'd assign 2 groups to the group Admin:
(Config from the Spigot version)
```  
  Admin:
    commands:
      - ban
    tabcomplete:
      - ban
    priority: 20
    inherited-groups:
      - default
      - Moderator
```
**Note that groups are inherited recursively**. For example, if moderator also inherits default, you don't have to inherit default for the Admin group as well. 



## **How do my players get pl-hide group?**

By default everyone gets the group "default" regardless of whether you assign it or not. Otherwise, you need to add the permission for example "**plhide.group.test**" to apply the group "Test". 
If your player has * perms, they will get the group with the highest priority.

## **How to block a specific command?**

Use `"!command"` to explicitly block a command (negation). **The quotation marks are necessary!**

**Negated entries take priority** over non-negated ones.  

**Examples**:  
- `cmd test` + `"!cmd test admin"`: Allows `/cmd test` but blocks `/cmd test admin`.  
- `"*"` + `"!warp"`: Whitelists all commands except `/warp`. 

## **How to block all subargs of a command?** 
That's what the "\~" character is for. It blocks everything from the "\~" character.
<br><br>
For example: If you whitelist "help \~" you can only execute "/help" but not "/help 1", same with the tabcompletion. It's also not possible to execute for "/help 1 1"

## **How to allow the base command and some subargs? [Only for the commands lists]**

If you want the base command and only some subargs of the command to be executable, then you need the "\~" after the base command:
For example, you have the warp command with the subargs admin, test, player, city
Then if you would like to allow "/warp", "/warp player", and "/warp city" to be executable, you would list it like this:
```
commands:
  - warp ~
  - warp player
  - warp city
```

## **What is the operator ```*```?**

The * stands for every possible word.
<br>Examples:

Using whitelist mode:
<br>If you list `"ban * test"` it's allowed to execute `/ban player test` or `/ban Nononitas test` but it's not allowed to execute `/ban Nononitas Hello`. You are also allowed to execute `/ban player test Lol` but you are not allowed to execute `/ban player Lol Hello`

It can also used with negated entries:
<br>If you list `"!ban * test"` `/ban player test` is blocked or `/ban Nononitas test` is blocked but not `/ban Nononitas Hello`. The command `/ban player test Lol` is also blocked, but `/ban player Lol Hello` is not

Same applies for the tabcompletion list

## **How to whitelist all commands at once?**

To do this, simply add the `"*"` entry to the commands/tabcompelte list.
Note it has to be surrounded quotation marks!

## **Add all commands of a plugin automatically**

You can add all commands from a plugin with this entry `plugin:<PluginName>`<br>
For example with WorldEdit it would be this entry `plugin:WorldEdit`<br>
**Note**: Some plugins might not work as they don't register their commands via the Bukkit or Bungeecord API. This feature also doesn't work for Velocity plugins.

## **Add worldedit commands?**

There's a common misconception that adding ```- /``` will work. It isn't going to work because that isn't a command. Instead use ```- /wand``` as an example.


## **I think my groups are not set correctly**

- Check if the priority is correctly set.
- Check if the servers list is correctly [Bungee/Velocity]
- If you are using the Bungee/Velocity version, check that the permissions are set via a Bungee/Velocity permission manager and are set without context
- If you have * or op you might also be always in the * and/or op group
- Execute /plhide check <playerName> for detailed information (might /plhide-bungee or /plhide-velocity depending where you installed plhide)

## **Create a bypass group**

If you want to create a group where neither commands nor tab complete is blocked, create a group as shown below

Spigot:
```  
  Bypass:
    commands: ["*"]
    tabcomplete: ["*"]
    priority: 20 
    blocked-command-message: "Unknown command. Type \"/help\" for help."
    inherited-groups: []
```
Bungee/Velocity:
```  
  Bypass:
    servers: 
      all:
        commands: ["*"]
        tabcomplete: ["*"]
    enabled_servers:
      - all
    priority: 20 
    blocked-command-message: "Unknown command. Type \"/help\" for help."
    inherited-groups: []
```

Now give the user the permissions plhide.group.bypass and plhide.unblock-plugin-named-commands.*

## **Tab completion with a space**
If your tab a command that includes a space, like `command arg` (as one entry), you should represent it as `command%space%arg`. However, please note that this rule doesn't apply to commands with subcommands or arguments that have separate tab completions.

## How to whitelist the command /!?

Add this entry to the list `%!%`