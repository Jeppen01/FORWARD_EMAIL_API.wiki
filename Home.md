Welcome to the FORWARD_EMAIL_API wiki!

The project is a .net Core implementation of the https://forwardemail.net/.
The webservice is described with swagger.

# Configuration

To use the solution, there are 2 ways. 
1) Modify the Startup.cs and set the following string parameters manually:

`g_AppSettings.api_user = Configuration["api_user"];`

`g_AppSettings.DomainName = Configuration["DomainName"];`

After the modification

`g_AppSettings.api_user = "njasnjdkjasndkjasd"; //from https://forwardemail.net/en/my-account/security`

`g_AppSettings.DomainName = "discoparty.lu"; //your linked domain`

2) Set the secrets using command prompt

`dotnet user-secrets init`

then

`dotnet user-secrets set "api_user" "njasnjdkjasndkjasd"`

then

`dotnet user-secrets set "DomainName" "discoparty.lu" `

Press F5 and you are good to go.