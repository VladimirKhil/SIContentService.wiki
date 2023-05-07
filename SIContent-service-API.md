SIContent service provide API which is consumed by SIGame server.

You could integrate SIGame client and SIGame server with custom installation of SIContent service or even with completely different service itself if it implements the same API. Here is the API specification.

# SIGame server integration

To play a custom game package with SIGame server you should provide a PackageInfo object. It's fields are:

* **type**: should be equal to "Content" (0)
* **uri**: package URI relative to SIContent service
* **contentServiceUri**: SIContent service public uri
* **secret**: "admin" user password for accessing sensitive package data from SIContent service

Game server would request package data through **GET {contentServiceUri}{uri}{resourceUri}** requests. Following resource uris should be supported:

* **content.xml**: package content file. Should be protected by secret to disallow other player for accessing its content
* **files.txt**: a list of all package files, including subfolders, relative to package uri. Should be protected by secret to disallow other player for accessing its content
* **[Images|Video|Audio]/file**: media content files. Should be publicity available 

# SIGame client integration

Is you use custom SIGame client, you can upload necessary files to SIContent service in any way you like. If you use an official client, you would need to provide a custom SIContent service uri in client configuration file (that would be clarified here in the future).

Your service should support Package and Avatar Content API:

* **POST /api/v1/content/packages**
* **GET /api/v1/content/packages/{packageHash}/{packageName}**
* **POST /api/v1/content/avatars**
* **GET /api/v1/content/avatars/{avatarHash}/{avatarName}**

Note that GET API returns a link to an object, not an objects itself. That allows to easily check an object presence and to store the object outside the service, somewhere in S3 or CDN storage.