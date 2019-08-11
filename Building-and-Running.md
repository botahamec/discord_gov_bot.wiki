The project can be built quite easily using one of two different methods. Either method has the same requirements.

## Requirements
* Cargo (The Rust compiler and package manager)
* A discord bot token (Used to identify which bot to command)

### Cargo
#### Windows
##### Installer
You can quite easily install Rust using the Rustup installer tool at this link: https://www.rust-lang.org/tools/install
##### Chocolatey
If you prefer Chocolatey you may install Rust by using the following command
`choco install rustup.install`
#### Macintosh
##### Manual Install
As per the [Rust Docs](https://doc.rust-lang.org/1.0.0/book/installing-rust.html), the preferred way to install Rust on a Mac is to use the following installation command:

`curl -sf -L https://static.rust-lang.org/rustup.sh | sh`
If you are concerned about security, you may inspect the setup script using two commands:
``` shell
curl -sf -L https://static.rust-lang.org/rustup.sh
# This is the point where you would check the script
sh rustup.sh
```
##### Homebrew
You may also use the following command to install Rustup is you use Homebrew: `brew install rustup`
#### Linux
##### Manual Install
You may install Rust on Linux using the same method described above for Mac, using the following command:

`curl -sf -L https://static.rust-lang.org/rustup.sh | sh`
If you are concerned about security, you may inspect the setup script using two commands:
``` shell
curl -sf -L https://static.rust-lang.org/rustup.sh
# This is the point where you would check the script
sh rustup.sh
```

### Discord Bot Token
For security reasons we do not provide the token to our bot, but as long as you have a Discord account you can get your token to get the bot running

#### Token
1. Go to https://discordapp.com/developers/applications/ and sign in if prompted
2. Click the "New Application" button in the top right and give your bot a name
3. On the right, in the Settings menu, click "Bot"
4. You'll see a button which says, "Add Bot". Click it
5. There will be a token on the screen. this is the token that you need.

#### Adding Your Bot to a Server
In order to actually use the bot, you'll need the bot to be on a server. I'm not going to go through the process of creating a server since Discord makes it quite easy, but in order to add the bot to it, you must be an Administrator, and you must get a link to it. You can get this link by going to the OAuth2 section of your bot's settings in the Discord Developer Portal, scrolling down, and clinking the check box which says "bot". A link should appear at the bottom which you can use to add the bot to your server.

## Building
So at this point, you should have rust, the token, and the files, downloaded from this repository.

### Build
Open a terminal (Command Prompt, Konsole, Termite, etc.) and navigate to the project directory using "cd" commands. Then type the following command to build the bot: `cargo build`

### Necessary Files
After building there will be a newly created "target/debug" folder. Go there because there are still some files we need to create.

#### Key
The first file we need will be called ".key". In there, we'll put the Discord token we got earlier.

#### Files
We're also going to add a folder called "files". In the files folder we need to create a few text files, called "yeas.txt", "nays.txt", and "abst.txt". In each of these files, we need to add the list of voting commands, separated by new lines. Here is an example for "yeas.txt"
```
yea
yay
yes
yeah
yeet
```

#### Data
The last thing we need to do is create a "data" folder. Inside the data folder, we'll create a "servers" folder, and that's it. That's all we need.

## Running
In the "target/debug" folder there is an executable file. On Windows it'll be called "discord_gov_bot.exe" and on Linux and Mac it will simply be called "discord_gov_bot". In either case, run it. In a couple of seconds, assuming you've done everything correctly, a message will appear saying "The government is now online!" This means that your bot is up and running on your server and you may use it on any server which you've added it to. Once you close the application, the bot will go offline.