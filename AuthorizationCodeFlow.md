# Authorization Code Flow


>The authorization code flow is suitable for long-running applications (e.g. web and mobile apps) where the user grants permission only once.
>
>If you’re using the authorization code flow in a mobile app, or any other type of application where the client secret can’t be safely stored, then you should use the PKCE extension. Keep reading to learn how to correctly implement it.


1. The Application makes a request for authorization to access user data to the Spotify Accounts Service, which in term prompts the User to Login or otherwise approve the authorization of the Application to access their data. 

2. Once approved, the Applcation makes another request to the Spotify Accounts Service requesting access and refresh tokens. The Spotify Accounts Service returns a response with the access and refresh tokens. 

3. The Application can now use the access token in its requests to the Web API for user data. 

