Welcome to the mapp-connect-client-java wiki!

Mapp Connect is async API for Mapp Engage. It allows sending messages, updates/create contact profiles, injects e-commerce data(transactions, wishlist, abandoned carts) and locations for GEO.

All incoming data attributes require mapping in integration for every event type to be properly set to destination value.

Within one call you can set another event mapping and for example:

event 'user' with messageId parameter (prepared message Id) will update contact data and send email
event 'transaction' with mappings for user can store order data in Transactional RD, send order email and same time update contact profile with the attributes

This SDK can be used by any application that wants to communicate with Mapp Connect. It wraps up JWT token generation part and all the HTTP communication details.

In order to use it, it's enough to include attached jar file as Java project dependency.


## Example usage

Auth

`MappConnectClient mappConnectClient = new MappConnectClient("https://jamie.g.shortest-route.com/charon", "9c88b780-f470-4e64-a63b-a022f600859e",`
                `"WWbIbZmHxacRrmF4iQ1jHE3SdOZD7RUE");`


Get list of prepared messages

`Map<String, String> messages = mappConnectClient.getMessages();`


Get the list of groups

`Map<String, String> groups = mappConnectClient.getGroups();`


Send contact profile to be processed by Mapp Connect and saved by Engage

`mappConnectClient.sendUser("{\"email\":\"test@xx.xx\"}");`


Each operation can be triggered by sendXxxx method on the client, for now each of them expects the full JSON payload to be provided as an argument.