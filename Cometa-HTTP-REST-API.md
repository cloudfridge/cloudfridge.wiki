# Cometa HTTP REST API

The REST API is the way devices and application servers interact with the Cometa edge server.

The Cometa API is hosted at api.cometa.io and must be accessed via HTTP or HTTPS. Parameters are provided in the query string, with exception of the message in the publish POST method, that is in the POST body instead.

####Response

A response to a API request is a hash containing at least the response code. If the response code is `"response": "200"`, other attributes may be returned in the response hash.

###Subscribe

    GET /subscribe?<app_name>&<app_key>&<device_id>[&<platform]

Parameters:

* device\_id - the unique device ID (max 32 characters)
* app\_name - the application name
* app\_key - the application authentication key
* platform - (optional) an information string used to identify the device type (max 64 characters)

Successful response:

	{
		"status": "200",
		"heartbeat": "60",
                "epoch": "1376696796"
	}

If the device is successfully subscribed, in the response hash there is a heartbeat frequency in seconds for the device. This is only a hint and devices can decide whether to use it or to ignore it. The HTTP connection is reverted and persisted.

A status other than 200 in the hash, means that the device has not authenticated and the connection closed. 

Subscribing a device to a Cometa hosted application is the authentication process that allow a device to establish a permanent connection with the Cometa server. Authenticating a device involves a 3-way handshaking between the device itself, the application server, and the Cometa server. A device has a limited time to complete the authentication handshake before the Cometa server times out and closes the connection.

The following diagrams illustrates the device authentication process:

![Authentication](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=b3B0IERldmljZSBBdXRoZW50aWNhdGlvbiBTZXF1ZW5jZQpwYXJ0aWNpcGFuACMIAAYNV2ViQXBwABkNQ29tZXRhCgBSBi0-AAkGOiBHRVQgL3N1YnNjcmliZT88YXBwX25hbWU-JjxkAH4FX2lkPgoANwYtPgCBEAY6IENvbm5lYwCBDgVlc3RhYmxpc2hlZCAoImNoYWxsZW5nZSIpAGIJAIEHBjogaHR0cDoveW91cmFwcC9hAIFQCmU_AGELAG8Ja2V5PiYAgQsFAAQGAFIJPgoAgVkGAIEFCkhNQUMoAHIJLCBzZWNyZXQAeAoAgWUIKABHBzoAGhcpAIFYEQCDAAdTAIIZCGQgKCIyMDAiKQplbmQKCg&s=rose)


1. after sending the initial `GET /subscribe` request to the Cometa Server, the device receives a challenge in the response, typically a sequence identifying the connection. The HTTP connection remains open.

2. the device sends the challenge together with the other parameters to the authentication endpoint of the application server. The application server has an opportunity to authenticate the device at this step, for instance checking the DEVICE\_KEY and DEVICE\_ID against a database. If the device is authenticated by the application server, an authorization string is calculated by signing the challenge using the APP\_SECRET.

3. the APP\_KEY and the authorization string returned by the application server are sent to the Cometa Server as "chunked-data", using the HTTP connection established in step 1, which completes the authentication process if signature was calculated correctly.

###Publish

	POST /publish?<device_id>&<app_name>&<app_key>&<auth_signature>

Send a message to the `<device\_id>` subscribed to `<app\_name>`.

Parameters:

* device\_id - the unique device ID (max 32 characters)
* app\_name - the application name registered with Cometa
* app\_key - the application key
* auth\_signature - the authorization signature

The POST body contains the message. The message can be any type, including binary, providing that is not larger than 64 KB.

The authorization signature is a HMAC SHA256 hex digest of the URI.

Successful response:

A device may respond with a reply message that is returned back in the "reply" attribute of the response hash.

	{
		"status": "200",
		"device" : "40:6c:8f:08:7d:5c",
		"reply" : "{ "temperature" : "75.3","humidity":"35.7"}"
	}

###Info

	GET /info?<app_key>[&<app\_name>][&<device_id>]&<auth_signature>

Obtain statistics on devices subscribed to an application and on specific devices.

Parameters:

* app\_key - the application key
* device\_id - (optional) the unique device ID (max 32 characters)
* app\_name - (optional) the application name registered with Cometa
* auth\_signature - the authorization signature

Successful response:

	{
	    "status": "200", 
	    "device": "40:6c:8f:08:7d:5c", 
	    "ip_address": "54.241.16.45", 
	    "heartbeat": "1367769699", 
	    "info": "linux_client", 
	    "stats": {
	        "connected_at": "1367596124", 
	        "messages": "4007", 
	        "bytes_up": "5003423", 
	        "bytes_down": "20023", 
	        "latency": "32"
	    }
	}