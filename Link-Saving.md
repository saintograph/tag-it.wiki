# Storage

> Storage Library Used: localForage\
> Database type: Indexed DB\
> Documentation: https://github.com/localForage/localForage

# Object Model

> Type: JSON\
> Properties: id, address, timestamp
> > id: Unique ID generated for each JSON object\
> > address: URL from the active browser tab\
> > timestamp: Current timestamp from the system

# Pseudo-code

`function GENERATE_ID`
> `RETURN new UNIQUE_ID`\
`END`

`function GET_CURRENT_TIMESTAMP`
> `RETURN current date/time in JSON format`\
`END`

`function SAVE_URL`
> `urlObject ←new JSON object`\
> `urlObject address ←get URL from active browser tab`\
> `urlObject id ←GENERATE_ID`\
> `urlObject timestamp ←GET_CURRENT_TIMESTAMP`\
> `save urlObject`\
`END`

`function FROM_CLIPBOARD`
> `urlObject ←new JSON object`\
> `urlObject address ←get URL from clipboard <-validate URL`\
> `urlObject id ←GENERATE_ID`\
> `urlObject timestamp ←GET_CURRENT_TIMESTAMP`\
> `save urlObject`\
`END`
	

# Implementation

saveURL(): Triggered by the saveLinkButton event listener
* Calls chrome.tabs.query to retrieve the url
* Creates the JSON object
* Calls the localforage.setItem to persist the object in Indexed DB as a key/value pair

generateID(): Generates the unique ID for each object saved in the Indexed DB
* Returns a unique id to be used as the id property value on the JSON object

getCurrentTimeStamp(): Gets the current timestamp from the system
* Returns the current timestamp to be used as the timestamp property value on the JSON object

clipboardlink(): 
* Retrieves URL from clipboard validated using validation check
* Creates the JSON object
* Calls the localforage.setItem to persist the object in Indexed DB as a key/value pair

# Sample object

| Key  | Value |
| ------------- | ------------- |
| "kkk088pv9gj7uvczpa"  | "{"id":"kkk088pv9gj7uvczpa","address":"https://www.google.com/","timestamp":"2021-01-30T17:43:56.707Z"}"  |









``````