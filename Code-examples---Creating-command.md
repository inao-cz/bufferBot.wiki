To create command, you have to respect 3 rules:
1. Command class name is taken as COMMAND ITSELF - Meaning, if prefix is set as "!" and our command class is called "Xd.class" then command will be "!Xd".
2. Autoloading is used only if your class implements ICommand interface
3. Your class has to be in package me.inao.discordbot.command - This string in changeable in the Main class.