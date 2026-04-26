# Contact Management Knowledge

## Overview

The contact-manager agent handles creating and updating contacts from fragments scattered across multiple sources (iMessage conversations, Teams chats, Google Contacts, screenshots). Apple Contacts is the primary write target; Google Contacts is kept in sync as a backup mirror.

## Reading Existing Contacts

Always check for duplicates before creating. Use the server API:

```bash
curl -s "http://localhost:8420/api/contacts/search?q=NAME"
```

No auth header needed for localhost — the server trusts same-machine requests.
This returns names, phones, emails, and addresses from the macOS Contacts database.

To list all contacts with pagination:
```bash
curl -s "http://localhost:8420/api/contacts?limit=50&offset=0"
```

## Creating Contacts via AppleScript

### Create a basic contact

```bash
osascript -e '
tell application "Contacts"
    set newPerson to make new person with properties {first name:"FIRST", last name:"LAST"}
    make new phone at end of phones of newPerson with properties {label:"mobile", value:"PHONE"}
    make new email at end of emails of newPerson with properties {label:"home", value:"EMAIL"}
    save
end tell'
```

### Add a phone number to an existing contact

```bash
osascript -e '
tell application "Contacts"
    set thePeople to every person whose name is "FULL NAME"
    if (count of thePeople) > 0 then
        set thePerson to item 1 of thePeople
        make new phone at end of phones of thePerson with properties {label:"mobile", value:"PHONE"}
        save
    end if
end tell'
```

### Add an email to an existing contact

```bash
osascript -e '
tell application "Contacts"
    set thePeople to every person whose name is "FULL NAME"
    if (count of thePeople) > 0 then
        set thePerson to item 1 of thePeople
        make new email at end of emails of thePerson with properties {label:"work", value:"EMAIL"}
        save
    end if
end tell'
```

### Add a physical address

```bash
osascript -e '
tell application "Contacts"
    set thePeople to every person whose name is "FULL NAME"
    if (count of thePeople) > 0 then
        set thePerson to item 1 of thePeople
        make new address at end of addresses of thePerson with properties {label:"home", street:"STREET", city:"CITY", state:"STATE", zip:"ZIP", country:"COUNTRY"}
        save
    end if
end tell'
```

## Character Escaping for AppleScript

Before inserting values into AppleScript strings:
- Replace `\` with `\\`
- Replace `"` with `\"`
- Replace newlines with `\n`

## Google Contacts Sync

After writing to Apple Contacts, sync to Google Contacts using the GWS People API MCP tools. This is the backup mirror — Apple Contacts is always the primary.

## Important Rules

1. **NEVER create a contact without user confirmation.** Always present the assembled record and wait for explicit approval.
2. **Always check for duplicates first** via the server API before creating.
3. **Apple Contacts is the primary.** Google is the sync mirror.
4. **Anti-fabrication:** Do not guess or fill in contact fields the user hasn't provided. If a field is unknown, leave it empty.
