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

## License
Copyright 2021 Jeppen
   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

     http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.