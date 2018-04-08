The purpose of this tutorial is to introduce the concept of resources in API Connect, and also demonstrate how to leverage OAuth 2.0 providers for End User API Security in API Connect. End User in this tutorial describes 

Resources in API Connect are created at the Cloud, and Provider Organization level. Resources are re-useable artifacts for API Projects and the organizations that implement them. There are 4 types of resources that can be built in API Connect:
1. TLS Profiles- Key store configuration for communication between API Connect services, as well as for external connections to the API Connect services  
2. User Registries- Connections to different IAM systems such as local user registries, LDAP, Open ID Connect and more  
3. Notifications- Integration with Email servers for sending messages and alerts from API Connect
4. OAuth Providers- Configure DataPower to serve as a OAuth 2.0 provider or build connections to OAuth 2.0 providers for API Security

The focus of this tutorial will be on 4, where we will build a resource in API Connect that is a connection to APP ID, as an 3rd Party OAuth 2.0 Provider and then leverage APP ID for end user Authentication. The below diagram shows how the integration will work during a API Call.

1.Client Application presents the end user a login prompt, facilitated through APP ID. To mimic this behavior we have built an example APP, https://cmwalker-token.mybluemix.net/ . You can go through the OAuth flow here and retrieve an access token     


![](https://github.com/jakobleonard/APIC-2018.1--Tutorials/blob/master/Slide1.png)



