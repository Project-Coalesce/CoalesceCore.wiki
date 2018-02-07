## Overview
The design of this command framework is based on the builder pattern. This design method allows us to customize the commands at almost every point. Another upside to this method is we can have it do basic checks beforehand so we don't need to make the command code bloated with checks. Some of these checks include; permission checks, argument length checks, and Sender checks (the type of sender allowed to run the command... Player, Console etc.). With these simple checks, we can reduce the amount of code we need to make a command and make the code more readable.

### The CommandContext
The `CommandContext` class is the only argument of any command method. This object contains the base objects needed for a command to function and various utility classes.

The CommandContext is meant to be extended to allow th