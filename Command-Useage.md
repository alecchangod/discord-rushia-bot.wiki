# Command useage for chatbox command

# {prefix}command name
- Example: `=help`

# Commands
## Blacklist
- Useage: {prefix}bl ban/unban {word}
- Example: `=bl ban hi`

## Say
- Useage: {prefix}say {content}
- Example: `=say hello`

## Message delete
- Useage: {prefix}msgdel {amount}
- Example: `=msgdel 5`

## Purge message
- Useage: {prefix}purge {messageid}
- Example: `=purge 1021729575458429348`

## Screenshot
- Useage: {prefix}ss {website}
- Example: `=ss https://www.google.com`

## Set/update server prefix
- Useage: {current prefix}setprefix {new prefix}
- Example: `=setprefix -`

## Set/update server language
- Useage: {prefix}setlang {new language code}
- Example: `=setlang en-US`
- Check `lang.json` in the repo for language code.

## Set/update server welcoming channel
- Useage: {prefix}selwelcomme {channelid or directly channel}
- Example: `=setwelcome #welcoming`

## Spam (might disbale later)
- Useage: {prefix}spam {amount} {content}
- Example: `=spam 5 hi`

## Translate
- Useage: {prefix}tl {content} (tar: {target language code} ori: original language code)
- Example: `=tl hello!`
- You can add `tar: ` and `ori: ` based on your preference, as it was optional. If no tar: provided , it will use your server language setted with the `setlang` command or server default language.

## Warn
- Useage: {prefix} warn {tag the target user here} {reason for warning}
- Example: `=warn @user spamming`