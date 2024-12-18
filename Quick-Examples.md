# DiscoForge: Quick Examples
1. Discord Bot with slash command
```python
import DiscoForge as ds # Import the "DiscoForge" module as "ds"

# Replace this with the token for your Discord bot.
Discord_bot_token = "<PUT-YOUR-DISCORD-BOT-TOKEN-HERE>"

bot = ds.discord_bot(Discord_bot_token) # Create the new discord bot instance

intents = bot.configure_intents(True, True, True) # Configure your bot intents
bot.create_bot(intents) # Create the bot

# Wanna slash command? Let's do it!

# Include the "interaction" here and define the function for your command
async def test_command(interaction):
    await ds.send_msg(interaction, "Hello,") # Send a message
    await ds.send_followup_msg(interaction, "World!") # You know what, that was fun. Let's send a follow up message!

# Register the command
command1 = ds.command() # Create a new command
command1.create_command("helloworld", "Hello World!", test_command, params=None) # Create the function with the name "helloworld" and using our "test_command" function.

# Just one last thing! Let's start the bot!
bot.start_bot() # Boom. We're done!
```
2. Slash Command with parameters 
```python
async def test_command(interaction, param1: str, param2: int): # include the parameters here
    await ds.send_msg(interaction, param1) # send param1
    await ds.send_followup_msg(interaction, param2) # follow up with param2 value 

params = [
    {"name": "param1", "type": str, "required": True}, # Giving the name, type and if the parameter is required of param1
    {"name": "param2", "type": int, "required": True}, # Giving the name, type and if the parameter is required of param2
]
# Register the command
command1 = ds.command()
command1.create_command("test_command", "Command with two inputs", test_command, params=params)
```
![image](https://github.com/user-attachments/assets/c2d9ed0a-dc4b-4310-86e3-dc38561bcc51)
