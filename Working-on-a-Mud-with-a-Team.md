**This page is not linked to yet but I'm using it as a drafting area to work out a model for working together with others on MUD development**

# Rationale:
I want to work on a MUD together with a friend. So far, while setting things up we've run into a couple of questions.
I wasn't able to find all of the answers in one place in the existing documentation. I also couldn't find any guidance
on best practices.  So I'm going to create this wiki page to document my learning on the matter.

My hope is that others come and edit this page to change it from my journal to an authoritative source of guidance.

For the purpose of the narrative I'll introduce two characters Adam the admin and Devi the developer. If things go well we can look forward to being joined by Bella the builder and Petra the player.

# Getting started
At first Adam installs evennia on a host and goes through all the steps of the [[Getting Started]] tutorial.
This concludes with a working server called OurGame. It's live and Devi logs in and admires the default room, (limbo). 
"This is nice but we could do something with this place", says Devi. Adam agrees and invites Devi to become the first developer
of OurGame. 

Devi sets up an evennia environment of his own, aslo going through the first few steps of [[Getting Started]] but instead of initializing his own "mygame" he wants a copy of OurGame to work on. 

So Devi forks OurGame from the remote git repository (adam/OurGame on GitHub for example) and creates devi/OurGame.

Then Devi clones devi/OurGame into his own evennia development environment.  
Cd's into the game dir.

    evennia migrate

Next he'll try to launch evennia but it wont work. 

    If you are in a game directory but is missing a settings.py file,
    it may be because you have git-cloned an existing game directory.
    The settings.py file is not cloned by git (it's in .gitignore)
    since it can contain sensitive and/or server-specific information.
    You can create a new, empty settings file with

    evennia --initsettings


On the other hand, if Adam has already customized the settings on the original OurGame then it might be better to copy that settings file.
I don't recall if it was cloned or not by default.
 
I think Adam needs to follow some advice hidden away in the default .gitignore file: 

    # Installation-specific.
    # For group efforts, comment out some or all of these.
    server/conf/secret_settings.py
    server/logs/*.log.*
    web/static/*
    web/media/*

Though, I think secret_settings.py should be shared privately rather than published on a public repository, which is what we did at first.

I also note that server/conf/settings.py is not on the default .gitignore.  So ideally it should have been cloned as well. I would check into this again because my foggy memory seems to think that didn't happen.

# Server Issues
Here's a twist. Devi wants to use Adam's machine as the development environment, working in their own home directory and Evenia environment

    /home/devi/muddev/OurGame

We believe its possible to run both on the same server using different ports. Lets see how that goes...

Okay yes it works. The testing server needs its own settings.py and make sure the ports are different than any other evennia server on the same machine. So far everything seems to work.
