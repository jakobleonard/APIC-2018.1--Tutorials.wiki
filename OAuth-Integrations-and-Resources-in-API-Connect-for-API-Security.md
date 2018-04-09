# Introduction
The purpose of this tutorial is to introduce the concept of resources in API Connect, and also demonstrate how to leverage OAuth 2.0 providers for End User API Security in API Connect. End User in this tutorial describes 

Resources in API Connect are created at the Cloud, and Provider Organization level. Resources are re-useable artifacts for API Projects and the organizations that implement them. There are 4 types of resources that can be built in API Connect:
1. TLS Profiles- Key store configuration for communication between API Connect services, as well as for external connections to the API Connect services  
2. User Registries- Connections to different IAM systems such as local user registries, LDAP, Open ID Connect and more  
3. Notifications- Integration with Email servers for sending messages and alerts from API Connect
4. OAuth Providers- Configure DataPower to serve as a OAuth 2.0 provider or build connections to OAuth 2.0 providers for API Security

The focus of this tutorial will be on 4, where we will build a resource in API Connect that is a connection to APP ID, as an 3rd Party OAuth 2.0 Provider and then leverage APP ID for end user Authentication. APP ID is an aggregator of OAuth 2.0 providers, so the application developer just needs to integrate with APP ID and then the end users of the application can login with a variety of authenticators (Google, Facebook, Git, etc..)  The below diagram shows how the integration will work during a API Call.

1. Client Application presents the end user a login prompt (login with Google, Facebook, etc..), facilitated through APP ID. To mimic this behavior we have built an example APP, https://cmwalker-token.mybluemix.net/ 
2. APP ID as the OAuth Provider validates the end users identity against the selected platform and returns the client application an access token
3. The client application initiates the api call, providing both the client credentials and the end user authentication (the access token) as part of the api request
4. The DataPower Gateway will validate the access token against APP ID to make sure the token is valid authenticating the end user of the application
5,6,7. . After validating the token the Gateway will then process the request as normal. Processing the API Request, interacting with the back-end services and returning a respond to the client application. 

![](https://github.com/jakobleonard/APIC-2018.1--Tutorials/blob/master/Slide1.png)



# Tutorial:
## Creating and APP ID Connection and Service Credentials:
1. Navigate to https://console.bluemix.net/catalog/services/app-id and create an APP ID 

##Building 3rd Party OAuth Resource 

##Leveraging 3rd Party OAuth Provider for API Security  