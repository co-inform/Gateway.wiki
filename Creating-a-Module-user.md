# Instructions for creating a Module user
* Either use the Browser plugin, a rest client or the Swagger UI for the Gateway API to register a new user
* Verify the email for the user, make sure this is a company email, at least not a personal email
* Tell @andreas or @daffyDukk what email you used for creating the module user. We will change the newly created user to a Module user. Once we changed it and told you so you can obtain the JWT token.

## Quick and easy
1. Go to the [Swagger UI](https://co-inform.github.io/gateway-api/) and choose the /register endpoint
2. Click "try it out"
3. Fill out the email and chosen password of the Module user and the click execute
4. In the Server response section you will now see a JSON response saying {"status": "User Created"}
5. To verify the account you must click the link in a mail sent to the email.
6. Let @andreas or @daffyDukk know and we'll make it a module account coupled to your module(s).

# Obtaining the JWT token for your Module
There are two ways of obtaining a JWT token for your module, one is quick and easy, the other a bit more involved but should be a better long-term solution.

## Quick and easy
1. Go to the [Swagger UI](https://co-inform.github.io/gateway-api/) and choose the /login endpoint
2. Click "try it out"
3. Fill out the email and chosen password of the Module user and the click execute
4. In the Server response section you will now see a JSON response with a token in it. Copy the entire token
5. From now on with every request your module makes to the Gateway it will have to supply a header like

`Authorization: Bearer <your token goes here>`

## More involved
You will have to implement this in code in your service. That means if you get response status 401 when making requests you have to login and retry the request. How to best implement this is up to you but take into account the entire flow of login, check request status for 401, relogin and redo the request etc.

This should be a better solution for the long-term since if the JWT token for some reason is lost/invalidated your service will relogin and obtain a new one to use. The quick'n easy demands hands on by you if/whenever the JWT token needs to be updated.