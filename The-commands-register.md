NConsole uses the commands register for checking if the command exists and for trigger it. Before you can start using the register you have to initialize like this:
`commands_register = commands.CommandsRegister()` 
Now you can register the commands by using the `register_command` function like this:
`commands_register.register_command(TestCommand())`. you have to do this for all the commands that you want to use.