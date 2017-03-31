> This documentation is for the plugin support, is not released. You can see more in the branch feature/#7-plugin-support

# Hooks

## Session (session.Session)

### [void] session:create:after (Session instance)

### session:start:before (bridgesConfig)

### [sync] session:bridge.start:before (bridgeConfig)

### [sync] session:bridge.start:after (bridge instance)

### [void] session:start:after (bridges list)

## UserBridge (bridge.UserBridge)

### [void] userbridge:create:after (UserBridge instance)

### [void] userbridge:get.channel:before (IRC channel name)

### [void] userbridge:get.channel:after (IrcChannel instance)

### [sync] userbridge:get.by.options:before ({nick, options})

### [sync] userbridge:get.by.options:after (UserBridge instance)