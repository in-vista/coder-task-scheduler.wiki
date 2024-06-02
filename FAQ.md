FAQ

# When I make an HTTP request with an authorization token I get back Unauthorized and the header is gone

If a request is made to an API and a redirect is applied by the API then the HttpClient removes the authorization header for security before redirecting the request to the redirected URL. To get behind the redirect URL you can set a breakpoint where the request is executed. Then when the response comes back, which is Unauthorized, the `RequestUri` of the request contains the URL on which the Unauthorized was given. Compare this with the URL initially sent and modify it as needed.

# After creating a new version of the WTS, I get a message that MySql.Data.dll is the wrong version

It sometimes happens that when a publish is done to create a new version of the WTS an incorrect version of the MySql.Data.dll is put in the folder. In this case, check that in the release folder (one folder higher) does have the correct version and copy it.